**Actor**: Administrator

**Preconditions**:
- User is authenticated
- User has no institution membership OR is creating additional institution

**Main Flow**:
1. Admin navigates to "Create Institution"
2. Admin provides: name, code, address
3. System validates code uniqueness
4. System creates Institution
5. System creates StaffMembership (user, institution, role=enum(TEACHER, ADMIN, STUFF))
6. System displays success message

**Postconditions**:
- Institution created
- Admin is linked to institution with ADMIN role

**Alternative Flows**:
- 3a: Code already exists → Show error "Institution code must be unique"
- 4a: Missing required fields → Show validation errors

**Exceptions**:
- `InstitutionCodeAlreadyExistsError`
- `ValidationError`