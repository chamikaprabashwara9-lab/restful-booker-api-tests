# Restful-Booker REST API Test Suite (Postman + Newman)

Automated API testing portfolio project for the **Restful-Booker** API (`https://restful-booker.herokuapp.com`), covering dynamic variable chaining, full CRUD flow, assertions, negative scenarios, and CLI execution.

## Repository Contents
- `Restful-Booker API Suite.postman_collection.json` — Exported Postman collection (CRUD + negative tests)
- `Restful-Booker Env.postman_environment.json` — Exported Postman environment (`baseUrl`, `token`, `bookingId`)
- `collection.json` & `env.json` — Earlier local exports (kept for reference or can be removed)

## Test Coverage
- **Positive CRUD Flow:**
  - `01 - Auth (Get Token)` — Generates and stores `token` in the environment
  - `02 - Create Booking` — Creates a booking and stores `bookingId`
  - `03 - Get Booking` — Verifies created record
  - `04 - Update Booking` — Updates booking using `bookingId` and `token`
  - `05 - Delete Booking` — Cleans up test booking
- **Negative Scenarios:**
  - `06 - Get Booking - Invalid ID` — Expects `404 Not Found`
  - `07 - Create Booking - Missing Fields` — Validates missing payload handling (observed `500 Internal Server Error` from Restful-Booker instead of `400`)
  - `08 - Update Booking - Wrong Auth Token` — Expects `403 Forbidden`
- **Assertions:** Status code checks, response time checks, and response field/JSON validation.

## Run with Newman
```bash
newman run "Restful-Booker API Suite.postman_collection.json" -e "Restful-Booker Env.postman_environment.json"
