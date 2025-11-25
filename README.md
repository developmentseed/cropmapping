# Cropmapping

## Prerequisites

- Python 3.12 or higher
- [uv](https://docs.astral.sh/uv/) for dependency management

## Installation

### Installing uv

If you don't have uv installed, install it with:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Setting up the development environment

1. Clone the repository:
```bash
git clone https://github.com/marthamorrissey/cropmapping.git
cd cropmapping
```

2. Create a virtual environment with uv:
```bash
uv venv
```

This creates a `.venv` directory with a Python 3.12+ virtual environment.

3. Activate the virtual environment:
```bash
source .venv/bin/activate  # On macOS/Linux
# or
.venv\Scripts\activate     # On Windows
```

4. Install the package with development dependencies:
```bash
uv pip install -e ".[dev]"
```

5. Set up pre-commit hooks:
```bash
pre-commit install
```

## Development

### Running tests

```bash
pytest
```

### Linting and formatting

Format code with ruff:
```bash
ruff format .
```

Lint code with ruff:
```bash
ruff check .
```

Fix linting issues automatically:
```bash
ruff check --fix .
```

### Type checking

Run mypy for type checking:
```bash
mypy src/cropmapping
```

### Running all checks

Pre-commit will automatically run all checks when you commit. To run them manually:
```bash
pre-commit run --all-files
```
