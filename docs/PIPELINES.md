# CI/CD pipelines

`generate:pipeline` writes a thin provider pipeline, the shared shell scripts it
calls, and a `.env.pipeline` test environment — all at their canonical paths:

```bash
php artisan generate:pipeline github fortrabbit   # .github/workflows/ci.yml + scripts/ci/* + .env.pipeline
php artisan generate:pipeline bitbucket webhook   # bitbucket-pipelines.yml + scripts/ci/* + .env.pipeline
php artisan generate:pipeline github none         # checks only — no deploy steps, secrets or deploy-hook.sh
php artisan generate:pipeline                     # prompts for the provider and the deploy-hook host
php artisan generate:pipeline github fortrabbit --force   # overwrite existing files without asking
```

## The shared scripts

All logic lives in **`scripts/ci/*.sh`** — the YAML only wires them up, so both
providers run byte-identical sequences and every stage reproduces locally
(`bash scripts/ci/test.sh`):

- `bootstrap.sh` — composer install, `cp .env.pipeline .env`, Nova publish (only
  with `laravel/nova`), then a lockfile-strict Node install. When the pipeline
  needs to authenticate composer against a private or licensed registry it reads
  a `COMPOSER_AUTH` secret — offered automatically for Nova projects, or forced
  on/off for any project with `boot-up.pipeline.composer_auth`. The package
  manager is **detected from the committed lockfile at run time**, so switching
  from npm to pnpm never requires regenerating.
- `lint.sh` / `build.sh` / `test.sh` — three parallel status checks: Pint (only
  when installed), frontend build + an `artisan optimize` round-trip (mirrors
  what the deploy scripts run, so un-cacheable config or routes fail CI instead
  of the deploy), and the test suite with finalize/project commands around
  `migrate --force`.
- `deploy-hook.sh` — POSTs the environment's deploy webhook with retries, HTTPS
  enforcement and status checking. It always sends the `User-Agent: fortrabbit`
  header fortrabbit's webhook endpoint requires (without it, fortrabbit answers
  403); other hosts ignore it. Omitted when you pick the `none` host.

## Checks

Checks run on every pull request and on pushes to the deploy branches, against
in-memory SQLite unless `pipeline.env` says otherwise. `.env.pipeline` carries
the test configuration — commit it; the generated `APP_KEY` is only ever used
in CI.

The PHP version comes from your `composer.json` `require.php` (setup-php on
GitHub, the `laravelsail/php{XY}-composer` image on Bitbucket).

### Shared checks (GitHub)

A project that requires both `laravel/pint` and `larastan/larastan` gets a
`checks` job instead of the lint job. It calls the reusable
[`laravel-checks`](https://github.com/IGNE-Agency/github-workflows) workflow,
which runs `pint --test` and `phpstan analyse` with the project's own
`pint.json` and `phpstan.neon`. The deploys wait for it like any other check.

`pipeline.shared_checks` names the workflow (default
`IGNE-Agency/github-workflows/.github/workflows/laravel-checks.yml@v1`). That
repository is private to the IGNE-Agency organisation: a repository elsewhere
sets `shared_checks` to `null`, which keeps the lint job. Bitbucket always
runs `lint.sh`.

## Deploys

Deploys are **environment-scoped**: `boot-up.pipeline.branches` maps each branch
to a deployment environment. The defaults:

| Branch    | Environment   |
| --------- | ------------- |
| `develop` | `development` |
| `staging` | `staging`     |
| `main`    | `production`  |

Create each environment on your provider (GitHub → Settings → Environments;
Bitbucket → Repository settings → Deployments) and give **each one** a
`DEPLOY_HOOK` secret holding that environment's deploy trigger URL. The command
prints a single `DEPLOY_HOOK` entry that lists every environment and where to
find its value for the host you picked (fortrabbit, Laravel Forge, or a generic
webhook).

- An unset hook skips that deploy with a notice.
- A green push deploys only its own branch's environment; in-flight deploys are
  never cancelled.

No deploy-hook host yet? Pass `none` (or pick it at the prompt) to generate a
**checks-only pipeline**: lint, build and test still run on pull requests and on
pushes to the mapped branches, but the deploy steps, `DEPLOY_HOOK` secrets and
`deploy-hook.sh` are omitted. Rerun `generate:pipeline` with a host later to add
the deploys.

## Secrets & next steps

After generating, the command prints, in order:

- a **table** of the secrets/variables to create (one `DEPLOY_HOOK` row covering
  every environment, plus `COMPOSER_AUTH` when applicable);
- a **guidance section per secret** — the exact settings path and, for
  `DEPLOY_HOOK`, where each environment's value comes from on your deploy-hook
  host;
- a **"Good to know"** block of informational notes (branch-protection checks,
  the fortrabbit `User-Agent` requirement, how an unset `DEPLOY_HOOK` behaves,
  how to remap branches);
- a **"Next steps"** list of the actions to take — commit the files, add the
  secrets to your repository, and (Bitbucket) enable Pipelines once.

## Commit-time checks

`php artisan generate:git-hooks` installs a tracked pre-commit hook that runs
the pipeline's Pint check locally before each commit (requires `laravel/pint`).
The hook lives in `.githooks/` and is shared by pointing
`git config core.hooksPath` at it — commit `.githooks/` so the whole team gets
it. Git never enables hooks from a repository by itself; `php artisan app:up`
does it on every clone.

The hook checks what CI will check, and only that:

- **The staged contents, not the working tree.** A file with unstaged edits is
  checked as it will be committed, so a hook that passes is a lint job that
  passes.
- **Pint's own file selection.** Pint runs on a copy of the staged files without
  explicit paths — exactly how the lint job runs it — so its default excludes
  (`_ide_helper*.php`, Blade views) and the staged `pint.json` apply.

When it blocks a commit it says how to fix it, with commands ready to paste:

```text
==> Commit aborted: Pint found code style issues in the staged changes.

    The CI lint job runs the same check (vendor/bin/pint --test). To fix it:

    1. Let Pint format the files:

      vendor/bin/pint \
        app/Http/Controllers/UserController.php

    2. Stage the formatted files:

      git add \
        app/Http/Controllers/UserController.php

    3. Commit again.
```

It also warns when a file to fix has unstaged changes that `git add` would sweep
in, explains a file Pint cannot parse, and gives directions instead of "command
not found" when PHP or Pint is missing — looking for Herd's and Homebrew's PHP
itself first, because GUI git clients run hooks without your shell profile. The
hook needs Pint 1.15 or newer.

The lint job prints the same fix when it fails, and on GitHub Actions adds it as
an annotation on the run's summary.

## Extending the pipeline

Three config surfaces let you extend a generated pipeline without replacing the
generator. `generate:pipeline` regenerates its files from this config every run,
so reruns are **idempotent** — nothing is ever duplicated, and files it does not
manage are never touched.

### Inject steps

`boot-up.pipeline.steps` splices extra steps into a generated job. Each step
attaches to a **job anchor** — `lint` (only with Pint), `build`, `test`, or
`deploy` — `before` or `after` that job's own step:

```php
'pipeline' => [
    'steps' => [
        [
            'id' => 'notify-slack',   // unique — drives validation and idempotency
            'job' => 'test',          // lint | build | test | deploy
            'position' => 'after',    // before | after
            'name' => 'Notify Slack',
            'run' => 'bash scripts/ci/notify.sh',
            'env' => ['WEBHOOK' => '${{ secrets.SLACK_WEBHOOK }}'], // GitHub only
            'provider' => 'github',   // optional — omit to inject into every provider
        ],
    ],
],
```

On GitHub the step renders as a job step (with its optional `env` block). On
Bitbucket it renders as a `script` line (per-line `env` is a GitHub concept —
expose values as repository/deployment variables instead, which are already in
the environment).

### Add files

`boot-up.pipeline.files` emits extra whole files verbatim. Give each a relative
`path` and exactly one of `contents` (inline) or `stub` (a file read verbatim,
relative to the project root):

```php
'pipeline' => [
    'files' => [
        [
            'path' => '.github/workflows/nightly.yml',
            'stub' => 'stubs/nightly.yml',
            'provider' => 'github',   // optional
            'executable' => false,    // optional — chmod 0755 when true
        ],
    ],
],
```

### Override the test environment

`boot-up.pipeline.env` changes the generated `.env.pipeline`. Keys the template
already has are replaced in place, new keys are appended as a block at the end,
and values are written verbatim — quote them yourself when a value has spaces
or a `#`:

```php
'pipeline' => [
    'env' => [
        'DB_CONNECTION' => 'mysql',
        'DB_DATABASE' => 'laravel',
        'DB_USERNAME' => 'root',
        'DB_PASSWORD' => '',
    ],
],
```

`APP_KEY` stays with the command: the committed key is kept across
regenerations and `--regenerate-app-key` mints a new one, so leave it out.

### Validation

Configuration is validated before anything is written, so a mistake fails the
run cleanly (and leaves your files untouched) rather than emitting broken YAML:
unknown job anchors, duplicate step ids, an invalid `position`, an unknown
`provider`, a missing `run`, absolute or `..` paths, a file with both/neither
`contents` and `stub`, and missing stub files all produce an actionable error.

## Custom git providers

Using GitLab or something else? Register your own generator — see
[Extending the package](EXTENDING.md#custom-git-providers).
