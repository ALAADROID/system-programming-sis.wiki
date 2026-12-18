# Bash Orchestration Scripts

## Overview

The project uses Bash scripts to automate Docker environment management.

All scripts use error handling to make execution safer and more predictable.

## Available Scripts

### start.sh
- Creates the Docker network and database volume if needed.
- Starts the PostgreSQL container.
- Waits until PostgreSQL is ready.
- Builds and starts the SIS application container.

### stop.sh
Stops and removes the running project containers without deleting the persistent database volume.

### status.sh
Displays the current status of the project containers.

### reset.sh
Resets the Docker environment and removes the database volume. This permanently deletes stored student records.

### push.sh
Builds and publishes the application Docker images to Docker Hub.

## Safety

The scripts use strict Bash settings and error handling to reduce unexpected failures.

The reset operation should only be used when deleting the database is intended.