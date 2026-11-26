# Feature Specification: User Accounts & Authentication

**Feature Branch**: `001-user-auth`

**Created**: 2026-11-26

**Status**: Draft

**Input**: User description: "Módulo inicial de usuarios, manejo de usuarios, roles básicos (user/admin) y autenticación de sesión para kallpaTrain, preparado para vincular cuentas externas a futuro y manteniendo separado el perfil fitness para una fase posterior."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Account Registration (Priority: P1)

A new person using the application wants to register a personal account using their email address, password, and optional full name so they can securely access their own training space.

**Why this priority**: Without account creation, no user can enter the application or own personal data.

**Independent Test**: Can be fully tested by submitting valid registration details, verifying a unique account is created with default standard-user access, and confirming duplicate emails are rejected.

**Acceptance Scenarios**:

1. **Given** no account exists for `ana@example.com`, **When** a visitor submits registration with a valid email, a valid password, and an optional full name, **Then** the system creates an active standard-user account and returns the public account summary without exposing sensitive credential data.
2. **Given** an account already exists for `ana@example.com` (regardless of letter casing), **When** another registration attempts to use the same email, **Then** the system rejects the request with a clear duplicate-account error and does not create a second account.
3. **Given** invalid registration input (malformed email or password failing minimum length rules), **When** submitted, **Then** the system rejects the request with descriptive validation feedback.

---

### User Story 2 - Session Sign-In (Priority: P1)

A registered user wants to sign in with their email and password to receive a valid session credential that grants access to protected actions on their behalf.

**Why this priority**: Authentication is the gateway to every personalized feature in the application.

**Independent Test**: Can be fully tested by signing in with valid credentials to obtain a session token and using that token to reach a protected action, while invalid credentials or deactivated accounts are denied.

**Acceptance Scenarios**:

1. **Given** an active user with valid credentials, **When** they sign in with matching email and password, **Then** the system issues a valid session credential bound to that user's identity and role.
2. **Given** an incorrect password or unregistered email, **When** someone attempts to sign in, **Then** the system denies access with a generic authentication failure message without revealing which field was wrong.
3. **Given** an account that has been deactivated, **When** the user attempts to sign in, **Then** the system denies access and indicates the account is inactive.

---

### User Story 3 - Self Account Inspection & Update (Priority: P2)

An authenticated user wants to view their own account summary and update basic account details (such as their display name) without seeing or altering other users' accounts or elevating their own role.

**Why this priority**: Users need visibility and basic control over their identity immediately after signing in.

**Independent Test**: Can be fully tested by requesting and updating the current user's own account using a valid session credential, and verifying that unauthenticated requests or attempts to change role/status are rejected or ignored.

**Acceptance Scenarios**:

1. **Given** an authenticated active user, **When** they request their current account information, **Then** the system returns their non-sensitive account details (identifier, email, full name, role, active status, timestamps).
2. **Given** an authenticated active user, **When** they update their full name, **Then** the change is persisted and reflected on subsequent lookups.
3. **Given** a request without a valid session credential (missing, malformed, or expired), **When** accessing self-account actions, **Then** the system denies access.

---

### User Story 4 - Basic Administrative Account Management (Priority: P3)

An administrator wants to list registered accounts and activate or deactivate specific accounts for support and moderation without deleting historical records.

**Why this priority**: Operational safety requires a way to inspect accounts and disable abusive or compromised users without breaking referential history.

**Independent Test**: Can be fully tested by authenticating as an administrator to list users and toggle another user's active status, while verifying that a standard user receives an authorization error for those actions.

**Acceptance Scenarios**:

1. **Given** an authenticated administrator, **When** they request the user directory (with pagination), **Then** the system returns non-sensitive account summaries.
2. **Given** an authenticated administrator, **When** they deactivate a standard user's account, **Then** the user's `is_active` state becomes false and that user can no longer sign in or access protected actions.
3. **Given** an authenticated standard user, **When** they attempt to list all users or change another user's active status, **Then** the system denies the request with an insufficient-permissions error.

---

### Edge Cases

- What happens when an email is registered with uppercase letters (`Ana@Example.COM`) and sign-in uses lowercase (`ana@example.com`)? Emails are normalized (trimmed and lowercased) on registration and lookup so duplicates cannot bypass uniqueness.
- What happens when an account created without a local password (reserved for future external sign-in providers) attempts password-based sign-in? Sign-in fails safely without crashing and rejects password authentication for that account.
- What happens when an administrator attempts to deactivate their own account? The system rejects self-deactivation to prevent accidental admin lockout.
- What happens when a previously valid session token belongs to a user whose account was subsequently deactivated? Protected requests validate current account activity and deny access.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow visitors to register an account using a valid unique email address, a password meeting minimum strength criteria (at least 8 characters), and an optional full name.
- **FR-002**: System MUST normalize email addresses (trim whitespace and convert to lowercase) before uniqueness checks, storage, and authentication lookups.
- **FR-003**: System MUST assign every newly registered account the standard `user` role and active status by default; public registration MUST NOT accept role or active-status overrides.
- **FR-004**: System MUST store passwords only as irreversible cryptographic hashes and MUST allow the local password field to remain empty for accounts linked exclusively to future external identity providers.
- **FR-005**: System MUST authenticate users by email and password and issue a signed, time-limited session credential containing the user's unique identifier.
- **FR-006**: System MUST reject sign-in attempts and protected requests for deactivated accounts.
- **FR-007**: System MUST expose self-service account retrieval and basic profile-name update strictly scoped to the currently authenticated user.
- **FR-008**: System MUST restrict account listing and activation/deactivation operations exclusively to accounts with the `admin` role, preventing administrators from deactivating themselves.
- **FR-009**: System MUST assign globally non-sequential unique identifiers (UUID) to every user record to prevent identifier enumeration.
- **FR-010**: System MUST never include secret credential data (such as password hashes) in any response payload.

### Key Entities *(include if feature involves data)*

- **User**: Represents an individual account in the platform. Key attributes: globally unique identifier (UUID), normalized unique email, optional password hash, optional full name, role (`user` or `admin`), active flag, creation timestamp, and last-update timestamp.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A new user can complete account registration and sign in to access their own account details in under 30 seconds across 2 consecutive interactions.
- **SC-002**: 100% of duplicate email registration attempts (including mixed-case variants) are rejected without creating duplicate accounts.
- **SC-003**: 100% of unauthenticated requests to protected account actions and 100% of non-admin requests to administrative actions are denied.
- **SC-004**: Deactivating an account immediately blocks both new sign-ins and subsequent protected requests made with previously issued session credentials.

## Assumptions

- Fitness onboarding data (goals, weight, height, injuries, equipment) is intentionally excluded from this feature and will live in a separate `UserProfile` feature once domain requirements are finalized.
- External OAuth providers (Google/Apple) are out of scope for v1, though the `User` entity keeps the local password optional so external identities can be attached later without breaking changes.
- Persistent refresh-token rotation and multi-device revocation are deferred until pre-production hardening; v1 uses signed time-limited access tokens.
- Initial administrator accounts are provisioned via controlled seed/CLI or direct database setup rather than public self-registration.
