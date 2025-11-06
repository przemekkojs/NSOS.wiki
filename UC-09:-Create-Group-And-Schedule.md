# UC-09: Create Group & Define Schedule

**Actor**: Administrator

**Preconditions**: 
- Administrator is logged in
- At least one institution exists in the system
- At least one semester exists in the system
- At least one subject (course) exists in the system (UC-08)
- At least one room/location is available (can be "TBD" initially)
- Administrator has permission to manage groups and schedules

**Main Flow**:
1. Administrator navigates to group management page
2. Administrator selects target institution and semester
3. Administrator selects subject to create group for
4. Administrator clicks "Create Group"
5. Administrator provides:
   - group_name (e.g., "CS101-L1", "Group A")
   - group_type (matches subject_type: lecture, lab, seminar, etc.)
   - max_students (capacity limit)
   - language (Polish, English, etc.)
6. Administrator defines schedule using recurrence rules:
   - start_date (first occurrence)
   - end_date (last possible occurrence, typically semester end)
   - recurrence_rule (RRule format: weekly pattern, specific days)
   - time_slot (start_time, end_time, duration in minutes)
   - location/room (can be "TBD" or specific room)
7. Administrator optionally adds exceptions:
   - cancelled_dates (specific dates when class is cancelled)
   - rescheduled_dates (date changes with new time/location)
   - additional_dates (extra classes outside regular pattern)
8. System validates:
   - Date range is within semester bounds
   - Time slots don't conflict with room bookings (if room specified)
   - Max students is positive integer
   - Recurrence rule is valid
9. System generates class occurrences based on RRule
10. System excludes semester holidays and custom holidays
11. System calculates total contact hours for the group
12. System saves group and schedule to database
13. System displays confirmation with generated class dates preview

**Postconditions**:
- Group is created and associated with subject
- Schedule is generated with all class occurrences
- Group appears in schedule views and is available for teacher assignment (UC-10)
- Group is available for student enrollment (UC-16)
- Class occurrences are calculated and stored

**Alternative Flows**:
- 6a: Administrator uses "Quick Schedule" template → System prefills common patterns (e.g., "Every Monday 10:00-12:00")
- 7a: No exceptions needed → Administrator skips exception definition
- 8a: Room booking conflict detected → System shows conflicting bookings and suggests alternative rooms/times
- 8b: Date range exceeds semester bounds → Show error "Schedule must be within semester period"
- 8c: Invalid RRule format → Show error "Invalid recurrence pattern"
- 10a: Generated schedule has too few/many classes → Administrator adjusts RRule or adds exceptions
- 13a: Administrator wants to clone this group → System offers "Duplicate Group" with modified parameters

**Exceptions**:
- `DateOutsideSemesterBoundsError` - schedule dates invalid
- `InvalidRecurrenceRuleError` - RRule format incorrect
- `RoomBookingConflictError` - time slot already occupied
- `InvalidTimeSlotError` - start time after end time
- `SubjectNotFoundError` - selected subject doesn't exist
- `MaxStudentsInvalidError` - capacity ≤0
- `InsufficientPermissionsError` - user lacks group management rights
- `ScheduleGenerationError` - failed to generate occurrences from RRule

**Business Rules**:
- Group name should be unique within subject and semester (suggested, not enforced)
- Max students should align with room capacity (warning if exceeded)
- Minimum class duration: 45 minutes (one academic hour)
- Maximum class duration: 240 minutes (4 academic hours)
- RRule must generate at least one occurrence within semester
- Total contact hours for group should approximately match subject's hours_per_week × semester weeks
- Holidays (national and custom) automatically exclude class occurrences
- Room booking conflicts only checked for specified rooms (not "TBD")
- Multiple groups can exist for same subject (different times, teachers, or languages)
- Class occurrences can be modified after creation (substitutions, cancellations)

**RRule Implementation Details**:
- Uses RFC 5545 standard (iCalendar Recurrence Rule)
- Common patterns:
  - Weekly on specific days: `FREQ=WEEKLY;BYDAY=MO,WE,FR`
  - Every other week: `FREQ=WEEKLY;INTERVAL=2;BYDAY=TU`
  - First Monday of month: `FREQ=MONTHLY;BYDAY=1MO`
- Python implementation: `python-dateutil` library with `rrule`
- System stores: RRule string + generated occurrence cache
- Regeneration triggered when: holidays added, RRule modified, exceptions added

**Data Import Considerations** (CSV format):
```csv
subject_code,group_name,group_type,max_students,language,start_date,end_date,rrule,start_time,end_time,room,cancelled_dates,additional_dates
CS101,L1,lecture,120,EN,2025-02-17,2025-06-15,"FREQ=WEEKLY;BYDAY=MO,WE",10:00,11:45,A101,"2025-03-15;2025-04-20",
CS101L,Lab-A,lab,30,EN,2025-02-18,2025-06-15,"FREQ=WEEKLY;BYDAY=TU",14:00,15:45,CompLab-1,,2025-05-10 14:00-15:45 CompLab-1
MATH101,G1,lecture,90,PL,2025-02-17,2025-06-15,"FREQ=WEEKLY;BYDAY=TU,TH",08:00,09:45,B205,"2025-04-01",
```

---

## Flow Diagram

```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Administrator navigates to group management]
    
    %% Main Flow
    A1 --> A2[Administrator selects institution, semester, and subject]
    A2 --> A3[Administrator clicks 'Create Group']
    A3 --> A4[Administrator provides group details:<br/>name, type, max students, language]
    
    A4 --> A5[Administrator defines schedule:<br/>dates, RRule, time slot, location]
    A5 --> A6{Add exceptions?}
    
    A6 -->|Yes| A7[Administrator adds:<br/>cancelled/rescheduled/additional dates]
    A6 -->|No| A8
    A7 --> A8[System validates date range]
    
    A8 -->|Within semester| A9[System validates RRule format]
    A8 -->|Outside bounds| B1[Show error: Dates must be within semester]
    
    A9 -->|Valid| A10[System validates time slot]
    A9 -->|Invalid| B2[Show error: Invalid recurrence pattern]
    
    A10 -->|Valid| A11[System checks room availability]
    A10 -->|Invalid| B3[Show error: Invalid time slot]
    
    A11 -->|Available/TBD| A12[System generates class occurrences from RRule]
    A11 -->|Conflict| B4[Show conflict warning + suggest alternatives]
    
    B4 --> C1{Administrator action}
    C1 -->|Change room/time| A5
    C1 -->|Proceed anyway| A12
    C1 -->|Cancel| A2
    
    A12 --> A13[System excludes holidays from occurrences]
    A13 --> A14[System applies exceptions]
    A14 --> A15[System calculates total contact hours]
    A15 --> A16{Hours match expected?}
    
    A16 -->|Close match| A17[System saves group and schedule]
    A16 -->|Mismatch| B5[Show warning: Hours don't match subject hours_per_week]
    
    B5 --> C2{Administrator action}
    C2 -->|Adjust schedule| A5
    C2 -->|Proceed anyway| A17
    
    A17 --> A18[System displays confirmation with class dates preview]
    A18 --> A19{Create another group?}
    
    A19 -->|Yes| A3
    A19 -->|Duplicate this| A20[System clones group with modifications]
    A20 --> A3
    A19 -->|No| A21([End: Group created successfully])
    
    %% Alternative Flow Returns
    B1:::alt --> A5
    B2:::alt --> A5
    B3:::alt --> A5
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    classDef warning fill:#fff3e0,stroke:#f57c00,stroke-width:1px,color:#333;
    
    class A0,A1,A2,A3,A4,A5,A7,A8,A9,A10,A11,A12,A13,A14,A15,A17,A18,A20,A21 main;
    class B1,B2,B3 alt;
    class B4,B5 warning;
    class A6,A16,A19,C1,C2 decision;
```

## Data Model Impact

**Models Affected**:

**New/Primary Model: `Group`**
```
Group:
  - id: UUID (PK)
  - subject_id: UUID (FK → Subject)
  - semester_id: UUID (FK → Semester)
  - group_name: String(100)
  - group_type: Enum(lecture, lab, seminar, project, workshop, exam)
  - max_students: Integer [positive]
  - current_enrollment: Integer [default: 0, calculated]
  - language: String(10) [ISO 639-1 code: PL, EN, DE, etc.]
  - is_active: Boolean [default: true]
  - created_at: Timestamp
  - updated_at: Timestamp
  - created_by: UUID (FK → User)
  
  Indexes:
    - (subject_id, semester_id, group_name)
    - (semester_id, group_type)
    - (is_active)
```

**New Model: `Schedule`**
```
Schedule:
  - id: UUID (PK)
  - group_id: UUID (FK → Group)
  - start_date: Date
  - end_date: Date
  - recurrence_rule: Text [RFC 5545 RRule format]
  - start_time: Time
  - end_time: Time
  - duration_minutes: Integer [calculated]
  - room_id: UUID (FK → Room) [nullable, can be TBD]
  - room_name: String(100) [denormalized for display, nullable]
  - created_at: Timestamp
  - updated_at: Timestamp
  
  Indexes:
    - (group_id)
    - (room_id, start_date, end_date)
```

**New Model: `ClassOccurrence`** (generated from Schedule + RRule)
```python
ClassOccurrence:
  - id: UUID (PK)
  - schedule_id: UUID (FK → Schedule)
  - group_id: UUID (FK → Group) [denormalized for performance]
  - occurrence_date: Date
  - start_time: Time
  - end_time: Time
  - room_id: UUID (FK → Room) [nullable]
  - status: Enum(scheduled, cancelled, rescheduled, completed, in_progress)
  - actual_start_time: Time [nullable, for attendance tracking]
  - actual_end_time: Time [nullable, for attendance tracking]
  - notes: Text [nullable, for cancellation reasons, etc.]
  - created_at: Timestamp
  - updated_at: Timestamp
  
  Indexes:
    - (group_id, occurrence_date)
    - (schedule_id, occurrence_date) UNIQUE
    - (occurrence_date, start_time, room_id) [for conflict detection]
    - (status)
```

**New Model: `ScheduleException`**
```python
ScheduleException:
  - id: UUID (PK)
  - schedule_id: UUID (FK → Schedule)
  - exception_type: Enum(cancellation, reschedule, additional)
  - original_date: Date
  - exception_date: Date [nullable for cancellations, required for reschedule/additional]
  - new_start_time: Time [nullable, for rescheduled classes]
  - new_end_time: Time [nullable, for rescheduled classes]
  - new_room_id: UUID (FK → Room) [nullable]
  - reason: Text [nullable]
  - created_at: Timestamp
  - created_by: UUID (FK → User)
  
  Indexes:
    - (schedule_id, original_date)
    - (schedule_id, exception_type)
```

**New Model: `Room`** (referenced but not detailed in previous UCs)
```python
Room:
  - id: UUID (PK)
  - institution_id: UUID (FK → Institution)
  - room_code: String(50) [e.g., "A101", "CompLab-1"]
  - room_name: String(200) [e.g., "Computer Laboratory 1"]
  - building: String(100) [nullable]
  - floor: Integer [nullable]
  - capacity: Integer
  - room_type: Enum(lecture_hall, laboratory, seminar_room, computer_lab, workshop, outdoor, virtual)
  - equipment: JSONB [nullable, list of available equipment]
  - is_available: Boolean [default: true]
  - created_at: Timestamp
  
  Indexes:
    - (institution_id, room_code) UNIQUE
    - (room_type, capacity)
```

**Association Table: `GroupTeacher`** (M2M, for UC-10)
```python
GroupTeacher:
  - id: UUID (PK)
  - group_id: UUID (FK → Group)
  - staff_id: UUID (FK → Staff)
  - role: Enum(primary, assistant, substitute) [default: primary]
  - assigned_at: Timestamp
  - assigned_by: UUID (FK → User)
  
  Indexes:
    - (group_id, staff_id) UNIQUE
    - (staff_id, group_id)
```

## API Endpoint

**POST** `/api/v1/groups`

**Request Body**:
```json
{
  "subject_id": "uuid",
  "semester_id": "uuid",
  "group_name": "CS101-L1",
  "group_type": "lecture",
  "max_students": 120,
  "language": "EN",
  "schedule": {
    "start_date": "2025-02-17",
    "end_date": "2025-06-15",
    "recurrence_rule": "FREQ=WEEKLY;BYDAY=MO,WE",
    "start_time": "10:00:00",
    "end_time": "11:45:00",
    "room_id": "uuid-or-null",
    "room_name": "A101"
  },
  "exceptions": [
    {
      "exception_type": "cancellation",
      "original_date": "2025-03-15",
      "reason": "National holiday"
    },
    {
      "exception_type": "reschedule",
      "original_date": "2025-04-20",
      "exception_date": "2025-04-21",
      "new_start_time": "14:00:00",
      "new_end_time": "15:45:00",
      "new_room_id": "uuid",
      "reason": "Room maintenance"
    },
    {
      "exception_type": "additional",
      "exception_date": "2025-05-10",
      "new_start_time": "10:00:00",
      "new_end_time": "11:45:00",
      "new_room_id": "uuid",
      "reason": "Make-up class"
    }
  ]
}
```

**Response** (201 Created):
```json
{
  "id": "uuid",
  "subject": {
    "id": "uuid",
    "subject_code": "CS101",
    "subject_name": "Introduction to Programming",
    "hours_per_week": 4.0
  },
  "semester": {
    "id": "uuid",
    "name": "Spring 2025",
    "start_date": "2025-02-15",
    "end_date": "2025-06-30"
  },
  "group_name": "CS101-L1",
  "group_type": "lecture",
  "max_students": 120,
  "current_enrollment": 0,
  "language": "EN",
  "schedule": {
    "id": "uuid",
    "start_date": "2025-02-17",
    "end_date": "2025-06-15",
    "recurrence_rule": "FREQ=WEEKLY;BYDAY=MO,WE",
    "start_time": "10:00:00",
    "end_time": "11:45:00",
    "duration_minutes": 105,
    "room": {
      "id": "uuid",
      "room_code": "A101",
      "room_name": "Lecture Hall A101",
      "capacity": 150
    }
  },
  "class_occurrences_count": 28,
  "class_occurrences_preview": [
    {
      "occurrence_date": "2025-02-17",
      "start_time": "10:00:00",
      "end_time": "11:45:00",
      "status": "scheduled"
    },
    {
      "occurrence_date": "2025-02-19",
      "start_time": "10:00:00",
      "end_time": "11:45:00",
      "status": "scheduled"
    }
  ],
  "total_contact_hours": 49.0,
  "expected_contact_hours": 48.0,
  "hours_match_warning": false,
  "exceptions_count": 3,
  "created_at": "2025-01-15T11:00:00Z",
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
- `404 Not Found` - subject/semester/room not found
- `409 Conflict` - room booking conflict (if strict mode enabled)
- `422 Unprocessable Entity` - invalid RRule or date range

---

**Additional Endpoints**:

**GET** `/api/v1/groups?subject_id={id}&semester_id={id}&group_type={type}`
- List all groups with filters

**GET** `/api/v1/groups/{id}`
- Get specific group with full schedule details

**GET** `/api/v1/groups/{id}/occurrences?start_date={date}&end_date={date}`
- Get class occurrences for a date range

**PUT** `/api/v1/groups/{id}`
- Update group details (regenerates occurrences if schedule changed)

**DELETE** `/api/v1/groups/{id}`
- Delete group (only if no enrollments or teacher assignments)

**POST** `/api/v1/groups/{id}/clone`
- Clone group with modifications (e.g., different time, teacher, or semester)

**POST** `/api/v1/groups/import`
- Bulk import groups from CSV
- Request: multipart/form-data with CSV file
- Response: summary of imported/failed records

**PATCH** `/api/v1/occurrences/{id}`
- Modify individual class occurrence (cancel, reschedule)

**POST** `/api/v1/groups/{id}/regenerate-occurrences`
- Force regenerate all occurrences (useful after holiday changes)

**GET** `/api/v1/rooms/availability`
- Check room availability for given time slots (conflict detection)
- Query params: `date`, `start_time`, `end_time`, `room_id` (optional)

## UI Considerations

**Form Layout** (Multi-step wizard):

**Step 1: Group Details**
- Subject selection (dropdown with search)
- Group name (auto-suggest based on subject code + counter)
- Group type (dropdown, auto-filled from subject type)
- Max students (number input with room capacity hint)
- Language (dropdown with flag icons)

**Step 2: Schedule Definition**
- Visual calendar picker for date range
- Semester bounds displayed prominently
- RRule builder with visual interface:
  - Frequency selector (weekly/biweekly/monthly)
  - Day selector (checkboxes with day abbreviations)
  - Visual preview of selected pattern
  - "Quick templates" buttons (common patterns)
- Time picker (start & end with duration auto-calculation)
- Room selector with:
  - Search/filter by building, type, capacity
  - Room availability indicator (real-time)
  - "TBD" option prominent
  - Suggested rooms based on group type and capacity

**Step 3: Exceptions (Optional)**
- Calendar view showing generated occurrences
- Click on date to add exception:
  - Cancel class
  - Reschedule to different date/time
  - Add additional class
- Holidays automatically highlighted (greyed out)
- List view of all exceptions with edit/delete

**Step 4: Review & Confirm**
- Summary of all settings
- Full occurrence list (paginated/scrollable)
- Total hours calculation with expected hours comparison
- Warning if mismatch > 10%
- Conflict warnings if any

**RRule Builder Interface**:
```
┌─────────────────────────────────────────────┐
│ Repeat pattern:                             │
│ ○ Weekly  ○ Every 2 weeks  ○ Monthly       │
│                                             │
│ On these days:                              │
│ [Mon] [Tue] [Wed] [Thu] [Fri] [Sat] [Sun] │
│   ✓           ✓                             │
│                                             │
│ Preview: Every Monday and Wednesday         │
│                                             │
│ Quick templates:                            │
│ [MWF] [TuTh] [Mon only] [Custom]           │
└─────────────────────────────────────────────┘
```

**Calendar View Features**:
- Mini calendar showing all occurrences
- Color coding: scheduled (green), cancelled (red), rescheduled (orange)
- Hover tooltip showing time and room
- Click to edit individual occurrence
- Export to iCal format

**Validation & Feedback**:
- Real-time room conflict checking (debounced)
- Duration calculation (auto-update when times change)
- Occurrence count display (updates live as RRule changes)
- Warning if total hours significantly differ from subject hours_per_week
- Success notification with "View Schedule" and "Assign Teachers" quick actions

**Bulk Import UI**:
- CSV template download with example data
- Drag-and-drop upload area
- Preview table with validation status per row
- RRule syntax helper/validator
- Progress bar during import
- Detailed error report with line numbers
- Option to skip errors and import valid rows

**Mobile Responsiveness**:
- Wizard steps converted to accordion on mobile
- Touch-friendly day selector (larger tap targets)
- Simplified RRule builder (use native controls)
- Calendar view switches to list view on small screens

**Accessibility**:
- Keyboard navigation for entire wizard
- Screen reader announcements for dynamic updates
- Clear focus indicators
- ARIA labels for visual-only controls (calendar, day selector)
- Skip to step navigation

---

## RRule Examples & Validation

**Common Patterns**:
```python
# Every Monday and Wednesday
"FREQ=WEEKLY;BYDAY=MO,WE"

# Every Tuesday, every 2 weeks
"FREQ=WEEKLY;INTERVAL=2;BYDAY=TU"

# Every weekday (Mon-Fri)
"FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR"

# First Monday of each month
"FREQ=MONTHLY;BYDAY=1MO"

# Every Monday and Wednesday until specific date
"FREQ=WEEKLY;BYDAY=MO,WE;UNTIL=20250615T000000Z"

# Every Monday, 15 occurrences total
"FREQ=WEEKLY;BYDAY=MO;COUNT=15"
```

**Validation Rules**:
- Must include `FREQ` component
- `BYDAY` required for weekly patterns
- `UNTIL` date must not exceed semester end_date
- `COUNT` should generate at least 1 occurrence
- Cannot use both `UNTIL` and `COUNT`
- System ignores `DTSTART` in RRule (uses schedule.start_date instead)

**Occurrence Generation Algorithm**:
```python
from dateutil.rrule import rrulestr
from datetime import datetime, time

def generate_occurrences(schedule, semester, holidays, exceptions):
    """
    Generate ClassOccurrence records from Schedule
    """
    # Parse RRule
    rrule = rrulestr(
        schedule.recurrence_rule,
        dtstart=datetime.combine(schedule.start_date, time.min)
    )
    
    # Generate all dates
    dates = list(rrule.between(
        datetime.combine(schedule.start_date, time.min),
        datetime.combine(schedule.end_date, time.max),
        inc=True
    ))
    
    # Filter out holidays
    holiday_dates = {h.date for h in holidays}
    dates = [d for d in dates if d.date() not in holiday_dates]
    
    # Apply exceptions
    cancellations = {e.original_date for e in exceptions if e.exception_type == 'cancellation'}
    dates = [d for d in dates if d.date() not in cancellations]
    
    # Create occurrences
    occurrences = []
    for d in dates:
        occurrence = ClassOccurrence(
            schedule_id=schedule.id,
            group_id=schedule.group_id,
            occurrence_date=d.date(),
            start_time=schedule.start_time,
            end_time=schedule.end_time,
            room_id=schedule.room_id,
            status='scheduled'
        )
        occurrences.append(occurrence)
    
    # Add rescheduled occurrences
    for exception in exceptions:
        if exception.exception_type == 'reschedule':
            # Update existing occurrence or create new one
            ...
    
    # Add additional occurrences
    for exception in exceptions:
        if exception.exception_type == 'additional':
            occurrence = ClassOccurrence(...)
            occurrences.append(occurrence)
    
    return occurrences
```

---

## TODOs & Next Steps

1. **Immediate (for UC-10)**:
   - Define how teacher assignments relate to specific occurrences vs entire group
   - Specify substitute teacher mechanism

2. **Room Management**:
   - Create UC for room CRUD operations (or add to admin panel)
   - Implement room equipment matching (e.g., computer labs for programming courses)
   - Virtual room support (for online/hybrid classes)

3. **Conflict Detection**:
   - Implement sophisticated conflict detection:
     - Room double-booking
     - Teacher schedule conflicts (when implementing UC-10)
     - Student schedule conflicts (when students enroll)
   - Configurable conflict resolution (strict vs. warning mode)

4. **Schedule Optimization**:
   - Algorithm to suggest optimal time slots based on:
     - Room availability
     - Teacher availability
     - Student preference data
   - "Auto-schedule" feature for bulk group creation

5. **CSV Import Implementation**:
   - RRule validation and parsing from CSV
   - Batch conflict detection
   - Transaction management (all-or-nothing vs. partial import)
   - Import preview with conflict warnings

6. **Performance Optimization**:
   - Occurrence generation can be expensive for long semesters
   - Consider caching generated occurrences
   - Implement lazy regeneration (only when needed)
   - Database indexing for occurrence queries

7. **Future Enhancements**:
   - Recurring substitutions (teacher X always substitutes teacher Y on Fridays)
   - Room change notifications (notify enrolled students)
   - Integration with calendar apps (Google Calendar, Outlook)
   - Automatic rescheduling suggestions when class cancelled
   - Attendance tracking per occurrence
   - Class recording/material upload per occurrence
   - Student feedback per occurrence

8. **Hybrid/Online Classes**:
   - Support for hybrid format (some students in-room, some online)
   - Virtual meeting room links per occurrence
   - Recording availability flags

---

**Related Use Cases**:
- ← Depends on: UC-02 (Institution), UC-04 (Semester), UC-06 (Holidays), UC-08 (Subject)
- → Enables: UC-10 (Assign Teachers), UC-13 (Teacher Schedule), UC-16 (Student Enrollment), UC-17 (Course Schedule)
- → Affects: UC-11 (Teacher Workload - hours calculation), UC-14 (Hour Register)