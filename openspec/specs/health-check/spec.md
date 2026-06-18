# health-check Specification

## Purpose
Define the behavior of the root health-check endpoint that confirms the API is running and reachable.

## Requirements

### Requirement: Liveness response

The root endpoint SHALL respond to unauthenticated GET requests with a fixed JSON payload indicating the service is alive.

#### Scenario: GET / returns 200 with JSON body

- **WHEN** a GET request is made to `/`
- **THEN** the system SHALL return HTTP 200
- **AND** the response body SHALL be `{ "hello": "world" }`

#### Scenario: No authentication required

- **WHEN** a GET request is made to `/` without any `Authorization` header
- **THEN** the system SHALL return HTTP 200
- **AND** SHALL NOT require or validate any credentials

#### Scenario: Response is JSON

- **WHEN** a GET request is made to `/`
- **THEN** the `Content-Type` response header SHALL include `application/json`
