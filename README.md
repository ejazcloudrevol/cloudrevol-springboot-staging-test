# CloudRevol Spring Boot staging

This sample runs on Java 21 and uses Maven to build the application.

The root endpoint returns a JSON health response.

## Deployment verification

This repository is used to verify CloudRevol's staging deployment pipeline.
A documentation-only commit can be used to exercise the push webhook.

The deployed health endpoint can be checked with `GET /`.
