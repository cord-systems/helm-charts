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