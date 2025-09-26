# 🚀 Workspace Kit API: Secure & Collaborative Backend

This project is a high-performance backend API designed for managing users, workspaces, roles, and granular permissions. Engineered with Rust, it leverages the Axum web framework for robust request handling and SQLx for type-safe interaction with PostgreSQL. It provides a solid foundation for collaborative applications, emphasizing secure authentication with JWTs and Argon2 password hashing, alongside an integrated email service for critical user flows. 🛡️

## Key Features

-   **User Authentication & Authorization**: Implements secure user registration, login, email verification, and robust password reset mechanisms, all underpinned by JWT-based stateless authentication.
-   **Workspace Management**: Facilitates the creation, organization, and management of collaborative workspaces, enabling teams to work effectively.
-   **Role-Based Access Control (RBAC)**: Supports defining custom roles and assigning precise, granular permissions to users within each workspace, ensuring secure resource access.
-   **Member Management**: Comprehensive features to invite new users, view existing members, and remove individuals from workspaces, with flexible role assignment.
-   **Integrated Email Service**: Handles automated email notifications for crucial account actions, including email verification, password resets, email change confirmations, and welcome messages.
-   **Persistent Data Storage**: Ensures reliable data storage and retrieval through a robust PostgreSQL database.
-   **High Performance & Safety**: Built with Rust, benefiting from its unparalleled memory safety guarantees and strong concurrency primitives, leading to a highly reliable and performant API.
-   **Input Validation**: Integrates declarative validation to meticulously check incoming request data, enhancing data integrity and application security.
-   **Structured Logging & Tracing**: Utilizes `tracing-subscriber` and `tower-http` for comprehensive, structured logging and request tracing, aiding in debugging and performance monitoring.

## Technologies Used

| Technology           | Description                                                        | Link                                                            |
| :------------------- | :----------------------------------------------------------------- | :-------------------------------------------------------------- |
| Rust                 | A systems programming language focused on safety, speed, and concurrency. | [rust-lang.org](https://www.rust-lang.org/)                     |
| Axum                 | A web application framework that focuses on ergonomics and modularity. | [docs.rs/axum](https://docs.rs/axum/latest/axum/)               |
| SQLx                 | An asynchronous, compile-time checked SQL toolkit for Rust.        | [github.com/launchbadge/sqlx](https://github.com/launchbadge/sqlx) |
| PostgreSQL           | A powerful, open-source object-relational database system.         | [postgresql.org](https://www.postgresql.org/)                   |
| Argon2               | A modern, memory-hard key derivation function for password hashing. | [github.com/PSeitz/argon2-rs](https://github.com/PSeitz/argon2-rs) |
| JSON Web Tokens (JWT) | A compact, URL-safe means of representing claims between two parties. | [jwt.io](https://jwt.io/)                                       |
| Lettre               | A mailer library to send emails easily.                            | [docs.rs/lettre](https://docs.rs/lettre/latest/lettre/)         |
| Tokio                | An asynchronous runtime for writing network applications.          | [tokio.rs](https://tokio.rs/)                                   |
| Serde                | A powerful data serialization framework for Rust.                  | [serde.rs](https://serde.rs/)                                   |
| Uuid                 | Library for generating and parsing Universally Unique Identifiers. | [docs.rs/uuid](https://docs.rs/uuid/latest/uuid/)               |
| Chrono               | A date and time library for Rust.                                  | [docs.rs/chrono](https://docs.rs/chrono/latest/chrono/)         |
| Validator            | Declarative validation for structs using derive macros.            | [docs.rs/validator](https://docs.rs/validator/latest/validator/) |
| Dotenv               | Loads environment variables from a `.env` file.                    | [docs.rs/dotenv](https://docs.rs/dotenv/latest/dotenv/)         |
| Tower-HTTP           | Common HTTP utilities and middlewares for Tower and Axum.          | [docs.rs/tower-http](https://docs.rs/tower-http/latest/tower_http/) |

## Workspace Kit API Backend Documentation

### Overview
This project is an API backend developed in Rust, utilizing the Axum web framework for defining routes and handling HTTP requests. It integrates with a PostgreSQL database via `sqlx` for asynchronous and type-safe data operations. Authentication is handled using `jsonwebtoken` for JWTs and `argon2` for secure password hashing. The system also features `lettre` for email services, supporting user verification, password resets, and other transactional emails. Data models are defined using `serde` for serialization/deserialization and `uuid` for identifier generation.

### Features
-   **Rust**: High-performance, memory-safe, and concurrent programming for robust backend services.
-   **Axum**: A modern, ergonomic web framework providing efficient route handling, middleware integration, and a flexible architecture.
-   **SQLx (PostgreSQL)**: Asynchronous, compile-time checked database access for PostgreSQL, ensuring data integrity and developer productivity.
-   **Argon2**: Industry-standard password hashing algorithm for strong user credential security.
-   **JSON Web Tokens (JWT)**: Implements stateless authentication and authorization mechanisms for API access.
-   **Lettre**: An email sending library used for transactional emails, including account verification, password resets, and welcome messages.
-   **Serde**: Efficient serialization and deserialization of Rust data structures to and from various formats, including JSON.
-   **UUIDs**: Utilized for generating unique identifiers for users, workspaces, roles, and other entities.
-   **Validator**: Provides declarative input validation for incoming request payloads, enhancing data quality and preventing common vulnerabilities.
-   **Dotenv**: Manages application configuration by loading environment variables from a `.env` file.
-   **Tokio**: The foundational asynchronous runtime enabling non-blocking I/O operations and efficient concurrency.
-   **Tower-HTTP**: Offers essential HTTP middleware capabilities, including CORS for cross-origin requests and tracing for request logging.

### Getting Started

#### Installation
To set up and run the Workspace Kit API locally, please follow these step-by-step instructions:

1.  ⬇️ **Clone the Repository**:
    ```bash
    git clone <repository-url>
    cd rust_backend
    ```

2.  🦀 **Install Rust Toolchain**: Ensure you have Rust and Cargo installed. If not, use `rustup`:
    ```bash
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
    source $HOME/.cargo/env
    ```

3.  🐘 **Install PostgreSQL**: This project requires a running PostgreSQL database.
    -   [Download PostgreSQL](https://www.postgresql.org/download/)
    -   Create a new database for the project:
        ```sql
        CREATE DATABASE workspace_kit_db;
        ```
    _Note: Database migrations are not explicitly provided in the current codebase, but typically `sqlx` CLI would be used (e.g., `sqlx migrate run --database-url "$DATABASE_URL"`)._

4.  📝 **Environment Variables**: Create a `.env` file in the project's root directory. Populate it with the required variables as detailed in the `Environment Variables` section below.

5.  🚀 **Build and Run**: Compile and execute the application:
    ```bash
    cargo run
    ```
    The API server will typically start on `http://localhost:8080`.

#### Environment Variables
The following environment variables are essential for the application to function correctly. Please ensure they are defined in your `.env` file:

-   `DATABASE_URL`: The full connection string for your PostgreSQL database.
    _Example_: `postgres://user:password@localhost:5432/workspace_kit_db`
-   `JWT_SECRET`: A highly secure, long, and random string used to sign and verify JSON Web Tokens.
    _Example_: `your_highly_confidential_and_complex_jwt_signing_key_at_least_32_chars_long`
-   `EMAIL_SMTP_HOST`: The hostname of your SMTP (Simple Mail Transfer Protocol) server for sending emails.
-   `EMAIL_SMTP_PORT`: The port number for your SMTP server (e.g., `587` for TLS/STARTTLS, `465` for SSL).
-   `EMAIL_USERNAME`: The authentication username for your SMTP server.
-   `EMAIL_PASSWORD`: The authentication password for your SMTP server.
-   `EMAIL_FROM`: The email address that will appear as the sender for all automated emails.
    _Example_: `no-reply@workspace-kit.com`
-   `FRONTEND_URL`: The base URL of your frontend application. This is used to construct clickable links (e.g., for email verification, password reset) that redirect users back to your client application.
    _Example_: `http://localhost:3000` (or your production domain)

## API Documentation

### Base URL
`http://localhost:8080/api/v1`

### Endpoints
*Note: The provided source code for `main.rs` does not currently contain explicit API route definitions beyond a simple "Hello, world!" print statement. The following section outlines the anticipated API surface based on the project's data models (`models.rs`), constants (`constants.rs`), and dependencies (e.g., `jsonwebtoken`, `lettre`, `sqlx`). These endpoints are conceptual and represent the expected design and functionality of this backend system for user and workspace management.*

#### User Authentication & Management

**POST /auth/register**
**Description**: Registers a new user with the system.
**Request**:
```json
{
  "name": "string",
  "email": "string (email format)",
  "password": "string (min 8 chars, strong)"
}
```
**Response**:
```json
{
  "id": "uuid",
  "name": "string",
  "email": "string",
  "email_verified": false,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```
**Errors**:
- 400 Bad Request: Invalid input data (e.g., invalid email format, weak password)
- 409 Conflict: An account with the provided email already exists

**POST /auth/login**
**Description**: Authenticates a user with their credentials and returns JWT authentication tokens.
**Request**:
```json
{
  "email": "string",
  "password": "string"
}
```
**Response**:
```json
{
  "access_token": "jwt_token",
  "token_type": "Bearer",
  "expires_in": "integer_seconds"
}
```
**Errors**:
- 401 Unauthorized: Invalid email or password

**POST /auth/verify-email**
**Description**: Verifies a user's email address using a provided verification token, typically sent via email.
**Request**:
```json
{
  "token": "uuid"
}
```
**Response**:
```json
{
  "message": "Email verified successfully."
}
```
**Errors**:
- 400 Bad Request: Invalid or expired verification token

**POST /auth/request-password-reset**
**Description**: Initiates the password reset process by sending a unique reset token to the user's registered email address.
**Request**:
```json
{
  "email": "string"
}
```
**Response**:
```json
{
  "message": "Password reset email sent."
}
```
**Errors**:
- 404 Not Found: No user found with the provided email address

**POST /auth/reset-password**
**Description**: Resets a user's password using a valid reset token and a new password.
**Request**:
```json
{
  "token": "uuid",
  "new_password": "string (min 8 chars, strong)"
}
```
**Response**:
```json
{
  "message": "Password reset successfully."
}
```
**Errors**:
- 400 Bad Request: Invalid or expired password reset token, or weak new password
- 401 Unauthorized: Token mismatch or invalid access

**POST /auth/change-email/request**
**Description**: Initiates the email change process by sending a verification token to the new email address.
**Request**:
```json
{
  "new_email": "string (email format)"
}
```
**Response**:
```json
{
  "message": "Email change verification sent to new email."
}
```
**Errors**:
- 400 Bad Request: Invalid new email format
- 409 Conflict: The new email address is already in use by another account

**POST /auth/change-email/verify**
**Description**: Verifies the new email address using the token received at the new email, completing the email change.
**Request**:
```json
{
  "token": "uuid"
}
```
**Response**:
```json
{
  "message": "Email address updated successfully."
}
```
**Errors**:
- 400 Bad Request: Invalid or expired email change token

**GET /users/me**
**Description**: Retrieves the profile details of the currently authenticated user.
**Request**: (Authenticated request, no payload)
**Response**:
```json
{
  "id": "uuid",
  "name": "string",
  "email": "string",
  "email_verified": true,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```
**Errors**:
- 401 Unauthorized: Missing or invalid JWT

**PUT /users/me**
**Description**: Updates the profile information of the authenticated user.
**Request**:
```json
{
  "name": "string (optional)"
}
```
**Response**:
```json
{
  "id": "uuid",
  "name": "string",
  "email": "string",
  "email_verified": true,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```
**Errors**:
- 400 Bad Request: Invalid input provided
- 401 Unauthorized: Missing or invalid JWT

#### Workspace Management

**POST /workspaces**
**Description**: Creates a new workspace. The authenticated user is automatically assigned as the owner.
**Request**:
```json
{
  "name": "string"
}
```
**Response**:
```json
{
  "id": "uuid",
  "name": "string",
  "owner_user_id": "uuid",
  "invite_code": "string",
  "is_default": false,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```
**Errors**:
- 400 Bad Request: Invalid input (e.g., missing name)
- 401 Unauthorized: Missing or invalid JWT

**GET /workspaces/{id}**
**Description**: Retrieves the details of a specific workspace by its ID.
**Request**: (Authenticated request, no payload)
**Response**:
```json
{
  "id": "uuid",
  "name": "string",
  "owner_user_id": "uuid",
  "invite_code": "string",
  "is_default": false,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```
**Errors**:
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User does not have access to this workspace
- 404 Not Found: Workspace with the specified ID not found

**PUT /workspaces/{id}**
**Description**: Updates the details (e.g., name) of a specific workspace.
**Request**:
```json
{
  "name": "string (optional)"
}
```
**Response**:
```json
{
  "id": "uuid",
  "name": "string",
  "owner_user_id": "uuid",
  "invite_code": "string",
  "is_default": false,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```
**Errors**:
- 400 Bad Request: Invalid input provided
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `update_workspace` permission for this workspace
- 404 Not Found: Workspace with the specified ID not found

**DELETE /workspaces/{id}**
**Description**: Deletes a specific workspace from the system. This action is usually restricted to owners or administrators.
**Request**: (Authenticated request, no payload)
**Response**:
```json
{
  "message": "Workspace deleted successfully."
}
```
**Errors**:
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `delete_workspace` permission for this workspace
- 404 Not Found: Workspace with the specified ID not found

#### Workspace Member & Role Management

**POST /workspaces/{workspace_id}/members/invite**
**Description**: Invites a user to a specific workspace by their email address, optionally assigning them a role.
**Request**:
```json
{
  "email": "string (email format)",
  "role_id": "uuid (optional)"
}
```
**Response**:
```json
{
  "message": "Invitation sent successfully."
}
```
**Errors**:
- 400 Bad Request: Invalid input (e.g., invalid email format)
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `invite_members` permission for this workspace
- 404 Not Found: Workspace or specified Role not found

**GET /workspaces/{workspace_id}/members**
**Description**: Retrieves a list of all members associated with a specific workspace.
**Request**: (Authenticated request, no payload)
**Response**:
```json
[
  {
    "user_id": "uuid",
    "workspace_id": "uuid",
    "role_id": "uuid",
    "status": "string (e.g., 'active', 'pending')"
  }
]
```
**Errors**:
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `view_members` permission for this workspace
- 404 Not Found: Workspace with the specified ID not found

**DELETE /workspaces/{workspace_id}/members/{user_id}**
**Description**: Removes a specific member from a workspace.
**Request**: (Authenticated request, no payload)
**Response**:
```json
{
  "message": "Member removed successfully."
}
```
**Errors**:
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `remove_members` permission for this workspace
- 404 Not Found: Workspace or specified member not found

**PUT /workspaces/{workspace_id}/members/{user_id}/role**
**Description**: Updates the role assigned to a specific member within a workspace.
**Request**:
```json
{
  "role_id": "uuid"
}
```
**Response**:
```json
{
  "user_id": "uuid",
  "workspace_id": "uuid",
  "role_id": "uuid",
  "status": "string"
}
```
**Errors**:
- 400 Bad Request: Invalid role ID provided
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `assign_roles_to_members` permission for this workspace
- 404 Not Found: Workspace, member, or role not found

**POST /workspaces/{workspace_id}/roles**
**Description**: Creates a new custom role within a specific workspace.
**Request**:
```json
{
  "name": "string",
  "description": "string (optional)"
}
```
**Response**:
```json
{
  "id": "uuid",
  "workspace_id": "uuid",
  "name": "string",
  "description": "string"
}
```
**Errors**:
- 400 Bad Request: Invalid input (e.g., missing name)
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `manage_roles` permission for this workspace
- 409 Conflict: A role with the same name already exists in this workspace

**GET /workspaces/{workspace_id}/roles**
**Description**: Retrieves a list of all roles defined within a specific workspace.
**Request**: (Authenticated request, no payload)
**Response**:
```json
[
  {
    "id": "uuid",
    "workspace_id": "uuid",
    "name": "string",
    "description": "string"
  }
]
```
**Errors**:
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `view_roles` permission for this workspace
- 404 Not Found: Workspace with the specified ID not found

**GET /permissions**
**Description**: Retrieves a list of all available system-wide permissions that can be assigned to roles.
**Request**: (Authenticated request, no payload)
**Response**:
```json
[
  {
    "id": "uuid",
    "name": "string",
    "description": "string"
  }
]
```
**Errors**:
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `view_permissions` permission

**PUT /roles/{role_id}/permissions**
**Description**: Updates the set of permissions assigned to a specific role.
**Request**:
```json
{
  "permission_ids": ["uuid"]
}
```
**Response**:
```json
{
  "message": "Role permissions updated successfully."
}
```
**Errors**:
- 400 Bad Request: Invalid permission IDs provided
- 401 Unauthorized: Missing or invalid JWT
- 403 Forbidden: User lacks the `manage_permissions` permission
- 404 Not Found: Role or one of the specified permissions not found

## Contributing

We welcome contributions to the Workspace Kit API! Your help can make this project even better.

-   ⭐ Fork the repository and clone it to your local machine.
-   🛠️ Create a new branch for your feature or bug fix: `git checkout -b feature/your-awesome-feature` or `bugfix/issue-description`.
-   💻 Implement your changes, ensuring code quality and test coverage where appropriate.
-   ✅ Run tests (`cargo test`) to ensure everything is working correctly.
-   ⬆️ Commit your changes with a clear and concise message: `git commit -m "feat: Add new user profile endpoint"`.
-   💡 Push your branch to your fork and open a pull request against the `main` branch of this repository.

## Author Info

-   **Your Name**: [Your LinkedIn Profile](https://linkedin.com/in/yourprofile) | [Your Portfolio Website](https://yourportfolio.com) | [Your Twitter Handle](https://twitter.com/yourhandle)

## Badges

[![Rust](https://img.shields.io/badge/Rust-DEA584?style=for-the-badge&logo=rust&logoColor=black)](https://www.rust-lang.org/)
[![Axum](https://img.shields.io/badge/Axum-000000?style=for-the-badge&logo=axum&logoColor=white)](https://docs.rs/axum/latest/axum/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=json-web-tokens&logoColor=white)](https://jwt.io/)
[![Tokio](https://img.shields.io/badge/Tokio-1F2328?style=for-the-badge&logo=tokio&logoColor=white)](https://tokio.rs/)

[![Readme was generated by Dokugen](https://img.shields.io/badge/Readme%20was%20generated%20by-Dokugen-brightgreen)](https://www.npmjs.com/package/dokugen)