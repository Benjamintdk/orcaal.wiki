

# Key Features


### Github Actions

- Basic pipeline for CI/CD to perform linting, versioning and deployment, as well as basic health check on the Github Pages sites ([link](https://github.com/orcasound/orcaal/pull/13))
- Refactoring the actions to perform testing in a separate workflow ([link](https://github.com/orcasound/orcaal/pull/28))
- Refactoring linting and formatting to use pre-commit hooks and as a separate workflow along with the testing above ([link](https://github.com/orcasound/orcaal/pull/29))
- Refactoring of the healthcheck to check the Lightsail instance as well as include a hotfix ([link](https://github.com/orcasound/orcaal/pull/22))

### Docker

- Dockerizing all the different services and optimization of the docker files ([link](https://github.com/orcasound/orcaal/pull/27))
- Creation of multiple docker compose files for development and testing ([link](https://github.com/orcasound/orcaal/pull/28))

### Dependency Management

- Integration of pip tools with dependency management ([link](https://github.com/orcasound/orcaal/pull/26))

### Local and AWS set-ups isolated

- Config file and utilities created, and refactored code to allow for developers to switch between the 2 states easily, depending on where their data lives ([link](https://github.com/orcasound/orcaal/pull/31))

# Future Work

- Fixing of CORS error when using both AWS and local setups
- Replacing utilities to move and modify data in the AWS store to instead store data state in the Postgres database, and modify based on that
- Further improving the AWS deployment by separating out the different instances into dedicated infrastructure