# CTD AutoLoan API Documentation

## API Overview

- Base URL: http://localhost:3000
- Authentication: JWT Bearer Token
- Interactive Docs: http://localhost:3000/api-docs

Note: run server first `bin/rail s1 to get access to Swagger

## Authentication Endpoints

**1. Register New User**

POST `/signup`

Register a new user (customer, loan_officer, or underwriter).

**Request Body**
```
{
  "user": {
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "phone_number": "1234567890",
    "password": "Password123!",
    "password_confirmation": "Password123!",
    "role": "customer"
  }
} 
```

**Response (201 Created)**

```
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "user": {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "phone_number": "1234567890",
    "role": "customer",
    "created_at": "2026-01-09T22:17:21.638Z",
    "updated_at": "2026-01-09T22:17:21.638Z"
  }
}
```

**Error Response (422 Unprocessable Entity)**
```
{
  "errors": {
    "email": ["has already been taken"],
    "password": ["is too short (minimum is 8 characters)"]
  }
}
```

**Error Response for empty body: **
```
{
    "status": {
        "code": 422,
        "message": "User couldn't be created successfully.",
        "errors": [
            "Email can't be blank",
            "Password can't be blank",
            "Email can't be blank",
            "Email must be a valid email address",
            "First name can't be blank",
            "Last name can't be blank",
            "Phone number can't be blank",
            "Phone number must be a valid phone number",
            "Role can't be blank"
        ]
    }
}
```

**2. User Login**

POST `/login`

Description: Authenticate and receive JWT token. No authentication required

**Request Body**
```
{
  "email": "john.doe@example.com",
  "password": "Password123!"
  }
}
```

**Response (201 Created)**
```
{

  "user": {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "phone_number": "1234567890",
    "role": "customer",
    "created_at": "2026-01-09T22:17:21.638Z",
    "updated_at": "2026-01-09T22:17:21.638Z"
   },
   "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxI...",
}
```

**Error Response (401) for invalid credentials:**
```
{ "Invalid email or password." }
```

**Error Response (401) for empty body:**

```{ You need to sign in or sign up before continuing. } ````


**3. User Logout**

Description: Logout current user. 

**Requires authentication**
**Headers Required**: 
`Authorization: Bearer {{access_token}} (example: eyJhbGciOiJIUzI1NiJ9...)`

**Request Body**
(Empty request body) or `{}`

**Success Response (204)**
(Empty response body) or `{}`

**Error Response (401)**
```
{ "You need to sign in or sign up before continuing." }
```

## User Management

**4. Get Current User**

GET `/me`

Description: Get profile of logged-in user

**Requires authentication**
**Headers Required**: 
`Authorization: Bearer {{access_token}} (example: eyJhbGciOiJIUzI1NiJ9...)`

**Request Body**
empty or {}

Success Response (200)

**Response (201 Created)**
```
{
  "id": 1,
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@example.com",
  "phone_number": "1234567890",
  "role": "customer",
  "created_at": "2026-01-09T22:17:21.638Z",
  "updated_at": "2026-01-09T22:17:21.638Z"
}
```

**5. List All Users**

GET `/api/v1/users`

**Requires authentication & specific role**
**Headers Required**: 
`Authorization: Bearer {{access_token}} (example: eyJhbGciOiJIUzI1NiJ9...)`

**Request Body**
empty ot {}

**Response (201 Created)**
```
[
  {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "phone_number": "1234567890",
    "role": "customer",
    "created_at": "2026-01-09T22:17:21.638Z",
    "updated_at": "2026-01-09T22:17:21.638Z"
  },
  {
    "id": 2,
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane.smith@example.com",
    "phone_number": "0987654321",
    "role": "loan_officer",
    "created_at": "2026-01-09T22:18:21.638Z",
    "updated_at": "2026-01-09T22:18:21.638Z"
  }
]
```

** Error Response (401 Unauthorized)**
`"You need to sign in or sign up before continuing." `

or for cumstomer (does not have access to other user)
```
{
    "errors": [
        "Unauthorized"
    ]
}
```

**6. Get Specific User**

GET `/api/v1/users/:id`

Description: Get user by ID

**Requires authentication & parameters** 
**Headers Required**: 
`Authorization: Bearer {{access_token}} (example: eyJhbGciOiJIUzI1NiJ9...)`
**Parameters Required**:  User ID (integer) 

**Request Body**
empty ot {}

**Response (200 OK)**
```
{
  "id": 1,
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@example.com",
  "phone_number": "1234567890",
  "role": "customer",
  "created_at": "2026-01-09T22:17:21.638Z",
  "updated_at": "2026-01-09T22:17:21.638Z"
} 
```

**Error Response (422 Unprocessable Entity)**
```
{
    "errors": [
        "User not found"
    ]
} 
```

**7. Update User**

PATCH `/api/v1/users/{id}`

Description: Update user information

**Requires authentication & parameters** 
**Headers Required**: 
`Authorization: Bearer {{access_token}} (example: eyJhbGciOiJIUzI1NiJ9...)`
**Parameters Required**:  User ID (integer) 

**Request Body**
``` 
{
  "user": {
    "first_name": "John",
    "last_name": "Doe",
    "phone_number": "1234567890"
  }
}
```

**Response (200 OK)**
```
{
  "id": 1,
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@example.com",
  "phone_number": "1234567890",
  "role": "customer",
  "created_at": "2026-01-09T22:17:21.638Z",
  "updated_at": "2026-01-09T22:17:21.638Z"
} 
```

**Error Response (422 Unprocessable Entity)**
```
{
    "errors": [
        "phone_number": ["is invalid"]
    ]
} 
```

**8. Delete User**

Description: Delete user account

**Requires authentication & parameters** 
**Headers Required**: 
`Authorization: Bearer {{access_token}} (example: eyJhbGciOiJIUzI1NiJ9...)`
**Parameters Required**:  User ID (integer) 

**Request Body**
empty ot {}

** Success Response (204)**
(Empty response body)

**Error Response (401)**
```
{
    "errors": [
        "User not found"
    ]
} 
```


