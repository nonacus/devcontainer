# devcontainer

Base devcontainer configuration for use as a git submodule in other projects.

## Adding to a project

From your project root:

```bash
git submodule add https://github.com/nonacus/devcontainer.git .devcontainer
```

This clones the devcontainer config into `.devcontainer/`, which is the standard path VS Code and GitHub Codespaces look for.

## Cloning a project that uses this submodule

After cloning a project that includes this submodule:

```bash
git clone --recurse-submodules <project-url>
```

Or if you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

## Updating to the latest devcontainer config

From within a project that uses this as a submodule:

```bash
cd .devcontainer
git pull origin main
cd ..
git add .devcontainer
git commit -m "Update devcontainer to latest"
```

## Opening in a devcontainer

1. Open the project in VS Code
2. When prompted, click **Reopen in Container** (or use the command palette: `Dev Containers: Reopen in Container`)
3. VS Code will build and start the container using the config from `.devcontainer/`

## Contributing

Changes to the devcontainer configuration should be made in this repo directly, not in consuming projects. Open a PR against `nonacus/devcontainer` with your proposed changes.
