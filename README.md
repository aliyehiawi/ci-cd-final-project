# CI/CD Final Project

[![CI workflow](https://github.com/aliyehiawi/ci-cd-final-project/actions/workflows/workflow.yml/badge.svg)](https://github.com/aliyehiawi/ci-cd-final-project/actions/workflows/workflow.yml)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Python 3.9](https://img.shields.io/badge/python-3.9-green.svg)](https://shields.io/)

Final project for the **Continuous Integration and Continuous Delivery (CI/CD)** course of the IBM DevOps and Software Engineering Professional Certificate.

A small Python Flask service (hit counter) that demonstrates a complete CI/CD pipeline:

- **CI** with GitHub Actions — lint with `flake8` and run unit tests with `nose` on every push and pull request to `main`
- **CD** with Tekton on OpenShift — clean workspace, clone, lint, test, build, and deploy

## Project layout

```
.
├── .github/workflows/workflow.yml   # GitHub Actions CI pipeline
├── .tekton/
│   ├── tasks.yml                    # Tekton tasks (cleanup, nose, …)
│   ├── pipeline.yml                 # CD pipeline definition
│   └── pvc.yml                      # PersistentVolumeClaim used as the pipeline workspace
├── service/                         # Flask application
├── tests/                           # nose unit tests
├── Dockerfile                       # Container image build
├── requirements.txt                 # Python dependencies
└── setup.cfg                        # nose / coverage / flake8 / pylint config
```

## Running locally

```bash
pip install -r requirements.txt
honcho start
```

The service listens on port `8080`.

## License

Apache 2.0. See [LICENSE](LICENSE).
