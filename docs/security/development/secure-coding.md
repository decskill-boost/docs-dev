---
sidebar_position: 2
slug: /security/secure-coding
title: Secure Coding
description: OWASP Top 10 and the coding rules that prevent the most common vulnerabilities
---

# Secure Coding

These rules apply to all code we write, in any language. They are based on the [OWASP Top 10 (2025)](https://owasp.org/Top10/2025/) and the [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/). Language-specific style guides are in [Best Practices](/docs/best-practices).

## OWASP Top 10 (2025)

The OWASP Top 10 is the reference list of the most critical web application security risks. Every developer SHOULD know it, and every reviewer MUST check for it.

| # | Risk | What it means | What we do |
|---|------|---------------|------------|
| A01 | **Broken Access Control** | Users act outside their permissions: see other users' data, call admin functions, change IDs in URLs. Includes server-side request forgery (SSRF). | Authorise every request on the server; deny by default; check ownership of every object; allow-list outbound destinations. [More](#authorisation) |
| A02 | **Security Misconfiguration** | Insecure defaults, open storage, verbose errors, unnecessary features, missing security headers. | Hardened configuration in code, reviewed; debug off in production; [security headers](#security-headers). |
| A03 | **Software Supply Chain Failures** | Vulnerable, malicious or unmaintained dependencies, compromised build tools or pipelines. | Scanning, lockfiles, pinned pipeline actions, trusted registries. [Dependencies and Vulnerabilities](./dependencies-and-vulnerabilities) |
| A04 | **Cryptographic Failures** | Sensitive data in clear text, weak algorithms, poor key handling. | TLS everywhere, standard libraries, keys in a secret manager. [More](#cryptography) |
| A05 | **Injection** | Untrusted data interpreted as code or commands: SQL, NoSQL, OS commands, LDAP, templates, and cross-site scripting. | Parameterised queries, safe APIs, output encoding. [More](#injection) |
| A06 | **Insecure Design** | Missing or weak security controls by design: no rate limits, no abuse cases, trust in the client. | Security requirements, threat modelling, abuse cases. [Secure Development Lifecycle](./secure-development-lifecycle#3-design) |
| A07 | **Authentication Failures** | Weak login, credential stuffing, poor session management, missing MFA. | Use an identity provider; MFA; secure sessions and tokens. [More](#authentication-and-sessions) |
| A08 | **Software or Data Integrity Failures** | Trusting code, updates or data without verifying them: unsafe deserialisation, unsigned updates, unprotected pipelines. | Verify signatures and checksums; avoid unsafe deserialisation; protect pipelines. [More](#deserialisation-and-integrity) |
| A09 | **Security Logging and Alerting Failures** | Attacks go unnoticed because events are not logged, or nobody is alerted. | Log security events; never log secrets; alert on anomalies. [Logging and Monitoring](./logging-and-monitoring) |
| A10 | **Mishandling of Exceptional Conditions** | Errors, timeouts and unexpected states leave the system open, leak details, or crash it. | Fail closed; generic error messages; timeouts and limits. [More](#error-handling-and-exceptional-conditions) |

## General rules

- All security checks run on the **server**. Client-side checks are for user experience only.
- Treat every input as untrusted: request bodies, headers, cookies, query strings, files, messages from queues, responses from other services.
- Prefer framework features (ORM, templating, authentication middleware, CSRF protection) over custom code. Do not disable them without a recorded reason.
- Never put secrets, tokens or personal data in source code, URLs, logs or error messages.
- Keep security-sensitive code (authentication, authorisation, cryptography) small, centralised and covered by tests.
- Remove dead code, unused endpoints, test accounts and debug features before release.

## Input validation

- Validate **type, length, format and range** on the server, at the boundary where data enters.
- Use **allow-lists** (what is accepted) rather than block-lists (what is rejected).
- Use a schema validation library instead of hand-written checks: Zod or Joi (JavaScript/TypeScript), FluentValidation or data annotations (.NET), Bean Validation (Java), Pydantic (Python).
- Reject invalid input. Do not try to "fix" it.
- Limit request body size, number of items in arrays, and nesting depth.

```typescript
import { z } from "zod";

const CreateUserSchema = z.object({
  email: z.string().email().max(254),
  name: z.string().min(1).max(100),
  role: z.enum(["viewer", "editor"]), // allow-list: "admin" cannot be requested here
});

app.post("/users", (req, res) => {
  const result = CreateUserSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json({ error: "Invalid request" });
  }
  // use result.data from here on, never req.body
});
```

## Injection

### SQL and NoSQL

Always use parameterised queries or an ORM. Never build queries by concatenating strings.

```javascript
// Bad: SQL injection
const query = `SELECT * FROM users WHERE id = ${userId}`;

// Good: parameterised query
const query = "SELECT * FROM users WHERE id = ?";
db.query(query, [userId]);
```

```csharp
// Bad
var cmd = new SqlCommand($"SELECT * FROM Orders WHERE CustomerId = '{customerId}'", conn);

// Good
var cmd = new SqlCommand("SELECT * FROM Orders WHERE CustomerId = @customerId", conn);
cmd.Parameters.AddWithValue("@customerId", customerId);
```

When a value cannot be parameterised (for example a column name in `ORDER BY`), map it from an allow-list:

```javascript
const SORT_COLUMNS = { name: "name", created: "created_at" };
const column = SORT_COLUMNS[req.query.sort] ?? "created_at";
```

For NoSQL databases, never pass request objects straight into queries: `{ "$ne": null }` sent as a password bypasses the check.

### Operating system commands

Avoid calling the shell. If you must run a process, pass arguments as a list, never as a single string built from input.

```python
# Bad: shell injection
subprocess.run(f"convert {filename} out.png", shell=True)

# Good: arguments as a list, no shell
subprocess.run(["convert", filename, "out.png"], check=True)
```

### Cross-site scripting (XSS)

- Rely on the framework's automatic output encoding (React, Angular, Vue, Razor, Thymeleaf).
- Avoid `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `[innerHTML]` and `@Html.Raw`. If HTML from users must be shown, sanitise it with a maintained library such as DOMPurify.
- Encode for the right context: HTML body, HTML attribute, JavaScript, URL and CSS each need different encoding.
- Set a **Content Security Policy** as a second line of defence.

## Authentication and sessions

- Use an identity provider with standard protocols (OpenID Connect, OAuth 2.0, SAML). Do not implement your own login or token signing.
- Require **MFA** for administrative users and for any system that handles confidential or personal data.
- If passwords must be stored, hash them with **Argon2id**, **scrypt** or **bcrypt**. Never with MD5, SHA-1 or plain SHA-256.
- Protect login, password reset and MFA endpoints with rate limiting and lockout or progressive delays.
- Use generic messages: "Invalid username or password", never "User does not exist".
- Session cookies: `Secure`, `HttpOnly`, `SameSite=Lax` or `Strict`, with a short idle timeout. Issue a new session ID after login.
- Validating tokens (JWT): check the **signature, issuer, audience and expiry**. Reject `alg: none` and unexpected algorithms. Keep access tokens short-lived.
- Store tokens in browsers in `HttpOnly` cookies when possible, not in `localStorage`.
- Logout invalidates the session on the server, not only on the client.

## Authorisation

- Check authorisation on **every request**, on the server, before doing any work.
- **Deny by default.** A new endpoint is closed until a rule opens it.
- Check that the user may access **this specific object**, not only this type of object. This prevents insecure direct object references (IDOR).
- Centralise rules in middleware, policies or guards instead of repeating checks in each handler.
- Do not rely on hidden fields, disabled buttons or obscure URLs.
- Write automated tests that prove a user **cannot** access another user's data ([Security Testing](./security-testing#writing-security-tests)).

```csharp
// Bad: any authenticated user can read any invoice by changing the ID
[Authorize]
[HttpGet("invoices/{id}")]
public async Task<IActionResult> Get(Guid id) => Ok(await _db.Invoices.FindAsync(id));

// Good: the query is scoped to the caller's company
[Authorize]
[HttpGet("invoices/{id}")]
public async Task<IActionResult> Get(Guid id)
{
    var invoice = await _db.Invoices
        .SingleOrDefaultAsync(i => i.Id == id && i.CompanyId == User.GetCompanyId());
    return invoice is null ? NotFound() : Ok(invoice);
}
```

### Server-side request forgery (SSRF)

When the server fetches a URL that comes from input (webhooks, previews, imports):

- allow-list the destinations (domains, and ports where relevant);
- block private, loopback and link-local addresses, including cloud metadata endpoints such as `169.254.169.254`;
- do not follow redirects automatically;
- do not return the raw response to the user.

## Cryptography

- Use **TLS 1.2 or higher** for all connections, internal ones included. Do not disable certificate validation, not even in test code that could reach production.
- Use the platform's cryptography libraries. Never write your own algorithms.
- Symmetric encryption: **AES-256-GCM**. Hashing for integrity: **SHA-256** or stronger. Never MD5 or SHA-1 for security purposes.
- Generate tokens, IDs used for access and secrets with a **cryptographically secure** random generator (`crypto.randomBytes`, `RandomNumberGenerator`, `SecureRandom`, `secrets`). Never `Math.random()`.
- Keys and certificates live in a secret manager or key vault, with access restricted and rotation planned ([Secrets Management](./secrets-management)).

## Error handling and exceptional conditions

- **Fail closed:** if an authorisation check, a validation or a dependency fails, deny the request.
- Show users a **generic message** with a correlation ID. Write the details to the logs.
- Never return stack traces, SQL errors, internal paths or framework versions in production.
- Set **timeouts** on every outgoing call and **limits** on resources: request size, upload size, query results, memory, retries.
- Handle partial failures: a transaction that fails halfway must not leave data in an inconsistent or more permissive state.
- Catch exceptions where you can handle them. Do not swallow them silently.

```javascript
app.use((err, req, res, next) => {
  logger.error({ err, correlationId: req.id }, "Unhandled error");
  res.status(500).json({ error: "Something went wrong", correlationId: req.id });
});
```

## Deserialisation and integrity

- Do not deserialise untrusted data into arbitrary types (Java native serialisation, .NET `BinaryFormatter`, Python `pickle`, unsafe YAML loaders). Use JSON with explicit types.
- Verify signatures or checksums of files, packages and updates you download.
- Protect webhooks with signatures (HMAC) and check timestamps to prevent replay.

## Security headers

Web applications and APIs SHOULD send these headers. Configure them centrally, at the gateway or in middleware.

| Header | Recommended value |
|--------|-------------------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `Content-Security-Policy` | Restrictive policy, starting from `default-src 'self'` |
| `X-Content-Type-Options` | `nosniff` |
| `Content-Security-Policy: frame-ancestors` | `'none'` or the allowed origins (replaces `X-Frame-Options`) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Disable features the application does not use |
| `Cache-Control` | `no-store` for responses containing personal or sensitive data |

Remove headers that reveal technology and versions, such as `X-Powered-By` and `Server`.

## APIs

- Authenticate every endpoint, except those explicitly designed to be public.
- Configure **CORS** with an allow-list of origins. Never use `*` with credentials.
- Rate limit by user and by IP address. Limit page sizes.
- Do not put sensitive data in URLs, because URLs end up in logs, history and proxies.
- Return only the fields the client needs. Do not serialise whole database entities.
- Protect against mass assignment: bind requests to explicit DTOs, never directly to entities.
- Publish API documentation (Swagger/OpenAPI) only in non-production environments, or protect it.

## File uploads

- Allow-list file types, and check the content, not only the extension.
- Limit file size and number of files.
- Store files outside the web root, with generated names.
- Scan files for malware when they come from external users.
- Serve downloads with `Content-Disposition: attachment` and the correct `Content-Type`.

## Frontend and mobile

- Never trust the client: everything in the browser or the app can be read and changed by the user.
- Never ship secrets, private API keys or internal URLs in frontend bundles or mobile apps.
- Use Subresource Integrity (SRI) for scripts loaded from CDNs, or host them yourself.
- Mobile apps store tokens in the platform's secure storage (Keychain, Keystore).

## References

- [OWASP Top 10 (2025)](https://owasp.org/Top10/2025/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/)
