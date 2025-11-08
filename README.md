# Code Healthcheck

A lightweight tool to run automated health checks against a codebase and surface actionable insights. Use it locally or in CI to enforce quality gates and monitor trends.

## Features
- Run a collection of common checks: linters, unit tests, code coverage, cyclomatic complexity, dependency vulnerabilities, static analysis.
- Output results to console, JSON, or HTML report.
- Configurable checks and thresholds.
- Exit codes suitable for CI pipelines.
- Extensible: add custom checks or plugins.

## Installation
Clone the repository and install dependencies (example for Node/Python — adapt to your implementation):

Node (example)
```bash
git clone <repo>
cd code-healthcheck
npm install
```

Python (example)
```bash
git clone <repo>
cd code-healthcheck
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage
Run all checks with default config:
```bash
./healthcheck run
```

Run a single check:
```bash
./healthcheck run --check lint
```

Produce JSON report:
```bash
./healthcheck run --output report.json --format json
```

Fail CI job on threshold violation:
```bash
./healthcheck run --fail-on error
```

## Configuration
A sample config file (.healthcheck.yml):
```yaml
checks:
    - lint:
            enabled: true
            command: "eslint ."
    - tests:
            enabled: true
            command: "pytest -q"
    - coverage:
            enabled: true
            min: 80
    - complexity:
            enabled: true
            max_cyclomatic: 10
output:
    format: html
    path: ./reports/healthcheck.html
```

## Checks (examples)
- Linting (ESLint, Flake8)
- Unit tests
- Test coverage threshold
- Complexity (radon, complexity reports)
- Dependency vulnerability scan (npm audit, safety, OWASP)
- Static analysis (bandit, sonarqube scanner)
- Code style & formatting

## CI Integration
Example (GitHub Actions):
```yaml
name: Healthcheck
on: [push, pull_request]
jobs:
    health:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v3
            - name: Run healthcheck
                run: |
                    ./healthcheck run --output report.json --format json --fail-on error
```

## Extending
- Add a new check by creating a new module under checks/ and registering it in the config.
- Implement outputters to support additional formats.

## Contributing
- Follow the repository's contribution guidelines.
- Add tests for new checks and update documentation.
- Keep commits focused and change descriptions clear.

## License
Specify a license in LICENSE file (e.g., MIT).

## Support
Open issues for bugs or feature requests. Include config, command used, and sample output when reporting problems.
