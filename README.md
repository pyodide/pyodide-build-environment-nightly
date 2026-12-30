# 🌉 pyodide-build-environment-nightly

Nightly cross build environments for building Pyodide packages

## 🔧 Usage

This repository contains nightly cross build environments for building Pyodide packages.
The target user of this repository is package maintainers who want to build their packages against the unreleased version of Pyodide.

Each release in this repository contains a tip-of-tree build of Pyodide of the given date.
You can use the `pyodide xbuildenv install` command to install the build environment for a given date.

### Cross build environments

#### Release builds

> [!NOTE]
> The `--nightly` and `--debug` flags below need `pyodide-build >= 0.35.0`. If you're on an older version, use the `--url` form shown further down instead.

```bash
pip install pyodide-build>=0.35.0

# See which nightly releases are available
pyodide xbuildenv search --nightly

# Install the latest nightly release
pyodide xbuildenv install --nightly

# Or install a specific nightly release by its date
pyodide xbuildenv install 20250125 --nightly

# Now you can use the build environment to build your package
pyodide build
```

On older `pyodide-build` versions, install directly from the release URL instead:

```bash
pip install pyodide-build

# Change the date to the date of the build you want to use
pyodide xbuildenv install --url "https://github.com/pyodide/pyodide-build-environment-nightly/releases/download/20250125/xbuildenv.tar.bz2"

# Now you can use the build environment to build your package
pyodide build
```

#### Debug builds

For debugging purposes, you can also use the debug version of the cross build environment:

```bash
pip install pyodide-build

# See which nightly debug releases are available
pyodide xbuildenv search --debug

# Install the latest nightly debug release
pyodide xbuildenv install --debug

# Or install a specific nightly debug release by its date
pyodide xbuildenv install 20250125 --debug

# Now you can use the build environment to build your package
pyodide build
```

On older `pyodide-build` versions, install directly from the release URL instead:

```bash
pip install pyodide-build

# Change the date to the date of the build you want to use
pyodide xbuildenv install --url "https://github.com/pyodide/pyodide-build-environment-nightly/releases/download/20250125/xbuildenv-debug.tar.bz2"

# Now you can use the build environment to build your package
pyodide build
```

The debug cross build environment is built with `PYODIDE_DEBUG=1` and provides additional debugging information.

> [!NOTE]
> The debug build does not make a difference in the build process itself. It is useful if you use the Pyodide CLI runner (`pyodide venv`), as
> it will automatically use the installed debug cross build environment for the Pyodide runtime and provide additional debugging information. To
> remove the debug build environment, you may use the `pyodide xbuildenv uninstall` command.

## 🔐 Verifying the release artifacts

If you would like to verify the provenance and integrity of the release artifacts, you may download them and use the `gh attestation` command.

```bash
gh attestation verify dist/xbuildenv.tar.bz2 --repo pyodide/pyodide-build-environment-nightly
gh attestation verify dist/xbuildenv-debug.tar.bz2 --repo pyodide/pyodide-build-environment-nightly
gh attestation verify dist/xbuildenv.tar.gz --repo pyodide/pyodide-build-environment-nightly
gh attestation verify dist/xbuildenv-debug.tar.gz --repo pyodide/pyodide-build-environment-nightly
```

For more details on how to use the `gh attestation` command, please refer to the the [GitHub CLI documentation](https://cli.github.com/manual/gh_attestation_verify).

For more information on attestations, please refer to the [GitHub Attestations documentation](https://docs.github.com/en/actions/how-tos/security-for-github-actions/using-artifact-attestations/).

## 📝 Maintainer Notes

This repository holds the workflows that publish the nightly cross-build environments, their metadata, and this documentation. Everything that decides how an environment is built and described lives in [pyodide/pyodide](https://github.com/pyodide/pyodide):

- `.github/workflows/build-xbuildenv.yml` builds the release and debug environments. Pyodide's own CI runs it as well.
- `tools/create_xbuildenv.py` assembles an environment and writes the summary of its contents that the release notes show.
- `tools/update_cross_build_releases.py` updates the two metadata files in this repository.

A nightly is published every day at 03:00 UTC from the `main` branch of Pyodide.

To publish one by hand, run the "Release Cross-build environment" workflow with these inputs:

- `branch`: the branch, tag, or commit of Pyodide to build, such as `abi_2026_5`.
- `release_version`: the tag for the release. It must be new, so a second release on the same day needs a suffix, such as `20260608-1`.
- `python_version`: optional, the host Python version to build with. The default is the version in `Makefile.envs` of what is being built.

From a Pyodide checkout, `python tools/release_nightly_xbuildenv.py` starts that workflow for the current branch.
