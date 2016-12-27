# Development
* Separate repos for each service and client.
* [Docker](https://docs.docker.com/opensource/project/set-up-dev-env/)
* Airbnb style guide - [base](https://www.npmjs.com/package/eslint-config-airbnb-base) for back-end services, and [full](https://www.npmjs.com/package/eslint-config-airbnb) for front-end client. See links for installation/config. Your .eslintrc should look like [this](https://github.com/airbnb/javascript/blob/master/linters/.eslintrc).

# Continuous Integration
* [Gitlabs](https://gitlab.com/help/ci/quick_start/README) looks great for testing each service/client individually.

# Continuous Deployment
Need to figure out how to deploy to a staging environment to run integration tests on all of the services as we develop them.