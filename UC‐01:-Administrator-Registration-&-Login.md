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

---

```mermaid
flowchart TD
    %% Title
    A0([Start]) --> A1[User navigates to registration page]

    %% Main Flow
    A1 --> A2[User provides: email, password, first name, last name]
    A2 --> A3[System validates email format]
    A3 -->|Valid| A4[System validates password strength]
    A3 -->|Invalid| B1[Show validation error: Invalid email format]
    
    A4 --> |Strong| A5[System checks if email already exists]
    A4 -->|Weak| B2[Show password requirements: Weak password]

    A5 -->|Unique| A6[System creates User account]
    A5 -->|Exists| B3[Show error: Email already registered]

    A6 --> A7[System sends verification email]


    A7 --> A8[User verifies email]
    A8 --> A9[User logs in]
    A9 --> A10[System creates session]
    A10 --> A11([End: User authenticated & account verified])

    %% Alternative / Exception Labels
    B1:::alt --> A2
    B2:::alt --> A2
    B3:::alt --> A2

    %% Styling
    classDef alt fill:#ffeaea,stroke:#ff4d4d,stroke-width:1px,color:#333;
    classDef main fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#000;
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A0 main;
```

