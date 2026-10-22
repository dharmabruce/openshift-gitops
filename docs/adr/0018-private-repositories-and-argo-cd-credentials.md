# ADR-0018: Private repositories; Argo CD reads them with a sealed repo-creds template

- **Status**: Proposed
- **Date**: 2026-10-22

## Context

This repo was public, and Argo CD pulled it anonymously, along with
`dharmabruce/dharmabruce.com` and `dharmabruce/lens-spark-site`. Nothing secret
is in plaintext (real secrets are SealedSecrets), but the repo shows the home
network layout: a LAN IP, internal hostnames, the apps domain, and the personal
email used as the SMTP login.

Making the repo private without giving Argo CD a credential stops every sync,
including the sync that would deliver the credential.

Two details of the current setup shape the migration:

1. The repo was transferred from `sean-vaughan` to `dharmabruce`. The
   ApplicationSet and AppProject still reference
   `https://github.com/sean-vaughan/openshift-gitops.git`, which works only
   through GitHub's transfer redirect.
2. The ApplicationSet lists `.spec.source.repoURL` and `.spec.source.path` in
   `ignoreApplicationDifferences` (ADR-0003). Changing the template default does
   not update Applications that already exist.

## Decision

Repositories under `https://github.com/dharmabruce` may be private. Argo CD
reads them with one credential template:

- A `Secret` labelled `argocd.argoproj.io/secret-type: repo-creds` with
  `url: https://github.com/dharmabruce`. Argo CD matches repo URLs by prefix,
  so it covers every repo under that owner.
- The token is a GitHub fine-grained personal access token, resource owner
  `dharmabruce`, limited to the repos Argo CD pulls, with **Contents: Read-only**
  and nothing else. A GitHub App (`githubAppID`, `githubAppInstallationID`,
  `githubAppPrivateKey`) is the alternative when token expiry becomes a chore.
- The secret is committed as a SealedSecret, sealed per cluster, in
  `clusters/<clusterName>/app-of-apps/` beside the cluster secret. That overlay
  is the bootstrap entry point (ADR-0005), so one `oc apply -k` gives a fresh
  cluster both its cluster identity and its read access.
- Every repoURL uses the canonical `dharmabruce` owner. The pre-transfer URL
  stays in AppProject `sourceRepos` only until existing Applications are patched,
  then it is removed.

## Switch-over (k8s-sno)

Order matters: everything before step 6 happens while the repo is still public,
so Argo CD can deliver the credential and each step can be checked.

1. Create the fine-grained PAT (Contents: Read-only; repos `openshift-gitops`,
   `dharmabruce.com`, `lens-spark-site`). Set an expiry and a reminder to rotate.
2. Seal it with the command in
   `clusters/k8s-sno/app-of-apps/repo-creds-github-dharmabruce-sealed.yaml` and
   replace the placeholder file. Commit to the PR branch.
3. Merge the PR. Wait for `k8s-sno---platform---app-of-apps` to sync (or sync
   it by hand), then confirm the secret exists:

   ```bash
   oc get secret repo-creds-github-dharmabruce -n openshift-gitops \
     -o jsonpath='{.metadata.labels}'
   ```

4. Repoint existing Applications at the canonical URL:

   ```bash
   oc get applications.argoproj.io -n openshift-gitops -o json \
     | jq -r '.items[]
         | select(.spec.source.repoURL == "https://github.com/sean-vaughan/openshift-gitops.git")
         | .metadata.name' \
     | xargs -r -I{} oc patch applications.argoproj.io {} -n openshift-gitops \
         --type merge \
         -p '{"spec":{"source":{"repoURL":"https://github.com/dharmabruce/openshift-gitops.git"}}}'
   ```

5. Check that nothing still uses the old URL and everything is Synced:

   ```bash
   oc get applications.argoproj.io -n openshift-gitops \
     -o custom-columns=NAME:.metadata.name,REPO:.spec.source.repoURL,SYNC:.status.sync.status
   ```

6. Flip the repo to private. Hard-refresh one Application and the
   `app-of-apps` ApplicationSet, and confirm both still resolve the latest commit.
7. Repeat step 6 for `dharmabruce.com` and `lens-spark-site` if they should be
   private too; the same credential already covers them.
8. Follow-up PR: drop the `sean-vaughan` URL from `sources/app-projects/values.yaml`.

Rollback at any point: flip the repo back to public. Nothing in this change
stops anonymous pulls from working.

## Fresh cluster bootstrap with a private repo

Argo CD cannot pull the SealedSecret controller or its key from a repo it cannot
read, so a rebuild runs from a local clone:

1. Install sealed-secrets and restore the cluster's sealing key from backup.
2. `oc apply -k clusters/<clusterName>/app-of-apps/`. This applies the cluster
   secret, the repo-creds SealedSecret, and the ApplicationSet together.

A new cluster with a new sealing key needs the token resealed for that cluster.

## Consequences

**Positive:**

- The home network layout is no longer published from this repo going forward.
- One credential covers every dharmabruce repo Argo CD reads, now and later.
- Removes the dependency on the `sean-vaughan` transfer redirect.

**Negative / constraints:**

- Making the repo private does not remove what was already public: two public
  forks keep their copies, and any separate public archive of this repo needs the
  same treatment. Rewriting history (for example with `git filter-repo`) would
  scrub the details from this repo only, and breaks clones and PR refs. It is an
  option, not part of this decision.
- The PAT expires and must be resealed and rotated. A GitHub App avoids this.
- On GitHub Free, branch protection and rulesets are not enforced on private
  repos. ADR-0008's protection on `main` needs GitHub Pro once the repo is
  private.
- Bootstrap gains one manual prerequisite: the sealing key must be restored before
  the app-of-apps overlay is applied.

## Related

- ADR-0003: Organizational defaults over boilerplate (`ignoreApplicationDifferences`)
- ADR-0005: Flywheel self-reference and bootstrapping seams
- ADR-0008: Branch protection and repository governance
- ADR-0012: Agent-owned repository (SealedSecret material is human-only)
- `clusters/k8s-sno/app-of-apps/repo-creds-github-dharmabruce-sealed.yaml`
