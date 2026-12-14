# Contributing

## Development install

Note: You will need Node.js to build the extension packages.
You may install it from [nodejs.org](https://nodejs.org/en/download). We
recommend using the latest LTS version of Node.js.

The `jlpm` command is JupyterLab's pinned version of
[yarn](https://yarnpkg.com/) that is installed with JupyterLab. You may use
`yarn` or `npm` in lieu of `jlpm` below.

```bash
# Clone the repo to your local environment
# Change directory to the jupyterlab-cursor-theme directory

# Set up a virtual environment and install the packages in development mode
python -m venv .venv
source .venv/bin/activate
pip install --editable "packages/jupyterlab-cursor-dark[dev]"
pip install --editable "packages/jupyterlab-cursor-light[dev]"

# Link your development versions of the extensions with JupyterLab
jupyter-builder develop packages/jupyterlab-cursor-dark --overwrite
jupyter-builder develop packages/jupyterlab-cursor-light --overwrite

# Rebuild all packages after making changes
# IMPORTANT: Unlike the steps above which are performed only once, do this step
# every time you make a change.
jlpm build
```

You can watch the source directory and run JupyterLab at the same time in different terminals to watch for changes in the extension's source and automatically rebuild the extension.

```bash
# Watch the source directory in one terminal, automatically rebuilding when needed
jlpm watch
# Run JupyterLab in another terminal
jupyter lab
```

With the watch command running, every saved change will immediately be built locally and available in your running JupyterLab. Refresh JupyterLab to load the change in your browser (you may need to wait several seconds for the extension to be rebuilt).

By default, the `jlpm build` command generates the source maps for the extensions to make it easier to debug using the browser dev tools. To also generate source maps for the JupyterLab core extensions, you can run the following command:

```bash
jupyter lab build --minimize=False
```

## Development uninstall

```bash
pip uninstall jupyterlab_cursor_dark jupyterlab_cursor_light
```

In development mode, you will also need to remove the symlinks created by `jupyter-builder develop`
command. To find their location, you can run `jupyter labextension list` to figure out where the `labextensions`
folder is located. Then you can remove the symlinks named `jupyterlab-cursor-dark` and `jupyterlab-cursor-light` within that folder.

## Packaging the extensions

See [RELEASE](RELEASE.md)
