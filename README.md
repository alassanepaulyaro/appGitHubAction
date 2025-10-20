# appGitHubAction

[![Python application CI](https://github.com/YOUR_USERNAME/appGitHubAction/actions/workflows/python-app.yml/badge.svg)](https://github.com/YOUR_USERNAME/appGitHubAction/actions/workflows/python-app.yml)

A demonstration project showcasing CI/CD pipeline implementation using GitHub Actions for a Python application with automated testing.

## Overview

This repository serves as an example of how to set up a Continuous Integration (CI) pipeline using GitHub Actions to automatically build, test, and validate Python applications. The project includes basic mathematical operations with comprehensive unit tests that run automatically on every push and pull request.

## Features

- **Automated CI/CD Pipeline**: GitHub Actions workflow for continuous integration
- **Python Testing**: Pytest-based unit tests with comprehensive coverage
- **Dependency Management**: Requirements file for easy environment setup
- **Code Quality**: Automated testing on every commit to main branch and pull requests

## Project Structure

```
appGitHubAction/
├── .github/
│   └── workflows/
│       └── python-app.yml      # GitHub Actions CI workflow configuration
├── src/
│   ├── __init__.py
│   └── math_operations.py      # Core mathematical functions (add, sub)
├── test/
│   ├── __init__.py
│   └── test_operation.py       # Unit tests for math operations
├── requirements.txt            # Python dependencies (pandas, pytest)
└── README.md                   # Project documentation
```

## Requirements

- Python 3.10 or higher
- pip (Python package installer)

### Dependencies

- **pandas**: Data manipulation library
- **pytest**: Testing framework

## Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/appGitHubAction.git
cd appGitHubAction
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Mathematical Operations

The project provides basic mathematical operations in [src/math_operations.py](src/math_operations.py):

```python
from src.math_operations import add, sub

# Addition
result = add(5, 3)  # Returns 8

# Subtraction
result = sub(10, 4)  # Returns 6
```

## Testing

### Running Tests Locally

Execute the test suite using pytest:

```bash
pytest
```

For verbose output:
```bash
pytest -v
```

For coverage report:
```bash
pytest --cov=src
```

### Test Coverage

Current tests in [test/test_operation.py](test/test_operation.py) cover:
- Addition operations (positive, negative, and zero cases)
- Subtraction operations (positive, negative, and zero results)

## CI/CD Pipeline

### GitHub Actions Workflow

The project uses GitHub Actions for automated continuous integration. The workflow is defined in [.github/workflows/python-app.yml](.github/workflows/python-app.yml).

#### Workflow Triggers

- **Push events**: Triggers on pushes to the `main` branch
- **Pull requests**: Triggers on pull requests targeting the `main` branch

#### Pipeline Steps

1. **Code Checkout**: Retrieves the latest code from the repository
2. **Python Setup**: Configures Python 3.10 environment
3. **Dependency Installation**: Installs required packages from requirements.txt
4. **Test Execution**: Runs the complete test suite using pytest

#### Viewing Workflow Results

- Navigate to the **Actions** tab in your GitHub repository
- Click on the latest workflow run to see detailed logs
- Check for passing/failing tests and build status

## Contributing

To contribute to this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Make your changes and add tests
4. Ensure all tests pass (`pytest`)
5. Commit your changes (`git commit -m 'Add some feature'`)
6. Push to the branch (`git push origin feature/your-feature`)
7. Open a Pull Request

### Code Guidelines

- Write unit tests for all new functions
- Follow PEP 8 style guidelines for Python code
- Ensure all tests pass before submitting a pull request
- Keep functions simple and focused on a single responsibility

## Development Workflow

1. **Local Development**: Make changes to code in the `src/` directory
2. **Write Tests**: Add corresponding tests in the `test/` directory
3. **Run Tests Locally**: Verify tests pass with `pytest`
4. **Commit & Push**: Push changes to trigger the CI pipeline
5. **Monitor CI**: Check GitHub Actions for build status
6. **Review**: Address any failing tests or issues

## Future Enhancements

Potential improvements for this project:

- [ ] Add code linting (flake8, black)
- [ ] Implement code coverage reporting
- [ ] Add more mathematical operations (multiply, divide, power, etc.)
- [ ] Deploy to PyPI as a package
- [ ] Add integration tests
- [ ] Implement pre-commit hooks
- [ ] Add documentation generation (Sphinx)

## License

This project is intended for educational and demonstration purposes.

## Contact

For questions or suggestions, please open an issue in the GitHub repository.

## Acknowledgments

- GitHub Actions for CI/CD automation
- pytest for the testing framework
- The Python community for excellent tooling and documentation
