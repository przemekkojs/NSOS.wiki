# UC-08: Create Subject (Course)

**Actor**: Administrator

**Preconditions**: 
- Administrator is logged in
- At least one institution exists in the system
- At least one semester exists in the system
- At least one field of study exists in the semester
- Administrator has permission to manage curriculum

**Main Flow**:
1. Administrator navigates to curriculum management page
2. Administrator selects target institution and semester
3. Administrator selects field of study (or multiple)
4. Administrator clicks "Create Subject"
5. Administrator provides:
   - subject_code (unique identifier, e.g., "CS101")
   - subject_name (e.g., "Introduction to Programming")
   - description (optional)
   - ects_credits (European Credit Transfer System points)
   - subject_type (lecture, lab, seminar, project, etc.)
   - hours_per_week (default contact hours)
   - semester_year (1st year, 2nd year, etc.)
   - is_mandatory (true/false)
6. System validates subject_code uniqueness within institution
7. System validates ECTS credits (must be positive number)
8. System validates hours_per_week (must be positive number)
9. System saves subject to database
10. System associates subject with selected field(s) of study
11. System displays confirmation message with subject details

**Postconditions**:
- Subject is created and stored in database
- Subject is associated with specified field(s) of study
- Subject appears in curriculum views
- Subject is available for group creation (UC-09)

**Alternative Flows**:
- 6a: Subject code already exists → Show error "Subject code must be unique within institution"
- 6b: Administrator chooses different subject code → Return to step 5
- 7a: Invalid ECTS credits (≤0 or non-numeric) → Show error "ECTS credits must be positive number"
- 8a: Invalid hours per week (≤0 or non-numeric) → Show error "Hours per week must be positive number"
- 10a: Subject needs to be added to multiple fields of study → Administrator selects multiple fields before creating
- 11a: Administrator wants to create another subject immediately → System offers "Create Another" option

**Exceptions**:
- `InsufficientPermissionsError` - user lacks curriculum management rights
- `SubjectCodeAlreadyExistsError` - duplicate subject code in institution
- `InvalidECTSCreditsError` - ECTS value out of valid range
- `InvalidHoursPerWeekError` - hours value invalid
- `SemesterNotFoundError` - selected semester doesn't exist
- `FieldOfStudyNotFoundError` - selected field of study doesn't exist
- `InstitutionNotFoundError` - selected institution doesn't exist

**Business Rules**:
- Subject codes must be unique within an institution (but can repeat across different institutions)
- ECTS credits typically range from 1-30 per subject (system allows 0.5-30)
- Hours per week typically range from 1-10 (system allows 0.5-20)
- Same subject can be associated with multiple fields of study
- Subject types affect scheduling rules (labs may require specific rooms, lectures may allow larger groups)
- Subjects can have prerequisites (future enhancement, not in MVP)
- Subjects can be reused across semesters (copy functionality)

**Data Import Considerations** (CSV format):
```csv
subject_code,subject_name,description,ects_credits,subject_type,hours_per_week,semester_year,is_mandatory,field_of_study_codes
CS101,Introduction to Programming,Basic programming concepts,6,lecture,4,1,true,CS;IT
CS101L,Programming Lab,Hands-on programming practice,3,lab,2,1,true,CS;IT
MATH101,Calculus I,Differential calculus,5,lecture,3,1,true,CS;IT;MATH
```

**Recurrence Rules Note**:
- Subjects themselves don't have recurrence rules
- Recurrence is handled at the Group level (UC-09) where actual class schedules are defined
- However, subject definition includes "hours_per_week" as a baseline for group scheduling


## Flow Diagram

```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Administrator navigates to curriculum management]
    
    %% Main Flow
    A1 --> A2[Administrator selects institution and semester]
    A2 --> A3[Administrator selects field of study]
    A3 --> A4[Administrator clicks 'Create Subject']
    A4 --> A5[Administrator provides subject details:<br/>code, name, ECTS, type, hours, year]
    
    A5 --> A6[System validates subject code uniqueness]
    A6 -->|Unique| A7[System validates ECTS credits]
    A6 -->|Duplicate| B1[Show error: Subject code already exists]
    
    A7 -->|Valid range| A8[System validates hours per week]
    A7 -->|Invalid| B2[Show error: Invalid ECTS credits]
    
    A8 -->|Valid range| A9[System saves subject to database]
    A8 -->|Invalid| B3[Show error: Invalid hours per week]
    
    A9 --> A10[System associates subject with field of study]
    A10 --> A11[System displays confirmation message]
    A11 --> A12{Create another subject?}
    
    A12 -->|Yes| A4
    A12 -->|No| A13([End: Subject created successfully])
    
    %% Alternative Flow Returns
    B1:::alt --> C1{Administrator action}
    C1 -->|Change code| A5
    C1 -->|Cancel| A2
    
    B2:::alt --> A5
    B3:::alt --> A5
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    
    class A0,A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A13 main;
    class B1,B2,B3 alt;
    class C1,A12 decision;
```

## Data Model Impact

**Models Affected**:

**New/Primary Model: `Subject`**
```
Subject:
  - id: UUID (PK)
  - institution_id: UUID (FK → Institution)
  - subject_code: String(20) [unique per institution]
  - subject_name: String(200)
  - description: Text [nullable]
  - ects_credits: Int [1-30] 
  - subject_type: Enum(lecture, lab, seminar, project, workshop, exam)
  - hours_per_week: Decimal(3,1) [0.5-20.0]
  - is_mandatory: Boolean [default: true]
  - created_at: Timestamp
  - updated_at: Timestamp
  - created_by: UUID (FK → User)
  
  Indexes:
    - (institution_id, subject_code) UNIQUE
    - (institution_id, subject_name)
    - (subject_type)
```

**Association Table: `SubjectFieldOfStudy`** (M2M)
```
SubjectFieldOfStudy:
  - id: UUID (PK)
  - subject_id: UUID (FK → Subject)
  - field_of_study_id: UUID (FK → FieldOfStudy)
  - semester_id: UUID (FK → Semester) [in which semester this association is active]
  - created_at: Timestamp
  
  Indexes:
    - (subject_id, field_of_study_id, semester_id) UNIQUE
```

**Related Models**:
- `FieldOfStudy` - existing (from UC-07)
- `Semester` - existing (from UC-04)
- `Institution` - existing (from UC-02)

## API Endpoint

**POST** `/api/v1/subjects`

<!-- TODO: insert example values -->

**Request Body**:
```json
{
  "institution_id": "uuid",
  "semester_id": "uuid",
  "field_of_study_ids": ["uuid1", "uuid2"],
  "subject_code": "CS101",
  "subject_name": "Introduction to Programming",
  "description": "Foundational programming concepts using Python",
  "ects_credits": 6,
  "subject_type": "lecture",
  "hours_per_week": 4.0,
  "semester_year": 1,
  "is_mandatory": true
}
```

**Response** (201 Created):
```json
{
  "id": "uuid",
  "institution_id": "uuid",
  "subject_code": "CS101",
  "subject_name": "Introduction to Programming",
  "description": "Foundational programming concepts using Python",
  "ects_credits": 6.0,
  "subject_type": "lecture",
  "hours_per_week": 4.0,
  "semester_year": 1,
  "is_mandatory": true,
  "fields_of_study": [
    {
      "id": "uuid1",
      "name": "Computer Science",
      "code": "CS"
    },
    {
      "id": "uuid2",
      "name": "Information Technology",
      "code": "IT"
    }
  ],
  "created_at": "2025-01-15T10:30:00Z",
  "created_by": {
    "id": "uuid",
    "email": "admin@university.edu"
  }
}
```

**Error Responses**:
- `400 Bad Request` - validation errors
- `401 Unauthorized` - not logged in
- `403 Forbidden` - insufficient permissions
- `409 Conflict` - subject code already exists
- `404 Not Found` - institution/semester/field not found

---

**Additional Endpoints**:

**GET** `/api/v1/subjects?institution_id={id}&semester_id={id}&field_of_study_id={id}`
- List all subjects with optional filters

**GET** `/api/v1/subjects/{id}`
- Get specific subject details

**PUT** `/api/v1/subjects/{id}`
- Update subject details

**DELETE** `/api/v1/subjects/{id}`
- Delete subject (only if no groups assigned)

**POST** `/api/v1/subjects/import`
- Bulk import subjects from CSV
- Request: multipart/form-data with CSV file
- Response: summary of imported/failed records

## UI Considerations

**Form Layout**:
- Two-column layout for better space utilization
- Left column: Basic info (code, name, description)
- Right column: Academic details (ECTS, hours, type, year)

**Field-specific UI elements**:
- **Subject Code**: Text input with real-time uniqueness validation (debounced API call)
- **Subject Name**: Text input with character counter (max 200)
- **Description**: Rich text editor (optional, expandable)
- **ECTS Credits**: Number input with 0.5 step, range 0.5-30
- **Subject Type**: Dropdown with predefined options + icon for each type
- **Hours per Week**: Number input with 0.5 step, range 0.5-20
- **Semester Year**: Dropdown (1-7) with "Elective/Any" option
- **Is Mandatory**: Toggle switch with clear labels
- **Fields of Study**: Multi-select dropdown with search

**Validation & Feedback**:
- Real-time validation on blur for each field
- Error messages displayed inline below each field
- Success notification with "View Subject" and "Create Another" buttons
- Unsaved changes warning when navigating away

**Bulk Import UI**:
- Drag-and-drop CSV file upload
- CSV template download button
- Preview table showing first 10 rows before import
- Progress indicator during import
- Detailed results table showing success/failure per row
- Download error report for failed imports

**Accessibility**:
- Proper label associations for screen readers
- Keyboard navigation support (Tab order)
- ARIA labels for dynamic content
- Error announcements for screen readers

---

## TODOs & Next Steps

1. **Immediate (for UC-09)**:
   - Define how subject types affect group creation constraints
   - Specify room type requirements per subject type (e.g., labs need computer rooms)

2. **CSV Import Implementation**:
   - Create CSV parser with validation
   - Handle duplicate detection strategy (skip, update, or error)
   - Implement transaction rollback on batch import failure
   - Add import history/audit log

3. **Future Enhancements**:
   - Subject prerequisites graph (DAG validation)
   - Subject cloning across semesters
   - Subject templates for common courses
   - Integration with external curriculum databases
   - Subject versioning (curriculum changes over years)
   - Learning outcomes definition per subject

4. **RRule Integration Note**:
   - While subjects don't use RRule directly, the hours_per_week here becomes the basis for RRule scheduling in UC-09
   - Consider adding "typical_schedule_pattern" field (e.g., "MON-WED-FRI" or "TUE-THU") as a hint for UC-09

---

**Related Use Cases**:
- ← Depends on: UC-02 (Institution), UC-04 (Semester), UC-07 (Field of Study)
- → Enables: UC-09 (Create Group), UC-10 (Assign Teachers)