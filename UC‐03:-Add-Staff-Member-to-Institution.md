**Actor**: Administrator

**Preconditions**:
- Admin is authenticated
- Admin belongs to target institution (role=ADMIN)

**Main Flow**:
1. Admin navigates to "Institution X" 
2. Admin navigates to "Staff Management"
3. Admin clicks "Add Staff"
4. Admin enters email of existing user OR invites new user
5. Admin selects role (TEACHER, ADMIN, ADMINISTRATIVE_STAFF)
6. If role=TEACHER:
   - Admin is prompted to select or add Position (can be done later)
7. System creates StaffMembership
8. System sends notification email (if new user)
9. System displays success message

**Postconditions**:
- StaffMembership created
- User can access institution data based on role

**Alternative Flows**:
- 4a: User already member of institution → Show error - flow terminates
- 4b: Email doesn't exist → Create pending invitation (post-MVP: skip for now, show error) - 
- 6a: Admin adds themselves as teacher → Allow - flow continues to step 7

**Exceptions**:
- `UserAlreadyMemberError`
- `UserNotFoundError`
- `InsufficientPermissionsError`

---

```mermaid
flowchart TD
    %% Title
    A0([Start]) --> A1[Admin navigates to Institution X]
    A1 --> A2[Admin navigates to Staff Management]
    A2 --> A3[Admin clicks Add Staff]
    A3 --> A4[Admin enters email of existing user or invites new user]
    A4 --> A5[Admin selects role: TEACHER, ADMIN, ADMINISTRATIVE_STAFF]
    A5 -->|Role = TEACHER| A6[Admin selects or adds Position - optional]
    A5 -->|Other roles| A7[System creates StaffMembership]

    A6 --> A7[System creates StaffMembership]
    A7 --> A8[System sends notification email - if new user]
    A8 --> A9[System displays success message]
    A9 --> A10([End: StaffMembership created])

    %% Alternative Flows
    A4 -->|User already member| B1[Show error: User already member of institution]
    A4 -->|Email not found| B2[Show error: User not found - no invitation feature yet]
    A5 -->|Admin adds themselves as teacher| A6

    %% Alternative / Exception Labels
    B1:::alt --> A3
    B2:::alt --> A3

    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    class A0,A1,A2,A3,A4,A5,A6,A7,A8,A9,A10 main;
```