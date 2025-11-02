PythTB is currently available from PyPI and conda-forge. This guide explains how to maintain the package across these channels, including:

- Managing dependencies via pyproject.toml
- Publishing releases on PyPI
- Updating the conda-forge feedstock

## The `pyproject.toml`

`pyproject.toml` declares the project’s metadata and build requirements.
It is the canonical place to specify:

- Package dependencies
- Optional dependency groups
- Build backend configuration
- Versioning and metadata

It is required for modern Python packaging workflows and provides a standardized interface for tools like PyPI, pip, and conda-forge to build the package from source. See [this guide for information on writing pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/).

## Releases of PyPI

