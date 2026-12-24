# Quality checks for a library management system

This is a fork of a library application that other students wrote ([original repository](https://github.com/Sgontardo/gestion-bibliotecaria), Spring Boot and Vue 3). The application is theirs. This fork adds the work of Team 11 in the Software Quality Assurance course at UCAB: automated checks, a test plan, defect reports and a public metrics dashboard.

**[See the metrics dashboard](https://odjaramillo.github.io/gestion-bibliotecaria-sqa/)** (in Spanish)

## What the fork adds

| Workflow | What it does |
| :--- | :--- |
| `ci-static.yml` | Compiles the backend and runs Checkstyle and SpotBugs |
| `ci-tests.yml` | Runs the tests in two groups, regression and known defects, with JaCoCo coverage |
| `ci-e2e.yml` | Runs acceptance tests in a browser with Playwright |
| `ci-metricas.yml` | Tests the Python scripts that calculate the metrics |
| `pages-dashboard.yml` | Calculates the metrics from the issues and the test reports, and publishes the dashboard |
| `pr-project.yml` | Adds each pull request to the project board and labels it |
| `sync-labels.yml` | Keeps the repository labels in sync with a file |

The quality plan, the test strategy and the incident reports are in [`sqa/`](sqa/README.md), in Spanish. They follow IEEE 730 and use the ISO/IEC 25010 quality model.

## What the numbers say

The dashboard shows failures too. In the copy published on 21 September 2026, all the regression tests pass, but instruction coverage is 30.8% and one of the two services measured for branch coverage is at 0%. The target was 50%, so that metric is marked as not met.

Known defects have their own test group. A red test there documents a bug that is already reported, and a red regression test means that something new broke.

## Run the application

You need Java 21, Node.js 18 or later and MySQL 8. Create the database with `src/main/resources/sql/schema.sql` and set your credentials in `src/main/resources/application.properties`.

```bash
./mvnw spring-boot:run                                    # backend
cd biblioteca-frontend && npm install && npm run serve    # frontend
```

The original Spanish documentation, with the endpoints and the screenshots, is in [`README.es.md`](README.es.md).
