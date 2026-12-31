# CI/CD Pipeline with Jenkins

A learning scaffold for a Java/Maven continuous integration and delivery pipeline.

## Included

- `Jenkinsfile`: examples of source checkout, Maven compilation, unit and integration testing, artifact packaging and deployment stages.
- A manual approval step before the production deployment stage.

## Status

This is a pipeline example, not a complete buildable Java application. There is no Maven project (`pom.xml`) in this repository. Deployment commands and environment-specific configuration must be supplied separately. The file also includes an additional testing-stage example that needs integration into the main pipeline before it can run as a complete Jenkins job.

## Before running

Use a Jenkins test environment and a separate Maven application. Review and configure the build agent, credentials, artifact paths, test reports and deployment steps for that application. Validate the Jenkinsfile and run a non-production test first.

No working deployment or passing build is claimed.
