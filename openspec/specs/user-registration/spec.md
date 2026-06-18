# user-registration Specification

## Purpose
Define the behavior of the user registration endpoint that creates a new account and returns an access token.

## Requirements

### Requirement: Input validation

The registration endpoint SHALL validate all input fields before creating a user.

#### Scenario: Valid payload creates user and token

- **WHEN** a POST request is made to `/api/v1/auth/signup` with a valid `email`, `password`, `passwordConfirmation`, and optional `fullName`
- **THEN** the system SHALL create a new user record
- **AND** return HTTP 201 with the user object and an access token string

#### Scenario: Missing required fields

- **WHEN** a POST request is made to `/api/v1/auth/signup` without `email` or `password`
- **THEN** the system SHALL return HTTP 422
- **AND** the response body SHALL include a `errors` array describing each missing field

#### Scenario: Invalid email format

- **WHEN** the `email` field is not a valid email address
- **THEN** the system SHALL return HTTP 422
- **AND** the `errors` array SHALL reference the `email` field

#### Scenario: Email exceeds maximum length

- **WHEN** the `email` field exceeds 254 characters
- **THEN** the system SHALL return HTTP 422

#### Scenario: Password too short

- **WHEN** the `password` field is shorter than 8 characters
- **THEN** the system SHALL return HTTP 422

#### Scenario: Password too long

- **WHEN** the `password` field exceeds 32 characters
- **THEN** the system SHALL return HTTP 422

#### Scenario: Password confirmation mismatch

- **WHEN** `passwordConfirmation` does not match `password`
- **THEN** the system SHALL return HTTP 422
- **AND** the `errors` array SHALL reference the `passwordConfirmation` field

### Requirement: Email uniqueness

The registration endpoint SHALL reject duplicate email addresses.

#### Scenario: Email already registered

- **WHEN** a POST request is made to `/api/v1/auth/signup` with an `email` that already exists in the database
- **THEN** the system SHALL return HTTP 422
- **AND** the `errors` array SHALL indicate the email is already taken

### Requirement: Response shape

The registration endpoint SHALL return a consistent response structure on success.

#### Scenario: Success response includes user and token

- **WHEN** registration succeeds
- **THEN** the response body SHALL include a `user` object with `id`, `fullName`, `email`, `createdAt`, `updatedAt`, and `initials`
- **AND** the response body SHALL include a `token` string

#### Scenario: Password is not exposed

- **WHEN** registration succeeds
- **THEN** the `user` object SHALL NOT include the `password` field

#### Scenario: Initials computed from fullName

- **WHEN** `fullName` is provided as `"John Doe"`
- **THEN** the `initials` field SHALL be `"JD"`

#### Scenario: Initials when fullName is absent

- **WHEN** `fullName` is not provided
- **THEN** the `initials` field SHALL be an empty string or derived from the email
