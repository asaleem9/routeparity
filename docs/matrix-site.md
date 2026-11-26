# Compatibility matrix site

The static site reads complete measured comparisons for Envoy Gateway, NGINX Gateway Fabric and Istio. It offers literal and converted route views, rule search and filtering, request-level deltas, controller versions, per-implementation recording times, unverified features and raw downloads. It contains no third-party scripts, fonts or analytics.

## Build and preview

From the repository root, with Go, Python 3, and Docker:

```sh
make build echo-image
python3 hack/run_matrix.py envoy-gateway
python3 hack/run_matrix.py nginx-gateway-fabric
python3 hack/run_matrix.py istio
python3 hack/build_matrix_site.py matrix --output dist/matrix --run-id local
python3 -m http.server 8769 --bind 127.0.0.1 --directory dist/matrix
```

Open `http://127.0.0.1:8769/`. Each implementation uses its own kind cluster, which the measurement script removes afterwards. The builder refuses a missing column, transport failures, mismatched source commits or missing replayable snapshots. It never substitutes an older result for a failed current measurement.

`--previous PATH` imports an earlier built site. The current run and the thirteen preceding complete runs are retained by default; `--keep N` changes that count. Historical results keep their original versions, recording times, comparisons and snapshots. Each run is immutable under `history/<run-id>/`; the selector reads the index in `runs.json`.

## GitHub Pages

This repository was configured for **GitHub Actions** publishing on November 19, 2026. Its first deployment awaits the matrix workflow being merged into `main`. For a fork, select **Settings → Pages → Build and deployment → Source: GitHub Actions**. Building the site locally does not publish it.

Once the workflow is on the default branch and Pages is enabled, run **Compatibility matrix** manually, or wait for its nightly schedule. The workflow:

1. Measures all three implementations in separate jobs, retaining comparisons and both snapshots for both route sources.
2. Builds Markdown and the static site only after all measurement jobs succeed.
3. Downloads the previous successful default-branch site artifact to retain run history. The first run starts with one entry.
4. Uploads a reviewable `compatibility-matrix-site` artifact and a Pages artifact.
5. Deploys the Pages artifact from `main` with the `github-pages` environment. Pull requests and tag-only runs retain artifacts without deploying.

The deployment job has `pages: write` and `id-token: write`; measurement jobs retain read-only repository permissions. History retrieval uses `actions: read`. A failed measurement or build leaves the last published site in place. History is recovered from retained Actions artifacts, which currently have ninety-day retention.

The configured project URL, available after successful deployment, is `https://asaleem9.github.io/routeparity/`. The workflow's deployment output is the authoritative URL.

As of November 24, 2026, [PR #8](https://github.com/asaleem9/routeparity/pull/8) is ready for review and remains unmerged. At implementation head `f7c8aa9`, all three measurement jobs and the site build [passed](https://github.com/asaleem9/routeparity/actions/runs/45498708199); deployment was skipped for the PR. Browser visual and interaction QA remains unverified because the browser-control host was unavailable. After merge, confirm the deployment and check both route-source tabs, filters, request details, history selection and raw downloads in the browser.

## Controller verification

The end-to-end CI suite runs one job per implementation. `ROUTEPARITY_E2E_IMPLEMENTATION=istio make e2e` runs just the Istio cases; use `envoy-gateway` or `nginx-gateway-fabric` for the other jobs. An unknown selection fails rather than silently skipping the suite. With no selection, local runs exercise all three.

## Interpretation

Rows group requests by the rule that generated them. Rejected routes can make several rows differ; this does not isolate each behavior independently. Request evidence shows which fields changed. A rule with no baseline hits is not exercised, and unverified features remain visible even when the observed requests match.
