# Flask Python MVC Application

This repository is at an early setup stage for a Flask application using an MVC-style structure. The application source code has not been added yet, so it is not currently runnable.

## Current Status

- A local Python virtual environment directory is checked into the repository.
- There is no application entry point such as `app.py`, `wsgi.py`, or `run.py`.
- There are no MVC packages or directories for models, views, controllers, routes, or templates.
- There is no dependency manifest (`requirements.txt`, `pyproject.toml`, or similar).
- GitHub Actions is configured to run Pylint across Python 3.8, 3.9, and 3.10.
- The active branch is `staging`.

The existing `source` and `venv` directories appear to contain pip/setuptools virtual-environment files, but they are not a portable or reproducible way to configure the project.

## Technology Direction

The repository name and commit history indicate the intended stack:

- Python
- Flask
- MVC-style organization
- Pylint
- GitHub Actions

Before application development begins, the environment and dependencies should be made reproducible.

## Intended Project Structure

The exact structure is not implemented yet. A typical starting layout would be:

```text
.
|-- app/
|   |-- __init__.py
|   |-- controllers/
|   |-- models/
|   |-- templates/
|   |-- static/
|   `-- routes.py
|-- tests/
|-- requirements.txt
|-- .gitignore
`-- README.md
```

This is a suggested structure, not the current repository layout.

## Planned Setup

The commands below describe the setup process for a development environment once the application dependencies are declared.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install flask
```

For a reproducible install, add the project dependencies to a manifest such as `requirements.txt` and replace the separate install command with:

```powershell
python -m pip install -r requirements.txt
```

## Planned Run Command

An application entry point has not been created. After one is added, document its run command here, for example:

```powershell
flask --app app run --debug
```

## Validation

A Pylint workflow is available at `.github/workflows/pylint.yml`. It runs on pushes and checks Python files tracked by Git:

```yaml
pylint $(git ls-files '*.py')
```

The workflow currently targets Python 3.8, 3.9, and 3.10.

## Next Steps

1. Remove committed virtual-environment directories and create a `.gitignore`.
2. Add a dependency manifest and pin direct dependencies.
3. Add the Flask application factory or entry point.
4. Create the initial model, controller, route, and template structure.
5. Add tests and a test command.
6. Document environment variables and database configuration when they are introduced.
