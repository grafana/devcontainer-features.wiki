*Customizing the [Development Containers](https://containers.dev/) provider.*

It is possible to customize the tools that provide Dev Containers. The following example is taken from the [`devcontainer.json`](https://github.com/grafana/xk6-faker/blob/v0.4.2/.devcontainer/devcontainer.json) file of the [grafana/xk6-faker](https://github.com/grafana/xk6-faker) k6 extension and demonstrates the customization of Visual Studio Code.

```json
{
  "customizations": {
    "vscode": {
      "settings": {
        "go.lintTool": "golangci-lint",
        "go.lintFlags": ["--fast"]
      },
      "extensions": [
        "EditorConfig.EditorConfig"
      ]
    }
  }
}
```

This will cause the [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) extension to be installed in every developer's Visual Studio Code if they open the project in Dev Container. In addition, [golangci-lint](https://github.com/golangci/golangci-lint) will be set as the linter tool with the `--fast` flag.

