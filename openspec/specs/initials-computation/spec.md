# initials-computation Specification

## Purpose
Define the rules for computing the `initials` field returned on every user object, covering all combinations of `fullName` and email values.

## Requirements

### Requirement: Initials derived from fullName when present

When a user has a `fullName`, the `initials` field SHALL be computed from that value, ignoring the email address.

#### Scenario: Two-word name produces two uppercase initials

- **WHEN** `fullName` is `"John Doe"`
- **THEN** `initials` SHALL be `"JD"`

#### Scenario: Three-or-more-word name uses first and second word only

- **WHEN** `fullName` is `"María José García"`
- **THEN** `initials` SHALL be `"MJ"`

#### Scenario: Single-word name produces first two characters

- **WHEN** `fullName` is a single word such as `"Madonna"`
- **THEN** `initials` SHALL be `"MA"`

#### Scenario: Initials are always uppercase

- **WHEN** `fullName` is `"john doe"`
- **THEN** `initials` SHALL be `"JD"`

### Requirement: Initials derived from email when fullName is absent

When a user has no `fullName` (null or empty string), the `initials` field SHALL be computed from the email address.

#### Scenario: Email local-part and domain produce two-character initials

- **WHEN** `fullName` is null and `email` is `"alice@example.com"`
- **THEN** `initials` SHALL be `"AE"`
- **AND** the first character SHALL come from the email local-part (`alice`) and the second from the domain (`example`)

#### Scenario: Email with no domain part falls back to first two characters

- **WHEN** `fullName` is null and the email cannot be split into two meaningful parts
- **THEN** `initials` SHALL be the first two characters of the available part, uppercased

### Requirement: Initials are included in every user response

The `initials` field SHALL appear in every API response that includes a user object.

#### Scenario: Signup response includes initials

- **WHEN** a user is created via `POST /api/v1/auth/signup`
- **THEN** the `user` object in the response SHALL include the `initials` field

#### Scenario: Login response includes initials

- **WHEN** a user authenticates via `POST /api/v1/auth/login`
- **THEN** the `user` object in the response SHALL include the `initials` field

#### Scenario: Profile response includes initials

- **WHEN** a user retrieves their profile via `GET /api/v1/account/profile`
- **THEN** the response body SHALL include the `initials` field
