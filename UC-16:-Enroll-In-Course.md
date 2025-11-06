**Actor**: Student

**Preconditions**: 
- Student is logged in
- Student account is active and verified
- At least one course with available groups exists
- Enrollment period is open for the semester
- Student meets course prerequisites (if any)

**Main Flow**:
1. Student navigates to course enrollment page
2. Student applies filters (kierunek, semestr, dzień tygodnia, godzina zajęć)
3. System displays filtered list of available courses with groups
4. Student selects desired course
5. System displays available groups with details (prowadzący, termin, sala, wolne miejsca)
6. Student selects preferred group
7. System validates enrollment eligibility
8. System checks group capacity
9. System checks for schedule conflicts
10. System enrolls student in selected group
11. System sends enrollment confirmation notification
12. System displays success message

**Postconditions**:
- Student is enrolled in the selected course group
- Group capacity is updated (available slots decreased by 1)
- Enrollment appears in student's course schedule
- Confirmation notification sent (email/SMS/in-app)

**Alternative Flows**:
- 8a: Group is full → Show error "Group has reached maximum capacity"
- 8b: Student can join waitlist → Show option "Join waitlist"
- 9a: Schedule conflict detected → Show warning "Time conflict with [course_name]"
- 9b: Student chooses to continue anyway → System flags conflict for administrator review
- 7a: Prerequisites not met → Show error "You must complete [prerequisite_courses] first"
- 7b: Student already enrolled in another group of same course → Show error "Already enrolled in this course"

**Exceptions**:
- `EnrollmentPeriodClosedError`
- `GroupCapacityExceededError`
- `ScheduleConflictError`
- `PrerequisitesNotMetError`
- `DuplicateEnrollmentError`
- `StudentAccountInactiveError`

**Business Rules**:
- Students can only enroll during open enrollment period
- Each student can enroll in only one group per course
- Group capacity must not be exceeded (unless administrator override)
- Schedule conflicts generate warnings but may be allowed with approval
- Enrollment confirmation must be sent within 5 minutes
- Students can unenroll before deadline (typically 2 weeks into semester)

## Flow Diagram
```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Student navigates to course enrollment page]
    
    %% Main Flow
    A1 --> A2[Student applies filters: kierunek, semestr, dzień, godzina]
    A2 --> A3[System displays filtered available courses]
    A3 --> A4[Student selects desired course]
    A4 --> A5[System displays available groups with details]
    A5 --> A6[Student selects preferred group]
    A6 --> A7[System validates enrollment period]
    
    A7 -->|Closed| B1[Show error: Enrollment period closed]
    A7 -->|Open| A8[System validates enrollment eligibility]
    
    A8 -->|Ineligible| B2[Show error: Account inactive or ineligible]
    A8 -->|Eligible| A9[System checks prerequisites]
    
    A9 -->|Met| A10[System checks for duplicate enrollment]
    A9 -->|Not met| B3[Show error: Prerequisites not met]
    
    A10 -->|Not enrolled| A11[System checks group capacity]
    A10 -->|Already enrolled| B4[Show error: Already enrolled in this course]
    
    A11 -->|Available| A12[System checks schedule conflicts]
    A11 -->|Full| B5[Show error: Group full]
    
    B5 --> C1{Waitlist available?}
    C1 -->|Yes| C2[Offer waitlist option]
    C1 -->|No| A5
    C2 --> D1{Student joins waitlist?}
    D1 -->|Yes| A13
    D1 -->|No| A5
    
    A12 -->|No conflict| A13[System enrolls student in group]
    A12 -->|Conflict| B6[Show warning: Schedule conflict detected]
    
    B6 --> C3{Student action}
    C3 -->|Continue| E1[Flag for admin review]
    C3 -->|Cancel| A5
    E1 --> A13
    
    A13 --> A14[System updates group capacity]
    A14 --> A15[System updates student schedule]
    A15 --> A16[System sends enrollment confirmation]
    A16 --> A17[System displays success message]
    A17 --> A18([End: Enrollment successful])
    
    %% Alternative Flow Returns
    B1:::alt --> A1
    B2:::alt --> A1
    B3:::alt --> A5
    B4:::alt --> A5
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    classDef warning fill:#fff3cd,stroke:#ff9800,stroke-width:1px,color:#000;
    
    class A0,A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12,A13,A14,A15,A16,A17,A18 main;
    class B1,B2,B3,B4,B5 alt;
    class B6 warning;
    class C1,C3,D1 decision;
```

## Data Model Impact

**Models Affected**:
- `Enrollment` (new record)
- `Group` (capacity update)
- `Student` (schedule update)
- `Notification` (confirmation sent)

## API Endpoint
TODO:


## UI Considerations

- Multi-select filters with real-time course list updates
- Visual indicators for group capacity (green: available, yellow: few spots, red: full)
- Clear display of schedule conflicts with affected courses highlighted
- Confirmation modal before final enrollment
- Progress indicator during enrollment process
- Toast notification for successful enrollment
- Option to view updated schedule immediately after enrollment - websocket
- Responsive design for mobile enrollment (students often enroll on-the-go)
- Breadcrumb: Courses → Browse → [Course Name] → Enroll