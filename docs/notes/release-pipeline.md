# Release pipeline

How a change becomes a GitHub release. The pipeline is the `ccdash-ci`
WorkflowTemplate in `jedarden/declarative-config`
(`k8s/ardenone-cluster/ci/ccdash-ci-workflowtemplate.yml`), synced to namespace
`ci` on ardenone-cluster by the ArgoCD application `ci-ns-ardenone-cluster`.
Change it there, not here: this repository keeps no copy of it.

## What happens on a push

1. **Push to `main`** (Forgejo). The webhook reaches the shared `ci-generic`
   Sensor, which starts a `ccdash-main-<commit>` workflow.
2. **Decide.** If only `.beads/` changed since the latest tag, the run ends. If
   only `docs/`, `notes/` or Markdown changed, it checks but does not release.
3. **Checks**, in one pod: `gofmt`, `go vet`, `go test -p 2 ./...` (with `jq`
   installed, because the hook tests run the real hook scripts) and `go build`.
   A failure stops here, so no tag is created.
4. **Tag.** A separate step that runs only Git, and is the only one holding the
   write token, uses `VERSION` when it is ahead of the latest tag, or else bumps
   the patch component. It pushes `main` and the tag together. It releases only
   the commit that was tested: if newer code has landed, it stops and that
   commit's own run makes the release.
5. **Tag push.** A `ccdash-<tag>-<commit>` workflow cross-compiles linux/darwin x
   amd64/arm64, writes `SHA256SUMS` and per-binary `.sha256` files, and then
   publishes the GitHub release from a container that only uploads, with that
   version's `CHANGELOG.md` section as notes.

## Turning releases on

Steps 4 and 5 are off (`release-enabled` is `"false"`) until there is a GitHub
token that can write releases for `jedarden/ccdash` only. Then, in
`declarative-config`:

1. Store it at OpenBao (openbao-v2)
   `secret/ardenone-cluster/ci/ccdash-github-release-token`, property `token`.
2. Rename `k8s/ardenone-cluster/ci/ccdash-github-release-token-externalsecret.yml.disabled`
   to `.yml`.
3. Set `release-enabled` to `"true"` in the template.

## When something fails

Each step is one pod with a pod-local volume, so there are no shared volumes to
attach. Pod-level errors are retried (`retryPolicy: OnError`), and
publishing retries transient GitHub API errors because it is idempotent: an
existing release gets its assets re-uploaded.

If a run still fails, fix the cause in the template and let the next push
carry the change. A version that never got a GitHub release loses nothing,
because the next release contains the same commits. Retrying a run by hand
with a cluster write kubeconfig is break-glass only.

## Shipping a change

Follow [`../../AGENTS.md`](../../AGENTS.md): set `VERSION`, add the
`CHANGELOG.md` section, push to Forgejo `origin`, and confirm the tag and the
GitHub release (nine assets).
