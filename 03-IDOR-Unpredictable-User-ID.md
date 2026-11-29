# Lab: User ID controlled by request parameter, with unpredictable user IDs (IDOR)

## Vulnerability Overview
* **Category:** Access Control / Horizontal Privilege Escalation (IDOR)
* **Severity:** High
* **Impact:** An authenticated attacker can access sensitive profile data and API keys belonging to other users despite the use of non-sequential GUIDs.

## Exploitation Steps
1. Inspected public blog posts to locate a post authored by the target user (`carlos`).
2. Clicked on the author's name (`carlos`), which disclosed their unique identifier (`userId` GUID) in the URL query parameter.
3. Authenticated as a standard user (`wiener:peter`) and navigated to `/my-account?id=<wiener_guid>`.
4. Replaced the `id` parameter value in the URL with `carlos`'s GUID, gaining unauthorized access to their account page and retrieving their private API key.

## Remediation
* **Server-Side Session Validation:** Never rely on user-supplied URL parameters (`id`) to determine which user's profile to render. Always fetch account data based on the authenticated server-side session token.
* **Minimize Identifier Exposure:** Avoid exposing internal user GUIDs in public-facing endpoints such as blog author links or comment sections.
