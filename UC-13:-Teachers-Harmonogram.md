# UC-13: Teacher Views Personal Schedule

**Actor**: Teacher (Staff Member)

**Preconditions**: 
- Teacher is logged in
- Teacher has staff account in at least one institution (UC-03)
- Teacher has been assigned to at least one group (UC-10)
- Teacher has permission to view their own schedule

**Main Flow**:
1. Teacher logs into system
2. System automatically displays teacher's current semester schedule (dashboard view)
3. System displays schedule in multiple view formats:
   - Weekly calendar view (default)
   - Daily agenda view
   - Monthly overview
   - List view (chronological)
4. For each class occurrence, system displays:
   - Subject name and code
   - Group name
   - Time (start and end)
   - Room/location
   - Duration
   - Role (primary, assistant, substitute)
   - Student enrollment count / max capacity
5. Teacher can interact with schedule:
   - Switch between view formats
   - Navigate to different weeks/days/months
   - Filter by institution (if multi-institution teacher)
   - Filter by role (primary only, all roles, etc.)
   - Search for specific group or subject
6. Teacher clicks on class occurrence to view details:
   - Full subject information
   - Student list (if available/permitted)
   - Class materials/notes (if integrated)
   - Location details (building, floor, directions)
   - Conflicts or warnings (if any)
7. Teacher can perform actions:
   - Export schedule to calendar format (iCal, Google Calendar)
   - Print schedule (PDF)
   - Set schedule preferences for notifications
   - Request substitution (if permitted)
   - Add personal notes to classes
8. System displays schedule statistics sidebar:
   - Total hours this week/month
   - Classes today
   - Next upcoming class (countdown)
   - Workload percentage
   - Upcoming conflicts or warnings

**Postconditions**:
- Teacher has clear visibility of their teaching schedule
- Schedule is displayed in teacher's preferred format
- Teacher can access schedule from any device
- No data modifications (read-only view with minor annotation capabilities)

**Alternative Flows**:
- 2a: Teacher has no assignments → Display empty schedule with message "No classes assigned yet"
- 3a: Teacher prefers specific default view → System remembers preference for future sessions
- 5a: Teacher is multi-institution → Schedule shows all institutions with color coding or filtering
- 6a: Class is cancelled or rescheduled → Display with visual indicator (strikethrough, different color)
- 7a: Teacher exports schedule → System generates file with selected date range and filters
- 7b: Teacher requests substitution → Navigate to substitution request form (if feature enabled)
- 8a: Teacher has schedule conflicts → Conflicts prominently displayed with resolution options

**Exceptions**:
- `NoAssignmentsFoundError` - teacher has no current assignments
- `SemesterNotActiveError` - no active semester for institution
- `InsufficientPermissionsError` - user account not authorized as teacher
- `ExportFailedError` - calendar export generation failed
- `DataSyncError` - schedule data temporarily unavailable

**Business Rules**:
- Teachers can only view their own schedule (not other teachers')
- Schedule shows only active assignments (not historical unless explicitly requested)
- Cancelled classes remain visible but marked as cancelled
- Rescheduled classes show both original and new time with indicator
- Substitute assignments clearly marked with original teacher info
- Schedule updates in real-time when assignments change (within cache refresh interval)
- Multi-institution teachers see combined schedule across all institutions
- Teachers cannot modify assignments (read-only except personal notes)
- Schedule respects teacher's timezone preference
- Past classes can be viewed for reference (historical mode)
- Conflicts are highlighted automatically
- Back-to-back classes in different buildings show travel time warnings
- Schedule syncs with mobile apps (if available)
- iCal export includes all future occurrences within selected range
- Personal notes are private (not visible to admins or students)

**Schedule Display Rules**:
- **Color coding**:
  - Green: Primary teacher role
  - Blue: Assistant teacher role
  - Yellow: Substitute teacher role
  - Red: Cancelled classes
  - Orange: Conflicts/warnings
- **Time display**: Use teacher's preferred time format (12h/24h)
- **Duration**: Show in hours and minutes (e.g., "1h 45m")
- **Travel time**: Calculate between consecutive classes if in different buildings
- **Conflicts**: Highlight overlapping time slots or physically impossible schedules

**Mobile App Considerations**:
- Push notifications for:
  - Upcoming class (30 min before, configurable)
  - Schedule changes (immediate)
  - Substitution requests (immediate)
  - Room changes (immediate)
- Offline mode: Cache schedule for offline viewing
- Quick actions: Mark attendance, view student list, navigate to room
- Widget: Show today's schedule on device home screen

---

## Flow Diagram

```mermaid
flowchart TD
    %% Start
    A0([Start: Teacher Login]) --> A1[Teacher logs into system]
    
    %% Main Flow
    A1 --> A2[System loads teacher's current semester schedule]
    A2 --> A3{Has assignments?}
    
    A3 -->|No| B1[Display empty schedule:<br/>'No classes assigned yet']
    B1 --> C1[Show contact admin message]
    C1 --> A14
    
    A3 -->|Yes| A4[System displays schedule in default view format]
    A4 --> A5[Display schedule statistics sidebar]
    
    A5 --> A6{Teacher interaction}
    
    A6 -->|Switch view| A7[Change to: weekly/daily/monthly/list view]
    A7 --> A8[Reload schedule in new format]
    A8 --> A6
    
    A6 -->|Navigate date| A9[Move to different week/day/month]
    A9 --> A8
    
    A6 -->|Filter| A10[Apply filters: institution/role/subject]
    A10 --> A8
    
    A6 -->|Search| A11[Search for specific group/subject]
    A11 --> A8
    
    A6 -->|Click class| A12[Display class occurrence details]
    A12 --> A13[Show: subject info, students, location, materials]
    
    A13 --> A14{Teacher action from details}
    
    A14 -->|View location| E1[Display room details and directions]
    E1 --> A6
    
    A14 -->|View students| E2[Display enrolled student list]
    E2 --> A6
    
    A14 -->|Add note| E3[Teacher adds personal note to class]
    E3 --> E4[Save note privately]
    E4 --> A6
    
    A14 -->|Request substitution| E5[Navigate to substitution request form]
    E5 --> A6
    
    A14 -->|Back to schedule| A6
    
    A6 -->|Export schedule| A15[Select export format and date range]
    A15 --> A16{Export format}
    
    A16 -->|iCal| A17[Generate iCal file with occurrences]
    A16 -->|Google Calendar| A18[Generate Google Calendar link]
    A16 -->|PDF| A19[Generate printable PDF schedule]
    
    A17 --> A20[Download file]
    A18 --> A20
    A19 --> A20
    A20 --> A6
    
    A6 -->|Set preferences| A21[Configure: default view, notifications, timezone]
    A21 --> A22[Save teacher preferences]
    A22 --> A6
    
    A6 -->|View conflicts| A23[Display conflict details and warnings]
    A23 --> A24{Conflict resolution}
    A24 -->|Contact admin| E6[Open support/contact form]
    A24 -->|Acknowledge| A6
    
    A6 -->|Historical view| A25[Switch to past semesters]
    A25 --> A26[Load historical schedule]
    A26 --> A6
    
    A6 -->|Logout/Exit| A27([End: Schedule viewed])
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    classDef external fill:#e3f2fd,stroke:#1976d2,stroke-width:1px,color:#000;
    classDef info fill:#fff3e0,stroke:#f57c00,stroke-width:1px,color:#333;
    
    class A0,A1,A2,A4,A5,A7,A8,A9,A10,A11,A12,A13,A15,A17,A18,A19,A20,A21,A22,A25,A26,A27 main;
    class B1,C1 info;
    class A3,A6,A14,A16,A24 decision;
    class E1,E2,E3,E4,E5,E6 external;
    class A23 alt;
```

## Data Model Impact

**Models Affected**:

**New Model: `TeacherSchedulePreference`**
```python
TeacherSchedulePreference:
  - id: UUID (PK)
  - staff_id: UUID (FK → Staff)
  - default_view: Enum(weekly, daily, monthly, list) [default: weekly]
  - default_timezone: String(50) [IANA timezone, e.g., 'Europe/Warsaw']
  - time_format: Enum(12h, 24h) [default: 24h]
  - notification_class_reminder: Boolean [default: true]
  - notification_reminder_minutes: Integer [default: 30]
  - notification_schedule_changes: Boolean [default: true]
  - notification_substitution_requests: Boolean [default: true]
  - show_student_count: Boolean [default: true]
  - show_workload_stats: Boolean [default: true]
  - calendar_color_scheme: String(20) [e.g., 'role_based', 'subject_based']
  - created_at: Timestamp
  - updated_at: Timestamp
  
  Indexes:
    - (staff_id) UNIQUE
```

**New Model: `ClassNote`** (teacher's private notes)
```python
ClassNote:
  - id: UUID (PK)
  - occurrence_id: UUID (FK → ClassOccurrence)
  - staff_id: UUID (FK → Staff)
  - note_content: Text
  - is_private: Boolean [default: true, always true for teacher notes]
  - created_at: Timestamp
  - updated_at: Timestamp
  
  Indexes:
    - (occurrence_id, staff_id) UNIQUE
    - (staff_id, created_at)
```

**New Model: `SubstitutionRequest`** (if feature enabled)
```python
SubstitutionRequest:
  - id: UUID (PK)
  - occurrence_id: UUID (FK → ClassOccurrence)
  - requesting_staff_id: UUID (FK → Staff)
  - substitute_staff_id: UUID (FK → Staff) [nullable, can be TBD]
  - request_reason: Text
  - request_status: Enum(pending, approved, rejected, cancelled)
  - requested_at: Timestamp
  - reviewed_by: UUID (FK → User) [nullable]
  - reviewed_at: Timestamp [nullable]
  - review_notes: Text [nullable]
  
  Indexes:
    - (occurrence_id, requesting_staff_id)
    - (request_status, requested_at)
    - (substitute_staff_id, request_status)
```

**New Model: `ScheduleExport`** (track export history)
```python
ScheduleExport:
  - id: UUID (PK)
  - staff_id: UUID (FK → Staff)
  - export_format: Enum(ical, google_calendar, pdf)
  - date_range_start: Date
  - date_range_end: Date
  - filters_applied: JSONB [institutions, roles, etc.]
  - file_path: String(500) [nullable, for PDF]
  - export_token: String(100) [nullable, for calendar subscriptions]
  - created_at: Timestamp
  - expires_at: Timestamp [nullable, for subscription links]
  
  Indexes:
    - (staff_id, created_at)
    - (export_token) UNIQUE WHERE export_token IS NOT NULL
```

**Updated Model: `ClassOccurrence`** (add teacher-facing fields)
```python
ClassOccurrence:
  # ... existing fields from UC-09 ...
  - teacher_notes_count: Integer [default: 0, denormalized]
  - has_conflicts: Boolean [default: false, cached]
  - travel_time_warning: Boolean [default: false, cached]
```

**New View: `v_teacher_schedule`** (Materialized view, refreshed frequently)
```sql
CREATE MATERIALIZED VIEW v_teacher_schedule AS
SELECT 
  gt.staff_id,
  co.occurrence_date,
  co.start_time,
  co.end_time,
  co.status,
  g.id as group_id,
  g.group_name,
  g.max_students,
  g.current_enrollment,
  s.subject_code,
  s.subject_name,
  gt.role,
  co.room_id,
  r.room_code,
  r.room_name,
  r.building,
  gt.total_hours as assignment_total_hours,
  sem.name as semester_name,
  inst.name as institution_name,
  inst.id as institution_id,
  -- Calculated fields
  EXTRACT(EPOCH FROM (co.end_time - co.start_time)) / 60 as duration_minutes,
  CASE 
    WHEN co.status = 'cancelled' THEN true 
    ELSE false 
  END as is_cancelled,
  -- Conflict detection
  EXISTS(
    SELECT 1 FROM class_occurrence co2
    JOIN group_teacher gt2 ON co2.group_id = gt2.group_id
    WHERE gt2.staff_id = gt.staff_id
      AND co2.id != co.id
      AND co2.occurrence_date = co.occurrence_date
      AND co2.status NOT IN ('cancelled')
      AND (
        (co2.start_time, co2.end_time) OVERLAPS (co.start_time, co.end_time)
      )
  ) as has_schedule_conflict
FROM group_teacher gt
JOIN "group" g ON gt.group_id = g.id
JOIN subject s ON g.subject_id = s.id
JOIN semester sem ON g.semester_id = sem.id
JOIN institution inst ON s.institution_id = inst.id
JOIN class_occurrence co ON g.id = co.group_id
LEFT JOIN room r ON co.room_id = r.id
WHERE gt.is_active = true
  AND co.occurrence_date >= CURRENT_DATE - INTERVAL '30 days'
  AND co.occurrence_date <= CURRENT_DATE + INTERVAL '180 days';

CREATE INDEX idx_v_teacher_schedule_staff_date ON v_teacher_schedule(staff_id, occurrence_date);
CREATE INDEX idx_v_teacher_schedule_date_time ON v_teacher_schedule(occurrence_date, start_time);
CREATE INDEX idx_v_teacher_schedule_institution ON v_teacher_schedule(staff_id, institution_id);
```

## API Endpoints

**GET** `/api/v1/teacher/schedule?view={weekly|daily|monthly|list}&date={YYYY-MM-DD}`
- Get teacher's schedule for current user
- Query params: view format, target date, filters

**GET** `/api/v1/teacher/schedule/occurrence/{id}`
- Get detailed information for specific class occurrence

**GET** `/api/v1/teacher/schedule/stats?date_range_start={date}&date_range_end={date}`
- Get schedule statistics (hours, class counts, etc.)

**GET** `/api/v1/teacher/schedule/conflicts`
- List all current schedule conflicts for teacher

**POST** `/api/v1/teacher/schedule/export`
- Generate schedule export (iCal, PDF, etc.)

**GET** `/api/v1/teacher/schedule/export/{token}`
- Download previously generated export or subscription feed

**GET** `/api/v1/teacher/preferences`
- Get teacher's schedule preferences

**PUT** `/api/v1/teacher/preferences`
- Update teacher's schedule preferences

**POST** `/api/v1/teacher/notes`
- Add note to class occurrence

**GET** `/api/v1/teacher/notes?occurrence_id={id}`
- Get notes for specific occurrence

**PUT** `/api/v1/teacher/notes/{id}`
- Update existing note

**DELETE** `/api/v1/teacher/notes/{id}`
- Delete note

**POST** `/api/v1/teacher/substitution-request`
- Request substitution for class (if enabled)

**GET** `/api/v1/teacher/substitution-requests?status={pending|approved|rejected}`
- List teacher's substitution requests

## UI Considerations

**Dashboard Layout (Weekly View - Default)**:

```
┌────────────────────────────────────────────────────────────────────────┐
│ 🏫 My Schedule - Spring 2025                    [Prof. John Doe ▼]    │
│ [Weekly ▼] [← Mar 10-16, 2025 →] [Today] [Export] [⚙️ Settings]      │
├────────────────────────────────────────────────────────────────────────┤
│ ┌──────────┐                                    ┌────────────────────┐│
│ │Statistics│                                    │ This Week          ││
│ │          │                                    │ Total: 18.5h       ││
│ │Classes   │                                    │ Classes: 8         ││
│ │this week:│     TIME    MON    TUE    WED     │ Workload: 94.2%    ││
│ │    8     │                                    │                    ││
│ │          │     08:00   ▪▪▪    ▪▪▪    ▪▪▪     │ 🔔 Next Class:     ││
│ │Total     │     09:00   ▪▪▪    ▪▪▪    ▪▪▪     │ CS101-L1           ││
│ │hours:    │     10:00  ┌────┐ ▪▪▪   ┌────┐   │ Today 10:00        ││
│ │  18.5h   │     11:00  │CS  │ ▪▪▪   │CS  │   │ Room A101          ││
│ │          │     12:00  │101 │ ▪▪▪   │101 │   │ (in 25 minutes)    ││
│ │Next:     │     13:00  └────┘ ▪▪▪   └────┘   │                    ││
│ │CS101     │     14:00   ▪▪▪  ┌────┐  ▪▪▪     │ ⚠️ Conflicts: 2     ││
│ │in 25min  │     15:00   ▪▪▪  │CS  │  ▪▪▪     │ [View Details]     ││
│ │          │     16:00   ▪▪▪  │201 │  ▪▪▪     │                    ││
│ └──────────┘     17:00   ▪▪▪  └────┘  ▪▪▪     └────────────────────┘│
│                  18:00   ▪▪▪    ▪▪▪    ▪▪▪                           │
│                                                                        │
│  Color Legend: 🟢 Primary  🔵 Assistant  🟡 Substitute  🔴 Cancelled │
└────────────────────────────────────────────────────────────────────────┘
```

**Class Card (on calendar)**:
```
┌─────────────────────────┐
│ 10:00 - 11:45 (1h 45m) │ 🟢 Primary
│ CS101-L1                │
│ Intro to Programming    │
│ 📍 A101 (Building A)    │
│ 👥 118/120 students     │
│ 📝 1 note               │
└─────────────────────────┘
```

**Daily View**:
```
┌────────────────────────────────────────────────────────────┐
│ Monday, March 10, 2025                      [← Today →]    │
├────────────────────────────────────────────────────────────┤
│ 🌅 08:00 - (no classes)                                    │
│                                                             │
│ 10:00 - 11:45 (1h 45m) 🟢                                 │
│ ┌──────────────────────────────────────────────────────┐  │
│ │ CS101-L1 - Introduction to Programming               │  │
│ │ 📍 Room A101, Building A, Floor 1                    │  │
│ │ 👥 118/120 students enrolled                         │  │
│ │ 📝 Note: "Remember to demo sorting algorithms"      │  │
│ │                                                       │  │
│ │ [View Details] [Add Note] [View Students]           │  │
│ └──────────────────────────────────────────────────────┘  │
│                                                             │
│ 12:00 - 14:00 - Free time (2h)                            │
│                                                             │
│ 14:00 - 15:45 (1h 45m) 🔵                                 │
│ ┌──────────────────────────────────────────────────────┐  │
│ │ CS301-Lab - Advanced Programming Lab                │  │
│ │ 📍 CompLab-1, Building C, Floor 2                   │  │
│ │ 👥 24/30 students enrolled                          │  │
│ │ 🔴 Role: Assistant (Dr. Jane Smith is primary)      │  │
│ │                                                       │  │
│ │ [View Details] [Add Note] [View Students]           │  │
│ └──────────────────────────────────────────────────────┘  │
│                                                             │
│ 🌙 16:00 - End of day                                      │
└────────────────────────────────────────────────────────────┘
```

**Monthly Overview**:
```
┌────────────────────────────────────────────────────────────┐
│ March 2025                        [← →]   [Export Month]   │
├────────────────────────────────────────────────────────────┤
│  Mon    Tue    Wed    Thu    Fri    Sat    Sun            │
│         ┌────┐ ┌────┐ ┌────┐ ┌────┐                       │
│         │ 4  │ │ 5  │ │ 6  │ │ 7  │                       │
│         │■■  │ │■■■ │ │■   │ │■■■ │                       │
│         └────┘ └────┘ └────┘ └────┘                       │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐                      │
│  │ 10 │ │ 11 │ │ 12 │ │ 13 │ │ 14 │  Total hours: 74.0h │
│  │■■  │ │■■■ │ │■   │ │■■■ │ │■   │  Classes: 32        │
│  └────┘ └────┘ └────┘ └────┘ └────┘  Workload: 94.2%    │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐                      │
│  │ 17 │ │ 18 │ │ 19 │ │ 20 │ │ 21 │                      │
│  │■■  │ │■■■ │ │    │ │■■■ │ │■   │  🔴 Holiday: Mar 19 │
│  └────┘ └────┘ └────┘ └────┘ └────┘                      │
│                                                             │
│  ■ = 2 hours  │  Click date to view details               │
└────────────────────────────────────────────────────────────┘
```

**List View**:
```
┌────────────────────────────────────────────────────────────┐
│ Schedule List - Next 30 Days      [Filter ▼] [Search...]  │
├────────────────────────────────────────────────────────────┤
│ Today - Monday, March 10, 2025                             │
│ ├─ 10:00-11:45  CS101-L1  │  A101  │  Primary  │  1h 45m │
│ └─ 14:00-15:45  CS301-Lab │  CL-1  │  Asst     │  1h 45m │
│                                                             │
│ Tomorrow - Tuesday, March 11, 2025                         │
│ ├─ 09:00-10:45  CS201-L1  │  A205  │  Primary  │  1h 45m │
│ ├─ 14:00-15:45  CS201-Lab │  CL-2  │  Primary  │  1h 45m │
│ └─ 16:00-17:00  CS150-L2  │  B101  │  Subst    │  1h     │
│     ⚠️ Substituting for Dr. Smith                         │
│                                                             │
│ Wednesday, March 12, 2025                                  │
│ └─ 10:00-11:45  CS101-L1  │  A101  │  Primary  │  1h 45m │
│                                                             │
│ [Load More...]                                             │
└────────────────────────────────────────────────────────────┘
```

**Class Detail Modal/Page**:
```
┌────────────────────────────────────────────────────────────┐
│ CS101-L1 - Introduction to Programming          [✕ Close] │
├────────────────────────────────────────────────────────────┤
│ 📅 Monday, March 10, 2025                                  │
│ ⏰ 10:00 - 11:45 (1 hour 45 minutes)                      │
│ 📍 Room A101, Building A, Floor 1                         │
│ 👤 Role: Primary Teacher                                   │
│ 👥 Enrolled: 118 / 120 students                           │
│                                                             │
│ ┌────────────────────────────────────────────────────┐    │
│ │ 📝 My Notes (Private)                              │    │
│ │ ┌────────────────────────────────────────────────┐ │    │
│ │ │ Remember to demo sorting algorithms.           │ │    │
│ │ │ Students struggle with Big-O notation.         │ │    │
│ │ └────────────────────────────────────────────────┘ │    │
│ │ [Edit Note]                                        │    │
│ └────────────────────────────────────────────────────┘    │
│                                                             │
│ 🗺️ Location Details:                                       │
│    Building A is near main entrance                        │
│    Elevator access available                               │
│    [Get Directions] [View on Map]                          │
│                                                             │
│ 👥 Students: [View Enrolled Students (118)]               │
│ 📚 Materials: [Upload] [View Course Materials]            │
│                                                             │
│ Actions:                                                    │
│ [Request Substitution] [Mark Attendance] [Export Class]    │
└────────────────────────────────────────────────────────────┘
```

**Conflict Warning Display**:
```
┌────────────────────────────────────────────────────────────┐
│ ⚠️ Schedule Conflicts Detected                              │
├────────────────────────────────────────────────────────────┤
│ Monday, March 10, 2025:                                    │
│ ┌──────────────────────────────────────────────────────┐  │
│ │ 🔴 Time Overlap                                       │  │
│ │ 14:00-15:00: Both CS201-L1 (A205) and CS150 (B101) │  │
│ │ Severity: Critical - Cannot be in two places        │  │
│ │ [Contact Administrator]                              │  │
│ └──────────────────────────────────────────────────────┘  │
│                                                             │
│ Tuesday, March 11, 2025:                                   │
│ ┌──────────────────────────────────────────────────────┐  │
│ │ 🟡 Back-to-back in Different Buildings                │  │
│ │ 11:45 (Building A) → 12:00 (Building C)             │  │
│ │ Only 15 min travel time, may be tight              │  │
│ │ Severity: Warning - Manageable but tight            │  │
│ │ [Acknowledge]                                        │  │
│ └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
```

**Export Options Modal**:
```
┌────────────────────────────────────────────────────────────┐
│ Export Schedule                                 [✕ Close]  │
├────────────────────────────────────────────────────────────┤
│ Date Range:                                                │
│ From: [2025-03-10 ▼]  To: [2025-06-30 ▼]                 │
│ ○ Current week                                             │
│ ○ Current month                                            │
│ ● Rest of semester                                         │
│ ○ Custom range                                             │
│                                                             │
│ Include:                                                    │
│ ☑ All institutions                                         │
│ ☑ All roles (Primary, Assistant, Substitute)              │
│ ☐ Include cancelled classes                               │
│ ☐ Include personal notes                                  │
│                                                             │
│ Format:                                                     │
│ ○ iCalendar (.ics) - Import to any calendar app           │
│ ○ Google Calendar - Direct link                            │
│ ● PDF - Printable schedule                                 │
│                                                             │
│ PDF Options:                                               │
│ Layout: [Weekly ▼]  Orientation: [Portrait ▼]            │
│ ☑ Include room information                                │
│ ☑ Include student counts                                  │
│                                                             │
│ [Cancel] [Generate Export]                                 │
└────────────────────────────────────────────────────────────┘
```

**Mobile View Features**:
- **Widget**: Today's classes with countdown to next class
- **Swipe navigation**: Swipe left/right for prev/next day
- **Pull to refresh**: Update schedule data
- **