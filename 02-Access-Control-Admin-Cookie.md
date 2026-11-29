# Lab: User role controlled by request parameter

## Vulnerability
The application relies on a client-side cookie named `Admin` to determine whether a user has administrative privileges, without validating the user's role on the server side.

## Exploitation
1. Logged in using standard user credentials (`wiener:peter`).
2. Opened Browser DevTools (`Application > Cookies`) and located the `Admin` cookie set to `false`.
3. Modified the `Admin` cookie value to `true` and refreshed the page.
4. Accessed the `/admin` panel and deleted the user `carlos`.

## Remediation
Never store authorization or role flags in unverified client-side cookies. Store user roles securely in server-side session data and enforce access control checks on every request.
