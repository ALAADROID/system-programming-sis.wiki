# Docker and Container Management

## Overview

Docker is used to run the SIS application and PostgreSQL database in separate containers.

## Containers

### PostgreSQL Container
- Uses the official PostgreSQL image.
- Stores student records.
- Provides database services to the application.

### SIS Application Container
- Uses a custom Docker image.
- Contains the compiled C++ application.
- Connects to PostgreSQL through the Docker network.

## Network

Both containers communicate through a private Docker network named `sis-network`.

## Persistent Storage

A named Docker volume called `sis-postgres-data` stores database files.

This allows student records to remain available after stopping and restarting the containers.

## Image Management

The application image is built locally and published to Docker Hub with the tags `latest` and `v1.0`.