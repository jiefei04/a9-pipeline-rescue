# Prompts used to read pipeline logs

AI used: my school's Claude account, as a log reader only (per CLAUDE.md: explain, don't fix).
I made every fix and wrote every bug card myself. Pasted logs and file listings are abbreviated below as `[pasted ...]`.

---

## 1. Lint failure (issue #2, PR #3)

**Prompt**

> Here is the failing log from my pipeline. Which stage and step failed, which line proves it, and what is the most likely root cause? Explain only, don't give me the fix.
>
> `[pasted output of gh run view <run-id> --log-failed | tail -40]`

**Answer**

Stage and step: The failure is in the Lint job, at the step "Run ruff check portal". The log prefix on every line (`Lint Run ruff check portal`) is job name, then step name. Because `--log-failed` only prints failed steps, nothing else in the pipeline (build, push, deploy) is shown here, and any jobs that depend on Lint likely never ran.

The line that proves it: Two lines together:

* `portal/app.py:13:8: F401 [*] 'json' imported but unused` is the actual finding. It names the file, line 13, column 8, and the rule (F401).
* `##[error]Process completed with exit code 1.` is what turned that finding into a failed step. Ruff exits non-zero whenever it reports any violation, and the Actions runner treats a non-zero exit as failure. `Found 1 error.` confirms the count.

Most likely root cause: Line 13 of `portal/app.py` has `import json`, but nothing in the file uses `json`. Ruff's F401 rule (pyflakes "unused import") flags this, and since the lint step is a hard gate with no `--exit-zero` or warn-only setting, a single violation fails the whole job. The code snippet in the log shows `import datetime`, `import json`, `import os`, `import socket` in sequence, so `json` was probably left behind after code that used it was removed or refactored, or it was added speculatively and never used.

This is a style/static-analysis failure, not an environment, dependency, credentials, or infrastructure problem. The env block (region, image path, Python 3.12) is just context printed at the top of the step and isn't implicated.

One small note on your first command: its error was unrelated to the pipeline. `gh run view` just needed a run ID when run non-interactively, which your second command supplied.

---

## 2. Test failure: analyst sees unmasked email (issue #4, PR #5)

**Prompt 1**

> Here is the failing log from my pipeline. Which stage and step failed, which line proves it, and what is the most likely root cause? Explain only, don't give me the fix.
>
> `[pasted Test log: 1 failed, 5 passed, test_rbac_analyst_sees_masked_email]`

**Answer 1**

Stage and step: The failure is in the Test job, at the step "Run python -m pytest -q portal/tests". Lint evidently passed this time, since the failed-step log now shows Test instead. The progress line `...F..` and the summary `1 failed, 5 passed in 0.14s` show that exactly one of six tests failed.

The lines that prove it:

* `FAILED portal/tests/test_app.py::test_rbac_analyst_sees_masked_email - AssertionError` names the failing test.
* `portal/tests/test_app.py:37: AssertionError` pins it to line 37, the `assert "m***@example.com" in page and "mary.smith@example.com" not in page` line (marked with `>` in the traceback).
* `##[error]Process completed with exit code 1.` is what turns the pytest failure into a failed pipeline step.

Most likely root cause: The test logs in as the user `ana` (an analyst) and expects the rendered page to show masked emails like `m***@example.com` and to hide the real `mary.smith@example.com`. The page that came back instead contains unmasked emails. The visible tail of the HTML shows `giulia.r@example.it` in plain text in the customer table. So the application is returning raw email addresses to the analyst role, meaning the masking logic isn't being applied for that user.

The assertion has two halves joined by `and`, and pytest's truncated message doesn't say which half failed, but the evidence points to the masked string being absent and the plaintext being present. Possible reasons, in rough order of likelihood:

1. The role-based masking rule in `portal/app.py` isn't triggering for `ana`, for example a role check that doesn't match how `ana` is assigned the analyst role, or masking that was accidentally removed or bypassed.
2. The masking function runs but doesn't cover every row or field, or its output format differs from what the test expects (for instance a different mask pattern than `m***@example.com`).
3. The test's expectations are stale relative to the data (for example, `mary.smith@example.com` may no longer be the first or only row), though this seems less likely given plaintext emails are visibly leaking.

Since the other five tests pass and the failure is an assertion rather than an exception or import error, this is a genuine behavior mismatch in the app's RBAC/masking path, not an environment, dependency, or infrastructure problem. If real, it's also the more serious kind of failure: a data-governance control not being enforced, which is exactly what this test exists to catch.

**Prompt 2**

> `[pasted output of grep -n -i -E "mask|role|analyst|ana" portal/app.py and cat -n portal/app.py]`

**Answer 2**

This confirms the root cause, and it's narrower than my earlier guesses.

The line: `portal/app.py` line 52.

```python
shown = email if a["role"] in ("owner", "steward", "analyst") else mask(email)
```

The tuple on that line includes `"analyst"`, so for `ana` (role `analyst`) the condition is true and `shown` is the raw email. `mask(email)` is only reached by a role not in that tuple, and the only four users are owner, steward and two analysts, so in practice no user is ever masked. The `else` branch is dead code.

Why the test fails: `test_rbac_analyst_sees_masked_email` logs in as `ana`, expecting `m***@example.com` and no `mary.smith@example.com`. Because the analyst role is in the "see the real email" list, the page contains `mary.smith@example.com` and never contains `m***@example.com`. That matches the plaintext emails visible in the log's HTML tail, such as `giulia.r@example.it`.

Evidence the test is right and the code is wrong: the comment on the same line says `# RBAC: analysts see masked email`, and the module docstring describes analysts as the restricted role. The code contradicts its own comment. The most likely origin is that `"analyst"` was added to the tuple, by mistake or while the task was being set up, so the tuple that was meant to list the privileged roles also lists the one that should be masked.

What I got wrong earlier: I listed several possible causes, including a role check not matching `ana` and a mask format mismatch. Both are ruled out. `ana`'s role is correctly `analyst` (line 27), and `mask()` (lines 42-44) would produce exactly `m***@example.com` for `mary.smith@example.com`. The masking function is fine; it just never gets called for analysts.

The ABAC rule on lines 50-51 (EU analysts see only EU rows) is separate and isn't implicated here.

---

## 3. Build failure: no OIDC token (issue #6, PR #7)

**Prompt 1**

> Here is the failing log from my pipeline. Which stage and step failed, which line proves it, and what is the most likely root cause? Explain only, don't give me the fix.
>
> `[pasted Build log and cat -n .github/workflows/deliver.yml]`

**Answer 1**

Stage and step: The failure is in the Build job, at the step "Run google-github-actions/auth@v2". Lint and Test evidently passed this time, since Build only runs after Test succeeds (`needs: test`) and the failed-step log now shows Build. The step never got far enough to authenticate to Google Cloud, so nothing was built or pushed.

The line that proves it: The `##[error]` line:
`google-github-actions/auth failed with: gitHub Actions did not inject $ACTIONS_ID_TOKEN_REQUEST_TOKEN or $ACTIONS_ID_TOKEN_REQUEST_URL into this job.`
The `with:` block printed above it shows the action received sensible inputs (a workload identity provider and a service account), so the configuration values themselves were present. The failure came a fraction of a second later (02:38:58.70), when the action looked for the OIDC token variables and found them missing.

Most likely root cause: The workflow's top-level `permissions` block (lines 19-21 of `deliver.yml`) grants only `contents: read` and `pull-requests: read`. It does not grant `id-token: write`. When a `permissions` block is specified, every permission not listed is set to `none`, so the runner has no authority to mint an OIDC token and never injects those two environment variables into the job. The auth action depends on that token to exchange for Google credentials through workload identity federation.

The file's own header comment (line 8) says the design relies on "short-lived OIDC token (id-token: write)", so the intent is clearly there but the permission is absent from the file. That is exactly what the error message points to as the likely cause.

What it is not:

* A fork problem. The error also mentions forks, which don't receive OIDC tokens, but this run came from your own repo's push to main (Build is skipped on pull requests), so that explanation is much less likely.
* A wrong variable or Google-side misconfiguration. The provider and service account values were passed in correctly, and the failure happened before any call to Google was made. If the permission were fixed, a bad provider path, a missing IAM binding for the service account, or a mismatch with the repo in the provider's attribute condition could surface as a different error at this same step, but this log doesn't show that yet.

One thing to expect next: the same `auth@v2` step is used in `deploy-dev` and `deploy-prod`, and they inherit the same top-level permissions, so they would hit this identical error once reached. That is a consequence of the same root cause, not a separate problem.

**Prompt 2**

> How do I grant id-token: write only to the jobs that need it, instead of the whole workflow?

**Answer 2**

Put a `permissions` block inside each job that needs it, and keep the top-level block as the minimal default. A job-level `permissions` block replaces the top-level one for that job rather than merging with it, so each job must list everything it needs.

Which jobs need it: the three that call `google-github-actions/auth@v2`: `build`, `deploy-dev` and `deploy-prod`. `lint`, `test` and `release` don't touch Google Cloud, so they keep the top-level permissions.

What each of those jobs needs:

* `id-token: write` for the OIDC token.
* `contents: read` for `build`, because it runs `actions/checkout`. Since the job-level block replaces the top-level one, leaving `contents: read` out would drop it to `none` and checkout would fail on a private repo. `deploy-dev` and `deploy-prod` have no checkout step, so they technically don't need it, but listing it does no harm.
* `pull-requests: read` isn't needed by any of these three, so you can omit it.

What it looks like:

```yaml
permissions:            # top-level default stays minimal
  contents: read
  pull-requests: read

jobs:
  build:
    name: Build
    needs: test
    if: github.event_name != 'pull_request'
    runs-on: ubuntu-latest
    permissions:
      contents: read    # for actions/checkout
      id-token: write   # for the OIDC token used by auth@v2
    ...

  deploy-dev:
    name: Deploy dev
    needs: build
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    ...

  deploy-prod:
    name: Deploy prod (needs approval)
    needs: [build, deploy-dev]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    ...
```

Notes:

* `release` is unaffected by this change, but be aware that it runs `gh release create`, which needs `contents: write`. Your top-level block only grants `contents: read`, so that job will likely fail with a permissions error once it's reached. It's the same kind of problem, and the same technique fixes it: give `release` its own `permissions: contents: write`.
* The `id-token: write` permission only lets the job request a token. Whether Google accepts it still depends on the workload identity provider and the service account binding on the GCP side, which is separate from this workflow file.

---

## 4. Deploy dev failure: container not healthy (issue #8, PR #9)

**Prompt**

> Here is the failing log from my pipeline. Which stage and step failed, which line proves it, and what is the most likely root cause? Explain only, don't give me the fix.
>
> `[pasted Deploy dev log and cat -n portal/Dockerfile]`

**Answer**

Stage and step: The failure is in the Deploy dev job, at the step "Deploy the image to Cloud Run (dev)". Build and the OIDC auth now work: the log shows credentials injected (`GOOGLE_APPLICATION_CREDENTIALS`, project variables), the image pushed to Artifact Registry by digest, and `gcloud run deploy` actually reaching Cloud Run ("Deploying new service...", "Setting IAM Policy...done"). The failure comes later, at revision creation.

The line that proves it:
`ERROR: (gcloud.run.deploy) Container failed to become healthy. Startup probes timed out after 4m (1 attempts with a period of 4m each).`
Together with the preceding `Creating Revision....failed` and `Deployment failed`, this says Cloud Run started the container but the startup probe never got a successful response. `##[error]Process completed with exit code 1.` is what turns that into a failed step. The timestamps back it up: revision creation began around 03:09:40 and failed at 03:18:17, roughly the probe window plus overhead.

Most likely root cause: A port mismatch in `portal/Dockerfile`. Cloud Run's startup probe checks the port the container is expected to listen on, which defaults to 8080 and is passed to the container as the `PORT` environment variable. The Dockerfile sets `ENV PORT=8080` and `EXPOSE 8080`, but the start command on line 14 is:
`CMD exec gunicorn --bind :5000 --workers 1 --threads 4 app:app`
Gunicorn is hard-coded to bind to port 5000, ignoring `PORT`. So the app starts fine inside the container, but nothing is listening on 8080, the probe never connects, and Cloud Run gives up after 4 minutes. The container isn't crashing; it's healthy on the wrong port. That's why the log shows a timeout rather than an application traceback.

Why this fits the evidence:

* The failure is a probe timeout, not an image pull error, permissions error, or crash loop. Those would produce different messages.
* `app.py` itself is not the problem. Its `app.run(... port=int(os.environ.get("PORT", 8080)))` line is under `if __name__ == "__main__":`, which gunicorn never executes, so the app's own port logic is bypassed. The listening port is decided entirely by the gunicorn flag.
* The Dockerfile contradicts itself (`PORT=8080` and `EXPOSE 8080` versus `--bind :5000`), which is the typical shape of a planted or leftover bug.

A secondary thing to be aware of: the workflow's dev smoke test calls `$URL/health`, but `app.py` only defines `/healthz`. Once the port issue is cleared, that step would likely fail with a 404, so it's a separate problem you can expect to hit next, not part of this failure.

---

## 5. Deploy dev smoke test 404 (issue #10, PR #11)

**Prompt**

> Here is the new failing log. Which step failed, which line proves it, and what is the root cause (file and line)? Explain only.
>
> `[pasted Smoke test log: curl: (22) The requested URL returned error: 404]`

**Answer**

Step: The Smoke test step of the Deploy dev job. The previous failure is cleared: the Cloud Run deploy step succeeded this time, the service has a live URL (`a9-jiefei04-portal-dev-r4t2qj432q-uc.a.run.app`), and the container is now answering requests on the right port. The step that ran and failed is the one after it.

The line that proves it:
`curl: (22) The requested URL returned error: 404`
followed by `##[error]Process completed with exit code 22.` Exit code 22 is curl's code for an HTTP error response when `-f` (fail on error) is set. The echoed script in the log shows the first command in the step is `curl -fsS "$URL/health"`, and it is the only curl that runs before the failure. The failure came at 03:27:34.5997, about 0.4 seconds after the step started, which fits a single quick request being rejected. Because the `bash -e` shell exits on the first failing command, the `/version` check and the "smoke test passed" summary line never ran.

The 404 itself tells you the server is up and routing requests; it just has no route at that path. A dead or unreachable service would produce a connection error or a 5xx, not a 404.

Root cause (file and line): `.github/workflows/deliver.yml`, line 109:

```
curl -fsS "$URL/health"
```

The workflow probes `/health`, but the app only defines `/healthz`: `portal/app.py`, line 114-116:

```python
@app.route("/healthz")
def healthz():
```

Flask returns 404 for any undefined route, so `/health` fails while `/healthz` would return `{"status": "ok", ...}`. This is a path mismatch between the workflow and the app, not a problem with the deployment itself. It is the secondary issue I flagged at the end of my last answer.

Corroborating detail: the prod job's smoke test (line 141) already uses `/healthz`, so the repo is inconsistent with itself. That suggests the dev check's path is the odd one out, though the log alone can't say whether the intended fix is in the workflow or in the app's routes.

What comes next: the `/version` check on line 110 is written as optional (it only emits a warning if it fails), so it won't block anything. And since `/version` isn't defined in `app.py` yet, which matches the comment "Your lab stories (#1 /version...)" in the module docstring, you would see that warning rather than a failure.

**My verification**

* Line numbers were stale. The AI read an older copy of deliver.yml. `grep -n` showed the line had moved to 115 (and the prod check to 150) after earlier fixes.
* Switching the smoke test to `/healthz` did not work. `curl -i` against the live dev service returned Google's own 404 page, because Cloud Run reserves paths ending in `z`. I added a `/health` route to the app instead (see #10).

---

## 6. Deploy prod skips the approval gate (issue #12, PR #13)

**Prompt**

> `[pasted output of gh api .../environments, grep -n -A5 "Environments" setup_a9.sh, and grep -n -A8 "deploy-prod:" deliver.yml]`
>
> Deploy prod ran without waiting for my approval. Why? Which file and line is the root cause?

**Answer**

Why it didn't wait: The `deploy-prod` job points at an environment named `production`, but the approval rule is configured on an environment named `prod`. Those are two different environments, and only the one with the reviewer rule can pause a job.

The evidence:

* Your `gh api .../environments` output lists three environments: `dev` (no rules), `prod` (one `required_reviewers` rule naming `jiefei04`), and `production` (`"protection_rules": []`, no rules at all).
* `.github/workflows/deliver.yml`, line 131, shows `name: production` under `deploy-prod`'s `environment:` block.
* GitHub matches the name literally. When a job references an environment that has no protection rules, it runs straight through. `production` has none, so there was nothing to wait for. The `prod` environment, which does have your approval gate, is never referenced by any job.

Root cause (file and line): `.github/workflows/deliver.yml`, line 131: `name: production`. It should refer to the environment that carries the approval rule, which is `prod`.

How `production` exists at all: `setup_a9.sh` (lines 63-67) only creates `dev` and `prod`. Nobody created `production` deliberately. GitHub auto-creates an environment the first time a workflow job references a name that doesn't exist yet, with no protection rules. So the first run that reached `deploy-prod` created an empty `production` environment and sailed through it.

Why it was easy to miss: The job's display name is "Deploy prod (needs approval)" (line 124), which reads as though approval is built in. But the display name is just a label. The gate lives entirely in the environment the job references, and the workflow references the wrong one. It's the same kind of naming mismatch as the `/health` versus `/healthz` issue, a string in one place that doesn't match the string in another.

One consequence to be aware of: because the run already went through, the production deployment happened without review. The workflow file is the only thing that decides which environment a job uses, so nothing about the `prod` environment's configuration needs to be wrong for this to have happened. The reviewer rule itself looks correct.

---

## 7. Deploy prod smoke test hits reserved /healthz (issue #14, PR #15)

No new prompt. Same Cloud Run reserved-path limitation I found in #10, so I reused that finding and confirmed `/health` on the live prod service before changing line 150.

---

## 8. Release fails with HTTP 403 (issue #16, PR #17)

**Prompt**

> `[pasted Release log and grep -n -A4 "  release:" deliver.yml]`
>
> Release failed with HTTP 403. What is the root cause (file and line), and what is the least-privilege fix?

**Answer**

Root cause (file and line): `.github/workflows/deliver.yml`, the `release` job starting at line 153. It has no `permissions:` block (lines 153-157 go straight from `runs-on` to `steps:`), so it inherits the workflow's top-level block at lines 19-21, which grants only `contents: read` and `pull-requests: read`.

The line that proves it:
`HTTP 403: Resource not accessible by integration (https://api.github.com/repos/jiefei04/a9-pipeline-rescue/releases)`
"Resource not accessible by integration" is GitHub's wording for a `GITHUB_TOKEN` that lacks the permission an API call needs. The call was `POST /repos/.../releases`, which is what `gh release create` makes, and creating a release requires `contents: write`. The log shows `GH_TOKEN: ***`, so the token was passed in correctly. It authenticated fine and was then refused for lack of scope. Everything upstream (lint, test, build, both deploys) succeeded, so this is the first job in the pipeline that needs to write to the repository itself.

This is the problem I flagged when we fixed the OIDC permissions: the `release` job would need `contents: write`, and I noted it would likely fail once reached.

Least-privilege fix: Add a job-level `permissions` block to `release` only, and leave the top-level default alone:

```yaml
  release:
    name: Release
    needs: deploy-prod
    runs-on: ubuntu-latest
    permissions:
      contents: write     # needed to create the release and its tag
    steps:
      ...
```

Why this is the minimal form:

* Job level, not workflow level. Raising the top-level block to `contents: write` would give every job, including lint and test, write access to the repo. Only `release` needs it.
* Nothing else listed. A job-level block replaces the top-level one, so `release` drops to `pull-requests: none`, which it doesn't use. `--generate-notes` reads merged PRs through the release API under `contents`, so it doesn't need `pull-requests`.
* Checkout still works. `contents: write` includes read access, so `actions/checkout` on line 155-ish is covered without also listing `contents: read`.
* No `id-token`. This job doesn't talk to Google Cloud, so it shouldn't get the OIDC permission.

One thing to check if it still returns 403: the repository's Settings → Actions → General → "Workflow permissions" can cap the token at read-only for the whole repo. A job-level `permissions` block can reduce what that setting allows but cannot exceed it in some configurations, so if the 403 persists after the YAML change, that setting is the next place to look.
