# UC-06: Add Custom Holiday to Semester

**Actor**: Administrator

**Preconditions**: 
- Administrator is logged in
- At least one semester exists in the system
- Administrator has permission to manage semester settings

**Main Flow**:
1. Administrator navigates to semester management page
2. Administrator selects target semester
3. Administrator clicks "Add Custom Holiday"
4. Administrator provides: holiday_name, date, is_recurring (optional)
5. System validates date is within semester bounds
6. System checks for date conflicts with existing holidays
7. System saves custom holiday to semester
8. System updates academic calendar
9. System displays confirmation message

**Postconditions**:
- Custom holiday is added to semester
- Academic calendar is updated
- Holiday appears in all schedule views for affected semester

**Alternative Flows**:
- 5a: Date outside semester bounds → Show error "Date must be within semester period"
- 6a: Holiday already exists on this date → Show warning "Holiday already defined for this date"
- 6b: Administrator chooses to override existing holiday → System updates holiday details

**Exceptions**:
- `DateOutsideSemesterBoundsError`
- `InvalidDateFormatError`
- `SemesterNotFoundError`
- `InsufficientPermissionsError`

**Business Rules**:
- Holidays affect class scheduling (no classes on holidays)
- Recurring holidays apply to same date in subsequent semesters
- Custom holidays override default academic calendar holidays if configured

---

## Flow Diagram
```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Administrator navigates to semester management]
    
    %% Main Flow
    A1 --> A2[Administrator selects target semester]
    A2 --> A3[Administrator clicks 'Add Custom Holiday']
    A3 --> A4[Administrator provides: holiday name, date, is_recurring]
    A4 --> A5[System validates date format]
    
    A5 -->|Valid| A6[System checks if date within semester bounds]
    A5 -->|Invalid| B1[Show error: Invalid date format]
    
    A6 -->|Within bounds| A7[System checks for date conflicts]
    A6 -->|Outside bounds| B2[Show error: Date must be within semester period]
    
    A7 -->|No conflict| A8[System saves custom holiday]
    A7 -->|Conflict exists| B3[Show warning: Holiday already exists]
    
    B3 --> C1{Administrator chooses action}
    C1 -->|Override| A8
    C1 -->|Cancel| A2
    
    A8 --> A9[System updates academic calendar]
    A9 --> A10[System recalculates affected schedules]
    A10 --> A11[System displays confirmation message]
    A11 --> A12([End: Holiday added successfully])
    
    %% Alternative Flow Returns
    B1:::alt --> A4
    B2:::alt --> A4
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    
    class A0,A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 main;
    class B1,B2,B3 alt;
    class C1 decision;
```


## Data Model Impact

**Models Affected**:
TODO:

## API Endpoint

TODO:

## UI Considerations

- Calendar picker for date selection
- Checkbox for recurring holiday option
- Visual indication of existing holidays in date picker
- Confirmation dialog for override scenarios
- Success notification with option to add another holiday