# Testing and Validation

## Overview
The project includes automated tests to verify database operations and input validation.

## Test Coverage

### Database Connection
Checks whether the application can connect to the PostgreSQL database.

### CRUD Operations
Tests the main student operations:
- Adding student records.
- Retrieving student records.
- Updating existing records.
- Deleting student records.

### Input Validation
Checks that invalid input is handled correctly, including invalid age values and duplicate email addresses.

## Running Tests
The test suite can be built and executed using CMake and CTest.

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## Result
The database integration test suite was executed successfully, with all 8 tests passing.