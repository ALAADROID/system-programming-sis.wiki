# Database Design and CRUD Operations

## Database Overview

The SIS project uses PostgreSQL to store student information.

The C++ application connects to the database using the libpqxx library.

## Student Records

Each student record contains information such as:

- Student ID
- Student name
- Email
- Age

## CRUD Operations

The application supports four main database operations:

### Create
Adds a new student record to the database.

### Read
Displays the stored student records.

### Update
Modifies an existing student's information.

### Delete
Removes a student record from the database.

## Data Validation

The application validates user input before storing data.

Examples include:
- Rejecting invalid ages.
- Preventing duplicate email addresses.
- Handling database errors.

## Transactions

Database operations use transactions to maintain data consistency. Successful operations are committed, while unsuccessful operations can be rolled back.