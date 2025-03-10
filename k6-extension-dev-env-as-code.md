*Reproducible k6 extension development environment using [Development Containers](https://containers.dev/).*

## Problems

### Difficult setup

The k6 extensions are developed using the go programming language. In addition to the go toolkit, the [xk6](https://github.com/grafana/xk6) CLI tool is also required during development. Part of the best practices is static analysis of the go source code, which is done with [golangci-lint](https://github.com/golangci/golangci-lint).

API documentation is often generated using the Node.js-based [TypeDoc](https://typedoc.org/) tool, which requires the Node.js runtime to be installed.

**Installing all these tools discourages many developers from developing or contributing to k6 extensions.**

### Difficult to reproduce

The [golangci-lint](https://github.com/golangci/golangci-lint) analyzer is an intensively developed tool, different versions are not always compatible at the configuration level. Therefore, it is important that developers working on the same extension use the same [golangci-lint](https://github.com/golangci/golangci-lint) version.

In the case of certain extensions, there are also restrictions on the go version that can be used. The development environment must be set up taking these restrictions into account.

Developers working on the same k6 extension must have the same version of each tool in their development environment.

**Manually creating a different development environment for each k6 extension discourages many developers from developing or contributing to k6 extensions.**

## Solution

The definition of the development environment should be stored as code in the extension's git repository.

Fortunately, [Development Containers](https://containers.dev/) supports exactly this and more. The development environment required for development can be defined in a JSON file, based on which a Docker container is automatically created. The Docker container will contain exactly the versions of the development tools that are defined in the JSON file.

[Development Containers](https://containers.dev/) are supported by many popular IDEs (including [Visual Studio Code](https://code.visualstudio.com/docs/devcontainers/containers), [JetBrains IDEs](https://blog.jetbrains.com/idea/2024/07/using-dev-containers-in-jetbrains-ides-part-1/), [zed](https://zed.dev/docs/remote-development)). Part of the IDE runs locally and provides a local editing experience, while a small server part of the IDE runs inside a Docker container.

**Benefits of Dev Containers**

- Consistent, reproducible development environment.
- Easy automated setup.
- A secure development environment isolated from the host.
- Automatic development environment update after configuration change.
- Support for remote development via SSH.
- Full-featured k6 extension development environment in GitHub Codespaces.

## Minimal setup

### devcontainer.json

A file named `.devcontainer/devcontainer.json` should be created in the k6 extension's git repository (contrary to its name, this is a JSONC file, meaning it can contain comments).

```json
{
  "name": "xk6-faker",
  "image": "mcr.microsoft.com/devcontainers/base:1-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/go:1": {
      "version": "1.23",
      "golangciLintVersion": "1.63.4"
    },
    "ghcr.io/grafana/devcontainer-features/xk6:1": { "version": "0.14.0" }
  }
}
```

The above example is a simplified version of the [`devcontainer.json`](https://github.com/grafana/xk6-faker/blob/v0.4.2/.devcontainer/devcontainer.json) found in the [grafana/xk6-faker](https://github.com/grafana/xk6-faker) k6 extension repository (removed parts not relevant to the minimal setup)

### GitHub Codespaces

The easiest way to try out k6 extension development in Dev Containers is to [fork the grafana/xk6-faker](https://github.com/grafana/xk6-faker/fork) repository (as a contributor would do). After the fork, [a codespace should be created](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository).

Codespace only needs to be created the first time, which is a bit time consuming. [Opening an existing codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/opening-an-existing-codespace) is much faster.

The codespace will automatically contain the environment defined in `devcontainer.json`, including the go toolkit and the xk6 tool. Simple, right? Contributing can be started without installation, in a web browser.

Just type it into the terminal window:

```bash
xk6 run script.js
```

### Visual Studio Code

Developing k6 extensions is convenient in the Visual Studio Code using the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

When opening the extension's working directory, Visual Studio Code automatically detects the Dev Containers configuration and offers to open the project in a Dev Container. Accepting this, it opens the project in Dev Containers and rebuilds the container image if necessary.

The development environment defined in `devcontainer.json` will be automatically available. Just type in the terminal window:

```bash
xk6 run script.js
```

### Other tools

In addition to GitHub Codespace and Visual Studio Code, several [other tools support Dev Containers](https://containers.dev/supporting). It is worth highlighting the [DevPod](https://devpod.sh/), which provides a convenient way to manage Dev Containers from the command line.

## Customization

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


## Personalization

In U*nix-derived operating systems, program configurations are often stored in files with names starting with the dot character, so configuration files are often called [dotfiles](https://dotfiles.github.io).

It is common practice to store dotfiles in a git repository using a dotfiles manager tool (like [chezmoi](https://www.chezmoi.io/)). Dotfiles can be cloned from the git repository to a new environment at any time.

The dotfiles repository can be specified in the [GitHub Codespaces user settings](https://docs.github.com/en/codespaces/setting-your-user-preferences/personalizing-github-codespaces-for-your-account#dotfiles). Dotfiles repository [can also be configured in the Visual Studio Code](https://code.visualstudio.com/docs/devcontainers/containers#_personalizing-with-dotfile-repositories) settings.

The dotfiles support ensures that the developer can work comfortably in the container with personalized settings.

## Real-world setup

The following is the complete Dev Containers configuration of the xk6-faker k6 extension. It contains all the tools that may be needed during development. The primary maintainer of [xk6-faker](https://github.com/grafana/xk6-faker) does not even install the necessary tools (xk6, go toolkit, etc.) on his computer, but uses Dev Containers exclusively to develop and maintain xk6-faker.

```json
{
  "name": "xk6-faker",
  "image": "mcr.microsoft.com/devcontainers/base:1-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/go:1": {
      "version": "1.23",
      "golangciLintVersion": "1.63.4"
    },
    "ghcr.io/grafana/devcontainer-features/xk6:1": { "version": "0.14.0" },
    "ghcr.io/michidk/devcontainers-features/bun:1": { "version": "1.2.1" },
    "ghcr.io/devcontainers/features/github-cli:1": {},
    "ghcr.io/szkiba/devcontainer-features/cdo:1": { "version": "0.1.2" },
    "ghcr.io/szkiba/devcontainer-features/mdcode:1": { "version": "0.2.0" },
    "ghcr.io/szkiba/devcontainer-features/bats:1": { "version": "1.11.1" }
  },
  "remoteEnv": {
    "GH_TOKEN": "${localEnv:GH_TOKEN}",
    "GITHUB_TOKEN": "${localEnv:GITHUB_TOKEN}"
  },
  "customizations": {
    "vscode": {
      "settings": {
        "go.lintTool": "golangci-lint",
        "go.lintFlags": ["--fast"],
        "go.buildTags": "codegen"
      },
      "extensions": [
        "EditorConfig.EditorConfig",
        "esbenp.prettier-vscode",
        "github.vscode-github-actions",
        "github.vscode-pull-request-github",
        "jetmartin.bats",
        "mads-hartmann.bash-ide-vscode",
        "foxundermoon.shell-format"
      ]
    }
  }
}
```