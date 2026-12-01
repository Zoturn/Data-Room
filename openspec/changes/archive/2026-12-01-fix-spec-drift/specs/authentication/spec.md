## ADDED Requirements

### Requirement: Account identity

The system SHALL identify each person by a unique email address, normalised to lower case and trimmed before storage and comparison. An address SHALL belong to exactly one account, and that account SHALL hold exactly one credential path: a password.

#### Scenario: Email uniqueness ignores case

- **WHEN** an account exists for `Owner@Acme.com` and someone registers `owner@acme.com`
- **THEN** registration is refused because the address is already in use

#### Scenario: Surrounding whitespace is not a new identity

- **WHEN** someone registers `  owner@acme.com  ` against an existing account for `owner@acme.com`
- **THEN** registration is refused, because the address is trimmed before it is compared

### Requirement: Password sign-in

The system SHALL authenticate a registered user by email and password and SHALL return one indistinguishable failure for an unknown email and for a wrong password.

#### Scenario: Successful sign-in

- **WHEN** a registered user submits their correct credentials
- **THEN** session cookies are set and the response describes the authenticated user

#### Scenario: Failures do not enumerate accounts

- **WHEN** sign-in is attempted with an unregistered email
- **AND** sign-in is attempted with a registered email and a wrong password
- **THEN** both responses are 401 with `code: "INVALID_CREDENTIALS"` and the same message

#### Scenario: An unknown address still pays for a verification

- **WHEN** sign-in is attempted with an address that has no account
- **THEN** the password is verified against a decoy digest before the failure is returned, so the response time does not reveal whether the account exists

## REMOVED Requirements

### Requirement: User identity

The system SHALL identify each person by a unique email address, normalised to lower case and trimmed before storage and comparison. A user MAY hold a password credential, a linked Google account, or both, and MUST retain the same identity across both sign-in methods.

#### Scenario: Email uniqueness ignores case

- **WHEN** an account exists for `Owner@Acme.com` and someone registers `owner@acme.com`
- **THEN** registration is refused because the address is already in use

#### Scenario: Google sign-in links to the existing account

- **WHEN** a user registered with email and password later signs in with Google using the same verified email address
- **THEN** the Google account is linked to the existing user
- **AND** no second account is created

**Reason**: Its text describes two credential paths and its second scenario describes linking them. Only one path exists, so the requirement promised a capability the system does not have. Replaced by `Account identity` above, which states the single path and keeps the normalisation rule that both scenarios were really testing.

**Migration**: None. Address normalisation is unchanged — the same trim and case-fold runs on every registration and sign-in, and the unique index that enforces it is untouched.

### Requirement: Google OAuth sign-in

The system SHALL support Google OAuth 2.0 sign-in, accepting only verified email addresses, and SHALL return the user to the frontend after the callback. The OAuth state parameter MUST be validated to prevent cross-site request forgery.

#### Scenario: First Google sign-in creates an account

- **WHEN** a person signs in with a Google account whose verified email is unknown to the system
- **THEN** an account is created with that email and Google's display name, and the session is established

#### Scenario: Unverified Google email is refused

- **WHEN** the Google profile reports an unverified email address
- **THEN** sign-in is refused and no account is created

#### Scenario: Tampered state is refused

- **WHEN** the callback arrives with a missing or mismatched state parameter
- **THEN** the request is rejected and no session is established

**Reason**: The brief asks for Google sign-in _or_ email and password. Email and password shipped, and the half-built Google path was removed in commit `12a4e6c` — the provider, the callback route, the `googleId` column and its unique index are all gone. The requirement described a feature no deployed code implements.

**Migration**: None. No account ever held a `googleId`, so no user loses a sign-in method and no data moves. Restoring the feature later is one additive migration against a column that never carried a value, plus a provider and a callback — the identity model already matches one person to one row by normalised email, which is the part that would have been expensive to get wrong.

### Requirement: Login with email and password

The system SHALL authenticate a registered user by email and password and SHALL return one indistinguishable failure for an unknown email and for a wrong password.

#### Scenario: Successful login

- **WHEN** a registered user submits their correct credentials
- **THEN** session cookies are set and the response describes the authenticated user

#### Scenario: Failures do not enumerate accounts

- **WHEN** login is attempted with an unregistered email
- **AND** login is attempted with a registered email and a wrong password
- **THEN** both responses are 401 with `code: "INVALID_CREDENTIALS"` and the same message

#### Scenario: Google-only account attempts password login

- **WHEN** a user who registered through Google attempts a password login
- **THEN** the response is the same 401 `INVALID_CREDENTIALS` and the client offers Google sign-in

**Reason**: Its third scenario describes an account that holds a Google identity and no password. With Google removed, that account cannot exist — every account is created through password registration — so the scenario specifies an unreachable state, and the requirement's own text promised a failure mode that has one fewer cause than it claims. Replaced by `Password sign-in` above, which keeps the indistinguishable-failure guarantee and documents the decoy verification that actually delivers it.

**Migration**: None. The behaviour is unchanged: an unknown address and a wrong password were already answered identically, and still are. Only the specification's account of why is corrected.
