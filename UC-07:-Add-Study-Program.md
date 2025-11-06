
**Actor**: Administrator

**Preconditions**: 
- Administrator is logged in
- At least one semester exists in the system
- Administrator has permission to manage academic programs

**Main Flow**:
1. Administrator navigates to semester management page
2. Administrator selects target semester
3. Administrator clicks "Add Study Program"
4. Administrator provides: program_name, program_code, degree_level, duration_semesters, faculty
5. System validates program_code uniqueness within semester
6. System validates degree_level (Bachelor, Master, PhD)
7. System validates duration_semesters (positive integer)
8. System creates study program associated with semester
9. System displays confirmation message

**Postconditions**:
- Study program is added to semester
- Program is available for course assignment
- Program appears in student enrollment options

**Alternative Flows**:
- 5a: Program code already exists in semester → Show error "Program code already exists"
- 5b: Administrator chooses different program code → Return to step 4
- 6a: Invalid degree level → Show error "Please select valid degree level"
- 7a: Invalid duration → Show error "Duration must be positive integer"

**Exceptions**:
- `DuplicateProgramCodeError`
- `InvalidDegreeLevelError`
- `InvalidDurationError`
- `SemesterNotFoundError`
- `InsufficientPermissionsError`

**Business Rules**:
- Program code must be unique within semester
- Degree levels: Bachelor (Licencjat), Master (Magister), PhD (Doktor)
- Duration typically: Bachelor=6-8 semesters, Master=3-4 semesters, PhD=6-8 semesters
- Programs can have specializations added later
- Deleting program requires no active enrollments

## Flow Diagram
```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Administrator navigates to semester management]
    
    %% Main Flow
    A1 --> A2[Administrator selects target semester]
    A2 --> A3[Administrator clicks 'Add Study Program']
    A3 --> A4[Administrator provides: program name, code, degree level, duration, faculty]
    A4 --> A5[System validates program code format]
    
    A5 -->|Valid format| A6[System checks code uniqueness in semester]
    A5 -->|Invalid format| B1[Show error: Invalid program code format]
    
    A6 -->|Unique| A7[System validates degree level]
    A6 -->|Duplicate| B2[Show error: Program code already exists]
    
    A7 -->|Valid| A8[System validates duration]
    A7 -->|Invalid| B3[Show error: Please select valid degree level]
    
    A8 -->|Valid| A9[System creates study program]
    A8 -->|Invalid| B4[Show error: Duration must be positive integer]
    
    A9 --> A10[System associates program with semester]
    A10 --> A11[System updates available programs list]
    A11 --> A12[System displays confirmation message]
    A12 --> A13([End: Study program added successfully])
    
    %% Alternative Flow Returns
    B1:::alt --> A4
    B2:::alt --> C1{Administrator action}
    B3:::alt --> A4
    B4:::alt --> A4
    
    C1 -->|Change code| A4
    C1 -->|Cancel| A2
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    
    class A0,A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12,A13 main;
    class B1,B2,B3,B4 alt;
    class C1 decision;
```

## Data Model Impact

**Models Affected**: TODO:

## API Endpoint

smth like that:

## UI Considerations

- Dropdown for degree level selection (pre-populated with valid options)
- Auto-suggest for faculty names (from existing faculties)
- Program code validation on blur (real-time uniqueness check)
- Duration field with numeric validation and reasonable bounds (1-12 semesters)
- Tooltips explaining program code format conventions
- Success notification with option to add courses to program
- Breadcrumb showing: Semester → Study Programs → Add New