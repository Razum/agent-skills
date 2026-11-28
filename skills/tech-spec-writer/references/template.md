# Tech spec template

Copy the block below. Replace `<...>` placeholders. Sections marked *(optional)* are dropped when they do not apply; renumber the rest so numbering stays contiguous and update the TOC and requirement IDs.

````markdown
# <Feature or system name>: Technical Specification

Status: Draft | In review | Approved · Author: <name> · Date: <YYYY-MM-DD> · Related: <ticket / PRD / RFC links>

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
  - [6.1 <Capability A>](#61-capability-a)
  - [6.2 <Capability B>](#62-capability-b)
- [7. Non-functional requirements](#7-non-functional-requirements)
- [8. Testing](#8-testing)
- [9. Rollout](#9-rollout)
- [10. Assumptions and open questions](#10-assumptions-and-open-questions)
  - [10.1 Assumptions](#101-assumptions)
  - [10.2 Open questions](#102-open-questions)

## 1. Overview

### 1.1 Context

<2–4 sentences from the input: current state, the problem, who is affected. Include "why now" and evidence only if the input gives them.>

### 1.2 Goals

- <Outcome the input asks for; measurable if the input gives a measure>

### 1.3 Non-goals

- <Explicitly out of scope, with one-clause reason if not obvious>

## 2. Architecture

### 2.1 Components

| Component | Responsibility | New / existing |
|---|---|---|
| `<ComponentName>` | <one line> | <new / existing / modified> |

### 2.2 Flow

```mermaid
sequenceDiagram
    participant C as <Client>
    participant S as <Service>
    participant D as <Store>
    C->>S: <request>
    S->>D: <query>
    alt <success>
        D-->>S: <result>
        S-->>C: <response>
    else <error>
        S-->>C: <error response>
    end
```

## 3. Folder structure

```
<root>/
├── <dir>/
│   ├── <file>            # new: <purpose>
│   └── <file>            # modified: <what changes>
└── <file>                # deleted: <why>
```

## 4. Types and entities

Approximate; final shapes may change during implementation.

```ts
interface <Entity> {
  id: string;            // <format, e.g. UUID v4>
  <field>: <type>;
  <optionalField>?: <type>;
  <relationId>: string;  // FK -> <OtherEntity>.id
  createdAt: Date;
}

type <Status> = '<a>' | '<b>';
```

<Optional: a table for indexes, uniqueness, retention, or a mermaid erDiagram if there are 3+ related entities.>

## 5. Interfaces

*(optional: the product's public surface. Use the table shape that fits it.)*

<HTTP API:>

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| `POST` | `/<path>` | `<Type>` | `<Type>` | `400 <reason>`, `409 <reason>` |

<CLI: `Flag | Type | Default | Effect`, plus `Exit code | Meaning`.>
<Events or queues: `Event | Producer | Payload | Consumers`.>
<Library or UI component: the public signatures or props in a code block.>

## 6. Functional requirements

### 6.1 <Capability A>

- **REQ-6.1-01** When <trigger>, the <product or public surface> shall <response>.
- **REQ-6.1-02** If <unwanted condition>, then the <product or public surface> shall <response>. (A1)

### 6.2 <Capability B>

- **REQ-6.2-01** While <state>, the <product or public surface> shall <response>.

## 7. Non-functional requirements

*(optional: include when the input or the project sets performance, security, reliability or accessibility constraints)*

- **REQ-7-01** The <product or public surface> shall <measurable performance / security / reliability constraint>.

## 8. Testing

*(optional: include when the input says how to test, or when some requirements need a non-obvious level, environment or test data)*

| REQ IDs | Level | Notes |
|---|---|---|
| REQ-6.1-01 – REQ-6.1-02 | <unit / integration / e2e> | <environment, test data> |

## 9. Rollout

*(optional: feature flags, migrations, backfills, backward compatibility, rollback)*

## 10. Assumptions and open questions

### 10.1 Assumptions

- **A1** <Inferred fact the spec relies on> (<REQ IDs or section it affects>)

### 10.2 Open questions

| # | Question | Proposed answer | Owner | Blocks |
|---|---|---|---|---|
| 1 | <question> | <default if you have one, else —> | <name / TBD> | <REQ IDs or section> |
````
