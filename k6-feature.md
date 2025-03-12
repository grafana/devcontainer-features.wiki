*Reproducible k6 test development environment using [Development Containers](https://containers.dev/).*

**Benefits of Dev Containers for k6 test development**

- Instant playground for trying out k6 (e.g. using CodeSandbox or Codespaces)
- Consistent, reproducible development environment (e.g. k6 version)
- Easy automated setup, no manual installaton required (e.g. k6)
- Automatic development environment update after configuration change.
- Support for remote development via SSH.
- Full-featured k6 test development environment in GitHub Codespaces.

## Minimal setup

### devcontainer.json

A file named `.devcontainer/devcontainer.json` should be created in the k6 test's git repository.

``` json
{
  "name": "devcontainer-feature-demo-k6",
  "image": "mcr.microsoft.com/devcontainers/base:0-alpine",
  "features": {
    "ghcr.io/grafana/devcontainer-features/k6:1": { "version": "0.57.0" }
  }
}
```

The above example is a [`devcontainer.json`](https://github.com/grafana/devcontainer-feature-demo-k6/blob/v0.1.0/.devcontainer/devcontainer.json) found in the [grafana/devcontainer-feature-demo-k6](https://github.com/grafana/devcontainer-feature-demo-k6) repository.

This is a minimal Dev Container configuration for developing k6 tests. In addition to the container name and the Alpine base image reference, it only contains the k6 Dev Container feature.

### GitHub Codespaces

The easiest way to try out k6 test development in Dev Containers is to [fork the grafana/devcontainer-feature-demo-k6](https://github.com/grafana/devcontainer-feature-demo-k6/fork) repository. After the fork, [a codespace should be created](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository).

Codespace only needs to be created the first time, which is a bit time consuming. [Opening an existing codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/opening-an-existing-codespace) is much faster.

The codespace will automatically contain the environment defined in `devcontainer.json`, including the k6 executable. Simple, right?

Just type it into the terminal window:

```bash
k6 run script.js
```

## Customization

[[Customization|Customization]] of the Dev Container provider is possible using the `customization` property in the `.devcontainer/devcontainer.json` configuration file.

## Personalization

Developers usually personalize their development environment. Dev Containers manager tools support automatic [[personalization|Personalization]] using dotfiles git repositories.
