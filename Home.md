# Nasz System Obsługi Studiów NSOS

## Project Overview

**NSOS** is an academic management system designed to help educational institutions monitor and minimize teacher overtime by providing visibility into workload distribution against contracted hours (pensum).

### Core Value
- **Track** teacher working hours vs. contracted pensum in real-time
- **Identify** overtime situations before they become problems
- **Optimize** teaching assignments to minimize unnecessary overtime
- **Report** on workload distribution for better resource planning

## Current Phase: MVP

We are currently developing the **Minimum Viable Product** focused on the core overtime tracking functionality.

### MVP Scope
The MVP includes essential features for administrators and teachers:
- Teacher account management
- Position and pensum definitions
- Subject and group creation with teacher assignments
- Real-time overtime dashboard
- Personal hour register for teachers
- Basic reporting capabilities

### What's NOT in MVP
- Student enrollment system
- Grade management
- Notifications
- Advanced filtering and search
- Historical trend analysis
- Backup/restore functionality

## Documentation

### Use Cases
Detailed use case documentation for MVP features:
- **[Use Cases Overview](Use-Cases/Overview)** - Summary table and actor descriptions
- [UC-01: Create Teacher Account](Use-Cases/UC-01-Create-Teacher-Account)
- [UC-02: Define Academic Position](Use-Cases/UC-02-Define-Academic-Position)
- [UC-03: Create Subject and Assign Groups](Use-Cases/UC-03-Create-Subject-Assign-Groups)
- [UC-04: View Teacher Overtime Dashboard](Use-Cases/UC-04-View-Overtime-Dashboard)
- [UC-05: View Personal Hour Register](Use-Cases/UC-05-View-Personal-Hour-Register)
- [UC-06: Modify Teacher Assignment](Use-Cases/UC-06-Modify-Teacher-Assignment)
- [UC-07: Generate Overtime Report](Use-Cases/UC-07-Generate-Overtime-Report)
- [UC-08: Manage Academic Semester](Use-Cases/UC-08-Manage-Academic-Semester)

### Technical Documentation
- [Architecture Overview](Architecture/Overview) _(coming soon)_
- [Database Schema](Architecture/Database-Schema) _(coming soon)_
- [API Documentation](API/Overview) _(coming soon)_
- [Setup Guide](Development/Setup-Guide) _(coming soon)_

## User Roles

### Administrator
**Access Level:** Full system access

**Key Responsibilities:**
- Manage teacher accounts and positions
- Create and assign teaching groups
- Monitor overtime across all teachers
- Generate reports for management
- Manage semesters and academic calendar

**Key Features:**
- Overtime Dashboard (UC-04)
- Teacher Assignment Management (UC-01, UC-06)
- Report Generation (UC-07)

### Teacher
**Access Level:** Read-only, personal data

**Key Responsibilities:**
- View personal teaching schedule
- Monitor own workload vs. pensum
- Access assigned group information

**Key Features:**
- Personal Hour Register (UC-05)

## Quick Links

### For Developers
- [GitHub Repository](https://github.com/przemekkojs/NSOS) _(update with actual link)_
- [Project Board](https://github.com/users/przemekkojs/projects/2) _(update with actual link)_
- [Issues](https://github.com/przemekkojs/NSOS/issues)
- [Contributing Guidelines](Development/Contributing) _(coming soon)_

## Key Concepts

### Pensum
**Definition:** The contracted number of teaching hours per semester that a teacher is obligated to fulfill based on their position and employment contract.

**Example:** An Assistant Professor with full-time employment might have a pensum of 180 hours per semester.

### Overtime
**Definition:** Teaching hours assigned beyond the teacher's pensum. Overtime may require additional compensation or approval.

**Calculation:** `Overtime = Assigned Hours - Pensum`

**Status Indicators:**
_TODO_

### Teaching Group
**Definition:** A specific class section with assigned time, location, teacher, and student capacity.

**Example:** "Introduction to Databases - Group 1A - Monday 10:00-12:00 - Room 301 - Dr. Smith - 30 students"

## Contributing

This project is currently in active development. If you'd like to contribute:

1. Check the [Project Board](https://github.com/users/przemekkojs/projects/2) for open tasks
2. Read the [Contributing Guidelines](Development/Contributing)
3. Pick an issue labeled `good-first-issue` or `help-wanted`
4. Submit a Pull Request

## Contact & Support

- **Email:** contact@example.com _(update with actual email)_
