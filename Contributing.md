# Contributing

Thank you for your interest in contributing to Python A2A! This guide will help you get started with developing, testing, and submitting your contributions.

## Setting Up the Development Environment

1. **Fork the Repository**

   Start by forking the [Python A2A repository](https://github.com/themanojdesai/python-a2a) on GitHub.

2. **Clone Your Fork**

   ```bash
   git clone https://github.com/YOUR-USERNAME/python-a2a.git
   cd python-a2a
   ```

3. **Set Up the Development Environment**

   We recommend using [UV](https://github.com/astral-sh/uv) for managing the development environment:

   ```bash
   # Create a virtual environment
   uv venv

   # Install development dependencies
   uv install -e ".[dev]"
   ```

   Alternatively, you can use pip:

   ```bash
   # Create a virtual environment
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate

   # Install development dependencies
   pip install -e ".[dev]"
   ```

4. **Install Pre-commit Hooks**

   ```bash
   pre-commit install
   ```

## Development Workflow

### Code Style

Python A2A follows these code style guidelines:

- **Black** formatting with 88 character line limit
- **isort** with Black profile for import ordering
- **Flake8** for linting
- **mypy** for type checking
- Google/NumPy style docstrings

You can run the formatting tools with:

```bash
# Format code
make format

# Lint code
make lint
```

### Type Annotations

All code should include proper type annotations:

```python
def example_function(param1: str, param2: int = 10) -> bool:
    """Example function demonstrating type annotations.
    
    Args:
        param1: A string parameter
        param2: An integer parameter, defaults to 10
        
    Returns:
        A boolean result
    """
    return len(param1) > param2
```

### Testing

Python A2A uses pytest for testing:

```bash
# Run all tests
make test

# Run a specific test
pytest tests/test_file.py::TestClass::test_function -v

# Run tests with coverage
make coverage
```

When adding new features, please include tests that verify the functionality.

## Pull Request Guidelines

1. **Create a Branch**

   Create a branch for your feature or bugfix:

   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bugfix-name
   ```

2. **Make Your Changes**

   Implement your changes following the code style guidelines.

3. **Write Tests**

   Add tests that cover your changes.

4. **Commit Your Changes**

   ```bash
   git add .
   git commit -m "Your descriptive commit message"
   ```

   Please follow these commit message guidelines:
   - Use present tense ("Add feature" not "Added feature")
   - Use imperative mood ("Move cursor to..." not "Moves cursor to...")
   - Reference issues or PRs when applicable ("Fix #123")

5. **Push to Your Fork**

   ```bash
   git push origin feature/your-feature-name
   ```

6. **Submit a Pull Request**

   Go to the [Python A2A repository](https://github.com/themanojdesai/python-a2a) and create a new pull request from your branch.

   In your pull request description:
   - Clearly describe what your PR does
   - Reference any related issues
   - Mention any breaking changes
   - Include any additional context that would help reviewers

## Documentation Guidelines

Documentation is crucial for Python A2A. Please follow these guidelines:

1. **Docstrings**

   Use Google/NumPy style docstrings:

   ```python
   def function_name(param1: Type, param2: Type) -> ReturnType:
       """Brief description of the function.
       
       More detailed description if needed.
       
       Args:
           param1: Description of param1
           param2: Description of param2
           
       Returns:
           Description of return value
           
       Raises:
           ExceptionType: When and why this exception is raised
       """
       ...
   ```

2. **Examples**

   Include examples in your docstrings to demonstrate usage:

   ```python
   def add_numbers(a: int, b: int) -> int:
       """Add two numbers together.
       
       Args:
           a: First number
           b: Second number
           
       Returns:
           Sum of a and b
           
       Examples:
           >>> add_numbers(1, 2)
           3
           >>> add_numbers(-1, 5)
           4
       """
       return a + b
   ```

3. **Documentation Files**

   When adding new features, update the relevant documentation files in the `docs/` directory. If your feature warrants a new document, create one and link to it from the appropriate section.

## Issue Guidelines

Before opening an issue:

1. **Check Existing Issues**

   Search the [existing issues](https://github.com/themanojdesai/python-a2a/issues) to see if your issue has already been reported.

2. **Use Issue Templates**

   Use the appropriate issue template:
   - Bug report
   - Feature request
   - Documentation improvement

3. **Provide Details**

   For bug reports, include:
   - Python version
   - Python A2A version
   - Operating system
   - Minimal, reproducible example
   - Expected vs. actual behavior
   - Any error messages or tracebacks

## Release Process

The Python A2A release process follows these steps:

1. **Version Bump**

   Update the version in `python_a2a/__init__.py` following [semantic versioning](https://semver.org/).

2. **Changelog Update**

   Update the CHANGELOG.md file with the changes in the new version.

3. **Documentation Update**

   Make sure the documentation is up-to-date with the new version.

4. **Release PR**

   Create a PR for the release that includes the version bump and changelog update.

5. **Publish Release**

   Once the PR is merged, create a new GitHub release with release notes and tag the release with the version number.

## License

By contributing to Python A2A, you agree that your contributions will be licensed under the [MIT License](LICENSE) that covers the project.

## Code of Conduct

Python A2A follows a [Code of Conduct](CODE_OF_CONDUCT.md) that all contributors are expected to adhere to. Please read it before contributing.

## Getting Help

If you need help with contributing:

- Ask questions in GitHub Issues
- Reach out to the maintainers via email
- Join the community discussions

Thank you for contributing to Python A2A!