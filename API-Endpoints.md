# API Documentation:

> [!IMPORTANT]
> All front facing may only make requests to the API Gateway. All other services are internal and cannot be accessed via the internet.

## API Gateway

### Endpoint Summary
| Method    | Endpoint                                                        | Summary                                 |
| :-------- | :-------------------------------------------------------------- | :-------------------------------------- |
| **GET**   | [`/`](#-get-)                                                   | Health check endpoint                   |
| **POST**  | [`/auth/login`](#-post-authlogin)                               | Authenticate and set token cookie       |
| **POST**  | [`/auth/logout`](#-post-authlogout)                             | Logout and clear token cookie           |
| **POST**  | [`/registry/register`](#-post-registryregister)                 | Register a service & its routes         |
| **POST**  | [`/registry/register-openapi`](#-post-registryregister-openapi) | Register by OpenAPI spec                |
| **POST**  | [`/registry/heartbeat`](#-post-registryheartbeat)               | Renew instance heartbeat                |
| **POST**  | [`/registry/deregister`](#-post-registryderegister)             | Deregister an instance                  |
| WebSocket | [`/ws/collab`](#websocket-wscollab)                             | WebSocket endpoint for Collab service   |
| WebSocket | [`/ws/fe`](#websocket-wsfe)                                     | WebSocket endpoint for Frontend clients |
| **GET**   | [`/ws/status`](#get-wsstatus)                                   | Get status of all WebSocket connections |
| **ANY**   | [`/{path}`](#-any-path)                                         | Forward request to registered service   |

### 🔍 **GET** `/`

Health check endpoint to verify the API Gateway is running.

**Response 200:**

```json
{
  "status": "working"
}
```

### 🔐 **POST** `/auth/login`

Authenticate user by forwarding credentials to the **User Service** `/auth/login`.
On success, an `HttpOnly` cookie is set with the access token.

**Request:**

```json
{
  "username": "user@example.com",
  "password": "password123"
}
```

**Response 200:**

```json
{
  "access_token": "<SESSION_TOKEN>"
}
```

**Cookie Set:**

```
access_token=<SESSION_TOKEN>; HttpOnly; Secure=False; SameSite=Lax; Expires=<timestamp>
```

**Errors:**

* `400 / 401` Invalid credentials
* `502` User Service no response

### 🔐 **POST** `/auth/logout`

Logs out the current user by invalidating the stored token and clearing the session cookie.

**Headers / Cookies:**

```
Cookie: access_token=<SESSION_TOKEN>
```

**Response 200:**

```
(access token removed)
```

### 🧾 **POST** `/registry/register`

Register a service instance and its available routes. Re-registering the same `service_name` overrides previous route definitions.

**Request body (`RegisterServicePayload`):**

```json
{
  "service_name": "qs",
  "instance_id": "b4a937a3-992d-46b8-946b-6d900c1e8134",
  "address": "localhost:8001",
  "routes": [
    {
      "path": "/questions",
      "methods": { "GET": ["user","admin"], "POST": ["admin"] }
    },
    {
      "path": "/questions/{id}",
      "methods": { "GET": ["user","admin"], "DELETE": ["admin"] }
    }
  ]
}
```

**Response 200:**

```json
{
  "detail": "Service registered"
}
```

**Errors:**
`422` Validation error

### 📘 **POST** `/registry/register-openapi`

Register a service by supplying its OpenAPI JSON. The gateway parses `paths` and HTTP methods (uppercased). Roles can be inferred via an `x-roles` extension at the operation level.

**Request body (`RegisterOpenApiPayload`):**

```json
{
  "service_name": "qs",
  "instance_id": "b4a937a3-992d-46b8-946b-6d900c1e8134",
  "address": "localhost:8001",
  "openapi": {
    "openapi": "3.1.0",
    "paths": {
      "/questions": {
        "get": {
          "summary": "List questions",
          "x-roles": ["user","admin"]
        },
        "post": {
          "summary": "Create question",
          "x-roles": ["admin"]
        }
      }
    }
  }
}
```

**Response 200:**

```json
{
  "detail": "Service registered from OpenAPI"
}
```

**Errors:**
`422` Validation error

### ❤️ **POST** `/registry/heartbeat`

Renew the heartbeat for a service instance so it remains routable.

> [!NOTE]
> Call this periodically **before the gateway’s configured TTL expires**.
> If a heartbeat expires, the instance is excluded from routing until it registers/heartbeats again.

**Request body (`ServiceInstancePayload`):**

```json
{
  "service_name": "qs",
  "instance_id": "b4a937a3-992d-46b8-946b-6d900c1e8134"
}
```

**Response 200:**

```json
{
  "detail": "Heartbeat refreshed"
}
```

**Errors:**
`422` Validation error

### 📴 **POST** `/registry/deregister`

Remove a service instance from the registry (use on graceful shutdown).

**Request body (`ServiceInstancePayload`):**

```json
{
  "service_name": "qs",
  "instance_id": "b4a937a3-992d-46b8-946b-6d900c1e8134"
}
```

**Response 200:**

```json
{
  "detail": "Service deregistered"
}
```

**Errors:**
`422` Validation error

### **WebSocket** `/ws/collab`

WebSocket endpoint for the Collab service to connect to the API Gateway.

**Connection**: Establishes a persistent connection between the collaboration service and the API Gateway.

**Message Format (Collab → Frontend)**:

```json
{
  "user_id": "target_user_id",
  "match_id": "match_id",
  "message": "message_content"
}
```

### **WebSocket** `/ws/fe`

WebSocket endpoint for Frontend clients to connect to the API Gateway.

**Authentication**: User is authenticated via HTTP cookies before WebSocket connection is established.

**Connection**: Establishes a persistent connection between a frontend client and the API Gateway.

**Message Format (Frontend → Collab)**:

```json
{
  "match_id": "match_id",
  "message": "message_content"
}
```

### **GET** `/ws/status`

Get the status of all active WebSocket connections.

**Response 200**:

```json
{
  "active_connections_count": 3,
  "active_connection": {
    "websocket:collab": {
      "url": "172.20.0.1:12345",
      "type": "collab"
    },
    "websocket:fe:user_id_1": {
      "url": "172.20.0.1:54321",
      "type": "fe",
      "user_id": "user_id_1"
    }
  }
}
```

### 🌐 **ANY** `/{path}`

Handles all other requests dynamically using the **Service Registry**.

**Headers / Cookies:**

```
Cookie: access_token=<SESSION_TOKEN>
```

**Response [200-299](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status#successful_responses):**

```json
{"data"}
```

**Errors:**

| Status | Description         |
| :----- | :------------------ |
| `404`  | Route not found     |
| `405`  | Method not allowed  |
| `401`  | Role not allowed    |
| `429`  | Rate limit exceeded |
| `502`  | Service error       |
| `504`  | Service timeout     |


## User

### Endpoint Summary
| Method     | Endpoint                     | Summary                          | Header                   |
| :--------- | :--------------------------- | :------------------------------- | :----------------------- |
| **GET**    | `/`                          | Health check endpoint            | —                        |
| **POST**   | `/auth/login`                | Authenticate user and return JWT | —                        |
| **POST**   | `/auth/register`             | Register new user                | —                        |
| **POST**   | `/auth/request-verify-token` | Request email verification token | —                        |
| **POST**   | `/auth/verify`               | Verify user via token            | —                        |
| **POST**   | `/auth/forgot-password`      | Send password reset email        | —                        |
| **POST**   | `/auth/reset-password`       | Reset password via token         | —                        |
| **GET**    | `/users/me`                  | Get current user info            | `X-User-ID` *(required)* |
| **PATCH**  | `/users/me`                  | Update current user info         | `X-User-ID` *(required)* |
| **GET**    | `/users/{id}`                | Get user by ID *(admin only)*    | `X-User-ID` *(required)* |
| **PATCH**  | `/users/{id}`                | Update user by ID *(admin only)* | `X-User-ID` *(required)* |
| **DELETE** | `/users/{id}`                | Delete user *(admin only)*       | `X-User-ID` *(required)* |

### 🔍 **GET** `/`
Health check endpoint to verify the User service is running.
**Response 200:**
```json
{
  "status": "working"
}
```

### **POST** `/auth/login`

Authenticate a user using email and password.

**Request (form):**

```json
{
  "username": "user@example.com",
  "password": "password123"
}
```

**Response 200:**

```json
{
  "access_token": "<JWT_TOKEN>",
  "token_type": "bearer",
  "user_id": "uuid",
  "role": { "id": 1, "role": "user" }
}
```

**Errors:**

* `400 LOGIN_BAD_CREDENTIALS` — invalid credentials or inactive user
* `400 LOGIN_USER_NOT_VERIFIED` — user not verified
* `422` — validation error


### **POST** `/auth/register`

Registers a new user account.

**Request:**

```json
{
  "email": "user@example.com",
  "password": "password123",
  "first_name": "John",
  "last_name": "Doe"
}
```

**Response 201:**
Returns created user details.

**Errors:**

* `400 REGISTER_USER_ALREADY_EXISTS`
* `400 REGISTER_INVALID_PASSWORD`
* `422` Validation error

### **POST** `/auth/request-verify-token`

Requests a verification token to be sent to the user’s email.
> [!NOTE]
> To prevent malicious users from guessing existing users in the database, the route will always return a `202 Accepted` response, even if the user requested does not exist, not active or already verified.

**Request:**

```json
{
  "email": "user@example.com"
}
```

**Response:** `202 Accepted`

### **POST** `/auth/verify`

Verifies the user account. Requires the token generated by the `/request-verify-token` route.

**Request:**

```json
{
  "token": "<verification_token>"
}
```

**Response 200:** Returns verified user details.

**Errors:**

* `400 VERIFY_USER_BAD_TOKEN`
* `400 VERIFY_USER_ALREADY_VERIFIED`

### **POST** `/auth/forgot-password`

Sends password reset token to the given email.
> [!NOTE]
> To prevent malicious users from guessing existing users in the database, the route will always return a `202 Accepted` response, even if the user requested does not exist.

**Request:**

```json
{
  "email": "user@example.com"
}
```

**Response:** `202 Accepted`

### **POST** `/auth/reset-password`

Resets a password. Requires the token generated by the `/forgot-password` route.

**Request:**

```json
{
  "token": "<reset_token>",
  "password": "newpassword123"
}
```

**Response:** `200 OK`

**Errors:**

* `400 RESET_PASSWORD_BAD_TOKEN`
* `400 RESET_PASSWORD_INVALID_PASSWORD`

---

> [!IMPORTANT]
> All `/users` routes require a header containing the UUID of the current user:<br>
> > Header:<br>
> > X-User-ID: <uuid> (required)<br>
> 
> ❌ No Authorization Bearer token is used — the gateway authenticates the user and injects this header.

### **GET** `/users/me`

Fetch details of the current authenticated user.

**Header:**

```yaml
X-User-ID: <uuid>
```

**Response 200:**

```json
{
  "id": "uuid",
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "role": { "id": 1, "role": "user" }
}
```

### **PATCH** `/users/me`

Updates the current user’s profile.

**Header:**

```yaml
X-User-ID: <uuid>
```

**Request:**

```json
{
  "first_name": "Jane",
  "last_name": "Doe"
}
```

**Response:** Updated user info.

**Errors:**

* `400 UPDATE_USER_EMAIL_ALREADY_EXISTS`
* `400 UPDATE_USER_INVALID_PASSWORD`

### **GET** `/users/{id}`

Fetch a user by ID.

**Header:**

```yaml
X-User-ID: <uuid>   # Required (admin user)
```

**Response 200:** User info

**Errors:**

* `403` Not a superuser
* `404` User not found

### **PATCH** `/users/{id}`

Update user info by ID.

**Header:**

```yaml
X-User-ID: <uuid>   # Required (admin user)
```

**Request:**

```json
{
  "first_name": "Jane",
  "last_name": "Doe"
}
```

**Response:** Updated user info.

**Errors:**

* `403` Not a superuser
* `404` User not found

### **DELETE** `/users/{id}`

Delete user by ID.

**Header:**

```yaml
X-User-ID: <uuid>   # Required (admin user)
```

**Response:** `204 No Content`

**Errors:**

* `403` Not a superuser
* `404` User not found


## Question

### Endpoint Summary
| Method     | Endpoint                              | Summary                                                       | Header                   |
| :--------- | :------------------------------------ | :------------------------------------------------------------ | :----------------------- |
| **GET**    | `/`                                   | Health check endpoint                                         | —                        |
| **GET**    | `/questions/`                         | Get all questions (with pagination) *(admin only)*            | —                        |
| **GET**    | `/questions/{question_id}`            | Get question by ID                                            | —                        |
| **POST**   | `/questions/`                         | Create new question *(admin only)*                            | —                        |
| **PUT**    | `/questions/{question_id}`            | Update question by ID *(admin only)*                          | —                        |
| **DELETE** | `/questions/{question_id}`            | Delete question by ID *(admin only)*                          | —                        |
| **GET**    | `/category/`                          | Get all categories *(admin only)*                             | —                        |
| **POST**   | `/category/`                          | Create new category *(admin only)*                            | —                        |
| **PUT**    | `/category/`                          | Update category name *(admin only)*                           | —                        |
| **DELETE** | `/category/`                          | Delete category *(admin only)*                                | —                        |
| **GET**    | `/difficulty/`                        | Get all difficulty levels *(admin only)*                      | —                        |
| **POST**   | `/difficulty/`                        | Create new difficulty level *(admin only)*                    | —                        |
| **PUT**    | `/difficulty/`                        | Update difficulty level name *(admin only)*                   | —                        |
| **DELETE** | `/difficulty/`                        | Delete difficulty level *(admin only)*                        | —                        |
| **GET**    | `/pool/category/`                     | Get categories available in question pool                     | —                        |
| **GET**    | `/pool/{category}/difficulty/`        | Get difficulty levels for a category in the question pool     | —                        |
| **GET**    | `/pool/{category}/{difficulty}/`      | Get random question from pool                                 | —                        |

### 🔍 **GET** `/`

Health check endpoint to verify the Question service is running.

**Response 200:**

```json
{
  "status": "working"
}
```

### **GET** `/questions/`

Fetch all questions with optional pagination.

**Query Parameters:**

| Parameter | Type   | Required | Description                          |
| :-------- | :----- | :------- | :----------------------------------- |
| start     | int    | No       | Start index for pagination (1-based) |
| end       | int    | No       | End index for pagination             |

**Response 200:**

```json
{
  "questions": [
    {
      "id": 1,
      "title": "Two Sum",
      "description": "Given an array of integers, return indices of the two numbers such that they add up to a specific target.",
      "difficulty": "Easy",
      "code_template": "def two_sum(nums, target):\n    # Write your solution here\n    pass",
      "solution_sample": "def two_sum(nums, target):\n    num_map = {}\n    for i, num in enumerate(nums):\n        complement = target - num\n        if complement in num_map:\n            return [num_map[complement], i]\n        num_map[num] = i",
      "categories": ["Array", "Hash Table"]
    }
  ]
}
```

### **GET** `/questions/{question_id}`

Fetch a specific question by its ID.

**Path Parameters:**

| Parameter     | Type | Required | Description        |
| :------------ | :--- | :------- | :----------------- |
| question_id   | int  | Yes      | ID of the question |

**Response 200:**

```json
{
  "id": 1,
  "title": "Two Sum",
  "description": "Given an array of integers, return indices of the two numbers such that they add up to a specific target.",
  "difficulty": "Easy",
  "code_template": "def two_sum(nums, target):\n    # Write your solution here\n    pass",
  "solution_sample": "def two_sum(nums, target):\n    num_map = {}\n    for i, num in enumerate(nums):\n        complement = target - num\n        if complement in num_map:\n            return [num_map[complement], i]\n        num_map[num] = i",
  "categories": ["Array", "Hash Table"]
}
```

**Errors:**

* `400` Invalid Question ID supplied

### **POST** `/questions/`

Create a new question.

**Request:**

```json
{
  "title": "Two Sum",
  "description": "Given an array of integers, return indices of the two numbers such that they add up to a specific target.",
  "difficulty": "Easy",
  "code_template": "def two_sum(nums, target):\n    # Write your solution here\n    pass",
  "solution_sample": "def two_sum(nums, target):\n    num_map = {}\n    for i, num in enumerate(nums):\n        complement = target - num\n        if complement in num_map:\n            return [num_map[complement], i]\n        num_map[num] = i",
  "categories": ["Array", "Hash Table"]
}
```

**Response 200:**

```json
{
  "message": "Question added successfully"
}
```

**Errors:**

* `400` Invalid Category provided
* `400` Invalid Difficulty provided

### **PUT** `/questions/{question_id}`

Update an existing question.

**Path Parameters:**

| Parameter     | Type | Required | Description        |
| :------------ | :--- | :------- | :----------------- |
| question_id   | int  | Yes      | ID of the question |

**Request:**

```json
{
  "title": "Two Sum Updated",
  "description": "Updated description",
  "difficulty": "Medium",
  "code_template": "def two_sum(nums, target):\n    # Updated template\n    pass",
  "solution_sample": "def two_sum(nums, target):\n    # Updated solution\n    pass",
  "categories": ["Array", "Hash Table", "Math"]
}
```

**Response 200:**

```json
{
  "message": "Question updated successfully"
}
```

**Errors:**

* `400` Invalid Question ID provided
* `400` Invalid Category provided
* `400` Invalid Difficulty provided

### **DELETE** `/questions/{question_id}`

Delete a question by its ID.

**Path Parameters:**

| Parameter     | Type | Required | Description        |
| :------------ | :--- | :------- | :----------------- |
| question_id   | int  | Yes      | ID of the question |

**Response 200:**

```json
{
  "message": "Question deleted successfully"
}
```

**Errors:**

* `400` Invalid Question ID provided

### **GET** `/category/`

Fetch all available categories.

**Response 200:**

```json
{
  "categories": ["Array", "Hash Table", "Math", "String"]
}
```

### **POST** `/category/`

Create a new category.

**Request:**

```json
{
  "name": "Dynamic Programming"
}
```

**Response 200:**

```json
{
  "message": "Category Dynamic Programming created successfully"
}
```

**Errors:**

* `400` Category {name} already exists

### **PUT** `/category/`

Update an existing category name.

**Request:**

```json
{
  "name": "Dynamic Programming",
  "new_name": "DP"
}
```

**Response 200:**

```json
{
  "message": "Category Dynamic Programming updated to DP successfully"
}
```

**Errors:**

* `400` Invalid Category provided
* `400` Category {new_name} already exists

### **DELETE** `/category/`

Delete a category.

**Request:**

```json
{
  "name": "Dynamic Programming"
}
```

**Response 200:**

```json
{
  "message": "Category Dynamic Programming deleted successfully"
}
```

**Errors:**

* `400` Invalid Category provided
* `400` Category {name} is currently in use. Unable to delete

### **GET** `/difficulty/`

Fetch all available difficulty levels.

**Response 200:**

```json
{
  "difficulties": ["Easy", "Medium", "Hard"]
}
```

### **POST** `/difficulty/`

Create a new difficulty level.

**Request:**

```json
{
  "level": "Expert"
}
```

**Response 200:**

```json
{
  "message": "Difficulty level Expert created successfully"
}
```

**Errors:**

* `400` Difficulty level {level} already exists

### **PUT** `/difficulty/`

Update an existing difficulty level name.

**Request:**

```json
{
  "level": "Expert",
  "new_level": "Advanced"
}
```

**Response 200:**

```json
{
  "message": "Difficulty Expert updated to Advanced successfully"
}
```

**Errors:**

* `400` Invalid Difficulty provided
* `400` Difficulty level {new_level} already exists

### **DELETE** `/difficulty/`

Delete a difficulty level.

**Request:**

```json
{
  "level": "Expert"
}
```

**Response 200:**

```json
{
  "message": "Difficulty Expert deleted successfully"
}
```

**Errors:**

* `400` Invalid Difficulty provided
* `400` Difficulty level {level} is in use

### **GET** `/pool/category/`

Fetch all categories available in the question pool (categories that have at least one question).

**Response 200:**

```json
{
  "categories": ["Array", "Hash Table", "Math"]
}
```

### **GET** `/pool/{category}/difficulty/`

Fetch all difficulty levels available for a specific category in the question pool.

**Path Parameters:**

| Parameter | Type | Required | Description   |
| :-------- | :--- | :------- | :------------ |
| category  | str  | Yes      | Category name |

**Response 200:**

```json
{
  "difficulty_levels": ["Easy", "Medium"]
}
```

### **GET** `/pool/{category}/{difficulty}/`

Fetch a random question from the pool based on category and difficulty.

**Path Parameters:**

| Parameter  | Type | Required | Description |
| :--------- | :--- | :------- | :---------- |
| category   | str  | Yes      | Category name |
| difficulty | str  | Yes      | Difficulty level |

**Response 200:**

```json
{
  "id": 1,
  "title": "Two Sum",
  "description": "Given an array of integers, return indices of the two numbers such that they add up to a specific target.",
  "difficulty": "Easy",
  "code_template": "def two_sum(nums, target):\n    # Write your solution here\n    pass",
  "solution_sample": "def two_sum(nums, target):\n    num_map = {}\n    for i, num in enumerate(nums):\n        complement = target - num\n        if complement in num_map:\n            return [num_map[complement], i]\n        num_map[num] = i",
  "categories": ["Array", "Hash Table"]
}
```

**Errors:**

* `400` Invalid category or difficulty

## Matching

### Endpoint Summary

| Method     | Endpoint                        | Summary                            | Header                   |
| :--------- | :------------------------------ | :--------------------------------- | :----------------------- |
| GET    | /                             | Health check endpoint              | —                        |
| GET    | /check_connection/queue       | Check Redis queue connection       | —                        |
| GET    | /check_connection/message_queue | Check Redis message queue connection | —                    |
| POST   | /find_match                   | Find a match for user              | X-User-ID *(required)* |
| DELETE | /terminate_match              | Terminate match request            | X-User-ID *(required)* |
| POST   | /confirm_match/{match_id}     | Confirm a match                    | X-User-ID *(required)* |

> [!IMPORTANT]
> All routes (except health checks) require a header containing the UUID of the current user:<br>
> > Header:<br>
> > X-User-ID: <uuid> (required)<br>
>
> ❌ No Authorization Bearer token is used — the gateway authenticates the user and injects this header.

### GET `/`

Health check endpoint to verify the matching service is running.

**Response 200**:

```json
{
  "status": "success"
}
```

### **GET** `/check_connection/queue`

Check the connection to the Redis queue service.

**Response 200**:

```json
{
  "status": "success",
  "redis": "responding"
}
```

### **GET** `/check_connection/message_queue`

Check the connection to the Redis message queue service.

**Response 200**:

```json
{
  "status": "success",
  "redis": "responding"
}
```

### **POST** `/find_match`

Find a match for a user based on category and difficulty. If a match is found immediately, returns the match ID. Otherwise, the user is added to the queue and the service will wait for a match (up to 3 minutes).

**Header**:

```yaml
X-User-ID: <uuid>
```

**Request**:

```json
{
  "difficulty": "Easy",
  "category": "Array"
}
```

**Response 200** (immediate match):

```json
{
  "match_id": "match-uuid",
  "message": "match has been found"
}
```

**Response 200** (when queued):

```json
{
  "match_id": "match-uuid",
  "message": "match has been found"
}
```

**Response 200** (no match found):

```json
{
  "message": "could not find a match after 3 minutes"
}
```

**Errors**:

* `400` User is already in the queue
* `400` User is not currently matchmaking

### **DELETE** `/terminate_match`

Terminate a match request for a user and remove them from the queue.

**Header**:

```yaml
X-User-ID: <uuid>
```

**Request**:

```json
{
  "difficulty": "Easy",
  "category": "Array"
}
```

**Response 200**:

(no content)


**Errors**:

* `400` User is not currently matchmaking
* `400` User is not queuing for the specified difficulty and category

### **POST** `/confirm_match/{match_id}`

Confirm a match with the given match ID. If both users confirm, the match is finalized and collaboration details are returned.

**Header**:

```yaml
X-User-ID: <uuid>
```

**Path Parameters**:

| Parameter  | Type | Required | Description      |
| :--------- | :--- | :------- | :--------------- |
| match_id   | str  | Yes      | ID of the match  |

**Response 200**:

```json
{
  "match_details": "collaboration-service-data",
  "message": "starting match"
}
```

**Errors**:

* `400` Invalid match ID
* `400` User does not have access to this match
* `200` Partner failed to accept the match

## Collaboration

### Endpoint Summary

| Method     | Endpoint                        | Summary                            | Header                   |
| :--------- | :------------------------------ | :--------------------------------- | :----------------------- |
| GET    | /                             | Health check endpoint              | —                        |
| GET    | /connect/{room_id}             | Connect to a collaboration room    | X-User-ID *(required)* |
| POST   | /reconnect                     | Reconnect to a match               | X-User-ID *(required)* |
| POST   | /exit                          | Exit a match                       | X-User-ID *(required)* |
| POST   | /terminate/{room_id}           | Terminate a match                  | X-User-ID *(required)* |

> [!IMPORTANT]
> All routes (except health checks) require a header containing the UUID of the current user:<br>
> > Header:<br>
> > X-User-ID: <uuid> (required)<br>
> >
> > ❌ No Authorization Bearer token is used — the gateway authenticates the user and injects this header.

### GET `/`

Health check endpoint to verify the collaboration service is running.

**Response 200**:

```json
{
  "status": "working"
}
```

### **GET** `/connect/{room_id}`

Connect to a collaboration room for real-time coding session.

**Header**:

```yaml
X-User-ID: <uuid>
```

**Path Parameters**:

| Parameter  | Type | Required | Description      |
| :--------- | :--- | :------- | :--------------- |
| room_id    | str  | Yes      | ID of the room  |

**Response 200**:

```json
{
  "message": "Connection details"
}
```

**Errors**:

* `400` User is not assigned to a room or the room does not exist

### **POST** `/reconnect`

Reconnect to a previously joined match session.

**Header**:

```yaml
X-User-ID: <uuid>
```

**Response 200**:

```json
{
  "message": "Reconnecting user"
}
```

**Errors**:

* `400` User is not assiged a room or the room has expired

### **POST** `/exit`

Exit the current match session and disconnect from the collaboration room.

**Header**:

```yaml
X-User-ID: <uuid>
```

**Response 200**:

```json
{
  "message": "Exit match"
}
```

**Errors**:

* `400` Cannot leave the match as the user is currently not in a room

### **POST** `/terminate/{room_id}`

Terminate a match session for all participants.

**Header**:

```yaml
X-User-ID: <uuid>
```

**Path Parameters**:

| Parameter  | Type | Required | Description      |
| :--------- | :--- | :------- | :--------------- |
| room_id    | str  | Yes      | ID of the room  |

**Request**:

```json
{
  "data": "match termination data"
}
```

**Response 200**:

```json
{
  "message": "match has been terminated"
}
```

**Errors**:

* `400` Cannot terminate match as user or room id is invalid

## Question History

### Endpoint Summary

| Method     | Endpoint                        | Summary                            | Header                   |
| :--------- | :------------------------------ | :--------------------------------- | :----------------------- |
| GET    | /                             | Health check endpoint              | —                        |
| GET    | /attempts                      | Get question history for user      | X-User-ID *(required)* |
| POST   | /attempts                      | Submit question attempt            | — *(admin only)*        |

> [!IMPORTANT]
> The GET /attempts route requires a header containing the UUID of the current user:<br>
> > Header:<br>
> > X-User-ID: <uuid> (required)<br>
> >
> > ❌ No Authorization Bearer token is used — the gateway authenticates the user and injects this header.

### GET `/`

Health check endpoint to verify the question history service is running.

**Response 200**:

```json
{
  "status": "working"
}
```

### **GET** `/attempts`

Fetch all question attempts for the current user.

**Header**:

```yaml
X-User-ID: <uuid>
```

**Response 200**:

```json
[
  {
    "id": "attempt_id",
    "title": "Two Sum",
    "description": "Given an array of integers...",
    "difficulty": "Easy",
    "category": ["Array", "Hash Table"],
    "time_elapsed": 1200,
    "submitted_solution": "def two_sum(...)",
    "created_at": "2023-01-01T00:00:00Z"
  }
]
```

### **POST** `/attempts`

Submit a new question attempt (admin only).

**Request**:

```json
{
  "title": "Two Sum",
  "description": "Given an array of integers, return indices of the two numbers such that they add up to a specific target.",
  "code_template": "def two_sum(nums, target):\n    # Write your solution here\n    pass",
  "solution_sample": "def two_sum(nums, target):\n    num_map = {}\n    for i, num in enumerate(nums):\n        complement = target - num\n        if complement in num_map:\n            return [num_map[complement], i]\n        num_map[num] = i",
  "difficulty": "Easy",
  "category": ["Array", "Hash Table"],
  "time_elapsed": 1200,
  "submitted_solution": "def two_sum(nums, target):\n    # User's solution\n    pass",
  "users": ["user_id_1", "user_id_2"]
}
```

**Response 200**:

```json
{
  "id": "attempt_id",
  "message": "Question attempt submitted successfully"
}
```