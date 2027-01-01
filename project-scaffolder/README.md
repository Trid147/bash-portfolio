# Project scaffolder
A lightweight Bash script to quickly scaffold a new Python project using `uv` with pre-configured `ruff` and `pytest`.

## Summary

`newproj` automates the initial setup of a Python library project. With a single command, it initializes the directory structure, configures `pyproject.toml` with minimal linting rules, sets up `.gitignore`, and installs development dependencies (`ruff` and `pytest`).

## Prerequisites

- Bash
- [uv](https://astral.sh/uv/install.sh) installed and available in your `PATH`

## Installation

1. Save the script as `newproj` and make it executable:

```bash
chmod +x newproj
```

2. Move it to a directory included in your `PATH` (for example, `~/.local/bin`):

```bash
mv newproj ~/.local/bin/
```

## Usage

Run the command followed by your desired project name:

```bash
newproj my_app
```

This will create the following structure:

```text
my_app/
├── src/
│   └── my_app/
│       └── __init__.py
├── tests/
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
└── uv.lock
```
