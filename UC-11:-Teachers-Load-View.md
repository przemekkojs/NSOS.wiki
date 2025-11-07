# UC-11: View Teacher Workload Dashboard

**Actor**: Administrator

**Preconditions**: 
- Administrator is logged in
- At least one institution exists in the system
- At least one semester exists in the system
- At least one teacher has been assigned to groups (UC-10)
- Administrator has permission to view workload reports

**Main Flow**:
1. Administrator navigates to workload dashboard
2. Administrator selects target institution and semester
3. System displays overview metrics:
   - Total teachers in institution
   - Average workload percentage
   - Teachers in overtime (count and percentage)
   - Teachers underutilized (count and percentage)
   - Total assigned hours vs total available pensum
4. System displays teacher workload table with columns:
   - Teacher name and position
   - Contracted pensum (hours)
   - Assigned hours (total from all groups)
   - Remaining hours (pensum - assigned)
   - Overtime hours (if exceeded)
   - Workload percentage (assigned/pensum × 100%)
   - Number of groups assigned
   - Status indicator (optimal, approaching limit, overtime, underutilized)
5. Administrator can interact with table:
   - Sort by any column (workload %, overtime, name, etc.)
   - Filter by status, position, department
   - Search by teacher name
   - Export to CSV/PDF
6. Administrator clicks on teacher row to view details:
   - List of assigned groups with hours breakdown
   - Weekly schedule visualization
   - Conflicts and warnings
   - Historical workload trend (if multiple semesters)
7. System provides actionable insights:
   - "X teachers in overtime - Review assignments"
   - "Y teachers under 50% pensum - Consider more assignments"
   - "Z schedule conflicts detected - Resolve conflicts"
8. Administrator can take actions:
   - Navigate to teacher's schedule (UC-13)
   - Navigate to assignment management (UC-10)
   - Navigate to optimization tool (UC-12)
   - Download detailed workload report

**Postconditions**:
- Administrator has clear visibility of teacher workloads
- Workload imbalances are identified
- No data is modified (read-only view)
- Workload snapshot can be saved for historical comparison

**Alternative Flows**:
- 3a: No teachers assigned yet → Display empty state with "Assign teachers to groups" CTA
- 5a: Administrator selects multiple teachers → Compare view shows side-by-side workload comparison
- 6a: Administrator selects date range filter → View workload for specific period within semester
- 7a: Administrator sets custom thresholds → System recalculates status indicators based on custom rules
- 8a: Administrator schedules automated report → System sends weekly/monthly workload reports via email

**Exceptions**:
- `SemesterNotFoundError` - selected semester doesn't exist
- `InstitutionNotFoundError` - selected institution doesn't exist
- `InsufficientPermissionsError` - user lacks workload viewing rights
- `DataNotAvailableError` - workload calculations not yet completed

**Business Rules**:
- Workload percentages calculated as: (assigned_hours / pensum) × 100%
- Status indicators:
  - **Optimal**: 70-100% of pensum
  - **Approaching limit**: 100-110% of pensum
  - **Overtime**: > 110% of pensum
  - **Underutilized**: < 70% of pensum
  - **Not assigned**: 0% of pensum
- Overtime threshold configurable per institution (default: 110%)
- Workload calculations include all assignment types (primary, assistant, substitute)
- Substitute assignments count toward workload proportionally to date range
- Multi-institution teachers show workload across all institutions (combined view)
- Historical snapshots taken weekly for trend analysis
- Workload dashboard refreshes daily (cached for performance)
- Real-time mode available (recalculates on each page load, slower)
- Department/field filtering based on teacher's primary association
- Anonymous export mode (removes teacher names, keeps metrics for privacy compliance)

**Dashboard Metrics Calculations**:
```
Total Teachers = COUNT(DISTINCT staff_id WHERE role contains 'teacher')

Average Workload % = AVG(assigned_hours / pensum × 100) across all teachers

Teachers in Overtime = COUNT(teachers WHERE assigned_hours > pensum × overtime_threshold)

Teachers Underutilized = COUNT(teachers WHERE assigned_hours < pensum × underutilization_threshold)

Total Assigned Hours = SUM(all teacher assignments.total_hours)

Total Available Pensum = SUM(all teachers.pensum)

Utilization Rate = (Total Assigned Hours / Total Available Pensum) × 100%
```

**Data Export Formats**:

**CSV Export:**
```csv
teacher_name,position,email,pensum_hours,assigned_hours,remaining_hours,overtime_hours,workload_percentage,group_count,status
"John Doe",Assistant Professor,john.doe@university.edu,180,169.5,10.5,0,94.2%,3,optimal
"Jane Smith",Associate Professor,jane.smith@university.edu,180,229,0,49,127.2%,5,overtime
"Bob Jones",Teaching Assistant,bob.jones@university.edu,120,94,26,0,78.3%,2,optimal
```

**PDF Export:** Formatted report with:
- Institution and semester header
- Summary metrics with charts
- Teacher table (formatted, color-coded)
- Overtime teachers highlighted section
- Recommendations section

---

## Flow Diagram

```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Administrator navigates to workload dashboard]
    
    %% Main Flow
    A1 --> A2[Administrator selects institution and semester]
    A2 --> A3{Teachers assigned?}
    
    A3 -->|No| B1[Display empty state:<br/>'No teachers assigned yet']
    B1 --> C1[Show 'Assign Teachers' CTA]
    C1 --> D1[Navigate to UC-10]
    
    A3 -->|Yes| A4[System calculates and displays overview metrics]
    A4 --> A5[System displays teacher workload table]
    
    A5 --> A6{Administrator interaction}
    
    A6 -->|Sort column| A7[System re-sorts table]
    A7 --> A5
    
    A6 -->|Filter/search| A8[System filters results]
    A8 --> A5
    
    A6 -->|Export data| A9[Generate CSV/PDF report]
    A9 --> A10[Download file]
    A10 --> A5
    
    A6 -->|Click teacher row| A11[System displays teacher detail view]
    A11 --> A12[Show: groups, schedule, conflicts, trends]
    
    A12 --> A13{Administrator action from details}
    
    A13 -->|View schedule| E1[Navigate to UC-13]
    A13 -->|Manage assignments| E2[Navigate to UC-10]
    A13 -->|Optimize| E3[Navigate to UC-12]
    A13 -->|Back to table| A5
    
    A6 -->|Compare teachers| A14[Select multiple teachers]
    A14 --> A15[Display side-by-side comparison]
    A15 --> A5
    
    A6 -->|Adjust thresholds| A16[Configure custom status thresholds]
    A16 --> A17[System recalculates status indicators]
    A17 --> A5
    
    A5 --> A18[System displays actionable insights panel]
    A18 --> A19{Administrator takes action?}
    
    A19 -->|Review overtime| E2
    A19 -->|Optimize workload| E3
    A19 -->|Schedule report| A20[Configure automated email reports]
    A20 --> A21[Save report schedule]
    A21 --> A5
    
    A19 -->|Done| A22([End: Workload reviewed])
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    classDef external fill:#e3f2fd,stroke:#1976d2,stroke-width:1px,color:#000;
    classDef info fill:#fff3e0,stroke:#f57c00,stroke-width:1px,color:#333;
    
    class A0,A1,A2,A4,A5,A7,A8,A9,A10,A11,A12,A14,A15,A16,A17,A18,A20,A21,A22 main;
    class B1,C1 info;
    class A3,A6,A13,A19 decision;
    class D1,E1,E2,E3 external;
```

## Data Model Impact

**Models Affected**:

**Updated Model: `WorkloadSnapshot`** (from UC-10, now fully detailed)
```python
WorkloadSnapshot:
  - id: UUID (PK)
  - staff_id: UUID (FK → Staff)
  - semester_id: UUID (FK → Semester)
  - snapshot_date: Date
  - total_assigned_hours: Decimal(6,2)
  - pensum: Decimal(6,2)
  - overtime_hours: Decimal(6,2)
  - workload_percentage: Decimal(5,2) [calculated: (assigned/pensum)*100]
  - group_count: Integer
  - status: Enum(optimal, approaching_limit, overtime, underutilized, not_assigned)
  - assignments_json: JSONB [denormalized list of groups for quick access]
  - conflicts_count: Integer
  - created_at: Timestamp
  
  Indexes:
    - (staff_id, semester_id, snapshot_date) UNIQUE
    - (semester_id, status)
    - (semester_id, overtime_hours) WHERE overtime_hours > 0
    - (snapshot_date)
```

**New Model: `WorkloadDashboardConfig`**
```python
WorkloadDashboardConfig:
  - id: UUID (PK)
  - institution_id: UUID (FK → Institution)
  - optimal_min: Decimal(5,2) [default: 70.0, %]
  - optimal_max: Decimal(5,2) [default: 100.0, %]
  - overtime_threshold: Decimal(5,2) [default: 110.0, %]
  - underutilization_threshold: Decimal(5,2) [default: 70.0, %]
  - cache_refresh_interval: Integer [minutes, default: 1440 = 24h]
  - snapshot_frequency: Enum(daily, weekly, biweekly, monthly) [default: weekly]
  - enable_email_alerts: Boolean [default: false]
  - overtime_alert_recipients: JSONB [list of email addresses]
  - created_at: Timestamp
  - updated_at: Timestamp
  - updated_by: UUID (FK → User)
  
  Indexes:
    - (institution_id) UNIQUE
```

**New Model: `WorkloadReport`**
```python
WorkloadReport:
  - id: UUID (PK)
  - institution_id: UUID (FK → Institution)
  - semester_id: UUID (FK → Semester)
  - report_date: Date
  - report_type: Enum(daily, weekly, monthly, on_demand)
  - total_teachers: Integer
  - average_workload_percentage: Decimal(5,2)
  - teachers_in_overtime: Integer
  - teachers_underutilized: Integer
  - total_assigned_hours: Decimal(8,2)
  - total_available_pensum: Decimal(8,2)
  - utilization_rate: Decimal(5,2)
  - report_data: JSONB [full snapshot for historical viewing]
  - generated_by: UUID (FK → User) [nullable for automated reports]
  - created_at: Timestamp
  
  Indexes:
    - (semester_id, report_date, report_type)
    - (institution_id, report_date)
```

**New Model: `WorkloadAlert`**
```python
WorkloadAlert:
  - id: UUID (PK)
  - staff_id: UUID (FK → Staff)
  - semester_id: UUID (FK → Semester)
  - alert_type: Enum(overtime_exceeded, approaching_overtime, severe_underutilization, excessive_conflicts)
  - alert_severity: Enum(info, warning, critical)
  - alert_message: Text
  - threshold_value: Decimal(6,2) [the value that triggered alert]
  - current_value: Decimal(6,2) [actual value]
  - is_resolved: Boolean [default: false]
  - resolved_at: Timestamp [nullable]
  - resolved_by: UUID (FK → User) [nullable]
  - created_at: Timestamp
  
  Indexes:
    - (staff_id, semester_id, is_resolved)
    - (alert_type, is_resolved)
    - (created_at) WHERE is_resolved = false
```

**New View: `v_teacher_workload_summary`** (Materialized view for performance)
```sql
CREATE MATERIALIZED VIEW v_teacher_workload_summary AS
SELECT 
  s.id as staff_id,
  s.first_name,
  s.last_name,
  s.email,
  p.position_name,
  p.pensum as contracted_pensum,
  sem.id as semester_id,
  sem.name as semester_name,
  COALESCE(SUM(gt.total_hours), 0) as total_assigned_hours,
  p.pensum - COALESCE(SUM(gt.total_hours), 0) as remaining_hours,
  GREATEST(0, COALESCE(SUM(gt.total_hours), 0) - p.pensum) as overtime_hours,
  CASE 
    WHEN p.pensum > 0 THEN (COALESCE(SUM(gt.total_hours), 0) / p.pensum * 100)
    ELSE 0 
  END as workload_percentage,
  COUNT(DISTINCT gt.group_id) as group_count,
  CASE
    WHEN COALESCE(SUM(gt.total_hours), 0) = 0 THEN 'not_assigned'
    WHEN (COALESCE(SUM(gt.total_hours), 0) / p.pensum * 100) < 70 THEN 'underutilized'
    WHEN (COALESCE(SUM(gt.total_hours), 0) / p.pensum * 100) <= 100 THEN 'optimal'
    WHEN (COALESCE(SUM(gt.total_hours), 0) / p.pensum * 100) <= 110 THEN 'approaching_limit'
    ELSE 'overtime'
  END as status
FROM staff s
JOIN staff_position sp ON s.id = sp.staff_id
JOIN position p ON sp.position_id = p.id
CROSS JOIN semester sem
LEFT JOIN group_teacher gt ON s.id = gt.staff_id AND gt.is_active = true
LEFT JOIN "group" g ON gt.group_id = g.id AND g.semester_id = sem.id
WHERE s.role_type = 'teacher' AND sem.is_active = true
GROUP BY s.id, s.first_name, s.last_name, s.email, p.position_name, p.pensum, sem.id, sem.name;

CREATE INDEX idx_v_workload_semester ON v_teacher_workload_summary(semester_id);
CREATE INDEX idx_v_workload_status ON v_teacher_workload_summary(status);
CREATE INDEX idx_v_workload_overtime ON v_teacher_workload_summary(overtime_hours) WHERE overtime_hours > 0;
```

## API Endpoint

**GET** `/api/v1/workload/dashboard?institution_id={id}&semester_id={id}`

**Query Parameters**:
- `institution_id` (required)
- `semester_id` (required)
- `refresh` (optional, boolean) - force recalculation instead of using cache
- `status_filter` (optional) - comma-separated: optimal,overtime,underutilized
- `position_filter` (optional) - filter by position name
- `sort_by` (optional) - field to sort by: name, workload_percentage, overtime_hours
- `sort_order` (optional) - asc/desc

**Response** (200 OK):
```json
{
  "institution": {
    "id": "uuid",
    "name": "University of Technology"
  },
  "semester": {
    "id": "uuid",
    "name": "Spring 2025",
    "start_date": "2025-02-15",
    "end_date": "2025-06-30"
  },
  "overview": {
    "total_teachers": 45,
    "average_workload_percentage": 87.3,
    "teachers_in_overtime": 8,
    "teachers_in_overtime_percentage": 17.8,
    "teachers_underutilized": 5,
    "teachers_underutilized_percentage": 11.1,
    "teachers_optimal": 28,
    "teachers_not_assigned": 4,
    "total_assigned_hours": 7057.5,
    "total_available_pensum": 8100.0,
    "utilization_rate": 87.1,
    "last_updated": "2025-01-15T00:00:00Z"
  },
  "insights": [
    {
      "type": "warning",
      "severity": "high",
      "message": "8 teachers are in overtime (142 total overtime hours)",
      "action": "Review assignments or increase pensum",
      "action_link": "/optimization"
    },
    {
      "type": "info",
      "severity": "medium",
      "message": "5 teachers are underutilized (averaging 45% workload)",
      "action": "Consider additional assignments",
      "action_link": "/assignments"
    },
    {
      "type": "error",
      "severity": "high",
      "message": "12 unresolved schedule conflicts detected",
      "action": "Review and resolve conflicts",
      "action_link": "/conflicts"
    }
  ],
  "teachers": [
    {
      "staff_id": "uuid",
      "first_name": "Jane",
      "last_name": "Smith",
      "email": "jane.smith@university.edu",
      "position": "Associate Professor",
      "department": "Computer Science",
      "pensum": 180.0,
      "assigned_hours": 229.0,
      "remaining_hours": 0.0,
      "overtime_hours": 49.0,
      "workload_percentage": 127.2,
      "group_count": 5,
      "status": "overtime",
      "conflicts_count": 2,
      "groups": [
        {
          "id": "uuid",
          "group_name": "CS101-L1",
          "subject_code": "CS101",
          "subject_name": "Introduction to Programming",
          "hours": 49.0,
          "role": "primary"
        },
        {
          "id": "uuid",
          "group_name": "CS201-L1",
          "subject_code": "CS201",
          "subject_name": "Data Structures",
          "hours": 45.0,
          "role": "primary"
        }
      ]
    },
    {
      "staff_id": "uuid",
      "first_name": "John",
      "last_name": "Doe",
      "email": "john.doe@university.edu",
      "position": "Assistant Professor",
      "department": "Computer Science",
      "pensum": 180.0,
      "assigned_hours": 169.5,
      "remaining_hours": 10.5,
      "overtime_hours": 0.0,
      "workload_percentage": 94.2,
      "group_count": 3,
      "status": "optimal",
      "conflicts_count": 0,
      "groups": [
        {
          "id": "uuid",
          "group_name": "CS102-L1",
          "subject_code": "CS102",
          "subject_name": "Programming Fundamentals",
          "hours": 56.0,
          "role": "primary"
        }
      ]
    }
  ],
  "cache_info": {
    "cached": true,
    "cache_age_minutes": 120,
    "next_refresh": "2025-01-16T00:00:00Z"
  }
}
```

---

**Additional Endpoints**:

**GET** `/api/v1/workload/teacher/{staff_id}?semester_id={id}`
- Detailed workload view for specific teacher
- Includes: all assignments, weekly schedule, historical trends, conflicts

**Response**:
```json
{
  "teacher": {
    "id": "uuid",
    "name": "Jane Smith",
    "position": "Associate Professor",
    "email": "jane.smith@university.edu"
  },
  "current_workload": {
    "pensum": 180.0,
    "assigned_hours": 229.0,
    "overtime_hours": 49.0,
    "workload_percentage": 127.2,
    "status": "overtime"
  },
  "assignments": [
    {
      "group_id": "uuid",
      "group_name": "CS101-L1",
      "subject": "Introduction to Programming",
      "role": "primary",
      "hours": 49.0,
      "schedule": "Mon 10:00-11:45, Wed 10:00-11:45",
      "room": "A101"
    }
  ],
  "weekly_schedule": {
    "monday": [
      {
        "start_time": "10:00",
        "end_time": "11:45",
        "group_name": "CS101-L1",
        "room": "A101"
      }
    ],
    "tuesday": [],
    "wednesday": [
      {
        "start_time": "10:00",
        "end_time": "11:45",
        "group_name": "CS101-L1",
        "room": "A101"
      }
    ]
  },
  "conflicts": [
    {
      "type": "schedule_overlap",
      "severity": "warning",
      "description": "Back-to-back classes in different buildings",
      "affected_groups": ["CS101-L1", "CS201-L1"]
    }
  ],
  "historical_trend": [
    {
      "semester": "Fall 2024",
      "workload_percentage": 95.5,
      "assigned_hours": 171.9,
      "overtime_hours": 0.0
    },
    {
      "semester": "Spring 2025",
      "workload_percentage": 127.2,
      "assigned_hours": 229.0,
      "overtime_hours": 49.0
    }
  ]
}
```

**GET** `/api/v1/workload/comparison?staff_ids={id1,id2,id3}&semester_id={id}`
- Side-by-side comparison of multiple teachers

**POST** `/api/v1/workload/export`
- Generate and download workload report
```json
{
  "institution_id": "uuid",
  "semester_id": "uuid",
  "format": "csv",
  "include_groups": true,
  "status_filter": ["overtime", "optimal"],
  "anonymous": false
}
```
**Response**: File download (CSV or PDF)

**GET** `/api/v1/workload/history?semester_id={id}&staff_id={id}`
- Historical snapshots for trend analysis

**POST** `/api/v1/workload/snapshot`
- Manually trigger snapshot creation (admin function)

**GET** `/api/v1/workload/alerts?semester_id={id}&is_resolved={bool}`
- List workload alerts

**PATCH** `/api/v1/workload/alerts/{id}/resolve`
- Mark alert as resolved

**GET** `/api/v1/workload/config?institution_id={id}`
- Get dashboard configuration

**PUT** `/api/v1/workload/config`
- Update dashboard configuration (thresholds, alerts, etc.)

**POST** `/api/v1/workload/reports/schedule`
- Schedule automated reports
```json
{
  "institution_id": "uuid",
  "semester_id": "uuid",
  "frequency": "weekly",
  "recipients": ["admin@university.edu"],
  "format": "pdf",
  "include_recommendations": true
}
```

## UI Considerations

**Dashboard Layout**:

**Header Section**:
```
┌────────────────────────────────────────────────────────────┐
│ Workload Dashboard - Spring 2025                           │
│ [Institution ▼] [Semester ▼]                    [↻ Refresh]│
└────────────────────────────────────────────────────────────┘
```

**Overview Metrics Cards** (4 columns on desktop):
```
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ Total        │ │ Average      │ │ Overtime     │ │ Underutilized│
│ Teachers     │ │ Workload     │ │              │ │              │
│              │ │              │ │              │ │              │
│     45       │ │   87.3%      │ │   8 (18%)    │ │   5 (11%)    │
│              │ │ ──────────   │ │   🔴         │ │   🟡         │
└──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘

┌────────────────────────────────────────────────────────────┐
│ Utilization Rate: 87.1%  (7,057.5h / 8,100h)              │
│ ████████████████████████████████████░░░░░░░░              │
└────────────────────────────────────────────────────────────┘
```

**Insights Panel** (collapsible):
```
┌────────────────────────────────────────────────────────────┐
│ ⚠️ 8 teachers in overtime (142 total overtime hours)       │
│    → [Review Assignments] [Optimize Workload]              │
│                                                             │
│ ℹ️ 5 teachers underutilized (averaging 45% workload)       │
│    → [View Available Teachers] [Assign Groups]             │
│                                                             │
│ 🔴 12 unresolved schedule conflicts                         │
│    → [View Conflicts] [Resolve All]                        │
└────────────────────────────────────────────────────────────┘
```

**Teacher Workload Table**:
```
┌────────────────────────────────────────────────────────────────────────────┐
│ [🔍 Search teachers...]  [Status ▼] [Position ▼] [Department ▼] [Export]  │
├────────────────────────────────────────────────────────────────────────────┤
│ Name ↕          │Position      │Pensum│Assigned│Remaining│Overtime│% ↕  │Groups│Status    │
├─────────────────┼──────────────┼──────┼────────┼─────────┼────────┼─────┼──────┼──────────┤
│Jane Smith       │Assoc Prof    │180h  │229h    │ 0h      │49h ⚠️  │127% │  5   │🔴 Overtime│
│John Doe         │Asst Prof     │180h  │169.5h  │10.5h    │ 0h     │ 94% │  3   │🟢 Optimal │
│Bob Jones        │Teaching Asst │120h  │ 94h    │26h      │ 0h     │ 78% │  2   │🟢 Optimal │
│Alice Brown      │Assoc Prof    │180h  │ 81h    │99h      │ 0h     │ 45% │  2   │🟡 Under   │
└─────────────────┴──────────────┴──────┴────────┴─────────┴────────┴─────┴──────┴──────────┘
```

**Table Features**:
- **Color coding**:
  - Green row: Optimal (70-100%)
  - Yellow row: Underutilized (<70%)
  - Orange row: Approaching limit (100-110%)
  - Red row: Overtime (>110%)
- **Clickable rows**: Expand to show teacher details
- **Sortable columns**: Click header to sort
- **Inline progress bars**: Visual workload percentage in % column
- **Hover tooltips**: Show detailed group assignments
- **Conflict indicator**: Warning icon if conflicts exist
- **Status badges**: Clear visual status indicators

**Teacher Detail View** (expanded row or modal):
```
┌────────────────────────────────────────────────────────────┐
│ Jane Smith - Associate Professor                           │
│ jane.smith@university.edu                                  │
├────────────────────────────────────────────────────────────┤
│ Workload: 229h / 180h (127%) | Overtime: 49h | Groups: 5  │
│ ████████████████████████████████████████░░ 127%            │
├────────────────────────────────────────────────────────────┤
│ Assigned Groups:                                           │
│ • CS101-L1 - Intro to Programming (49h) [Primary]          │
│   Mon 10:00-11:45, Wed 10:00-11:45, Room A101             │
│ • CS201-L1 - Data Structures (45h) [Primary]               │
│   Tue 14:00-15:45, Thu 14:00-15:45, Room A205             │
│ • CS301-Lab - Advanced Programming (35h) [Assistant]       │
│   Fri 10:00-13:00, Room CompLab-1                         │
│                                                             │
│ ⚠️ Conflicts:                                               │
│ • Schedule overlap: Mon 11:30-12:00 (CS101 & CS150)       │
│                                                             │
│ Historical Trend:                                           │
│ Fall 2024: 95.5% | Spring 2025: 127.2% (↑31.7%)           │
│                                                             │
│ [View Full Schedule] [Manage Assignments] [Export Report]  │
└────────────────────────────────────────────────────────────┘
```

**Comparison View** (select multiple teachers):
```
┌──────────────────────────────────────────────────────────────────┐
│ Compare Teachers (3 selected)                    [✕ Close Compare]│
├──────────────────────────────────────────────────────────────────┤
│              │ Jane Smith    │ John Doe      │ Alice Brown       │
├──────────────┼───────────────┼───────────────┼───────────────────┤
│ Pensum       │ 180h          │ 180h          │ 180h              │
│ Assigned     │ 229h          │ 169.5h        │ 81h               │
│ Workload %   │ 127% 🔴       │ 94% 🟢        │ 45% 🟡            │
│ Groups       │ 5             │ 3             │ 2                 │
│ Overtime     │ 49h           │ 0h            │ 0h                │
│ Conflicts    │ 2             │ 0             │ 0                 │
└──────────────┴───────────────┴───────────────┴───────────────────┘
```