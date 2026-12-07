# Entity Relationship Diagram (ERD) Specification

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Define durable MVP data structure and relationship cardinality |
| **Source Basis** | Based on confirmed repository database schema (SQL Server / EF Core) |
| **Constraint** | Do **not** add unconfirmed proposed entities as established facts |

---

## Confirmed Entities & Attributes (MVP)

### 1. `ApplicationUser`

| Field | Key / Constraint | Notes |
|---|---|---|
| `Id` | **PK** | Unique user identifier |
| `Email` | **Unique** | Normalized/unique email address |
| `PasswordHash` | Required | Hashed password |
| `FirstName` | Field | User given name |
| `LastName` | Field | User family name |
| `ProfilePictureUrl` | Optional | Profile image URL |
| `CreatedAtUtc` | Timestamp | Record creation time |
| `UpdatedAtUtc` | Timestamp | Last update time |

### 2. `RefreshToken`

| Field | Key / Constraint | References / Notes |
|---|---|---|
| `Id` | **PK** | Unique token record identifier |
| `UserId` | **FK** | References `ApplicationUser.Id` |
| `Token` | **Unique** | Refresh token value |
| `ExpiresAtUtc` | Timestamp | Token expiration |
| `CreatedAtUtc` | Timestamp | Token issuance time |
| `RevokedAtUtc` | Nullable Timestamp | Set on logout or rotation |
| `ReplacedByToken` | Nullable | Tracks token rotation chain |

### 3. `Meeting`

| Field | Key / Constraint | References / Notes |
|---|---|---|
| `Id` | **PK** | Unique meeting identifier |
| `HostId` | **FK** | References `ApplicationUser.Id` |
| `MeetingCode` | **Unique** | Shareable unique meeting code |
| `Title` | Required | Meeting title |
| `Description` | Optional | Meeting description |
| `Status` | Lifecycle status | Schema uses `Completed` vs. API `Ended` (`TBD`) |
| `ScheduledStartTimeUtc` | Nullable Timestamp | Optional planned start time |
| `ActualStartTimeUtc` | Nullable Timestamp | Set when host starts meeting |
| `ActualEndTimeUtc` | Nullable Timestamp | Set when meeting terminates |
| `CreatedAtUtc` | Timestamp | Record creation time |

### 4. `MeetingParticipant`

| Field | Key / Constraint | References / Notes |
|---|---|---|
| `Id` | **PK** | Unique participant session identifier |
| `MeetingId` | **FK** | References `Meeting.Id` |
| `UserId` | **FK** | References `ApplicationUser.Id` |
| `Role` | Role field | Maps to Host / Participant (`Admin`/`Member` mapping note) |
| `JoinedAtUtc` | Timestamp | Attendance join time |
| `LeftAtUtc` | Nullable Timestamp | Attendance departure time |
| `ConnectionState` | State field | Current connection state |
| `IsMuted` | Boolean | Mute status |

### 5. `TranscriptSegment`

| Field | Key / Constraint | References / Notes |
|---|---|---|
| `Id` | **PK** | Unique segment identifier |
| `MeetingId` | **FK** | References `Meeting.Id` |
| `ParticipantId` | **FK** | References `MeetingParticipant.Id` |
| `UserId` | **FK** | References `ApplicationUser.Id` |
| `SequenceNumber` | Ordering | Monotonic chronological sequence |
| `StartOffsetMs` | Timing | Segment start offset in milliseconds |
| `EndOffsetMs` | Timing | Segment end offset in milliseconds |
| `RawText` | Text | Raw recognized text |
| `NormalizedText` | Text | Cleaned/punctuated text |
| `ConfidenceScore` | Numeric | Recognition confidence |
| `IsFinal` | Boolean | Finality flag |
| `CreatedAtUtc` | Timestamp | Persistence timestamp |

---

## Relationships & Cardinality

| Parent Entity | Cardinality | Child Entity | Relationship / Foreign Key |
|---|---|---|---|
| `ApplicationUser` | **1 : M** | `RefreshToken` | `RefreshToken.UserId` → `ApplicationUser.Id` |
| `ApplicationUser` | **1 : M** | `Meeting` | `Meeting.HostId` → `ApplicationUser.Id` *(hosted meetings)* |
| `ApplicationUser` | **1 : M** | `MeetingParticipant` | `MeetingParticipant.UserId` → `ApplicationUser.Id` |
| `Meeting` | **1 : M** | `MeetingParticipant` | `MeetingParticipant.MeetingId` → `Meeting.Id` |
| `ApplicationUser` ↔ `Meeting` | **M : N** | *(via `MeetingParticipant`)* | Associative attendance & role join entity |
| `Meeting` | **1 : M** | `TranscriptSegment` | `TranscriptSegment.MeetingId` → `Meeting.Id` |
| `MeetingParticipant` | **1 : M** | `TranscriptSegment` | `TranscriptSegment.ParticipantId` → `MeetingParticipant.Id` |
| `ApplicationUser` | **1 : M** | `TranscriptSegment` | `TranscriptSegment.UserId` → `ApplicationUser.Id` |

> [!NOTE]
> No `1:1` relationships are specified in the confirmed schema.

---

## Planned / Proposed Entities *(Not Confirmed)*

| Candidate Entity | Status | Notes |
|---|---|---|
| `Decision`, `Task`, `OpenIssue` | **Planned post-MVP** | Add only after proposal/schema approval; fields & cardinality `TBD` |
| `KnowledgeNode`, `KnowledgeEdge`, `Embedding` | **Planned post-MVP** | Graph/vector storage technology and schema `TBD` |
| `ChatMessage` | **Proposed** | API documented, but persistence schema not settled (`TBD`) |

---

## Drawing Guidelines

| Aspect | Guideline |
|---|---|
| **Markers** | Show `PK`, `FK`, unique (`UQ`) constraints, and nullability where supplied |
| **Cardinality** | Distinguish `1:M` and `M:N` (resolved via `MeetingParticipant`) clearly using Crow's Foot or standard ERD notation |
| **Scope Boundary** | Keep confirmed entities solid; if planned entities are shown at all, annotate fields/cardinality as `TBD` |

---

## Academic Explanation

The ERD records confirmed identity, meeting, attendance-session, and transcript structures. Planned semantic and knowledge data must be added only after its schema is agreed.
