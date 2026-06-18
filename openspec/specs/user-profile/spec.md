# user-profile Specification

## Purpose
Define the behavior of the profile endpoint that returns the authenticated user's account information.

## Requirements

### Requirement: Authentication guard

The profile endpoint SHALL only be accessible to requests carrying a valid access token.

#### Scenario: Valid token returns profile

- **WHEN** a GET request is made to `/api/v1/account/profile` with a valid Bearer token in the `Authorization` header
- **THEN** the system SHALL return HTTP 200
- **AND** the response body SHALL contain the current user's profile data

#### Scenario: Missing token is rejected

- **WHEN** a GET request is made to `/api/v1/account/profile` without an `Authorization` header
- **THEN** the system SHALL return HTTP 401

#### Scenario: Invalid or expired token is rejected

- **WHEN** a GET request is made to `/api/v1/account/profile` with a malformed or revoked Bearer token
- **THEN** the system SHALL return HTTP 401

### Requirement: Profile response shape

The profile endpoint SHALL return a consistent, safe representation of the user.

#### Scenario: Response includes all public fields

- **WHEN** the request is authenticated
- **THEN** the response body SHALL include `id`, `fullName`, `email`, `createdAt`, `updatedAt`, and `initials`

#### Scenario: Password is never exposed

- **WHEN** the profile is returned
- **THEN** the response SHALL NOT include the `password` field

#### Scenario: Initials are computed from fullName

- **WHEN** `fullName` is `"Jane Smith"`
- **THEN** the `initials` field SHALL be `"JS"`

#### Scenario: Initials with single-word name

- **WHEN** `fullName` consists of a single word (e.g., `"Madonna"`)
- **THEN** the `initials` field SHALL contain only the first letter of that word

#### Scenario: Initials when fullName is null

- **WHEN** `fullName` is null or not set
- **THEN** the `initials` field SHALL be an empty string

### Requirement: Scope isolation

The profile endpoint SHALL return only the data of the authenticated user.

#### Scenario: User cannot access another user's profile

- **WHEN** a request is made with a valid token belonging to user A
- **THEN** the response SHALL contain only user A's data
- **AND** there SHALL be no query parameter or path segment to request a different user's profile
