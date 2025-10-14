**Actor**: Administrator

**Preconditions**:
- Admin is authenticated
- Admin belongs to institution

**Main Flow**:
1. Admin navigates to "Academic Calendar"
2. Admin clicks "Create Semester"
3. Admin provides: name, start_date, end_date
4. System validates:
   - start_date < end_date
   - No overlapping active semesters (warning, not blocking)
5. System creates Semester
6. System displays success message

**Postconditions**:
- Semester created
- Available for field of study assignments

**Alternative Flows**:
- 4a: start_date >= end_date → Show error "Start date must be before end date"
- 4b: Overlapping semester detected → Show warning, allow creation

**Exceptions**:
- `InvalidDateRangeError`
- `SemesterOverlapWarning` (warning, not exception)

---

```mermaid
flowchart TD
    %% Title
    A0([Start]) --> A1[Admin navigates to Academic Calendar]
    A1 --> A2[Admin clicks Create Semester]
    A2 --> A3[Admin provides name start_date end_date]
    A3 --> A4[System validates start_date less than end_date and overlapping semesters]
    A4 -->|Valid| A5[System creates Semester]
    A5 --> A6[System displays success message]
    A6 --> A7([End: Semester created and available for field of study assignments])

    %% Alternative Flows
    A4 -->|start_date greater or equal end_date| B1[Show error: Start date must be before end date]
    A4 -->|Overlapping semester detected| B2[Show warning: Allow creation]

    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333
    classDef warning fill:#fff3cd,stroke:#856404,stroke-width:1px,color:#333
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000
    class A0,A1,A2,A3,A4,A5,A6,A7 main
    class B1 alt
    class B2 warning
```