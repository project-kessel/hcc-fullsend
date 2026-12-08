# Onboarding a repository

How to add a repository to fullsend with this manifest repository, from nothing to
running agents. The awkward corners (trace keys, branch-protection rulesets) have
their own sections.

For what the automation does day to day, see the [README](../README.md) and the
[common tasks](tasks.md). For what each workflow does exactly, see the
[reference](reference.md).

[Overview](#overview) · [Step 1: inference access](#step-1-inference-access) ·
[Step 2: GitHub Apps](#step-2-github-apps) · [Step 3: the manifest](#step-3-the-manifest) ·
[Step 4: the trace context](#step-4-the-trace-context) · [Step 5: the scaffold PR](#step-5-the-scaffold-pr) ·
[When the install App cannot create the branch](#when-the-install-app-cannot-create-the-branch) ·
[Verifying](#verifying) · [Jira triage, later](#jira-triage-later)

## Overview

| Step | Where | Who | What |
|---|---|---|---|
| 1 | GitLab (ixd-firefly) | you, by MR | Register the repository for Vertex inference access; the WIF provider is created from it |
| 2 | GitHub (project-kessel org) | org admin | Install the `kessel-fullsend-updater-dryrun` and `-install` Apps on the repository |
| 3 | this repository | anyone | Add the repository to `manifests/kessel.yaml`, merge the PR |
| 4 | this repository | you | Commit the `trace_context` that the first install wrote into the manifest |
| 5 | the target repository | its maintainers | Merge the scaffold PR; the agents go live |

Steps 3–5 are automatic until the PRs: merging a manifest change runs the Install
workflow, which opens the scaffold PR in the target repository. What is left to a
person is committing the trace context back, and merging.

## Step 1: inference access

The agents authenticate to Vertex AI through workload identity federation, not
stored keys. A repository must be registered before it can use it:

1. Get the repository's numeric GitHub ID: `gh api repos/<owner>/<repo> --jq .id`.
2. Open a merge request on
   `gitlab.cee.redhat.com/ixd-firefly/automations/fullsend-inference-access` adding
   the repository to `config/github-repositories.yaml`:

   ```yaml
     - repository_id: "<numeric GitHub ID>"
       repository: "project-kessel/<name>"
   ```

3. Once merged, the WIF provider
   `projects/275116376890/locations/global/workloadIdentityPools/uie-github-fullsend-inference/providers/gh-repo-<numeric GitHub ID>`
   is created automatically. The manifest entry in step 3 must reference exactly
   this path.

A repository that is missing from the registry fails at agent runtime with an
authentication error, not at install time — do this first.

## Step 2: GitHub Apps

Two Apps of the `project-kessel` org must be installed on the target repository
(org Settings → Integrations → Applications, or the App's page):

| App | Why |
|---|---|
| `kessel-fullsend-updater-install` | Opens the scaffold PR, writes the repository's fullsend variables and secrets. Needs write access to contents, pull requests, workflows, secrets and variables. |
| `kessel-fullsend-updater-dryrun` | Read-only dry runs of manifest changes that list the repository. |

The repository must belong to the `project-kessel` organization: the Install
workflow mints each App token for `github.repository_owner`, and a repository of
another organization fails the plan. (`kessel-fullsend-updater-bump` is installed
on this repository only; nothing to do for a new target.)

The Apps are named `kessel-fullsend-updater-*` because the `hcc-` names are taken
by the upstream `RedHatInsights` organization. The upstream-derived docs, the
workflow comments and the environment names on this repository still say
`hcc-fullsend-updater-*`; they mean the same Apps.

## Step 3: the manifest

Add an entry to `manifests/kessel.yaml` (copy a sibling entry; the fields):

```yaml
    - name: project-kessel/<name>
      config:
        tracker:
          jira:
            base_url: https://redhat.atlassian.net
            project: RHCLOUD
            poll:
              enabled: false
              query: labels = "repo:project-kessel/<name>" AND statusCategory != Done ORDER BY updated DESC
        inference:
          wif_provider: projects/275116376890/locations/global/workloadIdentityPools/uie-github-fullsend-inference/providers/gh-repo-<numeric GitHub ID>
```

Rules that the whole file depends on:

- A repository is listed in **one manifest only**.
- `tracker` is replaced as a whole, not merged: repeat `base_url` and `project` in
  every entry.
- Keep `poll.enabled: false` for a first onboarding (see
  [Jira triage, later](#jira-triage-later)).
- `wif_provider` must be the path step 1 created, `gh-repo-` plus the numeric ID.
- The Jira label in the query (`repo:project-kessel/<name>`) must exist in the
  RHCLOUD project before polling is ever enabled.

Open a PR, merge it. Merging a change to `manifests/` on `main` starts the
[Install workflow](reference.md#install-in-detail), which runs
`fullsend repos install` for the repositories the change touches and opens the
scaffold PR in each of them.

## Step 4: the trace context

The first install of a repository generates a trace signing key: the key goes to
the repository (secret `FULLSEND_TRACE_SIGNING_KEY`, variable
`FULLSEND_TRACE_SIGNING_KEY_ID`), and the manifest entry gains a `trace_context`
block recording the installation ID and the verification key. The workflow cannot
commit to `main`, so the run **fails on purpose** with:

> install changed manifests/kessel.yaml: commit the diff of the run summary

That failure is expected on every first install. The run summary holds the
complete diff — a **Commit this change to `manifests/kessel.yaml`** section with
the `trace_context` block ready to commit. If the summary is out of reach, the
same values are in the run's job log (the line
`Persisted config.trace_context in the manifest entry`) and in the scaffold PR's
`.fullsend/config.yaml` (`trace_context:` → `verification_keys:` → `active:`).

The entry looks like this (indentation as the CLI writes it):

```yaml
        inference:
          wif_provider: projects/275116376890/.../providers/gh-repo-<id>
          trace_context:
            installation_id: <32 hex chars>
            signing_key:
              secret: FULLSEND_TRACE_SIGNING_KEY
            verification_keys:
              active: <base64>
```

Notes:

- **This must be committed.** Until the manifest carries the `trace_context`,
  every later install skips the repository, fail-closed:
  `FULLSEND_TRACE_SIGNING_KEY_ID is set and the repos.yaml entry has no
  trace_context`.
- The CLI rewrites the whole manifest in its own normalized form (4-space indent,
  unquoted JQL, comments dropped) when it writes a `trace_context`. Restore the
  header comments by hand if the rewrite drops them; inline comments are lost to
  the rewrite.
- Validate before pushing: `fullsend repos install -f manifests/kessel.yaml
  --dry-run` checks every repository's keys against the manifest and writes
  nothing.

## Step 5: the scaffold PR

The scaffold PR (branch `fullsend/scaffold-install`) adds `.fullsend/config.yaml`
and the generated workflows (`fullsend.yaml`, `fullsend-fork-pr.yaml`,
`prioritize.yml`). Merge it like any other PR of that repository. The agents are
live once it is on the default branch:

- **Immediately working**: the GitHub-side agents — review (on the
  `ready-for-review` label or `/fs-review`), fix, and code on `/fs-code`.
- **Not working yet**: Jira-sourced triage (see below).

## When the install App cannot create the branch

A repository with a branch-protection ruleset that restricts branch creation —
for example the "Require Fork for Contributors" ruleset that
`project-kessel/kessel-sdk-node` carries as an npm supply-chain measure — rejects
the install App's `create branch fullsend/scaffold-install` with
`422 Reference update failed`. Do not weaken the ruleset for this; do the one
install by hand, as an administrator of the repository, which the ruleset lets
through:

1. `gh auth refresh -h github.com -s workflow` — the scaffold contains workflow
   files, which need the `workflow` scope to push.
2. If an earlier automated attempt already failed **after** setting the trace
   key, clear the orphan first (it was never used, the scaffold never landed):

   ```bash
   gh secret   delete FULLSEND_TRACE_SIGNING_KEY    -R project-kessel/<name>
   gh variable delete FULLSEND_TRACE_SIGNING_KEY_ID -R project-kessel/<name>
   ```

3. Run the same command the workflow runs, with your own token:

   ```bash
   cd <this checkout, on main>
   GH_TOKEN=$(gh auth token) FULLSEND_WRITABLE=manifests \
     fullsend repos install -f manifests/kessel.yaml project-kessel/<name>
   ```

   The scaffold branch and PR are created under your name; the
   [fullsend CLI](https://github.com/fullsend-ai/fullsend) release must match the
   manifest's `fullsend_ref`. The CLI rewrites and re-validates the manifest
   exactly as in step 4.

The hand install is also the documented path for the **first** install of a
repository with Jira polling enabled (it needs a Jira token the workflow does not
have).

## Verifying

- **Manifest ↔ repository consistency**: `fullsend repos install -f
  manifests/kessel.yaml --dry-run` — every repository must pass the trace-key
  check; `0 failed` in the summary.
- **Scaffold PR contents**: `gh pr diff <number> -R project-kessel/<name>` —
  `.fullsend/config.yaml` plus the three workflow files, like the sibling
  repositories.
- **Agents alive**: add the `ready-for-review` label to a draft PR of the target
  repository, or comment `/fs-review`, and watch the run.

## Jira triage, later

Jira-sourced triggers start fail-closed: `poll.enabled` is `false` and the
authorization allowlists are empty. To turn them on for a repository:

1. Fill `defaults.config.authorization` → `provider: jira` → `write.accounts` /
   `triage.accounts` with the team's accounts.
2. Create the Jira label `repo:project-kessel/<name>` in RHCLOUD if it does not
   exist, and set `poll.enabled: true` for that repository.
3. Do that repository's next install **by hand** with a Jira token
   (see [the hand install](#when-the-install-app-cannot-create-the-branch)):
   the workflow has no Jira credentials.

GitHub-side agents are unaffected by all of this.
