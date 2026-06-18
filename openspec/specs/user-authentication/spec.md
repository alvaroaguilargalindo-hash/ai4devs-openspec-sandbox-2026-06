# user-authentication Specification

## Purpose
Define the behavior of the login and logout endpoints that manage API access tokens for authenticated sessions.

## Requirements

### Requirement: Token issuance on login

The login endpoint SHALL verify credentials and issue an opaque access token.

#### Scenario: Valid credentials return token

- **WHEN** a POST request is made to `/api/v1/auth/login` with a registered `email` and correct `password`
- **THEN** the system SHALL return HTTP 200
- **AND** the response body SHALL include a `user` object and a `token` string

#### Scenario: Unknown email is rejected

- **WHEN** a POST request is made to `/api/v1/auth/login` with an `email` that does not exist in the database
- **THEN** the system SHALL return HTTP 400
- **AND** the response SHALL NOT reveal whether the email exists

#### Scenario: Wrong password is rejected

- **WHEN** a POST request is made to `/api/v1/auth/login` with a valid `email` but incorrect `password`
- **THEN** the system SHALL return HTTP 400
- **AND** the response message SHALL be generic to avoid account enumeration

#### Scenario: Missing fields are rejected

- **WHEN** a POST request is made to `/api/v1/auth/login` without `email` or `password`
- **THEN** the system SHALL return HTTP 422
- **AND** the `errors` array SHALL describe each missing field

### Requirement: Login response shape

The login endpoint SHALL return a consistent structure on success.

#### Scenario: Response includes user and token

- **WHEN** login succeeds
- **THEN** the response body SHALL include a `user` object with `id`, `fullName`, `email`, `createdAt`, `updatedAt`, and `initials`
- **AND** the response body SHALL include a `token` string
- **AND** the `user` object SHALL NOT include the `password` field

### Requirement: Token revocation on logout

The logout endpoint SHALL invalidate the current access token.

#### Scenario: Authenticated user can log out

- **WHEN** a POST request is made to `/api/v1/account/logout` with a valid Bearer token in the `Authorization` header
- **THEN** the system SHALL delete the token from the database
- **AND** return HTTP 200 with `{ "message": "Logged out successfully" }`

#### Scenario: Subsequent requests with revoked token are rejected

- **WHEN** the same token is used after a successful logout
- **THEN** the system SHALL return HTTP 401

#### Scenario: Logout without token is rejected

- **WHEN** a POST request is made to `/api/v1/account/logout` without an `Authorization` header
- **THEN** the system SHALL return HTTP 401
