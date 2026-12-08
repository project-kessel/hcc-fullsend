# Common tasks

How to do each thing, step by step. For the big picture, read [How it works](../README.md#how-it-works) first.

[Review a bump pull request](#review-a-bump-pull-request) · [Change a setting](#change-a-setting) · [Add a repository](#add-a-repository) · [Add a manifest](#add-a-manifest) · [Run the Install workflow by hand](#run-the-install-workflow-by-hand) · [Run, skip or pause a bump](#run-skip-or-pause-a-bump) · [Use the CLI on your machine](#use-the-cli-on-your-machine)

## Review a bump pull request

It is named `chore: bump fullsend_ref to vX.Y.Z in manifests/<name>.yaml`, on the branch `fullsend/manifests-bump-<name>`. It has two comments:

- **Dry-run of `fullsend repos install`**: `passed` or `FAILED`, with the output. When it failed, the pull request is a draft.
- **Release analysis**, in these parts (empty parts are left out):

| Part | What it means | What you do |
|---|---|---|
| **Fix the dry-run** | Install would fail with this manifest. | Push the YAML edit it gives to the branch. |
| **Required in the manifest** | The manifest must change for install to work, or to behave as before. | Push the edit before you merge, unless it says otherwise. |
| **What will change** | No edit is needed, but people will notice a change. | Know it before you merge. |
| **New options** | A new setting could replace or simplify something in the manifest. | Your choice, now or later. |
| **Checked, no action needed** (folded) | What the model looked at and set aside, with the fact that settled it. | Skim it to catch a wrong call. |
| **Outside the manifest** | The release notes mention files that repositories write by hand. | Check those repositories: the model cannot see them. |

Then:

1. **Read the analysis, even when the dry-run passed.** A dry-run cannot tell a change of behavior from a valid configuration.
2. **Fix the manifest if needed.** Push to the branch, and mark a draft ready when it is fixed. Each push gets a new analysis, as a new comment.
3. **Merge.** The Install workflow starts. Its run summary lists the repositories and shows the log of each install.
4. **Each repository merges its pull request**, the way it approves and merges any other.

Good to know:

- **After you push, the pull request is yours.** The Bump workflow stops refreshing it, also when you amend or rebase its commit. If a newer release comes out, it says so once in a comment: edit the pull request yourself, or close it to get a new one.
- **Your commits get no new dry-run.** The analysis then says that the dry-run is from an older commit. For a fresh one, [use the CLI](#use-the-cli-on-your-machine).
- **If the analysis fails,** a comment says so. Run the Analyze workflow again from the checks of the pull request, or read the [release notes](https://github.com/fullsend-ai/fullsend/releases) yourself before you merge.

## Change a setting

1. Edit `defaults` to change every repository of the manifest, or one entry of `github.repos` to change one repository.
2. Open a pull request. GitHub asks the owners of the manifest for a review ([`CODEOWNERS`](../.github/CODEOWNERS)).
3. Merge. The Install workflow runs on one repository when you changed its entry, and on all of them when you changed anything outside the `repos` list.
4. Each repository merges the pull request that install opens in it.

> [!TIP]
> To see what install would do before you merge, run the dry-run [with the CLI](#use-the-cli-on-your-machine) from your branch.

## Add a repository

For the Kessel repositories — inference access, the trace context, and what to do when branch protection blocks the install App — follow the step-by-step [onboarding guide](onboarding-a-repo.md); it covers the same flow with this fork's specifics.

1. **Get the Apps installed** on the repository: the `hcc-fullsend-updater-install` and `hcc-fullsend-updater-dryrun` GitHub Apps. Without them, the workflows cannot reach it.
2. **Add an entry** to the manifest of your team. Copy an existing entry, then set its `name`, its `tracker` and its own `inference.wif_provider` (see fullsend's [inference guide](https://fullsend.sh/docs/guides/getting-started/getting-inference)). Delete the `trace_context` block if the copy has one: it belongs to one repository, and install refuses two entries that share one.
3. **Merge.** The Install workflow runs on the new repository only.
4. **Finish the first install.** Two things can stop it. Both fail the run and are explained in its summary:
   - *The repository uses Jira polling.* The first install needs a Jira token, which the workflow does not have. Do this one [with the CLI](#use-the-cli-on-your-machine), then follow its steps for after a first install.
   - *Install wrote into the manifest* (a `trace_context` block). The workflow cannot commit to `main`. Open a pull request with the diff shown under **Commit this change**.
5. **The repository merges the pull request** that install opened in it.

## Add a manifest

Each team can have its own manifest, with its own owners and its own bump pull requests. The workflows read every `manifests/*.yaml` file, so there is nothing to register.

1. Create `manifests/<team>.yaml`. Start from an existing manifest.
2. Add a line for the file in [`CODEOWNERS`](../.github/CODEOWNERS), so that the team reviews its own manifest.
3. Follow [Add a repository](#add-a-repository) for each repository.
4. Add the manifest to the [README](../README.md): a row in the table of [Manifests](../README.md#manifests), and a badge at the top.

## Run the Install workflow by hand

Use it to:

- **Preview** what a manifest would change, with `dry_run`.
- **Try again** after a failed run, once the cause is fixed.
- **Catch up** when a waiting run was replaced. Runs never overlap, and only the newest waiting run is kept. If several manifest changes merge while a run is in progress, the manifest of a replaced run is not installed.
- **Bring every repository in line.** A merge installs only what it changed. A manual run installs every repository of the manifest.

In the Actions tab, open **Install: manifest on its repos** and choose **Run workflow** on `main`. Or use `gh`:

```bash
# Preview one repository. Writes nothing.
gh workflow run hcc-fullsend-updater-install.yml \
  -f manifest=manifests/hcc-integrations.yaml \
  -f repos=RedHatInsights/pdf-generator \
  -f dry_run=true

# Install every repository of a manifest.
gh workflow run hcc-fullsend-updater-install.yml \
  -f manifest=manifests/hcc-integrations.yaml
```

| Input | Default | Meaning |
|---|---|---|
| `manifest` | empty: all manifests | The manifest to apply, such as `manifests/hcc-integrations.yaml`. |
| `repos` | empty: every repository of the manifest | Only these repositories: `owner/name`, separated by commas. |
| `update_unmanaged` | `true` | Also update the fullsend files that install does not manage. See [Install in detail](reference.md#install-in-detail). |
| `dry_run` | `false` | Run `fullsend repos install --dry-run`, print the other edits, write nothing. |

Run it from `main`: the environment that holds the App key accepts no other branch.

## Run, skip or pause a bump

The Bump workflow runs every day at 13:00 UTC. It proposes the latest release once that release is 3 days old.

- **Run it now:**

  ```bash
  # Dry run (the default): prints what it would propose in the run summary. Opens nothing.
  gh workflow run hcc-fullsend-updater-bump.yml

  # Opens or refreshes the pull requests.
  gh workflow run hcc-fullsend-updater-bump.yml -f dry_run=false
  ```

- **Propose a release before it is 3 days old:** run it with `min_release_age_days`. `0` means no wait.

  ```bash
  gh workflow run hcc-fullsend-updater-bump.yml -f dry_run=false -f min_release_age_days=0
  ```

- **Skip one release:** close its bump pull request without merging. That release is not proposed again for this manifest. The next release gets a new pull request.
- **Take a skipped release after all:** move `fullsend_ref` yourself in a pull request.
- **Pause the daily check:** set the `HCC_FULLSEND_UPDATER_ENABLED` variable to something other than `true`. Manual runs still work, and merged manifest changes are still installed.

## Use the CLI on your machine

The Install workflow runs the `fullsend` CLI. You need it yourself in two cases: the first install of a repository with Jira polling, and a dry-run of a branch that is not merged yet.

```bash
fullsend repos status  -f manifests/hcc-integrations.yaml            # the state of each repository
fullsend repos install -f manifests/hcc-integrations.yaml --dry-run  # what install would do
fullsend repos install -f manifests/hcc-integrations.yaml            # do it
```

- Add repository names at the end to work on those only.
- Use the CLI of the release that the manifest pins, so that the CLI and the manifest agree.
- Run `install` without `--dry-run` from an up-to-date `main` only.

After a first install by hand:

1. **Open a pull request with the manifest change.** Install wrote a `trace_context` block into the entry, in the manifest on your machine. Without it, the next install refuses the repository.
2. **Let the Install workflow finish the job.** The CLI does not update the [non-managed files](reference.md#install-in-detail). The workflow does: it runs on that repository when the pull request of step 1 is merged.

The [repo management guide](https://fullsend.sh/docs/guides/getting-started/repo-management) says how to get the CLI and what access it needs. The [CLI reference](https://fullsend.sh/docs/cli/repos#jira-polling) says how to pass the Jira token.
