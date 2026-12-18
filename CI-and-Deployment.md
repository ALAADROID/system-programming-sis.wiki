# CI and Deployment

## Overview
The project uses GitHub Actions to automate parts of the build and testing process.

## Continuous Integration
The workflow helps verify that the project can be built and tested after code changes.

## Docker Hub
The application Docker images are published to Docker Hub:

https://hub.docker.com/r/alaadroid/sis-project-app

The published image uses the following tags:

- `latest`
- `v1.0`

## Release
The project includes a GitHub release named `v1.0`.

## Deployment Workflow
1. Update the project source code.
2. Build and test the application.
3. Build the Docker image.
4. Publish the image to Docker Hub.
5. Use the published image when running the application.