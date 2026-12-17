# Security Headers & Transport Checklist

Check the live response headers (browser dev tools, Network tab, document
request), not only the framework config — a CDN or proxy can add or strip them.

## Transport

- [ ] HTTPS on every page and API route; HTTP redirects to HTTPS.
- [ ] `Strict-Transport-Security` present (for example
      `max-age=31536000; includeSubDomains`) once HTTPS is confirmed stable.
- [ ] No mixed content: no `http://` scripts, images, or API calls on an
      HTTPS page.

## Response headers

- [ ] `Content-Security-Policy` restricts script sources; avoid
      `unsafe-inline` and `unsafe-eval` for scripts. Start in report-only
      mode if the app is complex, then enforce.
- [ ] `X-Content-Type-Options: nosniff`.
- [ ] Frame protection: CSP `frame-ancestors 'self'` (or `'none'`) and/or
      `X-Frame-Options: SAMEORIGIN`, unless embedding is a feature.
- [ ] `Referrer-Policy: strict-origin-when-cross-origin` or stricter.
- [ ] `Permissions-Policy` disables camera/microphone/geolocation unless used.

## CORS and cookies

- [ ] CORS allows named origins only. Reflecting any `Origin` together with
      `Access-Control-Allow-Credentials: true` is a High finding.
- [ ] Cookies set `HttpOnly; Secure; SameSite` as in the auth checklist.
- [ ] API responses for private data send `Cache-Control: no-store`.

## Quick verification

```bash
curl -sI https://example.com | grep -iE 'strict-transport|content-security|x-content|referrer|permissions'
```

Replace `example.com` with the owner's domain. A header present on the
homepage but missing on API responses still counts as a finding.
