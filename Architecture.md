## Introduction
- **Purpose:** Provide a high-level overview of the system architecture.
- **Scope:** Covers main modules, interactions, integrations, and deployment overview.
- **Audience:** Developers (current/future), product managers, and technical reviewers.
- **Optional diagram:** System Context Diagram — shows users (professors, admins), external systems (OAuth, Google Calendar), and the web app as a box.

## System Overview
- **Goal:** Simplify overtime management for university staff, focusing on searchability and ease of use.
- **Primary Users:** Professors and administrative staff.
- **High-Level Components:**
  - **Frontend:** Web interface for users (Vue).
  - **Backend/API:** Python REST API handling business logic, authentication, and data storage.
  - **Database:** Stores user profiles, overtime logs, settings.
  - **Integration Layer:** Handles OAuth, Google Calendar sync, and future external services.
- **Key Features:** Searchable logs, easy overtime entry, role-based access, notifications.

- **Optional diagram:** High-Level Component Diagram — boxes for Frontend, Backend, Database, Integrations, arrows for communication.

```mermaid
graph TD
    %% Nodes
        Frontend[Frontend Web UI]
        Backend[Backend API]
        Database[(Database)]
        Integrations[Integration Layer]
        %% OAuth[OAuth Provider] - not in MVP
        %% Calendar[Google Calendar] - not in MVP

    %% Edge connections between nodes
        Frontend --> |API Calls| Backend --> Database & Integrations
        Integrations --> OAuth & Calendar
```

## Technology Stack
- **Frontend:** [Vue](https://vuejs.org/guide/introduction.html) + [Reka](https://reka-ui.com/docs/overview/getting-started) + [tailwind](https://tailwindcss.com/) & css for more complex styles
- **Backend:** Python + [Django](https://docs.djangoproject.com/en/5.2/), RESTful API
- **Database:** [PostgreSQL](https://www.postgresql.org/docs/)
- **Authentication/Integration:** [django-allauth(?)](https://docs.allauth.org/en/latest/)
- **Deployment:** Dockerized, deployable on VPS or cloud

## Modules / Components
```mermaid
graph TD
    UM[User Management]
    OM[Overtime Management]
    Backend
    Database
    Integrations
    Notifications

    UM -->|auth requests| Backend
    OM -->|CRUD requests| Backend
    Backend --> Database & Integrations & Notifications
```

## Data Flow / Interactions
Example:

```mermaid
sequenceDiagram
    participant Prof as Professor
    participant Frontend as Web UI
    participant Backend as Backend API
    participant DB as Database
    participant Cal as Google Calendar

    Prof->>Frontend: Fill overtime form
    Frontend->>Backend: Submit overtime entry
    Backend->>DB: Store entry
    Backend->>Cal: Sync event (optional)
    Backend-->>Frontend: Confirmation
    Frontend-->>Prof: Show success message
```

## Deployment / Environment
```mermaid
graph TD
    subgraph VPS/Cloud
        FE[Frontend Container]
        BE[Backend Container]
        DB[(Database Container)]
    end

    FE --> BE
    BE --> DB
    BE --> OAuth[OAuth Provider]
    BE --> Calendar[Google Calendar]
```

## References & Links
TODO: link to API documentation
TODO: links to external docs
