# Database Schema

## Institution
- **name**: `str`
- **code**: `str` (unique)
- **address**: `text`
- **created_at**: `datetime`
- **is_active**: `bool`

## User (Django AbstractUser + allauth)
- **email**: `str` (unique)
- **first_name**: `str`
- **last_name**: `str`
- **is_active**: `bool`
- **date_joined**: `datetime`

## StaffMembership
*Links User to Institution*
- **user**: `FK(User)`
- **institution**: `FK(Institution)`
- **role**: `enum(TEACHER, ADMIN, ADMINISTRATIVE_STAFF)`
- **is_active**: `bool`
- **joined_at**: `datetime`
- **left_at**: `datetime` (nullable)

## Position
*Defines pensum for a teacher at an institution*
- **staff_membership**: `FK(StaffMembership)` [teacher only]
- **semester**: `FK(Semester)`
- **pensum_hours**: `decimal` (total hours for semester)
- **pensum_type**: `enum(PER_SEMESTER, PER_MONTH, PER_WEEK)`
- **hour_types**: `JSONField` (lecture: true, lab: true, seminar: false)
- **notes**: `text`

## Semester
- **institution**: `FK(Institution)`
- **name**: `str` (e.g., "Winter 2024/2025")
- **start_date**: `date`
- **end_date**: `date`
- **is_active**: `bool`
- **created_at**: `datetime`

## CustomHoliday
- **semester**: `FK(Semester)`
- **date**: `date`
- **name**: `str`
- **affects_all_groups**: `bool` (default: True)
- **description**: `text`

## FieldOfStudy
- **institution**: `FK(Institution)`
- **name**: `str` (e.g., "Computer Science")
- **code**: `str`
- **is_active**: `bool`
- **opened_at**: `date`

## SemesterFieldOfStudy
*M2M through table*
- **semester**: `FK(Semester)`
- **field_of_study**: `FK(FieldOfStudy)`
- **is_active**: `bool` (can close a field for specific semester)
- **notes**: `text`

## Subject (Course)
- **field_of_study**: `FK(FieldOfStudy)`
- **name**: `str` (e.g., "Mathematics 101")
- **code**: `str`
- **hour_type**: `enum(LECTURE, LAB, SEMINAR, WORKSHOP, PROJECT)`
- **description**: `text`
- **ects_credits**: `int`

## Group
*Teaching group for a subject*
- **subject**: `FK(Subject)`
- **semester**: `FK(Semester)`
- **name**: `str` (e.g., "Group A", "Monday Morning")
- **student_limit**: `int`
- **location**: `str` (text for MVP)
- **created_at**: `datetime`
- **is_active**: `bool`

## GroupTeacherAssignment
- **group**: `FK(Group)`
- **teacher**: `FK(StaffMembership)` [must be TEACHER role]
- **assigned_at**: `datetime`
- **removed_at**: `datetime` (nullable)
- **hours_per_occurrence**: `decimal` (e.g., 1.5 for 90-min class)

## Schedule
*RRULE-based recurring sessions*
- **group**: `FK(Group)`
- **rrule**: `str` (RFC 5545 format)
- **start_time**: `time`
- **end_time**: `time`
- **effective_from**: `date`
- **effective_until**: `date` (nullable)
- **notes**: `text`

## ScheduleException
*Override/cancel specific occurrences*
- **schedule**: `FK(Schedule)`
- **exception_date**: `date`
- **is_cancelled**: `bool`
- **new_start_time**: `time` (nullable)
- **new_end_time**: `time` (nullable)
- **new_location**: `str` (nullable)
- **reason**: `text`

## QualificationSubject
*Which subjects can teacher teach*
- **teacher**: `FK(StaffMembership)` [TEACHER role]
- **subject**: `FK(Subject)`
- **granted_at**: `datetime`
- **notes**: `text`
