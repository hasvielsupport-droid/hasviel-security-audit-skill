# Authentication & Authorization Checklist

Authentication asks "who are you?". Authorization asks "are you allowed to do
this to this record?". Most AI-generated apps implement the first and forget
the second. Test with two ordinary user accounts wherever possible.

## Route protection

- [ ] Every protected API route checks the session on the server. Hiding a
      page or button in the UI is not a check.
- [ ] Admin routes verify an admin role server-side, not a flag the client sends.
- [ ] Webhooks verify the provider signature before trusting the payload.

## Object-level access (the ID-swap test)

- [ ] User A cannot read, edit, or delete user B's record by changing the ID
      in the URL or request body.
- [ ] List endpoints return only the caller's records — no "fetch all, filter
      in the browser" pattern.
- [ ] Database row-level security / rules enforce the same boundary, so a
      direct database call cannot bypass the API checks.

## Sessions and passwords

- [ ] Session cookies are `HttpOnly`, `Secure`, and `SameSite=Lax` or stricter.
- [ ] Passwords are hashed with a modern algorithm (bcrypt, scrypt, Argon2)
      by the auth provider — never stored or logged in plain text.
- [ ] Password reset links are single-use, expire quickly, and do not reveal
      whether an email is registered.
- [ ] Login, signup, reset, and one-time-code endpoints are rate-limited.
- [ ] Logout invalidates the session server-side where the provider supports it.
- [ ] Admin and owner accounts have multi-factor authentication enabled.
- [ ] Guest/anonymous mode cannot reach data that requires an account.

## Input trust

- [ ] Prices, roles, quotas, and ownership are decided on the server, never
      accepted from the request body.
- [ ] File uploads check type and size server-side and are stored outside the
      web root or in a private bucket with signed URLs.
