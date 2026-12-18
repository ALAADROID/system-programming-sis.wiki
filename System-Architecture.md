# System Architecture

## Overview

The SIS application uses a simple client-server architecture.

The C++ application communicates with a PostgreSQL database through the libpqxx library.

## Main Components

### 1. C++ Application
- Provides the command-line interface.
- Handles student management operations.
- Validates user input.
- Communicates with PostgreSQL.

### 2. PostgreSQL Database
- Stores student records.
- Handles database queries and transactions.
- Maintains persistent data using a Docker volume.

### 3. Docker Environment
- Runs the PostgreSQL database container.
- Runs the custom SIS application container.
- Connects containers through a private Docker network.

### 4. Bash Scripts
- Start and stop the system.
- Check container status.
- Reset the database environment.
- Build and push Docker images.

## Communication Flow

1. The user interacts with the CLI.
2. The C++ application processes the request.
3. libpqxx sends database queries to PostgreSQL.
4. PostgreSQL returns the result.
5. The application displays the result to the user.