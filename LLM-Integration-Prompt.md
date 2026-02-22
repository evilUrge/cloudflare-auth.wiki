# Integration Prompt for AI Assistants

To integrate the Cloudflare Auth Service into your application, simply copy the code block below, fill in the configuration values at the top, and paste it into your AI coding assistant (Claude Code, Kilo Code, Cursor, Copilot, etc.).

```markdown
# Context
I have deployed a custom Cloudflare Auth Service and I need to integrate it into my application.
Please generate a robust, production-ready Authentication Client/Service for my current project.

# Configuration
*   **Project Name:** [Your Project Name]
*   **Auth Service URL:** [e.g., https://auth.your-worker.workers.dev]
*   **Project ID:** [Your Project ID from Admin Panel]

# API Specification

**Base URL:** `[Auth Service URL]`

**Endpoints:**

1.  **Register User**
    *   `POST /api/auth/:projectId/register`
    *   Body: `{ "email": "user@example.com", "password": "...", "firstName": "...", "lastName": "..." }`
    *   Response: `{ "success": true, "data": { "user": { ... }, "accessToken": "...", "refreshToken": "..." } }`

2.  **Login User**
    *   `POST /api/auth/:projectId/login`
    *   Body: `{ "email": "user@example.com", "password": "..." }`
    *   Response: `{ "success": true, "data": { "user": { ... }, "accessToken": "...", "refreshToken": "..." } }`

3.  **Get Current User**
    *   `GET /api/auth/:projectId/me`
    *   Headers: `Authorization: Bearer <accessToken>`
    *   Response: `{ "success": true, "data": { "user": { ... } } }`

4.  **Refresh Token**
    *   `POST /api/auth/:projectId/refresh`
    *   Body: `{ "refreshToken": "..." }`
    *   Response: `{ "success": true, "data": { "accessToken": "...", "refreshToken": "..." } }`

5.  **Logout**
    *   `POST /api/auth/:projectId/logout`
    *   Body: `{ "refreshToken": "..." }`
    *   Response: `{ "success": true }`

6.  **Forgot Password**
    *   `POST /api/auth/:projectId/forgot-password`
    *   Body: `{ "email": "user@example.com" }`

7.  **Reset Password**
    *   `POST /api/auth/:projectId/reset-password`
    *   Body: `{ "token": "...", "newPassword": "..." }`

8.  **OAuth Flow** (Supported: `google`, `github`, `microsoft`)
    *   **Initiate**: `GET /api/auth/:projectId/oauth/:provider?redirect_uri=...`
        *   Response: `{ "success": true, "data": { "authUrl": "..." } }`
    *   **Callback**: `GET /api/auth/:projectId/oauth/:provider/callback?code=...&redirect_uri=...`
        *   Response: `{ "success": true, "data": { "user": { ... }, "accessToken": "...", "refreshToken": "..." } }`

# Requirements

1.  **Token Management**: Implement secure token storage.
    *   *For Web:* Use `localStorage` (or `httpOnly` cookies if I specify backend proxy).
    *   *For Mobile:* Use Secure Storage / Keychain.
2.  **Auto-Refresh Interceptor**: Implement an HTTP interceptor (e.g., Axios interceptor) that:
    *   Catches `401 Unauthorized` errors.
    *   Attempts to refresh the token using the Refresh Token endpoint.
    *   Retries the original failed request with the new token.
    *   Logs the user out if refresh fails.
3.  **State Management**:
    *   Provide a global Auth Context / Provider to access `user`, `isAuthenticated`, `login`, `logout`, etc.
    *   Ensure authentication state persists across page reloads / app restarts.
4.  **Type Safety**: Include full type definitions for User, AuthResponse, and API errors.
5.  **Error Handling**: Parse API error messages cleanly for UI display.
6.  **OAuth Support**:
    *   Implement methods to initiate OAuth login (redirect to `authUrl`).
    *   Handle the OAuth callback route (exchange `code` for tokens).

Please write the complete implementation code for the API Client and the Auth Provider.
```
