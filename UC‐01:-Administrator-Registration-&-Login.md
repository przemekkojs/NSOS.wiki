**Actor**: Unregistered User / Administrator

**Preconditions**: 
- User has valid email
- Institution exists (or will be created)

**Main Flow**:
1. User navigates to registration page
2. User provides: email, password, first_name, last_name
3. System validates email
4. Validate password strength
5. System creates User account (via django-allauth)
6. System sends verification email
7. User verifies email
8. User logs in
9. System creates session

**Postconditions**:
- User account created and verified
- User is authenticated

**Alternative Flows**:
- 3a: Invalid email format → Show validation error
- 3b: Email already exists → Show error "Email already registered"
- 4a: Password too weak → Show password requirements

**Exceptions**:
- `EmailAlreadyExistsError`
- `InvalidEmailFormatError`
- `WeakPasswordError`
