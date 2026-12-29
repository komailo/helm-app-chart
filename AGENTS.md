# App Chart

Edit this subtree in `komailo/mono`. Follow the [publishing guide](https://github.com/komailo/mono/blob/main/infra/k8s-manifests/argo-workflows/ott-production-1/helm-charts-publish/README.md#app-chart-setup).

- Define service requirements in `app-chart/values.yaml` under `apps`. Use simple keys such as `ingress.middlewares.stripPrefix`. Generate and connect the required resources in templates.
- Use spaces, two-space YAML indentation, lowercase hyphenated names, boolean `enabled` flags and DNS-1123 resource names. Use Go template whitespace trimming.
- Keep helpers small and close to their templates. Prefix names with `app-chart.` and add the template name outside `_helper.tpl`, for example `app-chart.ingress.my-function`. Document each helper's purpose in a short README.
- Run `helm lint .` and `helm template .` inside the target chart. Add render checks for changed features. Test new combinations with temporary overrides and run an upgrade dry run against the target namespace. Keep personal overrides and secrets out of Git.
- From the monorepo root, run `task infra:helm:app-charts:ci` with Helm 4.3.1.
- Review `infra/helm/helm-charts/.task-tmp/diff/manifests.diff`. Set `BASE_REF` and `HEAD_REF` to compare two commits.

Use short imperative commits for one change. Describe new or changed keys. Link the issue in the PR, list checks and explain intentional differences. Include rendered diffs for behavior changes.
