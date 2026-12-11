# Database Schema — DentaMosaic

## Design principles

- Normalized relational model (PostgreSQL)
- Portable knowledge data model
- Clear separation between public content and administrative data
- No patient health information (PHI) collected or stored
- Primary keys: UUID (generated via `gen_random_uuid()` or `uuid_generate_v4()`)
- Soft deletes via `deleted_at` timestamp where appropriate
- `created_at` and `updated_at` on all important entities

## Entity relationship model (textual)

```
users (1) — (N) user_roles
users (1) — (N) professional_profiles
users (1) — (N) credential_verifications
users (1) — (N) contributor_applications
users (1) — (N) articles (as author)
users (1) — (N) audit_events

organizations (1) — (N) professional_profiles
organizations (1) — (N) contributor_applications

article_categories (1) — (N) articles
articles (1) — (N) article_authorship
articles (1) — (N) article_references
articles (1) — (N) article_revisions
articles (1) — (N) clinical_reviews
articles (1) — (N) editorial_reviews
articles (1) — (1) publication_status

article_authorship (N) — (1) users
article_authorship (N) — (1) articles

clinical_reviews (N) — (1) users (reviewer)
editorial_reviews (N) — (1) users (reviewer)

publication_status (1) — (N) articles
```

## Entity definitions — Part 1

### users

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK, generated | Public identifier |
| email | String (255) | Yes | Unique, valid email format | Sensitive (PII) |
| email_verified | Boolean | No | Default false | Internal |
| password_hash | String (255) | Yes | bcrypt/argon2 hash | Secret — never stored plaintext |
| role | String | Yes | Enum: public, member, contributor, verified_professional, clinical_reviewer, editorial_admin, platform_admin | Internal |
| created_at | Timestamp | Yes | Default now() | Internal |
| updated_at | Timestamp | Yes | Default now() | Internal |
| deleted_at | Timestamp | No | Soft delete | Internal |

### user_roles

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Internal |
| user_id | UUID | Yes | FK → users.id | Internal |
| role | String | Yes | Enum (see users.role) | Internal |
| granted_by | UUID | No | FK → users.id | Internal |
| granted_at | Timestamp | Yes | Default now() | Internal |
| expires_at | Timestamp | No | Must be > granted_at | Internal |

### professional_profiles

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Public |
| user_id | UUID | Yes | Unique, FK → users.id | Sensitive (PII) |
| organization_id | UUID | No | FK → organizations.id | Public |
| license_number | String (100) | Yes (for verified professionals) | Unique where present | Sensitive |
| license_state | String (50) | No | | Public |
| specialty | String (100) | No | | Public |
| bio | Text | No | Max 2000 chars | Public |
| is_verified | Boolean | No | Default false | Internal |
| verification_date | Timestamp | No | | Internal |
| created_at | Timestamp | Yes | Default now() | Internal |
| updated_at | Timestamp | Yes | Default now() | Internal |

### credential_verifications

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Sensitive |
| user_id | UUID | Yes | FK → users.id | Sensitive |
| document_type | String | Yes | Enum: license, certification, degree | Sensitive |
| document_number | String (100) | Yes | | Sensitive |
| issuing_authority | String (255) | Yes | | Sensitive |
| status | String | Yes | Enum: pending, approved, rejected, expired | Internal |
| reviewed_by | UUID | No | FK → users.id | Internal |
| reviewed_at | Timestamp | No | | Internal |
| expires_at | Timestamp | No | | Internal |
| created_at | Timestamp | Yes | Default now() | Internal |

### organizations

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Public |
| name | String (255) | Yes | | Public |
| type | String | Yes | Enum: practice, university, association, network, public_health | Public |
| website | String (500) | No | Valid URL | Public |
| created_at | Timestamp | Yes | Default now() | Internal |

## Entity definitions — Part 2

### articles

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Public |
| title | String (500) | Yes | Max 500 chars | Public |
| slug | String (500) | Yes | Unique, URL-safe | Public |
| summary | Text | Yes | Max 1000 chars | Public |
| content | Text | Yes | | Public |
| category_id | UUID | Yes | FK → article_categories.id | Public |
| primary_author_id | UUID | Yes | FK → users.id | Public |
| publication_status_id | UUID | Yes | FK → publication_statuses.id | Public |
| published_at | Timestamp | No | | Public |
| last_reviewed_at | Timestamp | No | | Public |
| conflict_of_interest | Text | No | Max 2000 chars | Public |
| correction_notice | Text | No | Max 2000 chars | Public |
| withdrawal_reason | Text | No | Max 2000 chars | Public |
| withdrawn_at | Timestamp | No | | Public |
| created_at | Timestamp | Yes | Default now() | Internal |
| updated_at | Timestamp | Yes | Default now() | Internal |

### article_categories


### article_authorship

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Public |
| article_id | UUID | Yes | FK → articles.id | Public |
| user_id | UUID | Yes | FK → users.id | Public |
| author_order | Integer | Yes | >= 1 | Public |
| contribution_role | String | Yes | Enum: author, co_author, contributor | Public |

### clinical_reviews

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Internal |
| article_id | UUID | Yes | FK → articles.id | Internal |
| reviewer_id | UUID | Yes | FK → users.id (must have clinical_reviewer role) | Internal |
| status | String | Yes | Enum: pending, approved, rejected, changes_requested | Internal |
| comments | Text | No | | Internal |
| reviewed_at | Timestamp | No | | Internal |
| created_at | Timestamp | Yes | Default now() | Internal |

### editorial_reviews

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|

### article_references

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Public |
| article_id | UUID | Yes | FK → articles.id | Public |
| citation_text | Text | Yes | | Public |
| source_url | String (1000) | No | Valid URL | Public |
| reference_order | Integer | Yes | >= 1 | Public |

### article_revisions

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Internal/Public |
| article_id | UUID | Yes | FK → articles.id | Internal/Public |
| title | String (500) | Yes | | Public |
| summary | Text | Yes | | Public |
| content | Text | Yes | | Public |
| change_summary | Text | No | Max 2000 chars | Public |
| revised_by | UUID | Yes | FK → users.id | Internal |
| created_at | Timestamp | Yes | Default now() | Internal |

### publication_statuses

| Field | Type | Required | Validation | Classification |

### contributor_applications

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Sensitive |
| user_id | UUID | Yes | FK → users.id | Sensitive |
| organization_id | UUID | No | FK → organizations.id | Sensitive |
| professional_title | String (255) | No | | Sensitive |
| credentials | Text | No | | Sensitive |
| motivation | Text | Yes | Max 2000 chars | Sensitive |
| conflict_of_interest | Text | No | Max 2000 chars | Sensitive |
| status | String | Yes | Enum: pending, approved, rejected | Internal |
| reviewed_by | UUID | No | FK → users.id | Internal |
| reviewed_at | Timestamp | No | | Internal |
| created_at | Timestamp | Yes | Default now() | Internal |

### audit_events

| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Internal/Sensitive |
| user_id | UUID | No | FK → users.id | Sensitive |
| action | String (255) | Yes | | Internal |
| entity_type | String (100) | Yes | | Internal |
| entity_id | UUID | No | | Internal |
| metadata | JSONB | No | | Internal/Sensitive |

## Access permissions

- **Public**: articles (published only), article_categories, article_references, professional_profiles (basic info)
- **Registered member**: public + own contributor applications
- **Contributor**: member + submit articles, view own submissions
- **Verified dental professional**: contributor + author clinical articles, appear in expert directory
- **Clinical reviewer**: verified professional + perform clinical reviews on assigned articles
- **Editorial administrator**: editorial screening, publishing status changes, review contributor applications
- **Platform administrator**: all operations, user management, audit log access

## Sensitive data classification

- **Public**: article content, categories, references, professional profile public fields
- **Internal**: role assignments, review statuses, audit metadata
- **Sensitive (PII)**: email, password hash, license numbers, credential documents, IP addresses, contributor application details

## Validation requirements

- All email fields must conform to a valid email format
- Slugs must be URL-safe and unique within their scope
- License numbers must be unique where present
- Role assignments must reference valid roles
- Clinical reviewers must hold the `clinical_reviewer` role
- Editorial admins must hold the `editorial_admin` role
- Timestamps: `updated_at` must be >= `created_at`; `reviewed_at` must be >= `created_at`

## Indexes (recommended)

- users(email) — unique
- users(role)
- articles(slug) — unique
- articles(category_id)
- articles(publication_status_id)
- articles(primary_author_id)
- article_authorship(article_id)
- article_authorship(user_id)
- clinical_reviews(article_id)
- clinical_reviews(reviewer_id)
- editorial_reviews(article_id)
- contributor_applications(user_id)
- contributor_applications(status)
- audit_events(user_id)
- audit_events(created_at)
- Full-text search index on articles(title, summary, content) using PostgreSQL tsvector
| ip_address | String (45) | No | | Sensitive |
| user_agent | String (500) | No | | Sensitive |
| created_at | Timestamp | Yes | Default now() | Internal |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Internal |
| name | String (100) | Yes | Unique: draft, editorial_screening, clinical_review, approved, published, updated, superseded, withdrawn | Internal |
| description | Text | No | | Internal |
| id | UUID | Yes | PK | Internal |
| article_id | UUID | Yes | FK → articles.id | Internal |
| reviewer_id | UUID | Yes | FK → users.id (must have editorial_admin role) | Internal |
| status | String | Yes | Enum: pending, approved, rejected, changes_requested | Internal |
| comments | Text | No | | Internal |
| reviewed_at | Timestamp | No | | Internal |
| created_at | Timestamp | Yes | Default now() | Internal |
| Field | Type | Required | Validation | Classification |
|-------|------|----------|------------|----------------|
| id | UUID | Yes | PK | Public |
| name | String (255) | Yes | Unique | Public |
| slug | String (255) | Yes | Unique, URL-safe | Public |
| description | Text | No | | Public |
| parent_id | UUID | No | Self-referential FK | Public |
| created_at | Timestamp | Yes | Default now() | Internal |