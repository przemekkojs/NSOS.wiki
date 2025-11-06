## Introduction

This section contains detailed use case documentation for the **Nasz System Obsługi Studiów (NSOS) MVP**. Each use case describes a specific interaction between a user (actor) and the system to accomplish a particular goal.

The use cases are written following a standardized format to ensure consistency and completeness. They serve as the foundation for system requirements, development tasks, and acceptance testing.


## Use Case Index

| ID | Name | Primary Actor |
|---|---|---|
| [UC-01](UC-01-Create-Teacher-Account) | Create Teacher Account | Administrator | 
| [UC-02](UC-02-Define-Academic-Position) | Define Academic Position with Pensum | Administrator | 
| [UC-03](UC-03-Create-Subject-Assign-Groups) | Create Subject and Assign Groups | Administrator | 
| [UC-04](UC-04-View-Overtime-Dashboard) | View Teacher Overtime Dashboard | Administrator |
| [UC-05](UC-05-View-Personal-Hour-Register) | View Personal Hour Register | Teacher | 
| [UC-06](UC-06-Modify-Teacher-Assignment) | Modify Teacher Assignment | Administrator | 
| [UC-07](UC-07-Generate-Overtime-Report) | Generate Overtime Report | Administrator |
| [UC-08](UC-08-Manage-Academic-Semester) | Manage Academic Semester | Administrator |

## Use Case Index

| ID | Name | Primary Actor |
|---|---|---|
| **Authentication & Institution Setup** |
| [UC-01](UC-01-Register-And-Login-Admin) | Register and Login Administrator | Administrator |
| [UC-02](UC-02-Create-Institution) | Create Institution | Administrator |
| [UC-03](UC-03-Add-Employee-To-Institution) | Add Employee to Institution | Administrator |
| **Semester & Academic Structure** |
| [UC-04](UC-04-Create-Academic-Semester) | Create Academic Semester | Administrator |
| [UC-05](UC-05-Define-Academic-Position) | Define Academic Position with Pensum | Administrator |
| [UC-06](UC-06-Add-Custom-Holiday) | Add Custom Holiday to Semester | Administrator |
| [UC-07](UC-07-Add-Study-Program) | Add Study Program to Semester | Administrator |
| **Course & Group Management** |
| [UC-08](UC-08-Create-Subject) | Create Subject (Course) | Administrator |
| [UC-09](UC-09-Create-Group-Define-Schedule) | Create Group and Define Schedule | Administrator |
| [UC-10](UC-10-Assign-Teachers-To-Group) | Assign Teachers to Group | Administrator |
| **Workload Management** |
| [UC-11](UC-11-View-Teacher-Workload-Dashboard) | View Teacher Workload Dashboard | Administrator |
| [UC-12](UC-12-Optimize-Teacher-Assignments) | Optimize Teacher Assignments (Minimize Overtime) | Administrator |
| [UC-13](UC-13-View-Personal-Schedule) | View Personal Schedule | Teacher |
| [UC-14](UC-14-View-Personal-Hour-Register) | View Personal Hour Register | Teacher |
| **Student Functions** |
| [UC-15](UC-15-Browse-Available-Courses) | Browse and Filter Available Courses | Student |
| [UC-16](UC-16-Enroll-In-Course) | Enroll in Course | Student |
| [UC-17](UC-17-View-Course-Schedule) | View Course Schedule | Student |
| [UC-18](UC-18-View-Grades) | View Grades | Student |
| [UC-19](UC-19-Submit-Grade-Appeal) | Submit Grade Appeal | Student |
| **Teacher Grading Functions** |
| [UC-20](UC-20-View-Assigned-Groups) | View Assigned Teaching Groups | Teacher |
| [UC-21](UC-21-Assign-Grades) | Assign Grades to Students | Teacher |
| [UC-22](UC-22-Download-Student-List) | Download Student List | Teacher |
| **Notifications & Reporting** |
| [UC-23](UC-23-Send-Enrollment-Notification) | Send Enrollment Notification | System |
| [UC-24](UC-24-Send-Class-Cancellation-Notice) | Send Class Cancellation Notice | System |
| [UC-25](UC-25-Generate-Hours-Report) | Generate Hours Worked Report | Administrator |
| **User Management** |
| [UC-26](UC-26-Manage-User-Accounts) | Manage User Accounts (CRUD) | Administrator |
| [UC-27](UC-27-Manage-Enrollment-Records) | Manage Enrollment Records | Administrator |
| [UC-28](UC-28-Handle-Enrollment-Exceptions) | Handle Enrollment Exceptions | Administrator |

## Actor Descriptions

### Administrator

**Role:** System administrator with full access to all system functions.

**Responsibilities:**
- Manage user accounts (teachers)
- Define organizational structures (positions, departments)
- Create and schedule courses and teaching groups
- Assign teachers to teaching groups
- Monitor teacher workload and overtime across the institution
- Generate reports for management and HR
- Manage academic calendar and semesters

**Key Goals:**
- Minimize teacher overtime through optimal assignment distribution
- Ensure all courses have assigned teachers
- Provide accurate workload data to management
- Maintain system data accuracy

**Pain Points:**
- Manual tracking of teaching hours is time-consuming
- Difficult to identify overtime situations before they occur
- Lack of real-time visibility into workload distribution
- Generating reports requires consolidating data from multiple sources

### Teacher

**Role:** Faculty member with limited, read-only access to personal data.

**Responsibilities:**
- View personal teaching schedule
- Monitor own workload against pensum
- Access information about assigned teaching groups
- Review historical teaching assignments

**Frequency of Use:** Weekly (more frequent at semester start)

**Key Goals:**
- Understand current workload commitment
- Plan personal schedule around teaching obligations
- Ensure fair workload distribution
- Identify potential overtime situations

**Pain Points:**
- Unclear about total teaching hours committed
- Difficult to track whether approaching or exceeding pensum
- No central place to view all teaching assignments
- Manual calculation of total hours across multiple groups

## Use Case Categories

### User Management
- [UC-01: Create Teacher Account](UC-01-Create-Teacher-Account)

### System Configuration
- [UC-02: Define Academic Position with Pensum](UC-02-Define-Academic-Position)
- [UC-08: Manage Academic Semester](UC-08-Manage-Academic-Semester)

### Course Management
- [UC-03: Create Subject and Assign Groups](UC-03-Create-Subject-Assign-Groups)
- [UC-06: Modify Teacher Assignment](UC-06-Modify-Teacher-Assignment)

### Monitoring & Reporting
- [UC-04: View Teacher Overtime Dashboard](UC-04-View-Overtime-Dashboard)
- [UC-05: View Personal Hour Register](UC-05-View-Personal-Hour-Register)
- [UC-07: Generate Overtime Report](UC-07-Generate-Overtime-Report)

## Use Case Template Structure

Each use case follows this standard structure:

### Header Information
- **ID:** unique identifier (e.g. UC-01)
- **Name:** Short, descriptive title
- **Primary Actor:** Who initiates the use case
- **Scope:** Boundary of the system being described
- **Level:** One of _User Goal_, _Subfunction_, or _Summary_
- **Stakeholders:** All parties with interest in the use case

### Main Success Scenario
Step-by-step description of the typical, successful path through the use case.

> Example:
> 1. 'Actor performs an action.
> 2. 'System validates input.'
> 3. 'System provides confirmation.'



### Extensions
Alternative paths, error conditions, and variations from the main scenario. Referenced by step number (e.g., "3a" means alternative at step 3).

> Example:
> 3. Input is invalid -> System display an error message and returns to step 2.

### Preconditions
What must be true before the use case can start.

> Example: User is authenticated

### Postconditions (Success Guarantees)
What is guaranteed to be true after successful completion.

> Example: Data is stored and confirmed in the system.

### Minimal Guarantees (optional)
What the system guarantees even if the use case fails

> Example: No partial data is saved

### Frequency of Use (optional)
Indicates how often this use case is expected to occur.

> Example: Performed once per user registration

### Business Rules / Constraints (optional)

> Example: Password must meet security policy requirements.
---

## Priority Definitions

### Critical
**Core MVP functionality** - System cannot deliver value without this feature. Failure to implement blocks MVP launch.

**Examples:** UC-04 (Overtime Dashboard)

### High
**Essential for MVP** - Required for system to be useful and complete. Should be in first release.

**Examples:** UC-01, UC-03, UC-05, UC-06, UC-07

### Medium
**Important but not blocking** - Enhances usability or provides necessary support functions. Can be delivered shortly after MVP if needed.

**Examples:** UC-08

### Low
**Nice to have** - Provides additional value but system is functional without it. Can be deferred to future phases.


## Traceability

Each use case can be traced to:
- **GitHub Issues:** Implementation tasks reference use case IDs (e.g., `[UC-03] Implement subject creation`)
- **Test Cases:** Acceptance tests map to use case scenarios
- **API Endpoints:** REST endpoints implement use case actions
- **UI Components:** Screens/forms fulfill use case interactions

**Example Traceability Chain:**
```
UC-04 (View Dashboard) 
  → Issue #15: Implement overtime dashboard 
  → PR #23: Add dashboard component
  → API: GET /api/teachers/overtime-summary
  → Test: test_overtime_dashboard_displays_correctly
```

## Questions or Feedback?

If you find issues with use cases or need clarification:
1. Check if your question relates to a specific use case
2. Open a GitHub issue with label `documentation` and `use-case`
3. Reference the use case ID in your issue title

**Example:** `[UC-04] Clarification needed: What if teacher has multiple positions?`
