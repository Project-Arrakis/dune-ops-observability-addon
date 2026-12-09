# Releasing

This repository follows the organization's release requirement, Requirement 34: one release scheme for every repository. This page is the add-on's side of it: what the files are, what the maintainer runs, and what an installation pins to. *Operator* decides and approves, *maintainer* runs the tag and release commands, *Admin* is the GitHub role.

## The scheme in short

- Versions are SemVer. A tag is `vX.Y.Z` (final), `vX.Y.Z-beta.N` (feature-complete, on a test target) or `vX.Y.Z-rc.N` (frozen except fixes, every check green, evidence complete). `-alpha.N` exists but is never published. The stage is dotted (`rc.10` sorts above `rc.9`).
- **`addon.json`, `package.json` and `package-lock.json` hold the target `X.Y.Z`, never the stage** (the version shown in `web/index.html` stays `rX.Y.Z`, as `scripts/check-version-consistency.js` already requires). The stage lives only in the tag.
- **The final is the same commit as the last accepted `-rc.N`**, tagged again. A fix is a new commit and the next `-rc.N`. An accepted beta is not promoted: its commit gets `-rc.1` first.
- Tags are annotated, made on a commit that is on `main`, and never moved, renamed or deleted (a documented emergency repair approved by the operator is the one exception). A mistake is answered by a new tag.
- Only a final release is marked Latest.
- **Tagging is publishing**: pushing the tag runs `.github/workflows/release.yml`, which creates the GitHub release.

## The files

| File | What it does |
|---|---|
| `addon.json`, `package.json`, `package-lock.json` | The target version (both version fields of the lockfile). |
| `scripts/release-check.mjs` | The tag check and the pre-tag check, the release notes from `CHANGELOG.md`, the check-run gate, and the lookup of the candidate behind a final. Standard library only; it changes nothing. |
| `.github/workflows/release.yml` | On a `v*` tag (or run by hand on `main` with an existing tag): verify, then create or resume the release as a draft, fill the notes, attach the package, checksum and SBOM, publish. |
| `test/release-check.test.js` | The tests of the script. |

The tag check fails unless: the tag has the right shape; the three manifests hold exactly the tag without `v` and without the stage; `CHANGELOG.md` at the commit has a non-empty `## [X.Y.Z] - YYYY-MM-DD` section; the commit is on `origin/main`; the tag is annotated and points at that commit; and, for a final tag, an annotated `-rc.N` tag of the same `X.Y.Z` points at the same commit. The workflow also requires every check run of the commit to have finished and succeeded, with `Unit Tests` and `CI Gate` among them.

## Cutting a release (the maintainer)

`<FULL_SHA>` is the full 40-digit commit id of the merged release PR.

1. **Release PR** (branch `release/X.Y.Z`, own issue): set the three manifests and the version in `web/index.html` to `X.Y.Z`; in `CHANGELOG.md` move the entries under `## [X.Y.Z] - date` (the PR's merge date) and keep `## [Unreleased]` above it; link the evidence. Merge it.
2. **Pre-tag check**, on the merged commit, before any tag exists:

   ```
   git fetch origin --tags
   node scripts/release-check.mjs check --tag vX.Y.Z-rc.1 --ref <FULL_SHA> --pre-tag
   node scripts/release-check.mjs notes --tag vX.Y.Z-rc.1 --ref <FULL_SHA>
   gh api "repos/<OWNER>/<REPO>/commits/<FULL_SHA>/check-runs?per_page=100" --paginate > runs.json
   node scripts/release-check.mjs checks --json runs.json --require "Unit Tests" --require "CI Gate"
   ```

   Each must print `ok` (or the notes). The pre-tag check also fails when the tag name is already taken: a tag is never moved, take the next number. The last command is the gate the workflow runs after the tag exists; a red or unfinished check there would leave a tag that cannot be released, so it is run first. Tag creation is the last step.
3. **Tag the candidate** (Admin only, once the tag ruleset is on):

   ```
   git tag -a vX.Y.Z-rc.1 <FULL_SHA> -m "dune-ops-observability-addon X.Y.Z release candidate 1"
   git push origin refs/tags/vX.Y.Z-rc.1
   ```

   The workflow validates and packages the add-on, creates a draft, writes the notes from the changelog section, attaches the zip, its checksum and the SBOM, and publishes a pre-release that is not Latest. If a step fails, fix the cause and run the workflow again from the Actions tab with the tag as input: it resumes the same draft and never moves the tag. A release that is already published is left alone.
4. **Run the candidate on the test target**, record the evidence and the operator's acceptance. A fix goes in as an ordinary PR that adds its line under the same `## [X.Y.Z]` section, and the next candidate is tagged.
5. **Promote**: the final is the same commit as the last accepted `-rc.N`.

   ```
   node scripts/release-check.mjs check --tag vX.Y.Z --ref <FULL_SHA> --pre-tag
   git tag -a vX.Y.Z <FULL_SHA> -m "dune-ops-observability-addon X.Y.Z"
   git push origin refs/tags/vX.Y.Z
   ```

   The workflow attaches the candidate's package, checksum and SBOM to the final unchanged, after checking the package against its recorded checksum; it never publishes a rebuild. It writes the same notes and publishes the final as Latest. (The zip is not guaranteed to be byte-reproducible, which is why a final promotes instead of rebuilding.)

A production emergency may shorten only the time a candidate spends on the test target. It never skips the `-rc.N`, the same-commit rule or the evidence, and the shortening, its reason and the operator's approval are recorded in the evidence.

## Installing (the operator)

Production installs a final release only; a test target also takes a candidate. Install the zip of the release, and write down the tag, the full commit id and the date; rollback is the previous release written down at the last install.

## Not yet in place

Signed tags and build-provenance attestations are on the security roadmap and not required yet; a tag gives traceability, not authenticity. The tag rulesets and "Immutable releases" are repository settings that the operator owns; the maintainer applies them once the first release has worked (the JSON is in the adoption pull request).
