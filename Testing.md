In this section we describe how the system has been tested.

1. [Backend](#backend)

2. [Frontend](#frontend)

3. [Continuous integration](#continuous-integration)

4. [Acceptance criteria](#acceptance-criteria)

# Backend

Testing of the Rails backend is rather limited, as is the work it is doing. We have `rspecs` to test the database structure – i.e. associations between models. 

We initially thought that that we wouldn't really need to touch much any of the Rails controllers, however this turned out to not be the case. The result is that there is some untested Ruby code in the controllers under `/app/controllers`

# Frontend

Frontend testing has been implemented with [Jest](https://facebook.github.io/jest/) (test runner) and [Enzyme](http://airbnb.io/enzyme/) (test utility for React). 

The component structure of React allows writing quite thorough unit tests for each component. The test files for React components are under `/app/javascript/Components/__tests__`.

Here is the test coverage report for React components:

<add report here>

# Continuous integration

When code is pushed to master, tests are run in [Travis Continuous Ingeration](https://travis-ci.org) server. If tests pass, the new version is automatically deployed to Heroku.

# Acceptance criteria

TODO