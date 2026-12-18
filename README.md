# Add the repository to Helm
```shell
helm repo add cord-systems https://cord-systems.github.io/helm-charts
helm repo update
```

# List version
```shell
helm search repo cord-systems
```

# Install
```shell
helm install my-release-name cord-systems/global-one
```

# Scripts

#### run script (upgrade multiple services)
Environment \
`CHARTS_VALUES_PATH` - global path to values for helm charts \
`NAMESPACE` - namespace \
`CHARTS_VALUE_OVERRIDE` - if the override file exists
```
sh <(curl -sSL https://raw.githubusercontent.com/cord-systems/helm-charts/main/scripts/upgrade.sh)
```

# Releasing
Raise `version` in the chart's `Chart.yaml` and merge to `main`. The `release` workflow
releases every chart whose version has no release yet: the archive goes to a GitHub release
(`v<version>` for global-one) and to `oci://ghcr.io/cord-systems/charts`, `index.yaml` gains
the entry, and GitHub Pages serves it for `helm repo add`.

```shell
helm install my-release oci://ghcr.io/cord-systems/charts/global-one --version <version>
```

