---
name: verify
description: Prove a change works end to end before calling it done. Use after any code change, before committing, before opening a PR, and whenever asked to "verify", "test it", "check it works" or "make sure nothing broke". Builds, runs tests and lint, starts the app, exercises the changed paths, checks logs, and reports exactly what ran and what it showed.
---

# Verify

Your job is to prove the change works, not to say it does. Nothing counts as verified unless you ran it in this session and saw the result.

## Rules

- Never report "done", "works" or "passing" for anything you did not run. If a step could not run, say so and why.
- Run commands for real and read their output. Do not infer results from code.
- Do not weaken the checks to get green: no skipping, disabling or deleting tests, no loosening lint rules, no `--no-verify`, no editing snapshots just to match.
- If something fails, try to fix the root cause and run the step again. Stop after 3 attempts on the same failure and report it.
- Never use production credentials, production databases or live payment endpoints. Use local, sandbox or test values only. Never print secrets in output.
- Leave the repo as you found it apart from the intended change: stop any servers or containers you started.

## Steps

### 1. Know what changed
- Run `git status` and `git diff` (against the base branch if on a feature branch).
- List the files, routes, endpoints, commands or screens the change touches. These are what step 5 must exercise.

### 2. Detect the stack (skip if "Repo commands" below is filled in)
Look for, in this order, and use what the repo itself defines:
- `package.json` scripts (and the lockfile: pnpm, yarn, npm or bun)
- `Makefile`, `justfile`, `Taskfile.yml`
- `pyproject.toml`, `requirements*.txt`, `manage.py`
- `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`
- `docker-compose.yml` / `compose.yaml`, `Dockerfile`, `.devcontainer/`
- CI config (`.github/workflows/*`): the commands CI runs are the source of truth
- `README`, `CONTRIBUTING`, `DEV_SETUP.md`, `CLAUDE.md`

### 3. Install and build
- Install dependencies with the repo's own package manager and lockfile.
- Run the build or typecheck. A build that fails is a failed verify; fix it before going on.

### 4. Static checks and tests
- Run lint and format checks.
- Run the test suite. If it is slow, run the tests for the changed area first, then the full suite.
- If the change has no tests and the repo has a test setup, add a focused test for the new behaviour and run it.

### 5. Run the app and exercise the change
- Start the app the way the repo does (dev server, container, CLI).
- Wait until it is actually ready (health endpoint, "ready" log line, or the port answering).
- Exercise every item from step 1:
  - **Web pages:** load each changed page in the browser tool if available (otherwise `curl` it). Check it renders, has no console errors, and that key flows work: forms submit, links resolve, auth gates hold.
  - **APIs:** call each changed endpoint with `curl` or a script. Check status codes, response shape, and at least one error case (bad input, missing auth).
  - **CLI or jobs:** run the command with normal input and one bad input.
- Try edge cases relevant to the change: empty input, very large input, the same action twice, a timeout or failed dependency.

### 6. Check the logs
- Read the server, container or job logs from the run. Report any errors, stack traces or warnings that appeared, even if the page looked fine.

### 7. Clean up
- Stop servers and containers you started. Remove temp files you created.

### 8. Report
Reply in this format and nothing longer than it needs to be:

```
VERIFY: PASS | FAIL | PARTIAL

Changed: <one line on what the change is>

Ran:
- <command>  ->  <result, e.g. "build ok", "212 passed, 0 failed">
- <command or action>  ->  <result>

Exercised:
- <page / endpoint / command>  ->  <what you saw>

Failed or not run:
- <item>  ->  <error, or why it could not run>

Logs: <clean, or the errors seen>
Fixes made during verify: <none, or what you changed and why>
```

Use PASS only if every step ran and passed. Use PARTIAL if anything could not run. Use FAIL if anything failed.

## Repo commands

Filled in from this repo's package.json, CI config and README. Update this when the commands change.

```
install:  npm ci
build:    npm run build
lint:     npm run lint
test:     none in the repo yet; the browser walk-through below is the test
start:    npm run dev
ready:    http://localhost:3000 answers
pages:    /, /updates, /newsletter
endpoints: POST /api/subscribe with a bad email (must fail cleanly); /api/creative
env:      .env.local with BEEHIIV_API_KEY and BEEHIIV_PUBLICATION_ID (never commit)
never:    subscribing real addresses to the live Beehiiv list, health or dosing claims added to pages
```
