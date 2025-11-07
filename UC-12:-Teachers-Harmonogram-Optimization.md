# UC-12: Optimize Teacher Assignments (Overtime Minimization Tool)

**Actor**: Administrator

**Preconditions**: 
- Administrator is logged in
- At least one institution exists in the system
- At least one semester exists in the system
- Multiple teachers are assigned to groups (UC-10)
- At least some teachers have overtime or workload imbalance
- Administrator has permission to run optimization tools

**Main Flow**:
1. Administrator navigates to workload optimization tool
2. Administrator selects target institution and semester
3. System displays current workload status:
   - Total overtime hours across all teachers
   - Number of teachers in overtime
   - Workload distribution visualization (histogram/chart)
   - Potential savings estimate
4. Administrator configures optimization parameters:
   - Optimization goal (minimize overtime, balance workload, minimize conflicts, multi-objective)
   - Constraints:
     - Lock specific assignments (prevent changes)
     - Respect teacher preferences/expertise (if available)
     - Maintain minimum teachers per group
     - Respect subject-teacher expertise matching
   - Optimization aggressiveness (conservative, moderate, aggressive)
5. Administrator clicks "Preview Optimization"
6. System runs optimization algorithm:
   - Analyzes current assignments
   - Identifies reassignment opportunities
   - Calculates optimal distribution
   - Generates proposed changes
7. System displays optimization preview:
   - Proposed reassignments (move teacher X from group A to group B)
   - Before/after workload comparison per teacher
   - Expected overtime reduction
   - New conflicts introduced (if any)
   - Workload balance improvement metrics
8. Administrator reviews proposed changes:
   - View detailed impact per teacher
   - Filter changes by teacher or group
   - Accept all changes
   - Accept selected changes
   - Reject changes
9. Administrator clicks "Apply Changes"
10. System validates proposed changes (recheck conflicts)
11. System applies accepted reassignments
12. System recalculates all teacher workloads
13. System generates optimization report
14. System displays confirmation with before/after metrics

**Postconditions**:
- Teacher assignments are updated based on optimization
- Teacher workloads are rebalanced
- Overtime hours are reduced (if possible)
- Optimization report is saved for audit trail
- Teachers receive notifications about assignment changes
- Changes are reflected in workload dashboard (UC-11)
- Changes appear in teacher schedules (UC-13)

**Alternative Flows**:
- 3a: No optimization possible → System shows "All teachers optimally assigned" or "Insufficient flexibility for optimization"
- 6a: Optimization takes too long → System shows progress indicator or offers to run as background job
- 7a: Optimization suggests removing assignments → Administrator must manually reassign or accept gaps
- 8a: Administrator disagrees with suggestions → Can manually adjust specific assignments before applying
- 8b: New conflicts detected → System highlights conflicts, allows administrator to resolve or skip conflicting changes
- 11a: Validation fails (e.g., teacher no longer available) → System rolls back changes and reports errors
- 14a: Administrator wants to undo optimization → System provides rollback option (time-limited, e.g., 24 hours)

**Exceptions**:
- `OptimizationFailedError` - algorithm failed to find solution
- `InsufficientDataError` - not enough assignments to optimize
- `ValidationError` - proposed changes violate business rules
- `ConcurrentModificationError` - assignments changed during optimization
- `InsufficientPermissionsError` - user lacks optimization rights
- `OptimizationTimeoutError` - algorithm exceeded time limit

**Business Rules**:
- Optimization is a suggestion tool, not automatic (requires admin approval)
- Locked assignments cannot be modified by optimizer
- Primary teacher must remain assigned to each group (can reassign but not remove)
- Subject expertise matching scored higher in objective function
- Teacher preferences weighted in optimization (if data available)
- Minimum teacher qualifications respected (e.g., PhD required for graduate courses)
- Schedule conflicts are soft constraints (generate warnings but don't block)
- Optimization runs in transaction (all-or-nothing for applied changes)
- Historical assignments considered (minimize churn, prefer stability)
- Multi-institution teachers' workload across all institutions considered
- Optimization report stored for audit and comparison
- Can run multiple optimization scenarios before applying
- Rollback window: 24 hours after applying (preserves old assignments temporarily)

**Optimization Objectives**:

**Primary Objectives:**
1. **Minimize Total Overtime**: `minimize Σ(max(0, assigned_hours - pensum))`
2. **Balance Workload**: `minimize σ(workload_percentage)` (standard deviation)
3. **Minimize Conflicts**: `minimize count(schedule_conflicts)`

**Secondary Objectives:**
4. **Maximize Expertise Match**: `maximize Σ(teacher_subject_expertise_score)`
5. **Minimize Assignment Changes**: `minimize count(reassignments)` (stability)
6. **Respect Preferences**: `maximize Σ(preference_satisfaction_score)`

**Constraints:**
- `∀ group: count(primary_teachers) ≥ 1` (every group must have primary teacher)
- `∀ locked_assignment: no_change` (locked assignments preserved)
- `∀ teacher: assigned_hours ≤ max_allowed_hours` (hard limit if configured)
- `∀ assignment: teacher_qualifications ⊆ required_qualifications`
- `∀ assignment: no_hard_schedule_conflicts` (same time, same teacher, different groups)

**Optimization Algorithm Options:**
1. **Greedy Reassignment**: Fast, may not find global optimum
2. **Simulated Annealing**: Better solution quality, slower
3. **Linear Programming**: Optimal for single objective, requires constraints linearization
4. **Genetic Algorithm**: Good for multi-objective, moderate speed
5. **Constraint Programming**: Handles complex constraints well

**Data Import Considerations** (Optimization Configuration):
```csv
staff_email,subject_codes,expertise_level,preference_score,max_hours_override,min_hours_override
john.doe@university.edu,"CS101;CS102;CS201",expert,0.9,200,150
jane.smith@university.edu,"CS301;CS401",intermediate,0.7,180,140
bob.jones@university.edu,"CS101L;CS102L",expert,1.0,120,80
```

---

## Flow Diagram

```mermaid
flowchart TD
    %% Start
    A0([Start]) --> A1[Administrator navigates to optimization tool]
    
    %% Main Flow
    A1 --> A2[Administrator selects institution and semester]
    A2 --> A3[System displays current workload status]
    A3 --> A4{Optimization possible?}
    
    A4 -->|No flexibility| B1[Show: 'No optimization possible'<br/>Suggestions displayed]
    B1 --> C1{Administrator action}
    C1 -->|Adjust constraints| A5
    C1 -->|Exit| A25
    
    A4 -->|Yes| A5[Administrator configures optimization parameters]
    A5 --> A6[Set goal: minimize overtime / balance / multi-objective]
    A6 --> A7[Configure constraints:<br/>locked assignments, expertise, preferences]
    A7 --> A8[Select aggressiveness level]
    
    A8 --> A9[Administrator clicks 'Preview Optimization']
    A9 --> A10{Run as background job?}
    
    A10 -->|Long running| B2[System queues background job]
    B2 --> B3[Show progress indicator]
    B3 --> A11
    A10 -->|Quick| A11[System runs optimization algorithm]
    
    A11 --> A12[System analyzes current assignments]
    A12 --> A13[System identifies reassignment opportunities]
    A13 --> A14[System calculates optimal distribution]
    A14 --> A15{Solution found?}
    
    A15 -->|No| B4[Show: 'No better solution found'<br/>Suggestions for manual improvement]
    B4 --> C2{Try different parameters?}
    C2 -->|Yes| A5
    C2 -->|No| A25
    
    A15 -->|Yes| A16[System displays optimization preview]
    A16 --> A17[Show: proposed changes, before/after comparison,<br/>overtime reduction, new conflicts]
    
    A17 --> A18{Administrator reviews changes}
    
    A18 -->|View details| E1[Display per-teacher impact]
    E1 --> A18
    
    A18 -->|Filter changes| E2[Apply filters by teacher/group]
    E2 --> A18
    
    A18 -->|Manual adjustments| E3[Administrator modifies specific assignments]
    E3 --> A18
    
    A18 -->|Reject all| A5
    
    A18 -->|Accept selected| A19[Mark selected changes for application]
    A19 --> A20
    
    A18 -->|Accept all| A20[Administrator clicks 'Apply Changes']
    
    A20 --> A21[System validates proposed changes]
    A21 -->|Valid| A22[System applies accepted reassignments in transaction]
    A21 -->|Invalid| B5[Show validation errors]
    
    B5 --> C3{Administrator action}
    C3 -->|Fix issues| E3
    C3 -->|Skip invalid| A22
    C3 -->|Cancel| A17
    
    A22 --> A23[System recalculates all workloads]
    A23 --> A24[System generates optimization report]
    A24 --> A25[System displays confirmation with metrics]
    
    A25 --> A26{Further actions?}
    A26 -->|View report| E4[Display detailed report]
    E4 --> A26
    A26 -->|Run again| A5
    A26 -->|Rollback changes| E5[Restore previous assignments]
    E5 --> A3
    A26 -->|Done| A27([End: Optimization complete])
    
    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    classDef decision fill:#fff9e6,stroke:#f9a825,stroke-width:2px,color:#000;
    classDef external fill:#e3f2fd,stroke:#1976d2,stroke-width:1px,color:#000;
    classDef warning fill:#fff3e0,stroke:#f57c00,stroke-width:1px,color:#333;
    classDef process fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px,color:#000;
    
    class A0,A1,A2,A3,A5,A6,A7,A8,A9,A16,A17,A19,A20,A22,A23,A24,A25,A27 main;
    class A11,A12,A13,A14 process;
    class B1,B4,B5 warning;
    class B2,B3 alt;
    class A4,A10,A15,A18,A26,C1,C2,C3 decision;
    class E1,E2,E3,E4,E5 external;
```

## Data Model Impact

**Models Affected**:

**New Model: `OptimizationRun`**
```python
OptimizationRun:
  - id: UUID (PK)
  - institution_id: UUID (FK → Institution)
  - semester_id: UUID (FK → Semester)
  - run_date: Timestamp
  - status: Enum(pending, running, completed, failed, partially_applied, rolled_back)
  - optimization_goal: Enum(minimize_overtime, balance_workload, minimize_conflicts, multi_objective)
  - aggressiveness: Enum(conservative, moderate, aggressive)
  - constraints: JSONB [locked assignments, preferences, etc.]
  - algorithm_used: String(50) [e.g., 'simulated_annealing']
  - execution_time_seconds: Integer
  - initial_state: JSONB [workload snapshot before optimization]
  - proposed_changes_count: Integer
  - applied_changes_count: Integer
  - rejected_changes_count: Integer
  - metrics_before: JSONB [total_overtime, avg_workload, conflicts, etc.]
  - metrics_after: JSONB
  - improvement_percentage: Decimal(5,2)
  - created_by: UUID (FK → User)
  - applied_at: Timestamp [nullable]
  - applied_by: UUID (FK → User) [nullable]
  - rolled_back_at: Timestamp [nullable]
  - rolled_back_by: UUID (FK → User) [nullable]
  
  Indexes:
    - (semester_id, run_date)
    - (status, created_by)
    - (institution_id, semester_id, status)
```

**New Model: `OptimizationChange`**
```python
OptimizationChange:
  - id: UUID (PK)
  - optimization_run_id: UUID (FK → OptimizationRun)
  - change_type: Enum(reassign, add_teacher, remove_teacher, adjust_hours)
  - source_group_id: UUID (FK → Group) [nullable for add_teacher]
  - target_group_id: UUID (FK → Group) [nullable for remove_teacher]
  - staff_id: UUID (FK → Staff)
  - old_role: Enum(primary, assistant, substitute) [nullable]
  - new_role: Enum(primary, assistant, substitute) [nullable]
  - old_hours: Decimal(6,2) [nullable]
  - new_hours: Decimal(6,2) [nullable]
  - impact_score: Decimal(8,4) [contribution to objective function improvement]
  - conflicts_introduced: Integer [default: 0]
  - status: Enum(proposed, accepted, rejected, applied, failed)
  - failure_reason: Text [nullable]
  - is_locked: Boolean [default: false, cannot be modified by optimization]
  - created_at: Timestamp
  - applied_at: Timestamp [nullable]
  
  Indexes:
    - (optimization_run_id, status)
    - (staff_id, status)
    - (source_group_id, target_group_id)
```

**New Model: `TeacherExpertise`** (for optimization scoring)
```python
TeacherExpertise:
  - id: UUID (PK)
  - staff_id: UUID (FK → Staff)
  - subject_id: UUID (FK → Subject) [nullable, can be subject category]
  - subject_category: String(100) [nullable, e.g., "Programming", "Theory", "Mathematics"]
  - expertise_level: Enum(beginner, intermediate, advanced, expert)
  - expertise_score: Decimal(3,2) [0.0-1.0, normalized]
  - years_teaching: Integer [nullable]
  - preference_score: Decimal(3,2) [0.0-1.0, how much teacher wants to teach this]
  - last_taught_date: Date [nullable]
  - created_at: Timestamp
  - updated_at: Timestamp
  
  Indexes:
    - (staff_id, subject_id)
    - (staff_id, subject_category)
    - (expertise_level, expertise_score)
```

**New Model: `AssignmentLock`**
```python
AssignmentLock:
  - id: UUID (PK)
  - group_teacher_id: UUID (FK → GroupTeacher)
  - lock_reason: Text
  - locked_at: Timestamp
  - locked_by: UUID (FK → User)
  - unlocks_at: Timestamp [nullable, auto-unlock date]
  - is_active: Boolean [default: true]
  
  Indexes:
    - (group_teacher_id, is_active)
    - (is_active, unlocks_at)
```

**New Model: `OptimizationConstraint`**
```python
OptimizationConstraint:
  - id: UUID (PK)
  - institution_id: UUID (FK → Institution)
  - constraint_type: Enum(max_hours_per_teacher, min_hours_per_teacher, max_groups_per_teacher, expertise_required, preference_weight)
  - constraint_value: JSONB [flexible storage for different constraint types]
  - is_hard_constraint: Boolean [true = must satisfy, false = soft constraint]
  - penalty_weight: Decimal(5,2) [for soft constraints in objective function]
  - is_active: Boolean [default: true]
  - created_at: Timestamp
  - updated_at: Timestamp
  
  Indexes:
    - (institution_id, constraint_type, is_active)
```

**Updated Model: `GroupTeacher`** (add optimization-related fields)
```python
GroupTeacher:
  # ... existing fields from UC-10 ...
  - optimization_locked: Boolean [default: false, prevent changes by optimizer]
  - lock_reason: Text [nullable]
  - expertise_match_score: Decimal(3,2) [0.0-1.0, cached from TeacherExpertise]
  - last_optimization_change: Timestamp [nullable]
```

**New View: `v_optimization_opportunities`** (Materialized view)
```sql
CREATE MATERIALIZED VIEW v_optimization_opportunities AS
SELECT 
  sem.id as semester_id,
  gt1.staff_id as source_teacher_id,
  gt2.staff_id as target_teacher_id,
  gt1.group_id as source_group_id,
  gt2.group_id as target_group_id,
  gt1.total_hours as source_teacher_hours,
  gt2.total_hours as target_teacher_hours,
  s1.total_assigned_hours as source_total_workload,
  s2.total_assigned_hours as target_total_workload,
  s1.overtime_hours as source_overtime,
  s2.remaining_pensum as target_remaining,
  -- Potential improvement score
  CASE 
    WHEN s1.overtime_hours > 0 AND s2.remaining_pensum > gt1.total_hours 
    THEN gt1.total_hours -- full reassignment possible
    ELSE 0 
  END as potential_savings
FROM group_teacher gt1
JOIN staff s1 ON gt1.staff_id = s1.id
JOIN "group" g1 ON gt1.group_id = g1.id
JOIN semester sem ON g1.semester_id = sem.id
CROSS JOIN group_teacher gt2
JOIN staff s2 ON gt2.staff_id = s2.id
JOIN "group" g2 ON gt2.group_id = g2.id
WHERE g1.semester_id = g2.semester_id
  AND gt1.staff_id != gt2.staff_id
  AND s1.overtime_hours > 0
  AND s2.remaining_pensum > 0
  AND gt1.optimization_locked = false
  AND gt2.optimization_locked = false;
```

## API Endpoints

**POST** `/api/v1/optimization/preview`
- Request body: optimization parameters
- Response: proposed changes with impact analysis

**POST** `/api/v1/optimization/apply`
- Request body: optimization_run_id + selected change IDs
- Response: application results with updated workloads

**GET** `/api/v1/optimization/runs?semester_id={id}&status={status}`
- List optimization runs with filters

**GET** `/api/v1/optimization/runs/{id}`
- Get detailed optimization run with all proposed changes

**POST** `/api/v1/optimization/rollback/{run_id}`
- Rollback applied optimization (within time window)

**GET** `/api/v1/optimization/opportunities?semester_id={id}`
- Get list of potential reassignment opportunities

**POST** `/api/v1/optimization/lock-assignment`
- Lock specific assignment from optimization

**DELETE** `/api/v1/optimization/lock-assignment/{lock_id}`
- Unlock assignment

**GET** `/api/v1/optimization/config?institution_id={id}`
- Get optimization constraints and configuration

**PUT** `/api/v1/optimization/config`
- Update optimization constraints

**POST** `/api/v1/optimization/expertise/import`
- Bulk import teacher expertise data

## UI Considerations

**Optimization Wizard Layout**:

**Step 1: Current Status**
```
┌────────────────────────────────────────────────────────────┐
│ Workload Optimization - Spring 2025                        │
├────────────────────────────────────────────────────────────┤
│ Current Status:                                            │
│                                                             │
│ Total Overtime: 142 hours across 8 teachers               │
│ ████████████░░░░░░░░░░░░░░░░░░░░░░░░░░  (17.8%)          │
│                                                             │
│ Workload Distribution:                                     │
│     6 │     ▁▁                                             │
│     5 │   ▃▃██▃▃                                           │
│     4 │  ▅████████▅                                        │
│     3 │ ████████████▅                                      │
│     2 │███████████████▃                                    │
│     1 │██████████████████▁                                 │
│       └────────────────────────────────                    │
│       0%  25% 50% 75% 100% 125% 150%                      │
│                                                             │
│ Estimated Potential Savings: 80-120 hours                 │
│                                                             │
│ [Continue to Configuration →]                              │
└────────────────────────────────────────────────────────────┘
```

**Step 2: Configuration**
```
┌────────────────────────────────────────────────────────────┐
│ Optimization Goal:                                         │
│ ○ Minimize overtime hours (fastest)                       │
│ ● Balance workload across teachers (recommended)          │
│ ○ Minimize schedule conflicts                             │
│ ○ Multi-objective (balance all factors)                   │
│                                                             │
│ Aggressiveness:                                            │
│ ○ Conservative (minimal changes, 5-10% improvement)       │
│ ● Moderate (balanced, 10-20% improvement)                 │
│ ○ Aggressive (max improvement, many changes)              │
│                                                             │
│ Constraints:                                               │
│ ☑ Respect teacher expertise matching                      │
│ ☑ Respect locked assignments (12 locked)                  │
│ ☑ Maintain at least 1 primary teacher per group           │
│ ☐ Minimize assignment changes (prefer stability)          │
│                                                             │
│ Advanced Options: [Show ▼]                                 │
│                                                             │
│ [← Back] [Preview Optimization →]                          │
└────────────────────────────────────────────────────────────┘
```

**Step 3: Preview Results**
```
┌────────────────────────────────────────────────────────────┐
│ Optimization Preview                     ⏱️ Calculated in 2.3s│
├────────────────────────────────────────────────────────────┤
│ Expected Improvements:                                     │
│ • Overtime reduced: 142h → 24h (83% reduction)            │
│ • Average workload: 87.3% → 91.5% (better balance)        │
│ • Teachers in overtime: 8 → 2                              │
│ • Workload std deviation: 28.4 → 12.1 (better balance)    │
│ • New conflicts introduced: 3 (manageable)                 │
│                                                             │
│ Proposed Changes (18 reassignments):                       │
│ ┌──────────────────────────────────────────────────────┐  │
│ │ ☑ Jane Smith: CS101-L1 → Unassign (49h freed)       │  │
│ │   Impact: 229h → 180h (127% → 100%)                 │  │
│ │                                                       │  │
│ │ ☑ Bob Jones: Unassigned → CS101-L1 (49h added)      │  │
│ │   Impact: 94h → 143h (78% → 119% ⚠️ new overtime)   │  │
│ │                                                       │  │
│ │ ☑ Jane Smith: Unassigned → CS102-Lab (35h added)    │  │
│ │   Impact: 180h → 215h (stays in overtime)           │  │
│ │   Expertise match: High (0.95)                       │  │
│ └──────────────────────────────────────────────────────┘  │
│                                                             │
│ ⚠️ Warnings:                                                │
│ • 3 new schedule conflicts (back-to-back classes)         │
│ • Bob Jones will enter overtime (need approval)           │
│                                                             │
│ [View All Changes] [Adjust Selection]                      │
│ [← Back] [Apply Selected Changes]                          │
└────────────────────────────────────────────────────────────┘
```

**Change Detail View** (expandable):
```
┌────────────────────────────────────────────────────────────┐
│ Change #1: Reassign CS101-L1 from Jane Smith to Bob Jones │
├────────────────────────────────────────────────────────────┤
│ Source Teacher: Jane Smith                                 │
│ Before: 229h / 180h (127% - overtime 49h)                 │
│ After:  180h / 180h (100% - no overtime) ✅                │
│                                                             │
│ Target Teacher: Bob Jones                                  │
│ Before: 94h / 120h (78% - underutilized)                  │
│ After:  143h / 120h (119% - overtime 23h) ⚠️              │
│                                                             │
│ Group: CS101-L1 (Intro to Programming)                     │
│ Hours: 49h │ Schedule: Mon/Wed 10:00-11:45 │ Room: A101   │
│                                                             │
│ Expertise Match:                                            │
│ Jane Smith: Expert (0.95) → Bob Jones: Intermediate (0.75)│
│ Match quality: Acceptable ✓                                │
│                                                             │
│ New Conflicts: None                                        │
│                                                             │
│ Net Impact: -49h overtime (Jane) +23h overtime (Bob)       │
│ = -26h total overtime reduction                            │
│                                                             │
│ ☑ Accept this change                                       │
└────────────────────────────────────────────────────────────┘
```

**Filters & Selection**:
- Filter by: teacher, group, impact level, conflict status
- Bulk select: Accept all / Reject all / Accept high-impact only
- Change type icons: ➡️ Reassign, ➕ Add, ➖ Remove
- Impact indicator: 🟢 High positive, 🟡 Neutral, 🔴 Negative

**Applying Changes View**:
```
┌────────────────────────────────────────────────────────────┐
│ Applying Optimization Changes...                           │
│                                                             │
│ Progress: 12 / 15 changes applied                          │
│ ████████████████████████████░░░░░░░░░░  80%               │
│                                                             │
│ ✅ Jane Smith: CS101-L1 unassigned                         │
│ ✅ Bob Jones: CS101-L1 assigned                            │
│ ✅ Jane Smith: CS102-Lab assigned                          │
│ ⏳ Recalculating workloads...                              │
│                                                             │
│ Please wait, do not close this window.                     │
└────────────────────────────────────────────────────────────┘
```

**Completion Summary**:
```
┌────────────────────────────────────────────────────────────┐
│ ✅ Optimization Complete!                                   │
├────────────────────────────────────────────────────────────┤
│ Changes Applied: 15 of 18 proposed                         │
│ Time: 5.7 seconds                                          │
│                                                             │
│ Results:                                                    │
│ Before → After                                             │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│ Total Overtime:        142h → 31h (-78%)           🎉      │
│ Avg Workload:          87.3% → 91.5%               ✅      │
│ Teachers in Overtime:  8 → 3                       ✅      │
│ Workload Std Dev:      28.4 → 13.2                 ✅      │
│ Schedule Conflicts:    12 → 15 (+3)                ⚠️      │
│                                                             │
│ 🔔 15 teachers will be notified of assignment changes     │
│                                                             │
│ [View Detailed Report] [View Workload Dashboard]           │
│ [Rollback Changes] [Run Another Optimization]              │
└────────────────────────────────────────────────────────────┘
```

**Visual Features**:
- Before/after comparison charts (bar charts, distribution histograms)
- Teacher workload heat map (calendar view)
- Network graph showing reassignments (nodes = teachers, edges = changes)
- Progress animations during optimization
- Real-time validation feedback
- Undo/redo for change selection

**Mobile Considerations**:
- Simplified wizard (one parameter per screen)
- Swipe through proposed changes
- Quick accept/reject gestures
- Summary-focused view (hide detailed metrics)

---

## Backend Unit Tests

**Optimization Algorithm (`tests/services/test_optimization.py`):**
- `minimize_overtime()` correctness with known optimal solution
- `balance_workload()` distribution improvement
- `calculate_reassignment_impact()` scoring accuracy
- Constraint satisfaction validation
- Edge case: no feasible solution exists
- Edge case: all assignments locked
- Multiple objectives weighted combination
- Performance test: optimization time with 100 teachers, 500 groups

**Conflict Detection (`tests/services/test_optimization_conflicts.py`):**
- Detect new conflicts after reassignment
- Calculate conflict severity
- Validate conflict resolution
- Schedule validation after optimization

**Transaction Handling (`tests/services/test_optimization_transactions.py`):**
- Rollback on partial failure
- Concurrent modification detection
- Atomic application of multiple changes
- Rollback within time window

**API Endpoints (`tests/api/test_optimization.py`):**
- POST `/api/v1/optimization/preview` with various configurations
- POST `/api/v1/optimization/apply` success
- POST with validation errors (e.g., locked assignments changed)
- GET optimization run history
- POST rollback functionality

**Edge Cases:**
- Teacher removed from institution during optimization
- Group deleted during optimization
- Semester dates changed during optimization
- Pensum updated during optimization
- All reassignments rejected by admin
- Optimization timeout handling

## Frontend Unit Tests

**Components (`src/components/Optimization.test.tsx`):**
- Configuration form validation
- Change selection state management
- Before/after metrics calculation
- Progress indicator updates
- Error handling display

**State Management (`src/store/optimization.test.ts`):**
- Optimization run state transitions
- Change acceptance/rejection state
- Rollback state management
- Notification triggering

**Algorithm Mocking (`src/services/optimizationService.test.ts`):**
- Mock optimization results
- Preview generation from mock data
- Impact calculation utilities

## E2E Tests (Playwright)

**Happy Path (`e2e/optimization/optimize-workload.spec.ts`):**
```typescript
test('admin optimizes teacher workload successfully', async ({ page }) => {
  // Login → Navigate to optimization
  // Select semester with overtime teachers
  // Configure: balance workload, moderate aggressiveness
  // Click preview → Verify improvements shown