
# Spring Security Implementation – AutoLoc API

## 1. Security Configuration
I implemented Spring Security using SecurityFilterChain.

## 2. Authentication
I configured two in-memory users:

- USER: username `user`
- ADMIN: username `admin`

## 3. Authorization
- Public endpoints are accessible without authentication.
- Authenticated users can access `/api/hello`.
- Only ADMIN users can access `/api/admin/report`.

## 4. Security Testing

| Test | Expected HTTP status |
|---|---|
| Public endpoint | 200 OK |
| Authenticated USER | 200 OK |
| Authenticated ADMIN | 200 OK |
| Unauthenticated request | 401 Unauthorized |
| USER accessing ADMIN endpoint | 403 Forbidden |

## 5. Conclusion
I successfully implemented and tested authentication and
role-based authorization in the AutoLoc API.
