---
layout: post
title:  "Out of GitHub Actions minutes? Run a free self-hosted runner on your MacBook"
date:   2026-12-07 12:00:00 +0700
categories: [devops, github-actions]
---

A private repository on GitHub's Free plan gets 2,000 Actions minutes a month. That sounds like a lot until a busy week
of pull requests, security scans and two or three Next.js builds per push uses it up in days. When the minutes are
gone and there is no budget to go over, GitHub doesn't slow down. It refuses to start the job:

> The job was not started because recent account payments have failed or your spending limit needs to be increased.

If you can't add a payment method, there is a way out that costs nothing: a **self-hosted runner**. Jobs that run on
your own machine don't count against the hosted-minutes quota
([GitHub docs](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners)).
This post sets one up on a MacBook, and shows the one workflow change that lets you switch between your Mac and GitHub's
runners with a single repository variable.

### When this is a good idea (and when it isn't)

- **Good:** a private repo, a solo developer or a small trusted team, CI that needs no production secrets.
- **Not good:** a public repo. GitHub recommends against self-hosted runners there, because anyone can open a pull
  request that runs code on your machine.
- **Trade-off:** the Mac has to be on, awake and online. If it's off, jobs wait in the queue. That is why the toggle
  below matters.

### Step 0: don't run it as your own user

A workflow runs whatever the repository tells it to, including install scripts from a dependency that a bot bumped
last night. On a hosted runner that is a throwaway VM. On your Mac it is your account, with your SSH keys, browser
sessions and files.

Create a separate standard (non-admin) macOS user in System Settings, Users & Groups, and do everything below logged in
as that user (fast user switching, or `su` in a terminal). GitHub's own
[hardening guide](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions#hardening-for-self-hosted-runners)
says the same: treat a self-hosted runner as a machine that executes untrusted-ish code.

### Step 1: a container engine

Many workflows use Docker (a database, a scanner image). Install [OrbStack](https://orbstack.dev/) or Docker Desktop
for that user, start it, and check:

```bash
docker ps
```

### Step 2: download the runner

In the repository, go to **Settings, Actions, Runners, New self-hosted runner**. Choose **macOS**, and pick the
architecture that matches your Mac:

```bash
uname -m   # arm64 on Apple Silicon, x86_64 on Intel
```

Choose **ARM64** on Apple Silicon. The x64 build also runs, through Rosetta, but it is slower. The page shows the exact
commands for the current version. They look like this:

```bash
mkdir actions-runner && cd actions-runner
curl -o runner.tar.gz -L https://github.com/actions/runner/releases/download/v<VERSION>/actions-runner-osx-arm64-<VERSION>.tar.gz
echo "<SHA256 from the page>  runner.tar.gz" | shasum -a 256 -c    # must print: OK
tar xzf runner.tar.gz
```

Don't skip the checksum line. It is the only check that the download is what GitHub published.

### Step 3: register it

The same page gives you a registration token. It expires in about an hour and is for one registration, but treat it like
a password: don't paste it in chat or commit it.

```bash
./config.sh --url https://github.com/OWNER/REPO --token <TOKEN> --name macbook
```

The prompts:

- **Runner group:** press Enter for `Default`. (Typing your runner name here gives "Could not find any self-hosted
  runner group", a common slip.)
- **Name of runner:** `macbook`, or whatever you like. It is only a display name.
- **Additional labels:** optional. The runner always gets `self-hosted`, `macOS` and `ARM64` (or `X64`). You can match
  on those and skip custom labels.
- **Work folder:** press Enter.

### Step 4: start it

```bash
./run.sh
```

You should see `Listening for Jobs`. Back on the Runners page it turns **Idle**. To keep the Mac from sleeping while
jobs are queued:

```bash
caffeinate -i ./run.sh
```

If you prefer a background service, `./svc.sh install && ./svc.sh start` works, but a launchd service doesn't inherit
your shell's `PATH`. Put the directories your jobs need (for example Docker's) in a file named `.env` in the runner
folder, such as `PATH=/usr/local/bin:/opt/homebrew/bin:/usr/bin:/bin`, and restart the service.

### Step 5: point the workflow at it, with a way back

The obvious change is `runs-on: [self-hosted, macOS, ARM64]`. The problem is that it is a one-way door: when your Mac
is off, every job waits, and you have to edit and push a workflow to get back to GitHub's runners.

Use a repository variable instead:

```yaml
jobs:
  test:
    runs-on: ${{ fromJSON(vars.CI_RUNNER || '"ubuntu-latest"') }}
```

- Variable **unset**: the job runs on `ubuntu-latest`, as before.
- Variable `CI_RUNNER` set to `["self-hosted","macOS","ARM64"]` (Settings, Secrets and variables, Actions,
  **Variables** tab): the job runs on your Mac.
- Mac closing for the weekend, or the limit reset? Delete the variable. No commit needed.

It must be valid JSON, because `fromJSON` parses it. The `vars` context is available in `runs-on`.

### Step 6: what is different from `ubuntu-latest`

A Mac is not a Linux runner, and a few things bite:

- **No service containers.** `services:` (and `container:` jobs and Docker-based actions) are Linux-only
  ([GitHub docs](https://docs.github.com/en/actions/using-containerized-services/about-service-containers)). The job
  fails at startup. Start the database yourself in a step instead. It works on hosted Linux runners too, so one
  workflow serves both:

  ```yaml
  env:
    PG_CONTAINER: pg-${{ github.run_id }}-${{ github.run_attempt }}
  steps:
    - name: Start Postgres
      run: |
        docker run -d --rm --name "$PG_CONTAINER" -p 55432:5432 \
          -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=app_test postgres:15-alpine
        # Check over TCP: during first boot the server listens on the socket only.
        for _ in $(seq 1 40); do
          docker exec "$PG_CONTAINER" psql -h 127.0.0.1 -U postgres -d app_test -tAc 'select 1' >/dev/null 2>&1 && exit 0
          sleep 2
        done
        echo "postgres did not start" >&2; exit 1
    # ... your steps, with DATABASE_URL=postgres://postgres:postgres@localhost:55432/app_test ...
    - name: Stop Postgres
      if: always()
      run: docker rm -f "$PG_CONTAINER" || true
  ```

  A non-default port (`55432`) leaves any Postgres you already run locally alone.
- **Old tools.** macOS ships bash 3.2 and BSD `sed`/`date`. `sed -i` needs `sed -i ''`, and newer bash features
  (`mapfile`, associative arrays) are missing. Keep shell steps portable.
- **CPU architecture.** An Apple Silicon Mac pulls `arm64` images. If something only exists as `amd64`, pass
  `--platform linux/amd64` and expect it to be slower.
- **One job at a time per runner.** Jobs that ran in parallel on GitHub queue up behind each other, so a pull request
  takes longer end to end.

### Step 7: keep deploys off the Mac

Only move jobs that need no secrets: lint, type checks, tests, builds, scanners. Keep anything that deploys, with
production tokens in a GitHub Environment, on GitHub-hosted runners. A machine that runs pull-request code should never
be holding the keys to production.

### Check that it works

```bash
gh api repos/OWNER/REPO/actions/runners -q '.runners[] | {name, status, busy}'
```

`status` should be `online`. Open a pull request and watch the job get picked up. The first run is where macOS
differences show up, so expect to fix one or two steps.

### Housekeeping

- **Deleting the runner folder does not unregister it.** Run `./config.sh remove --token <REMOVAL_TOKEN>` first (the
  Remove option on the Runners page shows the token), or delete the offline entry from the page.
- Run Docker cleanup now and then (`docker system prune -af`), because every job leaves images behind.
- Consider `./config.sh ... --ephemeral`: the runner takes one job, then unregisters, so each job starts clean. The
  cost is that you have to register it again after each job unless you script that.
- Update the runner when GitHub asks. Old versions stop receiving jobs.

### Takeaways

- Self-hosted jobs don't use your hosted minutes, so a spare Mac is a free CI box for a private repo.
- Run it as a separate low-privilege macOS user, and never give it production secrets.
- A repository variable in `runs-on` gives you an off-switch: delete it and you are back on GitHub's runners.
- Service containers don't exist on macOS runners. Start the database with `docker run` in a step.
- It is a stopgap, not a system. If you need always-on CI, a small Linux VPS is closer to `ubuntu-latest`, and cutting
  wasteful runs (path filters, cancel-in-progress, skipping drafts) often helps more than any runner.
