# Example spec

Input from the user: *"Users who forget their password have to email support: about 40 tickets a week, see SUP-412, and they can't log in until someone answers. Add self-service password reset by email so that drops under 5 a week. We use NestJS + Prisma + Postgres, emails go through our existing MailerService."*

The agent had the project's repository open, so paths and existing names (`MailerService`, `SessionService`, `src/auth/password-policy.ts`) come from the code. Token lifetime, rate limit and session revocation were not in the input; they are assumptions and marked as such.

The *Rollout* section was dropped (one new table, no migration of existing data), so sections are renumbered 1–9.

````markdown
# Password reset by email: Technical Specification

Status: Draft · Date: 2026-11-28 · Related: SUP-412

## Table of contents

- [1. Overview](#1-overview)
  - [1.1 Context](#11-context)
  - [1.2 Goals](#12-goals)
  - [1.3 Non-goals](#13-non-goals)
- [2. Architecture](#2-architecture)
  - [2.1 Components](#21-components)
  - [2.2 Flow](#22-flow)
- [3. Folder structure](#3-folder-structure)
- [4. Types and entities](#4-types-and-entities)
- [5. Interfaces](#5-interfaces)
- [6. Functional requirements](#6-functional-requirements)
  - [6.1 Requesting a reset](#61-requesting-a-reset)
  - [6.2 Completing a reset](#62-completing-a-reset)
- [7. Non-functional requirements](#7-non-functional-requirements)
- [8. Testing](#8-testing)
- [9. Assumptions and open questions](#9-assumptions-and-open-questions)
  - [9.1 Assumptions](#91-assumptions)
  - [9.2 Open questions](#92-open-questions)

## 1. Overview

### 1.1 Context

Password resets are handled manually by support: about 40 tickets per week (SUP-412). Users cannot log in until support answers.

### 1.2 Goals

- Users reset their password without contacting support.
- Reset-related support tickets drop below 5 per week.

### 1.3 Non-goals

- Reset via SMS or authenticator apps.
- Changing the password while logged in (already exists).

## 2. Architecture

### 2.1 Components

| Component | Responsibility | New / existing |
|---|---|---|
| `PasswordResetController` | HTTP endpoints for request and confirm | new |
| `PasswordResetService` | Token issue, validation, password update | new |
| `MailerService` | Sends the reset email | existing |
| `UserRepository` | User lookup and password update | modified |

### 2.2 Flow

```mermaid
sequenceDiagram
    participant W as Web client
    participant C as PasswordResetController
    participant S as PasswordResetService
    participant M as MailerService
    W->>C: POST /auth/password-reset {email}
    C->>S: requestReset(email)
    opt email belongs to an active user
        S->>M: send reset link
    end
    C-->>W: 202 Accepted
    W->>C: POST /auth/password-reset/confirm {token, password}
    C->>S: confirmReset(token, password)
    alt token valid
        S-->>C: ok
        C-->>W: 204 No Content
    else token unknown, expired or used
        S-->>C: InvalidTokenError
        C-->>W: 400 invalid_token
    end
```

## 3. Folder structure

```
src/auth/
├── password-reset/
│   ├── password-reset.controller.ts   # new: request and confirm endpoints
│   ├── password-reset.service.ts      # new: token lifecycle
│   ├── dto/
│   │   ├── request-reset.dto.ts       # new: { email }
│   │   └── confirm-reset.dto.ts       # new: { token, password }
│   └── password-reset.service.spec.ts # new: unit tests
├── auth.module.ts                     # modified: register controller and service
└── user.repository.ts                 # modified: add updatePassword()
prisma/
└── schema.prisma                      # modified: add PasswordResetToken model
```

## 4. Types and entities

Approximate; final shapes may change during implementation.

```ts
interface PasswordResetToken {
  id: string;          // UUID v4
  userId: string;      // FK -> User.id, cascade on delete
  tokenHash: string;   // SHA-256 of the raw token; raw token is never stored
  expiresAt: Date;     // createdAt + 30 min
  usedAt?: Date;
  createdAt: Date;
}

interface RequestResetDto { email: string }
interface ConfirmResetDto { token: string; password: string }
```

Index on `tokenHash` (unique) and `userId`.

## 5. Interfaces

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| `POST` | `/auth/password-reset` | `RequestResetDto` | `202` | `429 rate_limited` |
| `POST` | `/auth/password-reset/confirm` | `ConfirmResetDto` | `204` | `400 invalid_token`, `400 weak_password` |

## 6. Functional requirements

### 6.1 Requesting a reset

- **REQ-6.1-01** When a reset is requested for an email that belongs to an active user, the API shall email that address a link containing a single-use token valid for 30 minutes. (A1)
- **REQ-6.1-02** When a new reset link is issued for a user, the API shall invalidate that user's earlier unused tokens. (A1)
- **REQ-6.1-03** When a well-formed reset request is within the rate limit, the API shall return `202` whether or not the email belongs to a user.
- **REQ-6.1-04** If more than 3 reset requests for the same email arrive within 15 minutes, then the API shall return `429 rate_limited` without sending an email. (A2)

### 6.2 Completing a reset

- **REQ-6.2-01** When a valid token and a password that meets the existing password policy are submitted, the API shall set the user's password to the submitted one.
- **REQ-6.2-02** When a password is reset, the API shall revoke all of that user's active sessions. (A3)
- **REQ-6.2-03** If the token is unknown, expired or already used, then the API shall return `400 invalid_token`.
- **REQ-6.2-04** If the password violates the password policy, then the API shall return `400 weak_password`, leaving the token usable.

## 7. Non-functional requirements

- **REQ-7-01** The API shall store only the SHA-256 hash of each token.
- **REQ-7-02** The API shall respond to reset requests for existing and non-existing emails with a p95 latency difference below 50 ms.
- **REQ-7-03** The API shall log reset requests and completions without the raw token or the password.

## 8. Testing

| REQ IDs | Level | Notes |
|---|---|---|
| REQ-6.1-01 – REQ-6.1-03, REQ-6.2-01 – REQ-6.2-04, REQ-7-01, REQ-7-03 | Unit | Mock `MailerService` and the clock; assert on stored rows and log output |
| REQ-6.1-04, REQ-7-02 | Integration | Real Postgres, rate limiter enabled |
| REQ-6.1-01, REQ-6.2-01 | E2E | Mail captured via local SMTP sink |

## 9. Assumptions and open questions

### 9.1 Assumptions

- **A1** A reset token lives 30 minutes, works once, and is invalidated when a newer one is issued (REQ-6.1-01, REQ-6.1-02).
- **A2** The rate limit is 3 requests per email per 15 minutes (REQ-6.1-04).
- **A3** A reset logs the user out everywhere, through the existing `SessionService.revokeAll(userId)` (REQ-6.2-02).
- **A4** The password policy validator in `src/auth/password-policy.ts` is reused (REQ-6.2-01, REQ-6.2-04).

### 9.2 Open questions

| # | Question | Proposed answer | Owner | Blocks |
|---|---|---|---|---|
| 1 | Should SSO-only users receive a "use your SSO provider" email instead of nothing? | Send nothing, same as an unknown email | Product | REQ-6.1-01 |
````
