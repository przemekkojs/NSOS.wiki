**Actor**: Administrator

**Preconditions**:
- User is authenticated
- User has no institution membership OR is creating additional institution

**Main Flow**:
1. Admin navigates to "Create Institution"
2. Admin provides: name, code, address
3. System validates code uniqueness
4. System creates Institution
5. System creates StaffMembership (user, institution, role=enum(TEACHER, ADMIN, STUFF))
6. System displays success message

**Postconditions**:
- Institution created
- Admin is linked to institution with ADMIN role

**Alternative Flows**:
- 3a: Code already exists → Show error "Institution code must be unique"
- 4a: Missing required fields → Show validation errors

**Exceptions**:
- `InstitutionCodeAlreadyExistsError`
- `ValidationError`

---

```mermaid
flowchart TD
    %% Title
    A0([Start]) --> A1[Admin navigates to Create Institution]

    %% Main Flow
    A1 --> A2[Admin provides: name, code, address]
    A2 --> A3[System validates code uniqueness]
    A3 -->|Unique| A4[System validates required fields]
    A3 -->|Exists| B1[Show error: Institution code must be unique]

    A4 -->|Valid| A5[System creates Institution]
    A4 -->|Invalid| B2[Show validation errors: Missing required fields]

    A5 --> A6[System creates StaffMembership: user, institution, role=ADMIN]
    A6 --> A7[System displays success message]
    A7 --> A8([End: Institution created and Admin linked])

    %% Alternative / Exception Labels
    B1:::alt --> A2
    B2:::alt --> A2

    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    class A0,A1,A2,A3,A4,A5,A6,A7,A8 main;
```