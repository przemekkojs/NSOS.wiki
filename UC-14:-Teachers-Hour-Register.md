# UC-14: Teacher Views Personal Hour Register

**Actor**: Teacher (Staff Member)

**Preconditions**: 
- Teacher is logged in
- Teacher has staff account in at least one institution (UC-03)
- Teacher has position with defined pensum (UC-05)
- Teacher has been assigned to groups (UC-10)
- Teacher has permission to view their own hour register

**Main Flow**:
1. Teacher navigates to hour register page
2. Teacher selects target semester (defaults to current)
3. System calculates and displays hour register summary:
   - Contracted pensum hours
   - Total assigned hours (from all assignments)
   - Hours completed (classes that have occurred)
   - Hours remaining (future classes)
   - Overtime hours (if exceeded pensum)
   - Utilization percentage
4. System displays detailed breakdown table with columns:
   - Group name and subject
   - Role (primary, assistant, substitute)
   - Total hours for assignment
   - Hours completed
   - Hours remaining
   - Start date and end date
   - Status (active, completed, cancelled)
5. System displays timeline/progress visualization:
   - Monthly breakdown of hours
   - Cumulative hours chart over semester
   - Comparison with pensum target line
6. Teacher can interact with register:
   - Filter by institution (if multi-institution)
   - Filter by role type
   - Filter by status (active, completed, all)
   - Sort by hours, date, subject
   - Expand assignment to see individual class occurrences
7. Teacher clicks on assignment to view occurrence details:
   - List of all class occurrences for that assignment
   - Status per occurrence (scheduled, completed, cancelled, rescheduled)
   - Hours per occurrence
   - Attendance records (if tracked)
   - Substitutions (if occurred)
8. System provides export options:
   - Export to CSV/Excel
   - Export to PDF report
   - Generate official hour certificate (if enabled)
9. Teacher can view historical comparison:
   - Compare current semester with previous semesters
   - Year-over-year workload trends
   - Average hours per semester

**Postconditions**:
- Teacher has clear visibility of hours worked and remaining
- Hour calculations are accurate and up-to-date
- Teacher can verify hours for payroll/administrative purposes
- Export generates official documentation (if needed)

**Alternative Flows**:
- 3a: Teacher has no assignments → Display zero hours with message
- 3b: Teacher is in overtime → Highlight overtime hours prominently
- 5a: Semester not yet started → Show only projected hours
- 6a: Teacher is multi-institution → Show combined view with institution breakdown
- 7a: Class was cancelled → Show cancelled status with hours not counted
- 7b: Class was substituted → Show substitute teacher info and hours transfer
- 8a: Generate certificate → System creates official document with institution seal/signature
- 9a: No historical data → Show message "No previous semesters available"

**Exceptions**:
- `NoAssignmentsError` - teacher has no assignments in selected semester
- `SemesterNotFoundError` - selected semester doesn't exist
- `CalculationError` - hour calculation failed
- `InsufficientPermissionsError` - user not authorized to view hour register
- `ExportFailedError` - report generation failed

**Business Rules**:
- **Hours calculation**: 
  - Total hours = sum of all assignment hours
  - Completed hours = sum of hours for classes that have occurred (occurrence_date < today)
  - Remaining hours = sum of hours for future classes
  - Cancelled classes don't count toward completed hours
- **Overtime calculation**: 
  - Overtime = max(0, total_assigned_hours - pensum)
  - Overtime only applies if hours are actually worked (not just assigned)
- **Substitution rules**:
  - If teacher substitutes: hours count toward their register
  - If teacher is substituted: hours don't count (transferred to substitute)
  - Partial substitutions counted proportionally
- **Multi-institution teachers**: 
  - Hours tracked separately per institution
  - Combined view shows total across all institutions
  - Pensum applies per institution (or combined based on contract)
- **Rescheduled classes**: 
  - Count hours based on actual occurrence date
  - If rescheduled to future: count as remaining
  - If rescheduled to past: count as completed
- **Historical data retention**: 
  - Hour registers preserved indefinitely for audit
  - Snapshots taken at semester end (final calculation)
  - Historical records are read-only
- **Hour precision**: 
  - Calculated to 0.25 hour precision (15-minute increments)
  - Displayed as decimal hours (e.g., 1.75h) or hours:minutes (1h 45m)
- **Verification**: 
  - Teachers can flag discrepancies for admin review
  - Admins can manually adjust hours with justification
  - All adjustments logged for audit trail
- **Certificate generation**: 
  - Requires semester completion (or admin override)
  - Includes official institution details
  - Digitally signed (if enabled)
  - Can be used for payroll, tax purposes, or external verification

**Hour Calculation Examples**:

**Example 1: Standard Assignment**
```
Group: CS101-L1
Schedule: Mon/Wed 10:00-11:45 (1.75h per class)
Occurrences: 28 classes in semester
Total Hours: 28 × 1.75h = 49h
Completed (as of March 10): 8 × 1.75h = 14h
Remaining: 20 × 1.75h = 35h
```

**Example 2: Substitute Assignment**
```
Group: MATH101-G1
Original Teacher: Dr. Smith
Substitute: Dr. Jones (3 weeks, 6 classes)
Dr. Smith Hours: Total 60h - 10.5h (substituted) = 49.5h
Dr. Jones Hours: +10.5h (substitute work)
```

**Example 3: Cancelled Classes**
```
Group: CS201-L1
Total Assigned: 45h (30 occurrences)
Cancelled: 3 classes (4.5h)
Adjusted Total: 40.5h (only classes that occurred or will occur)
```

---

TODO: flow diagram

## Data Model Impact

## API Endpoints

**GET** `/api/v1/teacher/hours?semester_id={id}&institution_id={id}`
- Get hour register summary and breakdown for teacher

**GET** `/api/v1/teacher/hours/summary?semester_id={id}`
- Get quick summary statistics

**GET** `/api/v1/teacher/hours/entries?semester_id={id}&status={active|completed|all}`
- Get detailed hour register entries (assignments)

**GET** `/api/v1/teacher/hours/occurrences?entry_id={id}`
- Get individual class occurrences for specific assignment

**GET** `/api/v1/teacher/hours/timeline?semester_id={id}&granularity={daily|weekly|monthly}`
- Get time-series data for visualization

**GET** `/api/v1/teacher/hours/comparison?staff_id={id}&semester_ids={id1,id2,id3}`
- Compare hours across multiple semesters

**POST** `/api/v1/teacher/hours/export`
- Generate hour register export

## UI Considerations

**Hour Register Dashboard**:

```
┌────────────────────────────────────────────────────────────────────────┐
│ 📊 Hour Register - Spring 2025           [Prof. John Doe]  [⚙️ Export] │
│ [Semester: Spring 2025 ▼]  [Institution: All ▼]                       │
├────────────────────────────────────────────────────────────────────────┤
│ ┌──────────────────────────────────────────────────────────────────┐  │
│ │ Summary                                                           │  │
│ │ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────┐ │  │
│ │ │ Contracted │ │  Assigned  │ │ Completed  │ │   Remaining    │ │  │
│ │ │   Pensum   │ │   Hours    │ │   Hours    │ │     Hours      │ │  │
│ │ │            │ │            │ │            │ │                │ │  │
│ │ │   180.0h   │ │   169.5h   │ │    56.5h   │ │     113.0h     │ │  │
│ │ └────────────┘ └────────────┘ └────────────┘ └────────────────┘ │  │
│ │                                                                   │  │
│ │ Utilization: 94.2%  ████████████████████░░  (10.5h under pensum) │  │
│ │                                                                   │  │
│ │ ⚠️ Note: 3.5h cancelled (not counted toward completed)           │  │
│ └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│ ┌──────────────────────────────────────────────────────────────────┐  │
│ │ 📈 Hours Timeline                                                 │  │
│ │    60h┤                                                    ╱─────  │  │
│ │    50h┤                                             ╱─────╱        │  │
│ │    40h┤                                      ╱─────╱               │  │
│ │    30h┤                               ╱─────╱                      │  │
│ │    20h┤                        ╱─────╱                             │  │
│ │    10h┤                 ╱─────╱                                    │  │
│ │     0h└────┬────┬────┬────┬────┬────┬────                         │  │
│ │          Feb  Mar  Apr  May  Jun                                  │  │
│ │                                                                    │  │
│ │ Legend: ─── Completed  ─ ─ ─ Projected  ••• Pensum Target        │  │
│ └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│ ┌──────────────────────────────────────────────────────────────────┐  │
│ │ Assignments Breakdown                    [Filter ▼] [Export CSV]  │  │
│ ├──────────────────────────────────────────────────────────────────┤  │
│ │ Group      │Subject        │Role    │Total│Done│Remain│Status    ││  │
│ ├────────────┼───────────────┼────────┼─────┼────┼──────┼──────────┤│  │
│ │CS101-L1    │Intro to Prog  │Primary │49.0h│16.6│32.4h │🟢 Active ││  │
│ │            │               │        │     │(10)│(19)  │          ││  │
│ │            │[Expand for details ▼]                                ││  │
│ ├────────────┼───────────────┼────────┼─────┼────┼──────┼──────────┤│  │
│ │CS201-L1    │Data Struct    │Primary │45.0h│15.0│30.0h │🟢 Active ││  │
│ │            │               │        │     │(9) │(18)  │          ││  │
│ ├────────────┼───────────────┼────────┼─────┼────┼──────┼──────────┤│  │
│ │CS301-Lab   │Adv Prog Lab   │Asst    │35.0h│11.7│23.3h │🟢 Active ││  │
│ │            │               │        │     │(7) │(14)  │          ││  │
│ ├────────────┼───────────────┼────────┼─────┼────┼──────┼──────────┤│  │
│ │MATH101-G1  │Calculus I     │Subst   │10.5h│10.5│ 0.0h │✅ Done   ││  │
│ │            │(3 weeks only) │        │     │(6) │(0)   │          ││  │
│ ├────────────┼───────────────┼────────┼─────┼────┼──────┼──────────┤│  │
│ │CS150-L2    │Programming 2  │Primary │30.0h│ 2.7│24.0h │⚠️ Issue  ││  │
│ │            │               │        │     │(1) │(9)   │3h missing││  │
│ │            │               │        │     │    │      │[Report]  ││  │
│ └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

**Expanded Assignment View**:

```
┌────────────────────────────────────────────────────────────────────────┐
│ CS101-L1 - Introduction to Programming (Primary Teacher)              │
├────────────────────────────────────────────────────────────────────────┤
│ Period: Feb 17, 2025 - Jun 15, 2025                                   │
│ Total Hours: 49.0h  │  Completed: 16.6h (10 classes)  │  Remaining: 32.4h (19 classes) │
│                                                                         │
│ Class Occurrences:                                                     │
│ ┌──────────────────────────────────────────────────────────────────┐  │
│ │ Date       │ Time        │ Room │ Hours │ Status      │ Notes    │  │
│ ├────────────┼─────────────┼──────┼───────┼─────────────┼──────────┤  │
│ │ 2025-02-17 │ 10:00-11:45 │ A101 │ 1.75h │ ✅ Completed│          │  │
│ │ 2025-02-19 │ 10:00-11:45 │ A101 │ 1.75h │ ✅ Completed│          │  │
│ │ 2025-02-24 │ 10:00-11:45 │ A101 │ 1.75h │ ✅ Completed│          │  │
│ │ 2025-02-26 │ 10:00-11:45 │ A101 │ 1.75h │ ✅ Completed│          │  │
│ │ 2025-03-03 │ 10:00-11:45 │ A101 │ 1.75h │ ✅ Completed│          │  │
│ │ 2025-03-05 │ 10:00-11:45 │ A101 │ 1.75h │ ✅ Completed│          │  │
│ │ 2025-03-10 │ 10:00-11:45 │ A101 │ 1.75h │ ✅ Completed│          │  │
│ │ 2025-03-12 │ 10:00-11:45 │ A101 │ 1.75h │ ✅ Completed│          │  │
│ │ 2025-03-15 │ 10:00-11:45 │ A101 │ 1.75h │ 🔴 Cancelled│ Holiday  │  │