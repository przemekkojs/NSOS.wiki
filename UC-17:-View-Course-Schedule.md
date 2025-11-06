# UC-17: View Course Schedule

**Actor**: Student

**Preconditions**: 
- Student is logged in
- Student has at least one active enrollment

**Main Flow**:
1. Student navigates to "My Schedule" page
2. System retrieves student's active enrollments
3. System fetches course and group details for each enrollment
4. System displays schedule in grid/calendar format
5. Student selects view type (week view, list view, calendar view)
6. System renders schedule in selected format
7. Student can filter by date range or course

**Postconditions**:
- Student views current course schedule
- Schedule is displayed in preferred format

**Alternative Flows**:
- 2a: No active enrollments → Display message "You are not enrolled in any courses"
- 2b: Offer link to browse available courses
- 5a: Student exports schedule to iCal/Google Calendar → System generates .ics file
- 7a: Student filters by specific week → System displays only that week's classes
- 7b: Student filters by course → System highlights selected course

**Exceptions**:
- `NoEnrollmentsFoundError`
- `ScheduleDataUnavailableError`

**Business Rules**:
- Only active enrollments are displayed (not dropped or completed)
- Schedule shows real-time updates (cancellations, room changes)
- Past classes may be shown in different color/style
- Schedule includes course name, instructor, room, and time
- Export format must be compatible with major calendar applications

---

## Flow Diagram
```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Student navigates to 'My Schedule' page]
    
    %% Main Flow
    A1 --> A2[System retrieves student's active enrollments]
    A2 --> A3{Has enrollments?}
    
    A3 -->|Yes| A4[System fetches course and group details]
    A3 -->|No| B1[Display: No active enrollments]
    
    B1 --> B2[Offer link to browse courses]
    B2 --> A1
    
    A4 --> A5[System displays schedule in default grid format]
    A5 --> A6[Student can interact with schedule]
    
    A6 --> C1{Student action}
    
    C1 -->|Change view| D1[Student selects view type]
    C1 -->|Apply filter| D2[Student applies date/course filter]
    C1 -->|Export| D3[Student clicks export]
    C1 -->|View details| D4[Student clicks course for details]
    C1 -->|Done| A7
    
    D1 --> E1{View type?}
    E1 -->|Week view| A5
    E1 -->|List view| E2[Display as list]
    E1 -->|Calendar view| E3[Display as monthly calendar]
    E2 --> A6
    E3 --> A6
    
    D2 --> E4[System filters schedule data]
    E4 --> E5[Display filtered results]
    E5 --> A6
    
    D3 --> E6[System generates .ics file]
    E6 --> E7[Download calendar file]
    E7 --> A6
    
    D4 --> E8[Display course details modal]
    E8 --> E9[Show: instructor, room, students, materials]
    E9 --> A6
    
    A7([End: Schedule viewed])
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    classDef info fill:#e3f2fd,stroke:#2196f3,stroke-width:1px,color:#000;
    
    class A0,A1,A2,A4,A5,A6,A7 main;
    class B1,B2 alt;
    class C1,E1 decision;
    class D1,D2,D3,D4,E2,E3,E4,E5,E6,E7,E8,E9 info;
    class A3 decision;
```

## Data Model Impact

**Models Affected**:
- `Enrollment` (retrieve active enrollments)
- `Group` (schedule details)
- `Course` (course information)
- `Teacher` (instructor information)

## API Endpoint

**GET** `/api/students/{student_id}/schedule/`

**Query Parameters**:

## UI Considerations

- **Week Grid View**: Default view showing Monday-Friday with time slots
- **List View**: Chronological list of upcoming classes
- **Calendar View**: Monthly calendar with color-coded courses
- Color coding: Each course has unique color for easy identification
- Visual indicators:
  - Current time marker (red line)
  - Past classes (grayed out)
  - Cancelled classes (strikethrough)
  - Room changes (highlighted)
- Quick actions: Click class for details, long-press for options
- Print-friendly CSS for physical schedule printouts
- Mobile: Swipe between days, tap for details
- Export button prominent in header
- Real-time updates via WebSocket for cancellations
- Timezone display (student's local timezone)
- Breadcrumb: Dashboard → My Schedule