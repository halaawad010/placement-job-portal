# Job & Application Tracker Portal
## Technical Design Document (TDD / RFC)

| Document Information | Details |
|---|---|
| Task ID | PK-FS-W1-02 |
| Project | Job & Application Tracker Portal |
| Author | Hala Awad |
| Role | Full-Stack Web Developer Intern |
| Sprint | Week 1 — Project Setup & Database Planning |
| Version | 1.0 |
| Status | Proposed for Technical Review |
| Database | MySQL |
| Architecture | Laravel + Inertia.js + Vue 3 |

---

## 1. Executive Summary

The Job & Application Tracker Portal is a centralized platform
designed to connect candidates with employment opportunities,
enable employers to manage recruitment workflows, and provide
administrators with platform oversight.

The proposed solution uses a modular monolithic architecture
built with Laravel, Inertia.js, Vue 3, Tailwind CSS, and MySQL.

The primary engineering objectives are:

- Maintain a normalized relational database in Third Normal Form.
- Enforce role-based and resource-level authorization.
- Prevent duplicate applications at the database level.
- Maintain an immutable application status history.
- Provide efficient candidate search and opportunity filtering.
- Separate business logic from HTTP controllers and UI components.
- Support automated testing and reproducible development.
- Deliver mandatory functionality within six weeks.

This document defines the proposed implementation rather than
claiming that the planned features have already been developed.

## 2. Scope Assumptions

The mission briefing requires 12 business modules but does not
provide an enumerated module list. Therefore, the following
12 modules represent the proposed Job Portal business scope,
derived from the required entities and user personas.

The grading rubric references OCMS terminology. This document
applies the engineering requirements to the assigned Job &
Application Tracker Portal capstone.

Additional assumptions:

- Each user has one primary role.
- Each candidate has one candidate profile.
- Each employer belongs to one company.
- A company may have multiple employer accounts.
- Each candidate may apply once to each opportunity.
- Application status history is append-only.
- Only synthetic data will be used during development.
- Mandatory requirements take priority over stretch features.
- Stretch functionality requires additional review before implementation.

## 3. User Personas

### 3.1 Candidate

A job seeker who creates a profile, manages skills, searches
for opportunities, submits applications, and tracks progress.

### 3.2 Employer

A recruiter or company representative who manages company
information, publishes opportunities, reviews applications,
searches eligible candidates, and updates application statuses.

### 3.3 Administrator

An authorized platform operator responsible for user moderation,
company oversight, security monitoring, and audit review.

## 4. Business Modules and User Stories

Priority definitions:

- MANDATORY: Required for the minimum viable product.
- STRETCH: Optional enhancement after mandatory acceptance
  criteria are satisfied.

### M01 — Authentication and Account Management

**Mandatory User Stories**

- As a Candidate, I want to register and authenticate so that
  I can securely manage my job search.
- As an Employer, I want to authenticate so that I can access
  my company's recruitment workspace.
- As an Admin, I want to access a protected administrative
  interface so that I can manage the platform.

**Stretch**

- Two-factor authentication.
- Account session management.

**Acceptance Criteria**

- Email addresses are unique.
- Passwords are securely hashed.
- Public registration cannot create an Admin account.
- Suspended accounts cannot access protected functionality.
- Employer privileges require administrator approval.

### M02 — Candidate Profile Management

**Mandatory User Stories**

- As a Candidate, I want to create and update my profile so
  that employers can evaluate my qualifications.
- As an Employer, I want to view authorized candidate profiles
  so that I can assess potential applicants.
- As an Admin, I want to moderate inappropriate profile content.

**Stretch**

- Resume uploads.
- Profile completeness scoring.

**Acceptance Criteria**

- A candidate account has at most one profile.
- Candidates can modify only their own profiles.
- Employer access respects candidate visibility and application
  ownership rules.

### M03 — Company and Employer Management

**Mandatory User Stories**

- As an Employer, I want to maintain my company's profile so
  that candidates can learn about the organization.
- As a Candidate, I want to view approved company information
  before submitting an application.
- As an Admin, I want to approve or suspend companies and
  employer associations.

**Stretch**

- Company verification badges.
- Granular recruiter permissions.

**Acceptance Criteria**

- Employer accounts are associated with an approved company.
- Employers cannot modify another company's information.
- Suspended companies cannot publish opportunities.

### M04 — Opportunity Management

**Mandatory User Stories**

- As an Employer, I want to create, edit, publish, and close
  opportunities for my company.
- As a Candidate, I want to view published opportunities.
- As an Admin, I want to moderate inappropriate listings.

**Stretch**

- Scheduled publishing.
- Automated expiration and listing duplication.

**Acceptance Criteria**

- Every opportunity belongs to a company.
- Only authorized employers can modify company opportunities.
- Draft and suspended opportunities are not publicly searchable.
- Closed or expired opportunities cannot accept applications.

### M05 — Skills and Competency Management

**Mandatory User Stories**

- As a Candidate, I want to associate relevant skills with
  my profile.
- As an Employer, I want to specify required skills for
  an opportunity.
- As an Admin, I want to maintain a consistent skill catalog.

**Stretch**

- Automated skill-match scoring.
- Skill endorsements.

**Acceptance Criteria**

- Skill names are unique after normalization.
- Candidate and opportunity skill associations cannot be duplicated.
- Skills are represented through many-to-many relationships.

### M06 — Search and Filtering

**Mandatory User Stories**

- As a Candidate, I want to filter opportunities by keyword,
  location, employment type, and required skills.
- As an Employer, I want to search discoverable candidates
  by location, experience, and skills.
- As an Admin, I want to search platform records for moderation.

**Stretch**

- Personalized recommendations.
- Saved searches and search alerts.

**Acceptance Criteria**

- Search results are paginated.
- Only published and eligible opportunities are returned.
- Candidate search excludes private profiles unless the employer
  has an authorized application relationship.
- Search queries use appropriate indexes.

### M07 — Application Management

**Mandatory User Stories**

- As a Candidate, I want to apply for an opportunity and
  view or withdraw my own applications.
- As an Employer, I want to review applications submitted
  to opportunities belonging to my company.
- As an Admin, I want to investigate application-related issues.

**Stretch**

- Application drafts.
- Reusable cover letter templates.

**Acceptance Criteria**

- A candidate cannot apply twice to the same opportunity.
- Duplicate applications are prevented by a database constraint.
- Closed, suspended, and expired opportunities reject applications.
- Candidates cannot access another candidate's applications.

### M08 — Application Status and History

**Mandatory User Stories**

- As an Employer, I want to update application statuses so
  that recruitment progress is recorded.
- As a Candidate, I want to view my application timeline.
- As an Admin, I want to review status transitions for auditing.

**Stretch**

- Interview scheduling.
- Calendar integration.

**Acceptance Criteria**

- Only permitted status transitions are accepted.
- Every status transition creates an immutable history record.
- The responsible user and transition timestamp are recorded.
- Status updates and history inserts occur in one transaction.

### M09 — Notifications and Communication

**Mandatory User Stories**

- As a Candidate, I want to receive notifications when my
  application status changes.
- As an Employer, I want to receive notifications when a
  new application is submitted.
- As an Admin, I want to monitor notification delivery failures.

**Stretch**

- Email preferences.
- Real-time notifications.

**Acceptance Criteria**

- Notifications are accessible only to their intended recipients.
- Notification processing uses queued jobs.
- Jobs are dispatched only after successful database commits.
- Failed jobs can be inspected and retried.

### M10 — Dashboards and Analytics

**Mandatory User Stories**

- As a Candidate, I want to see application counts and statuses.
- As an Employer, I want to see opportunity and applicant summaries.
- As an Admin, I want to see platform-level activity statistics.

**Stretch**

- Advanced visualizations.
- CSV exports and recruitment funnel analytics.

**Acceptance Criteria**

- Dashboard queries respect role and ownership boundaries.
- Dashboard totals match the underlying database records.
- Aggregation queries avoid unnecessary record loading.

### M11 — RBAC and Administration

**Mandatory User Stories**

- As a Candidate, I want my personal records protected.
- As an Employer, I want access limited to my company's resources.
- As an Admin, I want to approve employers, suspend accounts,
  and moderate platform resources.

**Stretch**

- Custom roles and granular permissions.
- Multi-level administrative approval workflows.

**Acceptance Criteria**

- Authorization is enforced on the server.
- Unauthorized resource access returns an appropriate error.
- Users cannot assign privileged roles to themselves.
- Administrative actions are recorded in activity logs.

### M12 — Audit Logging and Security

**Mandatory User Stories**

- As a Candidate, I want my information handled securely.
- As an Employer, I want recruitment changes to be traceable.
- As an Admin, I want to review sensitive platform activity
  so that unauthorized behavior can be investigated.

**Stretch**

- Automated anomaly detection.
- Audit report exports.

**Acceptance Criteria**

- Sensitive actions create audit records.
- Audit logs cannot be edited through ordinary application routes.
- Passwords, tokens, and real credentials are never logged.
- Production debug mode is disabled.

## 5. Requirement Traceability Matrix

| Module | Primary Database Entities | Priority |
|---|---|---|
| M01 Authentication | users | Mandatory |
| M02 Candidate Profiles | users, candidate_profiles | Mandatory |
| M03 Company Management | companies, users | Mandatory |
| M04 Opportunities | companies, opportunities | Mandatory |
| M05 Skills | skills, candidate_skill, opportunity_skill | Mandatory |
| M06 Search | candidate_profiles, opportunities, skill junction tables | Mandatory |
| M07 Applications | applications | Mandatory |
| M08 Status History | applications, application_status_histories | Mandatory |
| M09 Notifications | notifications | Mandatory |
| M10 Dashboards | opportunities, applications, users | Mandatory |
| M11 Administration | users, companies, activity_logs | Mandatory |
| M12 Audit and Security | activity_logs, application_status_histories | Mandatory |

Stretch features are separately identified within each module
and are not required for initial MVP acceptance.

## 6. Database Design

### 6.1 Design Conventions

- Database engine: MySQL InnoDB.
- Character encoding: utf8mb4.
- Primary keys: unsigned BIGINT unless otherwise specified.
- Foreign keys use compatible data types.
- Timestamps are stored in UTC.
- Nullable fields are explicitly identified.
- Monetary values use DECIMAL rather than floating-point types.
- Status and role values use controlled domains.
- Foreign key constraints enforce referential integrity.
- Business records are archived or suspended rather than
  indiscriminately deleted.
- Laravel infrastructure tables are separate from business entities.

### 6.2 Entity Relationship Diagram

```mermaid
erDiagram

    COMPANIES o|--o{ USERS : employs
    USERS ||--o| CANDIDATE_PROFILES : owns
    COMPANIES ||--o{ OPPORTUNITIES : publishes
    USERS ||--o{ OPPORTUNITIES : creates

    CANDIDATE_PROFILES ||--o{ CANDIDATE_SKILL : has
    SKILLS ||--o{ CANDIDATE_SKILL : classifies

    OPPORTUNITIES ||--o{ OPPORTUNITY_SKILL : requires
    SKILLS ||--o{ OPPORTUNITY_SKILL : classifies

    CANDIDATE_PROFILES ||--o{ APPLICATIONS : submits
    OPPORTUNITIES ||--o{ APPLICATIONS : receives

    APPLICATIONS ||--o{ APPLICATION_STATUS_HISTORIES : records
    USERS ||--o{ APPLICATION_STATUS_HISTORIES : changes

    USERS ||--o{ NOTIFICATIONS : receives
    USERS o|--o{ ACTIVITY_LOGS : performs

    USERS {
        bigint id PK
        bigint company_id FK
        string name
        string email UK
        string password
        string role
        string status
        datetime email_verified_at
        datetime created_at
        datetime updated_at
    }

    CANDIDATE_PROFILES {
        bigint id PK
        bigint user_id FK,UK
        string headline
        text summary
        string location
        string education_level
        int years_experience
        boolean is_searchable
        datetime created_at
        datetime updated_at
    }

    COMPANIES {
        bigint id PK
        string name
        string slug UK
        string industry
        string website
        string location
        text description
        string status
        datetime created_at
        datetime updated_at
    }

    OPPORTUNITIES {
        bigint id PK
        bigint company_id FK
        bigint created_by FK
        string title
        text description
        string location
        string employment_type
        string status
        decimal salary_min
        decimal salary_max
        string currency
        datetime published_at
        datetime application_deadline
        datetime created_at
        datetime updated_at
    }

    SKILLS {
        bigint id PK
        string name UK
        datetime created_at
        datetime updated_at
    }

    CANDIDATE_SKILL {
        bigint candidate_id PK,FK
        bigint skill_id PK,FK
        string proficiency
    }

    OPPORTUNITY_SKILL {
        bigint opportunity_id PK,FK
        bigint skill_id PK,FK
        boolean is_required
    }

    APPLICATIONS {
        bigint id PK
        bigint opportunity_id FK
        bigint candidate_id FK
        text cover_letter
        string status
        datetime submitted_at
        datetime created_at
        datetime updated_at
    }

    APPLICATION_STATUS_HISTORIES {
        bigint id PK
        bigint application_id FK
        string from_status
        string to_status
        bigint changed_by FK
        text note
        datetime created_at
    }

    NOTIFICATIONS {
        uuid id PK
        bigint user_id FK
        string type
        json data
        datetime read_at
        datetime created_at
        datetime updated_at
    }

    ACTIVITY_LOGS {
        bigint id PK
        bigint actor_id FK
        string action
        string subject_type
        bigint subject_id
        json metadata
        datetime created_at
    }
```

Composite keys, nullability, and additional constraints are
specified in the data dictionary below.

## 7. Database Data Dictionary

### 7.1 users

Purpose: Authentication, account identity, role assignment,
and employer-company association.

| Column | Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| company_id | BIGINT UNSIGNED | Nullable FK to companies.id |
| name | VARCHAR(120) | NOT NULL |
| email | VARCHAR(255) | NOT NULL, UNIQUE |
| password | VARCHAR(255) | NOT NULL, hashed |
| role | VARCHAR(20) | candidate, employer, admin |
| status | VARCHAR(20) | pending, active, suspended |
| email_verified_at | TIMESTAMP | Nullable |
| remember_token | VARCHAR(100) | Nullable |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Rules:

- Active employers require an approved company association.
- Candidates and administrators have no company association.
- Email addresses are normalized before storage.
- Admin accounts cannot be created through public registration.
- Existing Laravel authentication fields are preserved.

Indexes:

- UNIQUE(email)
- INDEX(role, status)
- INDEX(company_id, role, status)

### 7.2 candidate_profiles

Purpose: Candidate-specific professional information.

| Column | Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| user_id | BIGINT UNSIGNED | NOT NULL, UNIQUE FK to users.id |
| headline | VARCHAR(150) | Nullable |
| summary | TEXT | Nullable |
| location | VARCHAR(120) | Nullable |
| education_level | VARCHAR(50) | Nullable |
| years_experience | SMALLINT UNSIGNED | Default 0 |
| is_searchable | BOOLEAN | Default false |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Rules:

- Only Candidate users can own candidate profiles.
- Profiles are private by default.
- Experience cannot be negative.

Indexes:

- UNIQUE(user_id)
- INDEX(is_searchable, location, years_experience)
- INDEX(is_searchable, years_experience)
- FULLTEXT(headline, summary)

### 7.3 companies

Purpose: Company identity and employer organization ownership.

| Column | Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| name | VARCHAR(150) | NOT NULL |
| slug | VARCHAR(180) | NOT NULL, UNIQUE |
| industry | VARCHAR(100) | Nullable |
| website | VARCHAR(255) | Nullable |
| location | VARCHAR(120) | Nullable |
| description | TEXT | Nullable |
| status | VARCHAR(20) | pending, active, suspended |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Indexes:

- UNIQUE(slug)
- INDEX(status, name)

Company names are not necessarily globally unique.
The slug provides a unique platform identifier.

### 7.4 opportunities

Purpose: Employment and internship listings.

| Column | Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| company_id | BIGINT UNSIGNED | NOT NULL FK to companies.id |
| created_by | BIGINT UNSIGNED | NOT NULL FK to users.id |
| title | VARCHAR(180) | NOT NULL |
| description | TEXT | NOT NULL |
| location | VARCHAR(120) | NOT NULL |
| employment_type | VARCHAR(30) | Controlled values |
| status | VARCHAR(20) | draft, published, closed, suspended |
| salary_min | DECIMAL(12,2) | Nullable, non-negative |
| salary_max | DECIMAL(12,2) | Nullable, non-negative |
| currency | CHAR(3) | Nullable ISO currency code |
| published_at | TIMESTAMP | Nullable |
| application_deadline | TIMESTAMP | Nullable |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Employment types:

- full_time
- part_time
- internship
- contract
- temporary

Rules:

- Minimum salary cannot exceed maximum salary.
- Currency is required when salary information is provided.
- Published opportunities require published_at.
- Expired opportunities reject new applications.
- The creator must belong to the opportunity's company
  when the opportunity is created.

Indexes:

- INDEX(company_id, status, created_at)
- INDEX(created_by)
- INDEX(status, published_at, id)
- INDEX(status, location, employment_type, published_at, id)
- INDEX(status, employment_type, published_at, id)
- INDEX(status, application_deadline)
- FULLTEXT(title, description)

### 7.5 skills

Purpose: Centralized skill catalog.

| Column | Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| name | VARCHAR(100) | NOT NULL, UNIQUE |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Rules:

- Skill names are trimmed and normalized.
- Case-insensitive uniqueness prevents equivalent duplicates.

### 7.6 candidate_skill

Purpose: Many-to-many relationship between candidates and skills.

| Column | Type | Constraint |
|---|---|---|
| candidate_id | BIGINT UNSIGNED | FK to candidate_profiles.id |
| skill_id | BIGINT UNSIGNED | FK to skills.id |
| proficiency | VARCHAR(20) | Nullable controlled value |

Constraints:

- PRIMARY KEY(candidate_id, skill_id)
- INDEX(skill_id, candidate_id)

Proficiency values:

- beginner
- intermediate
- advanced

### 7.7 opportunity_skill

Purpose: Many-to-many relationship between opportunities and skills.

| Column | Type | Constraint |
|---|---|---|
| opportunity_id | BIGINT UNSIGNED | FK to opportunities.id |
| skill_id | BIGINT UNSIGNED | FK to skills.id |
| is_required | BOOLEAN | Default true |

Constraints:

- PRIMARY KEY(opportunity_id, skill_id)
- INDEX(skill_id, opportunity_id)

### 7.8 applications

Purpose: Candidate applications submitted to opportunities.

| Column | Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| opportunity_id | BIGINT UNSIGNED | NOT NULL FK to opportunities.id |
| candidate_id | BIGINT UNSIGNED | NOT NULL FK to candidate_profiles.id |
| cover_letter | TEXT | Nullable |
| status | VARCHAR(20) | Controlled status values |
| submitted_at | TIMESTAMP | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Critical constraints:

- UNIQUE(opportunity_id, candidate_id)
- INDEX(candidate_id, status, submitted_at, id)
- INDEX(candidate_id, submitted_at, id)
- INDEX(opportunity_id, status, submitted_at, id)

The composite unique constraint guarantees that a candidate
cannot submit more than one application for an opportunity,
including concurrent requests.

A withdrawn application remains part of the historical record
and does not permit a duplicate application.

### 7.9 application_status_histories

Purpose: Immutable application lifecycle history.

| Column | Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| application_id | BIGINT UNSIGNED | NOT NULL FK to applications.id |
| from_status | VARCHAR(20) | Nullable for initial submission |
| to_status | VARCHAR(20) | NOT NULL |
| changed_by | BIGINT UNSIGNED | NOT NULL FK to users.id |
| note | TEXT | Nullable |
| created_at | TIMESTAMP | NOT NULL |

Indexes:

- INDEX(application_id, created_at, id)
- INDEX(changed_by, created_at)

Immutability rules:

- No updated_at column is required.
- No ordinary update or delete routes are exposed.
- The application database account receives INSERT and SELECT
  permissions on this table in production.
- A separate migration account manages schema changes.
- Historical records are protected by restrictive foreign keys.
- Administrative corrections create new authorized history
  records rather than rewriting existing records.

### 7.10 notifications

Purpose: User-specific in-app notifications.

| Column | Type | Constraint |
|---|---|---|
| id | CHAR(36) | UUID PK |
| user_id | BIGINT UNSIGNED | NOT NULL FK to users.id |
| type | VARCHAR(100) | NOT NULL |
| data | JSON | NOT NULL |
| read_at | TIMESTAMP | Nullable |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Indexes:

- INDEX(user_id, read_at, created_at, id)
- INDEX(user_id, created_at, id)

A user-specific notification model and database channel will
be configured to support this explicit foreign key design.

JSON data contains notification presentation information and
reference identifiers, not authoritative business records.

### 7.11 activity_logs

Purpose: Security and operational audit events.

| Column | Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| actor_id | BIGINT UNSIGNED | Nullable FK to users.id |
| action | VARCHAR(100) | NOT NULL |
| subject_type | VARCHAR(100) | Nullable |
| subject_id | BIGINT UNSIGNED | Nullable |
| metadata | JSON | Nullable |
| created_at | TIMESTAMP | NOT NULL |

Indexes:

- INDEX(actor_id, created_at)
- INDEX(subject_type, subject_id, created_at)
- INDEX(action, created_at)
- INDEX(created_at)

Rules:

- A null actor_id represents a system-generated event.
- Audit records are append-only through the application.
- Metadata must exclude passwords, authentication tokens,
  credentials, and unnecessary personal information.
- Subject references are polymorphic audit references and
  intentionally do not use a single-table foreign key.
- Audit references remain useful when business resources
  are archived.

## 8. Foreign Key and Deletion Strategy

| Relationship | On Delete |
|---|---|
| users.company_id → companies.id | RESTRICT |
| candidate_profiles.user_id → users.id | RESTRICT |
| opportunities.company_id → companies.id | RESTRICT |
| opportunities.created_by → users.id | RESTRICT |
| candidate_skill.candidate_id → candidate_profiles.id | CASCADE |
| candidate_skill.skill_id → skills.id | RESTRICT |
| opportunity_skill.opportunity_id → opportunities.id | CASCADE |
| opportunity_skill.skill_id → skills.id | RESTRICT |
| applications.candidate_id → candidate_profiles.id | RESTRICT |
| applications.opportunity_id → opportunities.id | RESTRICT |
| application_status_histories.application_id → applications.id | RESTRICT |
| application_status_histories.changed_by → users.id | RESTRICT |
| notifications.user_id → users.id | CASCADE |
| activity_logs.actor_id → users.id | RESTRICT |

Accounts and companies are normally suspended or archived.

The existing Breeze account-deletion behavior must be adapted
before business records are introduced to avoid violating
historical integrity requirements.

Personal data deletion or anonymization will follow a
documented retention policy while preserving legally
permitted audit information.

## 9. Third Normal Form Justification

### First Normal Form (1NF)

- Relational business attributes contain atomic values.
- Candidate skills are not stored as comma-separated strings.
- Opportunity requirements use separate junction tables.
- Every relational table has an identifiable primary key.

### Second Normal Form (2NF)

Non-key attributes depend on the complete candidate key.

For example:

- candidate_skill.proficiency depends on both candidate_id
  and skill_id.
- opportunity_skill.is_required depends on both opportunity_id
  and skill_id.

Skill names are stored only in the skills table.

### Third Normal Form (3NF)

Non-key attributes do not unnecessarily depend on other
non-key attributes.

Examples:

- Company names and descriptions are stored in companies,
  not repeated in opportunities.
- Candidate identity is stored in users and referenced
  through candidate_profiles.
- Skill descriptions are not duplicated in junction tables.
- Applications reference opportunities and candidates
  rather than copying their complete records.
- Application histories reference the responsible user
  instead of duplicating user account details.

The current application status is maintained in applications
as an operational state, while status histories preserve
individual historical events.

This introduces controlled cross-table state redundancy.
Consistency is maintained through atomic transactions.

Notification payloads and audit metadata are intentionally
flexible event documents rather than authoritative normalized
business attributes.

## 10. Indexing and Query Performance Strategy

### 10.1 Candidate Search

Example query:

```sql
SELECT id, user_id, headline, location, years_experience
FROM candidate_profiles
WHERE is_searchable = 1
  AND location = 'Dallas'
  AND years_experience >= 2;
```

Supporting index:

```sql
CREATE INDEX idx_candidate_search
ON candidate_profiles
(is_searchable, location, years_experience);
```

Skill-based candidate search uses:

```sql
CREATE INDEX idx_candidate_skill_reverse
ON candidate_skill (skill_id, candidate_id);
```

Candidate keyword search uses a FULLTEXT index on
headline and summary.

### 10.2 Opportunity Filtering

Example query:

```sql
SELECT id, title, company_id, published_at
FROM opportunities
WHERE status = 'published'
  AND location = 'Dallas'
  AND employment_type = 'internship'
  AND (
      application_deadline IS NULL
      OR application_deadline > UTC_TIMESTAMP()
  )
ORDER BY published_at DESC, id DESC
LIMIT 20;
```

Supporting index:

```sql
CREATE INDEX idx_opportunity_filter
ON opportunities
(status, location, employment_type, published_at, id);
```

Separate indexes support queries that omit location
or employment type.

The deadline predicate may require residual filtering.
Execution plans will be verified against realistic data.

### 10.3 Opportunity Skill Filtering

```sql
CREATE INDEX idx_opportunity_skill_reverse
ON opportunity_skill (skill_id, opportunity_id);
```

This supports finding opportunities associated with a
selected skill without scanning the complete junction table.

### 10.4 Duplicate Application Prevention

```sql
ALTER TABLE applications
ADD CONSTRAINT uq_opportunity_candidate
UNIQUE (opportunity_id, candidate_id);
```

Equivalent Laravel migration:

```php
$table->unique(
    ['opportunity_id', 'candidate_id'],
    'uq_opportunity_candidate'
);
```

Application validation provides a user-friendly error,
but the database constraint is the final concurrency-safe
guarantee.

Duplicate key errors will be translated into an appropriate
validation response or HTTP 409 Conflict.

### 10.5 Application Dashboard Queries

Candidate dashboard:

- INDEX(candidate_id, status, submitted_at, id)
- INDEX(candidate_id, submitted_at, id)

Employer dashboard:

- INDEX(opportunity_id, status, submitted_at, id)
- INDEX(company_id, status, created_at) on opportunities

### 10.6 Indexing Trade-offs

Indexes improve read performance but increase storage
requirements and write overhead.

The design follows MySQL's leftmost-prefix principle:
equality predicates generally precede range and sorting
columns in composite indexes.

Not every optional filter combination requires a new index.

Index effectiveness will be evaluated using:

- EXPLAIN ANALYZE.
- Query execution time.
- Rows examined.
- Representative synthetic datasets.
- Review of redundant and unused indexes.

The SQL examples describe proposed migration changes.
They are not additional commands to execute during Week 1.

## 11. Application Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> UnderReview
    Submitted --> Rejected
    Submitted --> Withdrawn
    UnderReview --> Shortlisted
    UnderReview --> Rejected
    UnderReview --> Withdrawn
    Shortlisted --> Interview
    Shortlisted --> Rejected
    Shortlisted --> Withdrawn
    Interview --> Offered
    Interview --> Rejected
    Interview --> Withdrawn
    Offered --> Hired
    Offered --> Rejected
    Offered --> Withdrawn
    Hired --> [*]
    Rejected --> [*]
    Withdrawn --> [*]
```

Stored status values:

- submitted
- under_review
- shortlisted
- interview
- offered
- hired
- rejected
- withdrawn

Rules:

- Candidates can withdraw their own non-terminal applications.
- Employers can perform authorized recruitment transitions
  for applications belonging to their company.
- Hired, rejected, and withdrawn are terminal states.
- Invalid transitions are rejected.
- Every application starts with a history entry from NULL
  to submitted.
- Every subsequent transition records the previous and new
  status, responsible user, optional note, and timestamp.

### Atomic Status Update

1. Authenticate the requesting user.
2. Validate the requested status.
3. Authorize the action through ApplicationPolicy.
4. Begin a database transaction.
5. Lock the application row using SELECT FOR UPDATE.
6. Recheck authorization and transition validity.
7. Update applications.status.
8. Insert an application_status_histories record.
9. Record the corresponding audit event.
10. Commit the transaction.
11. Dispatch the notification job after commit.

If any database operation fails, the transaction is rolled
back and no notification is dispatched for the failed change.

## 12. System Architecture

### 12.1 Architecture Overview

The system uses a modular monolithic Laravel application
with Inertia.js and Vue 3.

Web and REST API routes share the same domain services,
authorization policies, and database models.

```mermaid
flowchart TD
    A[Browser] --> B[Vue 3 and Tailwind]
    B --> C[Inertia Web Routes]
    D[API Client] --> E[REST API v1 Routes]

    C --> F[Authentication Middleware]
    E --> F

    F --> G[Controllers and Form Requests]
    G --> H[Laravel Policies]
    H --> I[Domain Services]
    I --> J[Eloquent Models]
    J --> K[(MySQL Database)]

    I --> L[Queued Jobs After Commit]
    L --> M[Queue Worker]
    M --> N[Notification Service]
    N --> K

    G --> O[Inertia Responses or JSON Resources]
    O --> A
    O --> D
```

### 12.2 Layer Responsibilities

| Layer | Responsibility |
|---|---|
| Routes | Define endpoints and middleware |
| Middleware | Authentication, account status, throttling |
| Controllers | Coordinate HTTP requests and responses |
| Form Requests | Validate and normalize incoming data |
| Policies | Enforce role and resource ownership |
| Services | Execute business rules and transactions |
| Actions | Encapsulate focused reusable operations |
| Models | Define persistence and Eloquent relationships |
| API Resources | Transform authorized records into JSON |
| Queued Jobs | Process asynchronous operations |
| Vue Components | Present data and handle UI interactions |
| Database | Enforce integrity, uniqueness, and relationships |

Controllers remain thin. Business logic must not be
duplicated between web and API controllers.

### 12.3 Proposed Repository Structure

```text
app/
  Actions/
  Http/
    Controllers/
      Web/
      Api/V1/
    Requests/
    Resources/
  Jobs/
  Models/
  Notifications/
  Policies/
  Services/

database/
  factories/
  migrations/
  seeders/

resources/js/
  Components/
  Composables/
  Layouts/
  Pages/
    Candidate/
    Employer/
    Admin/

routes/
  web.php
  api.php

tests/
  Feature/
  Unit/

docs/
  ARCHITECTURE.md

.github/
  PULL_REQUEST_TEMPLATE.md
  workflows/
    ci.yml
```

This structure represents the target architecture.
Directories will be introduced as functionality requires them.

### 12.4 Proposed Services

| Service | Responsibility |
|---|---|
| CandidateProfileService | Candidate profile and skill updates |
| CompanyService | Company management and approval |
| OpportunityService | Listing lifecycle and publication |
| SearchService | Authorized candidate and opportunity queries |
| ApplicationService | Submission and withdrawal transactions |
| ApplicationStatusService | Status transitions and immutable history |
| NotificationService | Notification creation and dispatch |
| AuditService | Sensitive action recording |
| DashboardService | Role-scoped aggregate queries |

### 12.5 Web Request Flow

Example: Candidate submits an application.

1. Candidate submits an Inertia form.
2. Laravel authenticates the session and checks account status.
3. StoreApplicationRequest validates the submitted data.
4. ApplicationPolicy verifies Candidate permissions.
5. ApplicationService verifies opportunity eligibility.
6. A transaction locks the opportunity and creates the application.
7. The composite unique constraint prevents duplicate submissions.
8. The initial status history and audit event are inserted.
9. A notification job is dispatched after commit.
10. The controller returns an Inertia redirect with feedback.

### 12.6 REST API Request Flow

Versioned endpoints use the /api/v1 prefix.

Laravel Sanctum provides authenticated API access.
API controllers reuse the same services and policies
as Inertia web controllers.

Responses use Laravel API Resources to prevent accidental
exposure of sensitive model attributes.

Expected HTTP responses:

| Status | Meaning |
|---|---|
| 200 | Successful retrieval or update |
| 201 | Resource created |
| 204 | Successful operation without response body |
| 401 | Authentication required |
| 403 | Action forbidden |
| 404 | Resource unavailable or concealed |
| 409 | Duplicate application or conflicting state |
| 422 | Validation failed |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |

## 13. Proposed REST API Endpoints

All routes below are relative to /api/v1.

| Method | Endpoint | Authorized Role |
|---|---|---|
| GET | /me | Authenticated user |
| GET | /opportunities | Public or authenticated |
| GET | /opportunities/{id} | Published or authorized owner |
| POST | /opportunities | Employer |
| PATCH | /opportunities/{id} | Owning Employer |
| POST | /opportunities/{id}/publish | Owning Employer |
| POST | /opportunities/{id}/close | Owning Employer |
| GET | /candidate/profile | Candidate |
| PATCH | /candidate/profile | Candidate |
| PUT | /candidate/profile/skills | Candidate |
| GET | /candidates | Employer, Admin |
| GET | /candidates/{id} | Authorized Employer, Admin |
| GET | /skills | Authenticated user |
| POST | /skills | Admin |
| GET | /companies/{id} | Public or authorized user |
| PATCH | /companies/{id} | Owning Employer, Admin |
| POST | /opportunities/{id}/applications | Candidate |
| GET | /applications | Role-scoped access |
| GET | /applications/{id} | Authorized participant |
| POST | /applications/{id}/withdraw | Owning Candidate |
| PATCH | /applications/{id}/status | Owning Employer |
| GET | /applications/{id}/history | Authorized participant |
| GET | /notifications | Authenticated recipient |
| PATCH | /notifications/{id}/read | Owning recipient |
| GET | /dashboard | Authenticated user |
| GET | /admin/users | Admin |
| PATCH | /admin/users/{id}/status | Admin |
| PATCH | /admin/companies/{id}/status | Admin |
| PATCH | /admin/opportunities/{id}/moderation | Admin |
| GET | /admin/activity-logs | Admin |

API versioning permits future contract changes without
breaking existing clients.

## 14. Role-Based Access Control

### 14.1 Permission Matrix

Legend:

- Own: User's own records.
- Company: Resources belonging to the employer's company.
- Scoped: Explicitly authorized records.
- Moderate: Administrative oversight.
- No: Not permitted.

| Permission | Candidate | Employer | Admin |
|---|---|---|---|
| Manage own account | Own | Own | Own |
| Browse published opportunities | Yes | Yes | Yes |
| Edit candidate profile | Own | No | Moderate |
| Search candidate profiles | No | Scoped | Scoped |
| View approved companies | Yes | Yes | Yes |
| Edit company profile | No | Company | Moderate |
| Create opportunities | No | Company | No |
| Edit opportunities | No | Company | Moderate |
| Publish opportunities | No | Company | No |
| Close opportunities | No | Company | Moderate |
| Submit applications | Own | No | No |
| View applications | Own | Company | Scoped |
| Withdraw applications | Own | No | No |
| Update recruitment status | No | Company | No |
| View application history | Own | Company | Scoped |
| Edit status history | No | No | No |
| Read notifications | Own | Own | Own |
| View dashboard | Own | Company | Platform |
| Manage skill catalog | No | No | Yes |
| Approve employers | No | No | Yes |
| Suspend user accounts | No | No | Yes |
| Moderate companies | No | No | Yes |
| Review activity logs | No | No | Yes |
| Edit audit records | No | No | No |

### 14.2 Authorization Policies

Proposed policies:

- CandidateProfilePolicy
- CompanyPolicy
- OpportunityPolicy
- ApplicationPolicy
- NotificationPolicy
- ActivityLogPolicy
- UserPolicy

Authorization uses both role and resource ownership.

For example, an employer may review an application only if:

- The employer account is active.
- The employer belongs to an active company.
- The application references an opportunity owned by that company.
- The requested action is permitted for the current state.

A Candidate cannot access another Candidate's application
by modifying a resource identifier.

Administrators have explicitly defined moderation permissions.
Administrative status does not automatically bypass every
business rule or immutable history restriction.

Frontend visibility controls improve usability but do not
replace server-side authorization.

## 15. Queue and Notification Design

The MVP uses Laravel's database queue driver.

Proposed queued jobs:

- SendApplicationSubmittedNotification
- SendApplicationStatusChangedNotification
- ProcessOpportunityExpiration

Queue processing requirements:

- Dispatch notification jobs after transaction commit.
- Use deterministic event identifiers where practical.
- Make notification creation idempotent using a stable
  notification identifier for each recipient and event.
- Configure retry limits and backoff.
- Record failed jobs for investigation.
- Avoid storing sensitive information in job payloads.
- Revalidate relevant resource state when a job executes.

Proposed retry policy:

- Maximum attempts: 3.
- Backoff intervals: 10, 30, and 60 seconds.
- Job timeout: 60 seconds.

A failed notification must not invalidate an application
that was already committed successfully.

## 16. Security and Privacy Strategy

### Authentication

- Laravel Breeze for web authentication.
- Laravel Sanctum for API authentication.
- Secure password hashing.
- Session regeneration after login.
- Rate limiting for login and sensitive endpoints.

### Authorization

- Role and account-status middleware.
- Resource-level Laravel Policies.
- Explicit employer-company ownership validation.
- Deny-by-default behavior.
- No client-controlled role escalation.

### Input Validation

- Dedicated Form Request classes.
- Controlled role, status, and employment-type values.
- Maximum text lengths and numeric range validation.
- Explicitly allowed model attributes.
- Server-side validation for every write operation.

### Database Security

- Dedicated application database credentials.
- Least-privilege production database access.
- Separate migration and runtime database permissions.
- Parameterized queries through Eloquent or Query Builder.
- Foreign key and unique constraints.
- Transactional writes for critical workflows.

### Environment Security

- Actual .env files excluded from Git.
- Sanitized .env.example committed.
- APP_DEBUG=false in production.
- HTTPS and secure cookies in production.
- Credentials stored outside source control.
- Dependency and secret scanning integrated into CI.

### Privacy

- Synthetic data only during development and demonstrations.
- Candidate profiles private by default.
- Sensitive attributes excluded from API responses.
- Audit metadata restricted to necessary information.
- Documented retention and anonymization procedures.

### Future File Upload Security

If resume uploads are implemented as a stretch feature:

- Validate MIME type, extension, and file size.
- Store resumes in private storage.
- Use authorized download routes.
- Generate randomized filenames.
- Prevent executable uploads.
- Introduce malware scanning before production use.

## 17. Performance and Quality Targets

These are proposed acceptance targets, not measured results.

| Metric | Target |
|---|---|
| Mandatory acceptance tests | 100% passing |
| Duplicate applications | Zero |
| Successful unauthorized access attempts in tests | Zero |
| Committed credentials | Zero |
| CI build and test failures before merge | Zero |
| Default search page size | 20 records |
| Maximum API page size | 100 records |
| Opportunity search p95 latency | Under 300 ms |
| Candidate search p95 latency | Under 300 ms |
| Critical workflow API error rate | Under 1% during valid load tests |

Performance test conditions:

- 5,000 synthetic candidate profiles.
- 1,000 synthetic opportunities.
- 20,000 synthetic applications.
- 50 concurrent simulated users.
- Five-minute measured test window after warm-up.
- Documented hardware and software environment.
- Database indexes enabled.
- Search responses measured end-to-end at the application layer.

Additional performance measures:

- Eager-load required Eloquent relationships.
- Prevent N+1 queries.
- Paginate large result sets.
- Use database aggregation for dashboard totals.
- Select only required database columns.
- Use lazy-loaded Inertia page components with Vite.
- Inspect query plans before adding additional indexes.

## 18. Six-Week Technical Implementation Plan

### Week 1 — Project Setup and Technical Design

Deliverables:

- Laravel, Breeze, Vue 3, Inertia.js, and MySQL setup.
- Git branching and pull request workflow.
- Technical Design Document.
- Database ERD and indexing strategy.
- RBAC permission matrix.
- Mandatory and stretch scope definition.

Exit criteria:

- Technical specification submitted for review.
- Database and authorization boundaries documented.
- Required setup checks completed.

Key risk: Incomplete or ambiguous business requirements.

Mitigation: Document scope assumptions and obtain mentor
feedback before implementation.

### Week 2 — Database and Query Implementation

Deliverables:

- Core database migrations.
- Foreign keys, unique constraints, and composite indexes.
- Eloquent models and relationships.
- Factories and synthetic data seeders.
- Application submission and status services.
- Database integrity and query tests.

Exit criteria:

- All required tables migrate successfully.
- Duplicate applications are rejected.
- Relationships and query indexes are verified.
- Synthetic datasets can be generated reproducibly.

Key risk: Incorrect schema relationships or migration ordering.

Mitigation: Review ERD dependencies and test migrations
against a disposable database.

### Week 3 — Frontend and Dashboard Development

Deliverables:

- Candidate profile interface.
- Opportunity browsing and filtering.
- Employer opportunity management.
- Application submission and tracking interfaces.
- Candidate and employer dashboards.
- Reusable Vue components.

Exit criteria:

- Mandatory user journeys work end-to-end.
- Interfaces provide validation and error feedback.
- Search results are paginated.

Key risk: UI complexity and duplicated frontend logic.

Mitigation: Reusable components, composables, and
incremental feature delivery.

### Week 4 — Role Permissions and Workflow Security

Deliverables:

- Role and account-status middleware.
- Resource-level Laravel Policies.
- Employer-company ownership enforcement.
- Administrative moderation interfaces.
- Immutable status history.
- Audit logging and queued notifications.

Exit criteria:

- Cross-account access attempts are rejected.
- Privilege escalation tests pass.
- Status transitions and audit records are verified.

Key risk: Insecure direct object references and
incorrect authorization boundaries.

Mitigation: Explicit policy checks and negative
authorization tests for every protected resource.

### Week 5 — Automated Testing and Quality Assurance

Deliverables:

- Unit and feature test expansion.
- MySQL integration tests.
- Duplicate application concurrency tests.
- API authorization and validation tests.
- GitHub Actions CI workflow.
- Performance and dependency security checks.

Exit criteria:

- Mandatory acceptance tests pass.
- Production frontend build succeeds in CI.
- Database integrity tests pass.
- Performance results are recorded.

Key risk: Local tests passing while MySQL-specific
behavior fails in integration environments.

Mitigation: Run both isolated SQLite tests where
appropriate and MySQL integration tests in CI.

### Week 6 — Final Release and Documentation

Deliverables:

- Production configuration review.
- Fresh-clone installation verification.
- Deployment preparation.
- Final performance and security review.
- User and technical documentation.
- Synthetic demonstration dataset.
- Final presentation and release notes.

Exit criteria:

- Mandatory functionality accepted.
- No unresolved critical security issues.
- Installation instructions verified.
- Final demonstration completed.

Key risk: Late integration failures or incomplete
mandatory functionality.

Mitigation: Feature freeze, prioritized defect resolution,
and release readiness checklist.

## 19. Synthetic Dataset Plan

### 19.1 Functional Development Dataset

| Entity | Target Records |
|---|---|
| Admin users | 2 |
| Employer users | 20 |
| Candidate users | 100 |
| Candidate profiles | 100 |
| Companies | 10 |
| Opportunities | 50 |
| Skills | 40 |
| Candidate skill associations | 500 |
| Opportunity skill associations | 200 |
| Applications | 300 |
| Application status histories | 900 |
| Notifications | 600 |
| Activity logs | 1,000 |

### 19.2 Performance Dataset

| Entity | Target Records |
|---|---|
| Candidate profiles | 5,000 |
| Employer users | 200 |
| Companies | 100 |
| Opportunities | 1,000 |
| Skills | 100 |
| Candidate skill associations | 25,000 |
| Opportunity skill associations | 5,000 |
| Applications | 20,000 |
| Application status histories | 60,000 |
| Notifications | 40,000 |
| Activity logs | 100,000 |

### 19.3 Synthetic Data Generation

Laravel factories and seeders will generate:

- Fictional candidate names.
- Reserved example-domain email addresses.
- Fictional company names.
- Synthetic job descriptions.
- Diverse locations and employment types.
- Valid skill associations.
- Consistent application status timelines.
- Published, draft, closed, and expired opportunities.
- Active, pending, and suspended accounts.

Seeder requirements:

- Use deterministic random seeds where practical.
- Preserve foreign key integrity.
- Prevent duplicate candidate-opportunity combinations.
- Generate status histories consistent with current statuses.
- Avoid real resumes, credentials, and personal records.
- Use separate development and performance seeder classes.
- Restrict destructive reset commands to disposable databases.

Proposed seeder classes:

- DevelopmentPortalSeeder
- PerformancePortalSeeder

## 20. Testing Strategy

### Unit Tests

- Application status transition rules.
- Opportunity eligibility checks.
- Service-level business rules.
- Validation and normalization helpers.

### Feature Tests

- Authentication and account status.
- Candidate profile management.
- Employer opportunity management.
- Application submission and withdrawal.
- Role-based access control.
- Notification ownership.
- Administrative moderation.

### Database Integration Tests

- Foreign key integrity.
- Composite unique constraints.
- Many-to-many relationship integrity.
- Transaction rollback.
- Immutable status history.
- MySQL-specific query behavior.
- Concurrent application submission.

### Security Tests

- Unauthorized cross-candidate access.
- Unauthorized cross-company access.
- Role escalation attempts.
- Suspended account access.
- Invalid status transitions.
- Mass assignment protection.
- API response data exposure.
- Attempts to edit historical audit records.

### Critical Acceptance Test Matrix

| ID | Test Scenario | Expected Result |
|---|---|---|
| AT01 | Candidate submits valid application | Application created |
| AT02 | Candidate submits duplicate application | Duplicate rejected |
| AT03 | Two concurrent requests submit same application | Exactly one record created |
| AT04 | Candidate applies to closed opportunity | Request rejected |
| AT05 | Candidate accesses another candidate's application | Access denied |
| AT06 | Employer accesses another company's applications | Access denied |
| AT07 | Employer performs valid status transition | Status and history updated |
| AT08 | Employer performs invalid status transition | Request rejected |
| AT09 | History insertion fails during status update | Transaction rolled back |
| AT10 | User attempts to edit historical status record | Access denied |
| AT11 | Employer searches private candidate without authorization | Candidate excluded |
| AT12 | Candidate attempts to assign Admin role | Request rejected |
| AT13 | Suspended employer attempts to publish opportunity | Access denied |
| AT14 | User accesses another user's notification | Access denied |
| AT15 | Notification job fails after application commit | Application remains valid |
| AT16 | Opportunity search uses indexed filters | Query plan reviewed |
| AT17 | Fresh clone installs dependencies and builds | Successful setup |
| AT18 | Automated CI checks execute | All required checks pass |

## 21. Continuous Integration and Git Workflow

Branch strategy:

- main: Stable release baseline.
- develop: Integration branch.
- feat/*: Feature development.
- fix/*: Bug fixes.
- docs/*: Documentation changes.
- test/*: Testing improvements.

Proposed GitHub Actions workflow:

1. Check out the repository.
2. Configure the supported PHP and Node.js versions.
3. Install Composer dependencies from composer.lock.
4. Install npm dependencies using npm ci.
5. Prepare a safe testing environment.
6. Run Laravel Pint formatting checks.
7. Run automated Laravel tests.
8. Run MySQL integration tests.
9. Build frontend assets.
10. Run dependency and secret security checks.

Pull requests must document:

- Task ID and scope.
- Mandatory versus stretch changes.
- Architecture and schema changes.
- Verification evidence.
- Validation and policy checks.
- Security review.
- Known limitations.

Required checks should pass before merging.

The CI pipeline is a planned improvement identified during
the Week 1 Mission 1 mentor reflection.

## 22. Risk Register

| ID | Risk | Probability | Impact | Mitigation |
|---|---|---|---|---|
| R01 | Duplicate applications during concurrent requests | Medium | High | Composite unique constraint and concurrency tests |
| R02 | Unauthorized cross-company access | Medium | High | Ownership policies and negative authorization tests |
| R03 | Inconsistent application status history | Medium | High | Transactions, row locks, append-only history |
| R04 | Slow search queries | Medium | Medium | Composite indexes, pagination, EXPLAIN ANALYZE |
| R05 | Exposure of credentials | Low | High | Git exclusions, secret scanning, least privilege |
| R06 | Dependency or environment mismatch | Medium | High | Lock files, CI, fresh-clone verification |
| R07 | Notification delivery failure | Medium | Medium | Queues, retries, failed-job monitoring |
| R08 | Real personal data entering test datasets | Low | High | Synthetic factories and restricted seeders |
| R09 | Scope expansion beyond six weeks | High | Medium | Mandatory-first delivery and stretch prioritization |
| R10 | Migration failure or accidental data loss | Medium | High | Disposable test databases, backups, migration review |
| R11 | SQLite tests masking MySQL differences | Medium | High | Dedicated MySQL integration tests |
| R12 | Existing account deletion conflicts with audit history | Medium | High | Replace unrestricted deletion with controlled lifecycle management |
| R13 | Incomplete official module definitions | Medium | Medium | Explicit scope assumptions and mentor validation |
| R14 | Local storage exhaustion | Medium | Medium | Monitor disk space and clean generated dependencies safely |

## 23. Definition of Done

The proposed MVP is complete when:

- All 12 mandatory business modules are implemented.
- Required database entities and relationships exist.
- The relational schema satisfies documented normalization rules.
- Duplicate applications are prevented at the database level.
- Application status histories are immutable.
- Role and ownership permissions are enforced.
- Candidate search and opportunity filtering are indexed.
- Synthetic seeders generate consistent datasets.
- Mandatory acceptance tests pass.
- Required CI checks pass.
- No known critical security defects remain.
- Installation and deployment instructions are verified.
- Final deliverables are reviewed and documented.

Stretch features do not block MVP acceptance unless
explicitly approved as mandatory by the mentor.

## 24. Design Decisions and Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Laravel and Inertia monolith | Simpler deployment and shared business logic | Frontend and backend release cycles are coupled |
| MySQL relational database | Strong integrity and transactional support | Schema changes require migrations |
| Single primary user role | Simpler authorization model | Multi-role users require future schema changes |
| Employer-company association | Clear ownership boundaries | Multi-company recruiters are not initially supported |
| Composite unique application constraint | Concurrency-safe duplicate prevention | Reapplication requires a separately designed workflow |
| Immutable status history | Accountability and traceability | Additional storage and transaction complexity |
| Database-backed queue | Simple MVP infrastructure | Higher database load than a dedicated queue service |
| Composite search indexes | Improved query performance | Additional write and storage overhead |
| Synthetic datasets | Privacy-safe and repeatable testing | May not fully reproduce real-world data distributions |
| Mandatory-first delivery | Realistic six-week implementation | Advanced functionality is deferred |

## 25. Conclusion

This Technical Design Document establishes a proposed
engineering foundation for the Job & Application Tracker
Portal.

The design addresses the 12 proposed business modules,
normalized relational data structures, duplicate application
prevention, immutable status history, role-based access,
indexed search, modular architecture, queued notifications,
synthetic datasets, and a realistic six-week delivery plan.

Implementation will proceed incrementally through reviewed
feature branches, automated verification, and mentor feedback.

The architecture prioritizes security, maintainability,
data integrity, reproducibility, and measurable quality
over unnecessary feature complexity.
