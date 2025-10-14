**Actor**: Administrator

**Preconditions**:
- Admin is authenticated
- Target user has StaffMembership with role=TEACHER
- Semester exists

**Main Flow**:
1. Admin navigates to teacher's profile
2. Admin clicks "Add Position"
3. Admin selects semester
4. Admin enters pensum_hours (total for semester)
5. Admin selects pensum_type (PER_SEMESTER, PER_MONTH, PER_WEEK)
6. Admin selects allowed hour_types (lecture, lab, seminar, etc.)
7. System validates no duplicate Position for same teacher+semester
8. System creates Position
9. System displays success message

**Postconditions**:
- Position created with pensum defined
- System can calculate overtime against this pensum

**Alternative Flows**:
- 7a: Position already exists for teacher+semester → Show error or allow edit
- 7b: Pensum_hours <= 0 → Show validation error

**Exceptions**:
- `PositionAlreadyExistsError`
- `InvalidPensumValueError`
- `SemesterNotFoundError`

---

```mermaid
flowchart TD
    %% Title
    A0([Start]) --> A1[Admin navigates to teachers profile]
    A1 --> A2[Admin clicks Add Position]
    A2 --> A3[Admin selects semester]
    A3 --> A4[Admin enters pensum_hours]
    A4 --> A5[Admin selects pensum_type: PER_SEMESTER PER_MONTH PER_WEEK]
    A5 --> A6[Admin selects allowed hour_types: lecture lab seminar etc]
    A6 --> A7[System validates no duplicate Position for same teacher and semester]
    A7 -->|No duplicate| A8[System creates Position]
    A8 --> A9[System displays success message]
    A9 --> A10([End: Position created with pensum defined])

    %% Alternative Flows
    A7 -->|Duplicate exists| B1[Show error or allow edit: Position already exists]
    A4 -->|Pensum_hours less or equal 0| B2[Show validation error: Invalid pensum value]

    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000
    class A0,A1,A2,A3,A4,A5,A6,A7,A8,A9,A10 main
    class B1,B2 alt
```