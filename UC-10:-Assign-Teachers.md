# UC-10: Assign Teachers to Group

**Actor**: Administrator

**Preconditions**: 
- Administrator is logged in
- At least one institution exists in the system
- At least one semester exists in the system
- At least one group exists (UC-09)
- At least one staff member with teacher role exists (UC-03, UC-05)
- Administrator has permission to manage teacher assignments

**Main Flow**:
1. Administrator navigates to group management page
2. Administrator selects target semester and filters groups (optionally by subject, field of study, or unassigned status)
3. Administrator selects group to assign teachers to
4. System displays:
   - Group details (subject, schedule, current teachers)
   - Total hours per semester for this group
   - List of available teachers with:
     - Current workload (hours assigned)
     - Pensum limits (contracted hours)
     - Availability status
     - Schedule conflicts (if any)
5. Administrator clicks "Assign Teacher"
6. Administrator selects teacher from filtered/searchable list
7. Administrator specifies:
   - role (primary, assistant, substitute)
   - assignment_scope (all occurrences or specific date range)
   - hourly_rate_override (optional, if different from default)
8. System validates:
   - Teacher is staff member in this institution (or connected institution)
   - No schedule conflicts with teacher's other assignments
   - Teacher's pensum limit not exceeded (warning if close)
9. System calculates hours added to teacher's workload
10. System saves teacher assignment
11. System updates teacher's workload totals
12. System displays confirmation with updated workload summary
13. Administrator can assign additional teachers (repeat from step 5)

**Postconditions**:
- Teacher is assigned to group
- Teacher's workload is updated
- Group assignment appears in teacher's personal schedule (UC-13)
- Hours are recorded in teacher's hour register (UC-14)
- Assignment appears in workload dashboard (UC-11)

**Alternative Flows**:
- 4a: No available teachers found → System suggests: add staff (UC-03) or adjust filters
- 7a: Assignment to specific occurrences only (e.g., substitute for 3 weeks) → Administrator selects date range or specific dates
- 8a: Schedule conflict detected → System shows conflicting assignments and allows override with justification
- 8b: Pensum limit exceeded → System shows warning "Teacher will be in overtime (X hours over pensum)" and requires confirmation
- 8c: Teacher not in institution → System shows error "Teacher must be staff member of institution or connected institution"
- 10a: Multiple teachers assigned to same group → System supports co-teaching (e.g., lecture + lab assistant)
- 13a: Quick assign multiple groups → Administrator uses bulk assignment mode (select multiple groups, assign same teacher)

**Exceptions**:
- `TeacherNotFoundError` - selected teacher doesn't exist
- `TeacherNotInInstitutionError` - teacher not staff in relevant institution
- `ScheduleConflictError` - teacher already assigned to overlapping time slot
- `GroupNotFoundError` - selected group doesn't exist
- `InvalidRoleError` - role not recognized
- `InvalidDateRangeError` - assignment dates outside group's schedule
- `InsufficientPermissionsError` - user lacks assignment management rights
- `PensumExceededError` - teacher over contracted hours (can be warning vs hard error based on config)

**Business Rules**:
- Teachers can be assigned to multiple groups simultaneously
- Teachers can be assigned to groups in multiple institutions (M2M relationship)
- Primary teacher is required for each group (at least one)
- Multiple primary teachers allowed (co-teaching)
- Assistant and substitute teachers are optional
- Substitute teachers can be assigned to specific date ranges (temporary assignments)
- Schedule conflicts generate warnings but can be overridden (e.g., back-to-back classes in different buildings)
- Overtime assignments allowed but flagged for review
- Hourly rate can be overridden per assignment (e.g., higher rate for specialized courses)
- Assignment hours count toward teacher's pensum in the semester
- Removing teacher assignment recalculates workload
- Teachers can view their assignments (UC-13) but cannot modify them
- Historical assignments are preserved even after group/semester ends

**Workload Calculation Logic**:
```
For each assignment:
  hours = (group.schedule.duration_minutes / 60) * occurrence_count
  
  If assignment_scope is date_range:
    occurrence_count = occurrences within date_range
  Else:
    occurrence_count = total group occurrences
    
  teacher.total_assigned_hours += hours
  teacher.remaining_pensum = teacher.pensum - teacher.total_assigned_hours
  teacher.overtime_hours = max(0, teacher.total_assigned_hours - teacher.pensum)
```

**Data Import Considerations** (CSV format):
```csv
group_name,subject_code,teacher_email,role,assignment_scope_start,assignment_scope_end,hourly_rate_override,notes
CS101-L1,CS101,john.doe@university.edu,primary,,,50.00,
CS101-Lab-A,CS101L,jane.smith@university.edu,primary,,,45.00,
CS101-Lab-A,CS101L,bob.jones@university.edu,assistant,,,30.00,Lab support
MATH101-G1,MATH101,alice.brown@university.edu,substitute,2025-03-15,2025-04-10,55.00,Covering for Prof. White
```

---

## Flow Diagram

```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Administrator navigates to group management]
    
    %% Main Flow
    A1 --> A2[Administrator selects semester and filters groups]
    A2 --> A3[Administrator selects group]
    A3 --> A4[System displays:<br/>group details, current teachers,<br/>available teachers with workload]
    
    A4 --> A5{Available teachers found?}
    A5 -->|No| B1[System suggests: add staff or adjust filters]
    A5 -->|Yes| A6[Administrator clicks 'Assign Teacher']
    
    B1 --> C1{Administrator action}
    C1 -->|Add staff| D1[Navigate to UC-03]
    C1 -->|Adjust filters| A2
    C1 -->|Cancel| A2
    
    A6 --> A7[Administrator selects teacher from list]
    A7 --> A8[Administrator specifies:<br/>role, assignment scope, hourly rate override]
    
    A8 --> A9[System validates teacher is in institution]
    A9 -->|Valid| A10[System checks for schedule conflicts]
    A9 -->|Invalid| B2[Show error: Teacher not in institution]
    
    A10 -->|No conflict| A11[System checks pensum limit]
    A10 -->|Conflict detected| B3[Show warning: Schedule conflict with other assignments]
    
    B3 --> C2{Administrator action}
    C2 -->|View conflicts| E1[Display conflict details]
    E1 --> C2
    C2 -->|Override with justification| A11
    C2 -->|Change teacher| A7
    C2 -->|Cancel| A4
    
    A11 -->|Within limit| A12[System calculates hours for assignment]
    A11 -->|Exceeds limit| B4[Show warning: Teacher will be in overtime X hours]
    
    B4 --> C3{Administrator confirms?}
    C3 -->|Yes| A12
    C3 -->|No| A7
    
    A12 --> A13[System saves teacher assignment]
    A13 --> A14[System updates teacher workload totals]
    A14 --> A15[System displays confirmation with workload summary]
    A15 --> A16{Assign more teachers?}
    
    A16 -->|Yes, to this group| A6
    A16 -->|Yes, to other groups| A2
    A16 -->|Use bulk assign mode| F1[Select multiple groups]
    F1 --> F2[Assign same teacher to all]
    F2 --> A13
    A16 -->|No| A17([End: Teacher assigned successfully])
    
    %% Alternative Flow Returns
    B2:::alt --> A7
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    classDef warning fill:#fff3e0,stroke:#f57c00,stroke-width:1px,color:#333;
    classDef external fill:#e3f2fd,stroke:#1976d2,stroke-width:1px,color:#000;
    
    class A0,A1,A2,A3,A4,A6,A7,A8,A9,A10,A11,A12,A13,A14,A15,A17,F1,F2 main;
    class B2 alt;
    class B1,B3,B4 warning;
    class A5,A16,C1,C2,C3 decision;
    class D1,E1 external;
```

## Data Model Impact

**Models Affected**:

**Updated Model: `GroupTeacher`** (from UC-09, now fully detailed)
```python
GroupTeacher:
  - id: UUID (PK)
  - group_id: UUID (FK → Group)
  - staff_id: UUID (FK → Staff)
  - role: Enum(primary, assistant, substitute) [default: primary]
  - assignment_scope: Enum(all, date_range, specific_occurrences) [default: all]
  - assignment_start_date: Date [nullable, for date_range scope]
  - assignment_end_date: Date [nullable, for date_range scope]
  - hourly_rate_override: Decimal(10,2) [nullable, overrides staff default rate]
  - total_hours: Decimal(6,2) [calculated based on scope and occurrences]
  - justification: Text [nullable, required for conflict overrides]
  - is_active: Boolean [default: true]
  - assigned_at: Timestamp
  - assigned_by: UUID (FK → User)
  - updated_at: Timestamp
  
  Indexes:
    - (group_id, staff_id, role)
    - (staff_id, is_active)
    - (group_id, is_active)
```

**New Association: `TeacherOccurrenceAssignment`** (for specific occurrence assignments)
```python
TeacherOccurrenceAssignment:
  - id: UUID (PK)
  - group_teacher_id: UUID (FK → GroupTeacher)
  - occurrence_id: UUID (FK → ClassOccurrence)
  - is_substitute: Boolean [default: false]
  - substitute_for: UUID (FK → GroupTeacher) [nullable, original teacher being substituted]
  - created_at: Timestamp
  
  Indexes:
    - (occurrence_id, group_teacher_id) UNIQUE
    - (group_teacher_id)
```

**Updated Model: `Staff`** (add calculated fields)
```python
Staff:
  # ... existing fields from UC-03, UC-05 ...
  - total_assigned_hours: Decimal(6,2) [calculated, cached]
  - remaining_pensum: Decimal(6,2) [calculated: pensum - total_assigned_hours]
  - overtime_hours: Decimal(6,2) [calculated: max(0, total_assigned_hours - pensum)]
  - last_workload_update: Timestamp [cache invalidation tracker]
  
  Indexes:
    - (total_assigned_hours)
    - (overtime_hours) [WHERE overtime_hours > 0]
```

**New Model: `WorkloadSnapshot`** (for historical tracking and UC-11)
```python
WorkloadSnapshot:
  - id: UUID (PK)
  - staff_id: UUID (FK → Staff)
  - semester_id: UUID (FK → Semester)
  - snapshot_date: Date
  - total_assigned_hours: Decimal(6,2)
  - pensum: Decimal(6,2)
  - overtime_hours: Decimal(6,2)
  - group_count: Integer [number of groups assigned]
  - created_at: Timestamp
  
  Indexes:
    - (staff_id, semester_id, snapshot_date) UNIQUE
    - (semester_id, overtime_hours)
```

**New Model: `AssignmentConflict`** (for conflict tracking and reporting)
```python
AssignmentConflict:
  - id: UUID (PK)
  - group_teacher_id: UUID (FK → GroupTeacher)
  - conflicting_group_teacher_id: UUID (FK → GroupTeacher)
  - conflict_type: Enum(schedule_overlap, back_to_back_far_buildings, excessive_daily_hours)
  - conflict_severity: Enum(info, warning, error)
  - conflict_details: JSONB [occurrence dates, times, locations]
  - is_overridden: Boolean [default: false]
  - override_justification: Text [nullable]
  - overridden_by: UUID (FK → User) [nullable]
  - overridden_at: Timestamp [nullable]
  - created_at: Timestamp
  
  Indexes:
    - (group_teacher_id)
    - (is_overridden, conflict_severity)
```

## API Endpoint

**POST** `/api/v1/groups/{group_id}/teachers`

**Request Body**:
```json
{
  "staff_id": "uuid",
  "role": "primary",
  "assignment_scope": "all",
  "assignment_start_date": null,
  "assignment_end_date": null,
  "hourly_rate_override": 50.00,
  "justification": null
}
```

**Response** (201 Created):
```json
{
  "id": "uuid",
  "group": {
    "id": "uuid",
    "group_name": "CS101-L1",
    "subject": {
      "subject_code": "CS101",
      "subject_name": "Introduction to Programming"
    }
  },
  "teacher": {
    "id": "uuid",
    "staff_id": "uuid",
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@university.edu",
    "position": "Assistant Professor"
  },
  "role": "primary",
  "assignment_scope": "all",
  "assignment_start_date": null,
  "assignment_end_date": null,
  "hourly_rate": 50.00,
  "total_hours": 49.0,
  "workload_summary": {
    "previous_total_hours": 120.5,
    "new_total_hours": 169.5,
    "pensum": 180.0,
    "remaining_pensum": 10.5,
    "overtime_hours": 0.0,
    "is_approaching_limit": true
  },
  "conflicts": [],
  "assigned_at": "2025-01-15T12:00:00Z",
  "assigned_by": {
    "id": "uuid",
    "email": "admin@university.edu"
  }
}
```

**Response with Conflicts** (201 Created with warnings):
```json
{
  "id": "uuid",
  "group": { "...": "..." },
  "teacher": { "...": "..." },
  "role": "primary",
  "conflicts": [
    {
      "id": "uuid",
      "conflict_type": "schedule_overlap",
      "conflict_severity": "warning",
      "conflicting_assignment": {
        "group_name": "CS102-L1",
        "subject_code": "CS102",
        "schedule": "Monday 10:00-11:45"
      },
      "details": {
        "overlapping_dates": ["2025-02-17", "2025-02-24", "2025-03-03"],
        "overlap_count": 3
      },
      "is_overridden": true,
      "override_justification": "Teacher requested back-to-back classes"
    }
  ],
  "workload_summary": {
    "new_total_hours": 189.5,
    "pensum": 180.0,
    "overtime_hours": 9.5,
    "overtime_warning": "Teacher will be 9.5 hours over contracted pensum"
  }
}
```

**Error Responses**:
- `400 Bad Request` - validation errors
- `401 Unauthorized` - not logged in
- `403 Forbidden` - insufficient permissions
- `404 Not Found` - group or staff not found
- `409 Conflict` - strict conflict mode enabled and conflicts detected
- `422 Unprocessable Entity` - teacher not in institution

---

**Additional Endpoints**:

**GET** `/api/v1/groups/{group_id}/teachers`
- List all teachers assigned to group

**GET** `/api/v1/groups/{group_id}/teachers/available?date={date}`
- List available teachers with workload info and conflict checking

**DELETE** `/api/v1/groups/{group_id}/teachers/{assignment_id}`
- Remove teacher assignment (recalculates workload)

**PATCH** `/api/v1/groups/{group_id}/teachers/{assignment_id}`
- Update assignment (e.g., change role, adjust date range)

**POST** `/api/v1/teachers/bulk-assign`
- Bulk assign teacher to multiple groups
```json
{
  "staff_id": "uuid",
  "group_ids": ["uuid1", "uuid2", "uuid3"],
  "role": "primary",
  "check_conflicts": true
}
```
**Response**: Array of assignments with individual conflict reports

**GET** `/api/v1/teachers/{staff_id}/assignments?semester_id={id}`
- List all assignments for a teacher in semester

**POST** `/api/v1/assignments/check-conflicts`
- Pre-check conflicts before assignment
```json
{
  "staff_id": "uuid",
  "group_id": "uuid",
  "assignment_scope": "all"
}
```
**Response**: List of potential conflicts

**POST** `/api/v1/assignments/import`
- Bulk import assignments from CSV
- Request: multipart/form-data with CSV file
- Response: summary with conflicts and overtime warnings

**GET** `/api/v1/assignments/conflicts?severity={warning|error}&semester_id={id}`
- List all unresolved conflicts in semester

## UI Considerations

**Main Assignment Interface**:

**Layout**: Split view
- **Left panel**: Group list with filters
  - Unassigned groups highlighted
  - Group cards show: subject, schedule, current teachers count
  - Search by subject code/name
  - Filter by field of study, group type, assignment status
- **Right panel**: Assignment details
  - Group information (subject, schedule summary, total hours)
  - Current teachers list with roles
  - Available teachers list

**Teacher Selection UI**:
```
┌─────────────────────────────────────────────────────┐
│ Available Teachers                    [Search...]   │
├─────────────────────────────────────────────────────┤
│ ☑ John Doe                           👤 Primary     │
│   Assistant Professor                                │
│   📊 120.5h / 180h (66%) [+49h = 169.5h]           │
│   ✅ No conflicts                                    │
│                                                      │
│ ☐ Jane Smith                         👤 Primary     │
│   Associate Professor                                │
│   📊 180h / 180h (100%) [+49h = 229h ⚠️ OT: 49h]   │
│   ⚠️ 2 schedule conflicts (back-to-back)            │
│                                                      │
│ ☐ Bob Jones                          👥 Assistant   │
│   Teaching Assistant                                 │
│   📊 45h / 120h (37%) [+49h = 94h]                  │
│   ✅ No conflicts                                    │
└─────────────────────────────────────────────────────┘
```

**Assignment Form**:
- Role selector with radio buttons (Primary, Assistant, Substitute)
- Assignment scope:
  - Radio: "All classes" (default)
  - Radio: "Specific date range" → Date pickers appear
  - Radio: "Specific occurrences" → Calendar multi-select appears
- Hourly rate override (optional number input)
- Real-time workload preview as user types
- Conflict indicator with expandable details

**Conflict Display**:
- Expandable card for each conflict
- Color coding: 🔴 Error, 🟡 Warning, 🔵 Info
- Details: conflicting group, dates, times, locations
- "View on calendar" link (opens visual schedule)
- Override checkbox with required justification textarea

**Workload Visualization**:
- Progress bar: assigned hours vs pensum
- Color coding:
  - Green: < 80% pensum
  - Yellow: 80-100% pensum
  - Orange: 100-110% pensum (approaching overtime)
  - Red: > 110% pensum (overtime)
- Tooltip showing breakdown by group

**Bulk Assignment Mode**:
- Checkbox selection in group list
- "Assign to selected" button
- Modal showing:
  - Selected groups (with option to deselect)
  - Teacher selector
  - Role selector
  - Conflict summary for all assignments
  - "Assign All" button with confirmation

**Validation & Feedback**:
- Real-time conflict checking (debounced, 500ms)
- Workload calculation updates live
- Warning modals for:
  - Overtime (requires confirmation)
  - Schedule conflicts (show details, allow override)
  - Excessive daily hours (e.g., >8 hours in one day)
- Success notification with:
  - "View Teacher Schedule" link
  - "Assign Another" button
  - "Assign to Similar Groups" suggestion

**Mobile Responsiveness**:
- Stack layout (group list on top, details below)
- Swipe to see next/previous group
- Simplified teacher cards (tap to expand details)
- Bottom sheet for assignment form

**Accessibility**:
- Screen reader announcements for conflict detection
- Keyboard navigation for entire interface
- Focus management in modals
- High contrast mode for workload visualization
- ARIA labels for visual-only indicators

---

## Backend Unit Tests

**Models (`tests/models/test_group_teacher.py`):**
- GroupTeacher creation with valid/invalid roles
- Assignment scope validation (date ranges)
- Total hours calculation based on scope
- Hourly rate override application

**Services (`tests/services/test_assignment_service.py`):**
- `assign_teacher_to_group()` success cases
- `calculate_workload()` accuracy with multiple assignments
- `detect_conflicts()` various conflict types
- `calculate_assignment_hours()` with date range scope
- `remove_assignment()` workload recalculation
- Bulk assignment with conflict detection
- Substitute teacher assignment to specific occurrences

**Conflict Detection (`tests/services/test_conflict_detection.py`):**
- Schedule overlap detection
- Back-to-back classes in far buildings (warning)
- Excessive daily hours calculation
- Conflict severity classification
- Override validation

**API Endpoints (`tests/api/test_teacher_assignments.py`):**
- POST `/api/v1/groups/{id}/teachers` success (201)
- POST with schedule conflict (201 with warnings or 409)
- POST with pensum exceeded (201 with warning)
- POST with teacher not in institution (422)
- GET `/api/v1/groups/{id}/teachers/available` filtering
- DELETE assignment and workload update
- POST bulk assign with mixed success/failures
- POST CSV import with conflict resolution

**Edge Cases:**
- Assign teacher to group in different institution (but teacher has multi-institution access)
- Remove primary teacher when it's the only one (should prevent or warn)
- Concurrent assignments causing race conditions
- Assignment to group with no occurrences generated yet
- Workload calculation with fractional hours
- Substitute teacher for single occurrence
- Teacher assigned to overlapping groups (same time, different subjects)

## Frontend Unit Tests

**Components (`src/components/TeacherAssignment.test.tsx`):**
- Teacher list rendering with workload display
- Conflict indicator visibility based on conflicts
- Role selector state management
- Assignment scope selector (all/date_range/specific)
- Workload progress bar color coding
- Hourly rate override input validation
- Bulk selection checkbox behavior

**State Management (`src/store/assignments.test.ts`):**
- Assignment creation action
- Workload recalculation on assignment
- Conflict state updates
- Optimistic UI updates with rollback on error

**Utils (`src/utils/workload.test.ts`):**
- Workload percentage calculation
- Overtime hours calculation
- Conflict severity determination
- Hours formatting (e.g., "49.5h" vs "49h 30m")

**Services (`src/services/conflictDetection.test.ts`):**
- Frontend conflict checking (pre-API validation)
- Date range overlap detection
- Warning message generation

## E2E Tests (Playwright)

**Happy Path (`e2e/assignments/assign-teacher.spec.ts`):**
```typescript
test('admin assigns teacher to group', async ({ page }) => {
  // Login → Navigate to groups
  // Select group → Click assign teacher
  // Select teacher → Choose primary role
  // Verify workload update preview
  // Submit → Verify success message
  // Verify teacher appears in group's teacher list
});
```

**Conflict Scenarios (`e2e/assignments/conflicts.spec.ts`):**
```typescript
test('warns on schedule conflict', async ({ page }) => {
  // Assign teacher to group A (Mon 10-12)
  // Assign same teacher to group B (Mon 11-13)
  // Verify conflict warning appears
  // Enter override justification
  // Submit → Verify assignment created with override flag
});

test('warns on pensum exceeded', async ({ page }) => {
  // Assign teacher already at 180h pensum
  // Assign to new group (+50h)
  // Verify overtime warning (230h total, 50h over)
  // Confirm override → Verify assignment created
});
```

**Bulk Assignment (`e2e/assignments/bulk-assign.spec.ts`):**
```typescript
test('bulk assigns teacher to multiple groups', async ({ page }) => {
  // Select 3 groups via checkboxes
  // Click "Assign to Selected"
  // Choose teacher → Select role
  // Verify conflict summary shows 0 conflicts
  // Submit → Verify 3 assignments created
  // Verify teacher workload increased correctly
});
```

**Assignment Scope (`e2e/assignments/date-range.spec.ts`):**
```typescript
test('assigns substitute for specific date range', async ({ page }) => {
  // Select group → Assign teacher
  // Select "Substitute" role
  // Choose "Specific date range" scope
  // Pick start: 2025-03-15, end: 2025-04-10
  // Verify hours calculation shows reduced hours
  // Submit → Verify assignment with date range
});
```

**CSV Import (`e2e/assignments/import.spec.ts`):**
```typescript
test('imports teacher assignments from CSV', async ({ page }) => {
  // Upload CSV with 5 assignments
  // Verify preview shows all 5
  // 2 have conflicts → Verify warnings displayed
  // Submit → Verify success count: 5 assigned, 2 with overrides
  // Check teacher workloads updated
});
```

**Validation (`e2e/assignments/validation.spec.ts`):**
```typescript
test('prevents assignment to teacher not in institution', async ({ page }) => {
  // Select teacher from different institution
  // Submit → Verify error message
  // Verify assignment not created
});

test('requires justification for conflict override', async ({ page }) => {
  // Assign teacher with conflict
  // Check override box without entering justification
  // Submit → Verify validation error
  // Enter justification → Submit succeeds
});
```

---

## TODOs & Next Steps

1. **Immediate (for UC-11, UC-13, UC-14)**:
   - Define workload calculation caching strategy
   - Specify real-time workload update mechanism
   - Historical assignment tracking for hour register

2. **Conflict Resolution**:
   - Define building/location data model (for far building detection)
   - Implement travel time calculation between buildings
   - Configurable conflict rules (e.g., minimum break between classes)
   - Conflict notification system (email teachers when conflicts arise)

3. **Advanced Features**:
   - Teacher availability/preferences table (prefer morning slots, avoid Fridays, etc.)
   - "Suggest optimal teacher" algorithm based on:
     - Workload balance
     - Expertise match (subject ↔ teacher specialization)
     - Minimized conflicts
     - Teacher preferences
   - Automatic conflict resolution suggestions
   - Teacher swap functionality (swap assignments between two teachers)

4. **Workload Management**:
   - Workload equalization algorithm (UC-12 foundation)
   - Multi-semester workload planning
   - Workload templates (standard loads for different positions)
   - Overtime approval workflow

5. **CSV Import Enhancement**:
   - Match teachers by email, staff ID, or name
   - Conflict resolution modes:
     - Skip conflicting assignments
     - Override all conflicts
     - Prompt for each conflict
   - Dry-run mode (preview without committing)

6. **Performance Optimization**:
   - Cache workload calculations (invalidate on assignment changes)
   - Optimize conflict detection queries (use database indexes)
   - Lazy load teacher lists (pagination, virtual scrolling)
   - Background job for bulk assignment processing

7. **Substitute Teacher Management**:
   - Quick substitute assignment from mobile (emergency scenarios)
   - Substitute history tracking
   - Automatic substitute suggestions based on:
     - Subject expertise
     - Availability
     - Location proximity

8. **Integration with UC-12 (Optimization)**:
   - Define optimization objective function
   - Constraints for optimizer (must-have vs nice-to-have)
   - Assignment locking (prevent optimizer from changing certain assignments)

---

**Related Use Cases**:
- ← Depends on: UC-02 (Institution), UC-03 (Staff), UC-04 (Semester), UC-05 (Position/Pensum), UC-08 (Subject), UC-09 (Group)
- → Enables: UC-11 (Workload Dashboard), UC-12 (Optimize Assignments), UC-13 (Teacher Schedule), UC-14 (Hour Register)
- → Affects: All teacher-facing UCs (schedule visibility, hour tracking)