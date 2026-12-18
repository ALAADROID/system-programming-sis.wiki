# Installation and Usage

## Prerequisites
The following tools are required to build and run the project:

- Docker
- Git
- C++ compiler
- CMake
- libpqxx

## Configuration
1. Clone the repository.
2. Create a `.env` file based on `.env.example`.
3. Configure the database environment variables.

## Starting the Project
Run the following command from the project directory:

```bash
./scripts/start.sh
```

## Checking Container Status
Use:

```bash
./scripts/status.sh
```

## Stopping the Project
Use:

```bash
./scripts/stop.sh
```

## Resetting the Environment
Run:

```bash
./scripts/reset.sh
```

**Warning:** Resetting removes the persistent database volume and permanently deletes stored student records.

## Docker Images
The application images are published on Docker Hub:

https://hub.docker.com/r/alaadroid/sis-project-app