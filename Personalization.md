*Personalize temporary [Development Containers](https://containers.dev/) with dotfiles.*

In U*nix-derived operating systems, program configurations are often stored in files with names starting with the dot character, so configuration files are often called [dotfiles](https://dotfiles.github.io).

It is common practice to store dotfiles in a git repository using a dotfiles manager tool (like [chezmoi](https://www.chezmoi.io/)). Dotfiles can be cloned from the git repository to a new environment at any time.

The dotfiles repository can be specified in the [GitHub Codespaces user settings](https://docs.github.com/en/codespaces/setting-your-user-preferences/personalizing-github-codespaces-for-your-account#dotfiles). Dotfiles repository [can also be configured in the Visual Studio Code](https://code.visualstudio.com/docs/devcontainers/containers#_personalizing-with-dotfile-repositories) settings.

The dotfiles support ensures that the developer can work comfortably in the container with personalized settings.
