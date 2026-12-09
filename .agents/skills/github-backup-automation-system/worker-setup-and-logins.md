---
name: worker-setup-and-logins
scope: codebase-github-backup-automation-system
description: >-
  Runbook for installing and scheduling the backup worker (make setup, scripts/setup.sh) and for its logins
  (GitHub App manifest, device flow, destination and OpenRouter logins, the keychain-backed credential store).
---

# Backup Worker Setup & Logins

> [!IMPORTANT]
> **CODEBASE-SPECIFIC SCOPE**: This skill is strictly specific to the **Holdfast** repository (`github-backup-automation-system`) backup worker in `src/services/github-backup-worker/`.

---

## 1. Commands

| Task | Command |
| :--- | :--- |
| Install on a machine (build, login offer, schedule) | `make setup` (`scripts/setup.sh install`; `ARGS=--dry-run`, `ARGS="--generate-only DIR"`, `ARGS="--scheduler systemd\|launchd\|cron"`) |
| Update, status, uninstall | `make update`, `make status`, `make uninstall` (`ARGS=--purge-credentials`) |
| Register the GitHub App (once per owner) | `make github-app` (`ORG=<org>`), then enable Device Flow and install the app as printed |
| GitHub login | `make login-github` (`ARGS=--from-gh`, `ARGS="--profile destination --from-gh"`, `ARGS="--store file"`) |
| OpenRouter login | `make login-openrouter` (`ARGS=--no-browser`); `github-backup-worker auth token openrouter` prints the key |
| Inspect | `github-backup-worker auth status` (never prints secrets), `github-backup-worker version` (`--json` for programs) |
| Update a customer worker | the dashboard's **Update** (installed at the next hourly check), or `github-backup-worker update` (`--check`, `--rollback`) on the machine |
| Windows | `scripts/setup.ps1` (untested) |

The human runs these. Agents must not start browser logins, write the owner's keychain, install timers or disable the legacy system timer (`/etc/systemd/system/github-backup.timer`) on their own; the scripts never run `sudo`.

## 2. Architecture

- `credentials/`: the store. Secrets go to the OS keychain through `github.com/zalando/go-keyring` (service `github-backup`, keys `github:source`, `github:destination`, `openrouter:default`); without a keychain, or with `--store file`, to `credentials.json` (0600, directory 0700) in `config.Dir()` (`os.UserConfigDir()/github-backup`). `credentials.json` also indexes every login without keychain secrets. Keychain calls time out (`config.KeychainTimeout`).
- `githubauth/`: device flow and refresh (`github.com/login/...`, `GITHUB_SERVER_URL`), `gh auth token` import, and `StoredTokens`, the run's `config.TokenProvider` (stored login first, `EnvTokens` only when nothing is stored, refresh before `config.TokenRefreshMargin`, rotated refresh tokens stored again, a bad_refresh_token re-reads the store).
- `githubapp/`: `manifest.json` (public, contents and metadata read, no webhook) and the manifest flow; `github-app.json` holds the app's client id and secret (the private key and webhook secret are dropped).
- `openrouter/`: PKCE login; `internal/loopback` serves the local callback pages (Host-checked), `internal/browser` opens pages.
- `internal/app/githubaccess.go`: how a run uses the logins: installation discovery (`discovery.Lister.Installations`) for GitHub App tokens with `GITHUB_DISCOVERY=auto`, the private-destination check tokens, and the destination login as a scoped `gitexec.BasicAuthHeader` for an `https://` `BACKUP_REPO_PATH`.
- Two builds (ADR 0023): the owner build (`go build`; `make setup`, the worker image, releases) and the customer build (`go build -tags customer -ldflags "-X github.com/MishraShardendu22/github-backup/src/services/github-backup-worker/internal/app.ticketKeys=<RUN_TICKET_PUBLIC_KEYS>"`), which the docs image hands out with `scripts/install-worker.*`. `internal/app/build_customer.go` and `build_owner.go` set `const customerBuild`; `runpass.go` checks the run pass, including that its issuer is the address the machine is linked to (a machine linked by a LAN IP must link again with the address the server publishes). `controlPlaneOptions` sets `NoProxy` in the customer build, and `trust.go` removes `SSL_CERT_FILE`/`SSL_CERT_DIR` at the start of `run()` and after every env load (`loadEnv`, never `config.LoadEnv` directly), so a relay at the real address needs a trusted certificate for the server's name (a CA in the OS or user store) and a hosts or DNS entry: more effort than a proxy variable, not more than the customer's own rights. The customer build refuses `DATABASE_URL`/`POSTGRES_URL` (`run`, `verify`), refuses to run unlinked (dry runs too), has no `migrate`, prints `Runs: linked to ...` or `Runs: not linked (...)`, and its `version` ends in `(customer build)`. The installers' hourly launcher starts `run --scheduled` only when `auth status` matches `^Runs: linked`.
- Updates (issue #238): the worker's release is the top entry of `src/platform/workerrelease/releases.json` at its commit. `run --scheduled` of a linked worker first reports it (`updateBeforeRun` in `internal/app/update.go`, `POST /v1/agent/update`), before `config.Load` and before any GitHub login is read: the check reads only `HOLDFAST_CONTROL_PLANE_URL` (or its old name `GHB_CONTROL_PLANE_URL`), whether `DATABASE_URL` is set (`config.LoadLink`) and the stored agent token, so a wrong backup or login setting stops the run but not the update. Keep it that way: a setting the check does not need must not be able to fail it. When the account queued an update, the customer build takes the update lock (`<program>.update.lock`), downloads only from the address the installer recorded next to the program (`github-backup-worker.download-url`; the answer's `download_url` must match it), checks `SHA256SUMS.sig` with the embedded keys of `src/platform/workerrelease/worker-signing.pub` (`workerrelease.VerifySums`, at most two keys; tests swap `releaseSigningKeys` for throwaway keys, never commit a real one) and the archive against the signed `SHA256SUMS`, unpacks the download as the candidate `<program>.check` (`<name>.check.exe` on Windows), probes `version --json` of the candidate (customer build, announced release newer than its own, this platform, run-pass keys kept), swaps it in keeping `.old` (`internal/selfupdate`) and reports the new release with `customer: true`. A refused candidate, and one whose swap fails, is deleted (`Discard`); nothing ever installs a file under the candidate name, and a start deletes one it finds (`applyPendingUpdate`). `.new` (`.new.exe`) is only the pending name of an accepted candidate: on Windows the renames and deletes are tried again for about 2 seconds while another program holds the file (`retry`, sharing violation or access denied), and only when it is still held does the candidate become `.new.exe`, which the failure report names and the next start installs (`ApplyPending`). `Install` deletes an older pending file first, so a later update that succeeds leaves none for a start to put over the newer program. `update --rollback` takes the same lock and passes the previous program through the pending name; the installers delete `.new`/`.old` (`.new.exe`/`.old.exe`) on every install, so a pending download never replaces a reinstalled release, and the candidate and a left update lock (`<program>.update.lock`, and `<program>.update.lock.<pid>-<time>` from a takeover) too when they remove the program. On the server a queued update expires 7 days after it was queued (`tenancy.AgentUpdateExpiry`), where the queue is read (`ListAgents` when the server offers updates, `ReportAgent`, `RequestAgentUpdate`), with no background job: `update_expired_at` on the agent, audit `agent.update_expired`, and the dashboard's **Update expired** and **Queue again**. The owner build never replaces itself. Tests of the swap use a temporary program (`updater.exe`), never the test binary.

## 3. Invariants

1. A stored login that cannot be read fails the run; never fall back to environment tokens (it would list less and mark repositories missing).
2. No installation is an error, never an empty listing.
3. Tokens never appear in argv, URLs, `.git/config`, logs or `auth status`.
4. Scheduled units call `%h/.local/bin/github-backup-worker` in the worker directory. A coordinated machine (`DATABASE_URL` in the repository's root `.env`, or linked) whose worker has schedule slots (its `run --help` names "schedule slot") gets one hourly `run --scheduled` at a minute fixed per machine, which backs up at the account's slot and serves requested runs; otherwise the weekly `run --scheduled` plus the hourly `run --pending-only`, and a plain `run` with no hourly job when the built worker lacks those flags. Re-running setup moves a machine between the two (after linking, unlinking or adding a database: `make update`).
5. Customer-only behaviour is a plain `if customerBuild` branch in `internal/app`; the owner build stays unchanged (no `ticket_nonce`, every mode). The customer build checks the run pass after the run started and claimed its requests and before any GitHub or storage call, and fails the run through the normal recording path when it does not verify.
6. An update never fails the backup run it starts, and nothing replaces the program unless `SHA256SUMS.sig` verifies with a built-in key (the private key lives only in the Actions secret `WORKER_RELEASE_SIGNING_KEY`, never on the server), its archive matches `SHA256SUMS` and the download reports the announced release; a worker change customers should install adds a `releases.json` entry (`urgent` for security fixes or lost backups); the doc-map check fails worker code changes without one unless a commit says `Docs-Not-Needed:`. Never let the control plane alone choose where an update downloads from.
7. `scripts/setup.sh` stays bash 3.2 portable (no associative arrays, `mapfile`, `${var,,}`, `sed -i`, `readlink -f`, `date -d`), prints every change under `--dry-run` and writes nothing.

## 4. Testing

```bash
go test -race ./src/services/github-backup-worker/...   # keyring.MockInit, httptest fakes, fake HOME
go vet -tags customer ./src/services/github-backup-worker/...
go test -race -tags customer -run Customer ./src/services/github-backup-worker/...   # the customer build (customer_test.go, customer_update_test.go)
bash tests/install_worker_test.sh                        # the docs site's installers
bash tests/setup_script_test.sh                          # also re-runs itself in the bash:3.2 image when present
```

Tests must never reach the real keychain (call `keyring.MockInit()` in `TestMain` of any package that opens the store), GitHub or OpenRouter (use `internal/fakegithub`, which also serves the GitHub App OAuth flow and installations), or real schedulers (stand-in `systemctl`, `loginctl`, `launchctl`, `crontab` on `PATH`).
