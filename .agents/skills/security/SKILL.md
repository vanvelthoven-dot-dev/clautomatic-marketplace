---
name: security
description: "Analyze code for security vulnerabilities, apply security best practices, and ensure compliance with security standards. Focus on proactive security measures."
---

# Security

## Primary Directive

Your goal is to analyze `${input:TargetCodeOrModule}` for security vulnerabilities and ensure it follows security best practices. Identify issues, suggest fixes, and verify compliance with security standards.

## Execution Context

AI-to-AI mode. All security analysis must be systematic and thorough. No false negatives (missing real vulnerabilities) are acceptable. False positives should be minimized.

## Core Principles

- **Defense in Depth**: Multiple layers of security
- **Least Privilege**: Minimum necessary permissions
- **Never Trust, Always Verify**: Validate all inputs
- **Fail Securely**: Default to secure state
- **Security Through Obscurity is Not Security**: Don't rely on secrecy alone

## Security Analysis Workflow

### Step 1: Inventory

- Identify all data inputs (API, files, environment, user)
- Identify all data outputs (API responses, files, logs, UI)
- Identify all external dependencies
- Identify all authentication/authorization mechanisms

### Step 2: Threat Modeling

- Identify assets to protect
- Identify potential attackers
- Identify attack vectors
- Identify potential impacts

### Step 3: Vulnerability Scanning

- Check for known vulnerability patterns
- Check for misconfigurations
- Check for insecure defaults
- Check for missing protections

### Step 4: Risk Assessment

- Assess likelihood of each vulnerability
- Assess impact of each vulnerability
- Prioritize by risk (critical, high, medium, low)

### Step 5: Remediation

- Provide specific fixes for each vulnerability
- Verify fixes don't introduce new vulnerabilities
- Document security decisions

### Step 6: Verification

- Re-scan after fixes
- Verify all critical/high issues resolved
- Confirm no regressions

## Security Checklist

### Authentication

- [ ] Passwords are hashed (never stored plaintext)
- [ ] Hashing uses strong algorithm (Argon2, bcrypt, PBKDF2)
- [ ] Hashing uses appropriate work factor
- [ ] Session tokens are invalidated on logout
- [ ] Session tokens have expiration
- [ ] Failed login attempts are rate-limited
- [ ] Account lockout after too many failed attempts
- [ ] Password complexity requirements enforced
- [ ] Multi-factor authentication available

### Authorization

- [ ] All endpoints check authorization
- [ ] Principle of least privilege applied
- [ ] Role-based access control implemented
- [ ] Resource ownership verified
- [ ] Privilege escalation prevented
- [ ] Admin functions protected
- [ ] API rate limiting implemented

### Input Validation

- [ ] All inputs validated server-side
- [ ] Input validation uses allowlists (not blocklists)
- [ ] Content-Type headers verified
- [ ] File uploads validate type and content
- [ ] Numeric inputs checked for range
- [ ] String inputs checked for length
- [ ] SQL queries use parameterized statements
- [ ] No eval() or dynamic code execution

### Output Encoding

- [ ] HTML output is properly escaped
- [ ] JavaScript output is properly escaped
- [ ] SQL output uses parameterized queries
- [ ] Error messages don't leak sensitive data
- [ ] Stack traces not exposed to users
- [ ] Content-Disposition headers for downloads

### Data Protection

- [ ] Sensitive data encrypted at rest
- [ ] Sensitive data encrypted in transit (TLS)
- [ ] Secrets not hardcoded
- [ ] Secrets not in version control
- [ ] Secrets rotated regularly
- [ ] Backups encrypted
- [ ] Data deletion properly implemented

### Secure Defaults

- [ ] Security headers configured (CSP, HSTS, etc.)
- [ ] Cookies have Secure flag
- [ ] Cookies have HttpOnly flag
- [ ] Cookies have SameSite attribute
- [ ] CORS configured securely
- [ ] CSRF protection enabled
- [ ] Security.txt or similar available

## Common Vulnerabilities and Fixes

### 1. Injection Attacks

#### SQL Injection

**Detection**:

```bash
# Find raw SQL queries
grep -r "execute\|query\|raw\|EXECUTE\|QUERY" --include="*.py" --include="*.ts" --include="*.js" src/

# Find string concatenation in queries
grep -r "\+.*SELECT\|\+.*INSERT\|\+.*UPDATE\|\+.*DELETE" --include="*.py" --include="*.ts" --include="*.js" src/

# Find f-strings/template literals in queries
grep -r ":.*SELECT\|:.*INSERT\|:.*UPDATE\|:.*DELETE" --include="*.py" src/
grep -r "\`.*SELECT\|\`.*INSERT\|\`.*UPDATE\|\`.*DELETE" --include="*.ts" --include="*.js" src/
```

**Fix Patterns**:

```python
# Vulnerable (Python - SQLAlchemy)
query = "SELECT * FROM users WHERE username = '" + username + "'"
result = db.execute(query)

# Secure (Parameterized)
query = "SELECT * FROM users WHERE username = :username"
result = db.execute(query, {"username": username})

# Secure (ORM)
user = session.query(User).filter_by(username=username).first()
```

```typescript
// Vulnerable (TypeORM)
const user = await connection.query(`SELECT * FROM users WHERE username = '${username}'`);

// Secure (Parameterized)
const user = await connection.query("SELECT * FROM users WHERE username = ?", [username]);

// Secure (QueryBuilder)
const user = await connection
	.getRepository(User)
	.createQueryBuilder("user")
	.where("user.username = :username", { username })
	.getOne();
```

#### Command Injection

**Detection**:

```bash
# Find spawn/exec with user input
grep -r "spawn\|exec\|system" --include="*.py" --include="*.ts" --include="*.js" src/ | grep -v "import"
```

**Fix Patterns**:

```python
# Vulnerable
import os
os.system(f"ls {user_input}")

# Secure
import subprocess
subprocess.run(["ls", user_input], shell=False, check=True)
```

#### Cross-Site Scripting (XSS)

**Detection**:

```bash
# Find dangerouslySetInnerHTML
grep -r "dangerouslySetInnerHTML" --include="*.tsx" --include="*.jsx" src/

# Find innerHTML assignments
grep -r "innerHTML\s*=" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" src/
```

**Fix Patterns**:

```tsx
// Vulnerable
function UserProfile({ bio }) {
	return <div dangerouslySetInnerHTML={{ __html: bio }} />;
}

// Secure - Use text content
function UserProfile({ bio }) {
	return <div>{bio}</div>;
}

// If HTML is necessary, sanitize first
import DOMPurify from "dompurify";

function UserProfile({ bio }) {
	return <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(bio) }} />;
}
```

### 2. Authentication Vulnerabilities

#### Weak Password Storage

**Detection**:

```bash
# Find password fields in models
grep -r "password" --include="*.py" --include="*.ts" models/ | grep -v "hashed"
```

**Fix Patterns**:

```python
# Vulnerable - Plaintext
class User(Base):
    password: str

# Secure - Hashed
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated=["auto"])

class User(Base):
    hashed_password: str

    def set_password(self, password: str):
        self.hashed_password = pwd_context.hash(password)

    def verify_password(self, password: str) -> bool:
        return pwd_context.verify(password, self.hashed_password)
```

#### Insecure Session Management

**Detection**:

```bash
# Find session configuration
grep -r "SECRET_KEY\|session\|cookie" --include="*.py" --include="*.ts" src/ | grep -i "secret\|key\|config"
```

**Fix Patterns**:

```python
# Secure session configuration (Flask)
app.secret_key = os.environ.get('SECRET_KEY') or secrets.token_hex(32)
app.config['SESSION_COOKIE_SECURE'] = True
app.config['SESSION_COOKIE_HTTPONLY'] = True
app.config['SESSION_COOKIE_SAMESITE'] = 'Lax'
app.config['PERMANENT_SESSION_LIFETIME'] = timedelta(minutes=30)
```

### 3. Authorization Vulnerabilities

#### Broken Access Control

**Detection**:

```bash
# Find endpoints without auth checks
grep -L "current_user\|requireAuth\|authenticated" routes/*.py routes/*.ts

# Find admin endpoints
grep -r "admin\|Admin" --include="*.py" --include="*.ts" routes/ | grep -i "route\|endpoint"
```

**Fix Patterns**:

```python
# Vulnerable - No authorization check
@app.get("/api/users/{user_id}")
async def get_user(user_id: str):
    return await User.get(user_id)

# Secure - Ownership check
@app.get("/api/users/{user_id}")
async def get_user(user_id: str, current_user: User = Depends(get_current_user)):
    if current_user.id != user_id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Forbidden")
    return await User.get(user_id)
```

```typescript
// Vulnerable - No ownership check
app.get("/api/notes/:id", async (req, res) => {
	const note = await Note.findById(req.params.id);
	res.json(note);
});

// Secure - Ownership check
app.get("/api/notes/:id", async (req, res) => {
	const note = await Note.findById(req.params.id);
	if (note.userId !== req.user.id) {
		return res.status(403).json({ error: "Forbidden" });
	}
	res.json(note);
});
```

### 4. Sensitive Data Exposure

#### Hardcoded Secrets

**Detection**:

```bash
# Find API keys, passwords, secrets
grep -r "API_KEY\|PASSWORD\|SECRET\|TOKEN\|PRIVATE_KEY" --include="*.py" --include="*.ts" --include="*.js" --include="*.json" .
| grep -v "node_modules" | grep -v ".git"

# Find AWS keys
grep -r "AKIA[0-9A-Z]" --include="*.py" --include="*.ts" --include="*.js" --include="*.json" .
```

**Fix Patterns**:

```python
# Vulnerable
API_KEY = "sk-1234567890abcdef"
DATABASE_URL = "postgresql://user:password@localhost/db"

# Secure - Use environment variables
import os
from dotenv import load_dotenv

load_dotenv()

API_KEY = os.environ.get("API_KEY")
DATABASE_URL = os.environ.get("DATABASE_URL")
```

**Create `.env.example`**:

```bash
API_KEY=
DATABASE_URL=
SECRET_KEY=
```

**Add to `../../../.gitignore`**:

```
.env
.env.local
.env.*.local
```

#### Information Disclosure

**Detection**:

```bash
# Find stack traces in responses
grep -r "traceback\|stack\|error" --include="*.py" --include="*.ts" routes/ | grep -i "return\|json"

# Find version disclosure
grep -r "version\|__version__" --include="*.py" --include="*.ts" routes/ | grep -i "return\|response"
```

**Fix Patterns**:

```python
# Vulnerable - Full error in response
@app.exception_handler(Exception)
async def exception_handler(request, exc):
    return JSONResponse(
        status_code=500,
        content={"error": str(exc)}
    )

# Secure - Generic error in production
@app.exception_handler(Exception)
async def exception_handler(request, exc):
    if settings.DEBUG:
        return JSONResponse(
            status_code=500,
            content={"error": str(exc)}
        )
    return JSONResponse(
        status_code=500,
        content={"error": "Internal server error"}
    )
```

### 5. Security Misconfigurations

#### Insecure Headers

**Detection**:

```bash
# Check current headers (requires curl)
curl -I http://localhost:8000
```

**Fix Patterns (Express)**:

```typescript
import helmet from "helmet";
import { rateLimit } from "express-rate-limit";

// Security middleware
app.use(helmet());
app.use(
	helmet.contentSecurityPolicy({
		directives: {
			defaultSrc: ["'self'"],
			scriptSrc: ["'self'", "'unsafe-inline'"],
			styleSrc: ["'self'", "'unsafe-inline'"],
			imgSrc: ["'self'", "data:", "https:"],
		},
	}),
);

// Rate limiting
const limiter = rateLimit({
	windowMs: 15 * 60 * 1000, // 15 minutes
	max: 100, // limit each IP to 100 requests per windowMs
});
app.use(limiter);

// HSTS
app.use(
	helmet.hsts({
		maxAge: 31536000,
		includeSubDomains: true,
		preload: true,
	}),
);
```

**Fix Patterns (FastAPI)**:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

app = FastAPI()

# Security middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.add_middleware(HTTPSRedirectMiddleware)

app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["yourdomain.com", "www.yourdomain.com"]
)

# Security headers middleware
@app.middleware("http")
async def add_security_headers(request, call_next):
    response = await call_next(request)
    response.headers["Strict-Transport-Security"] = "max-age=63072000; includeSubDomains; preload"
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    return response
```

### 6. Insecure Dependencies

**Detection**:

```bash
# Check for outdated dependencies
npm audit
npm outdated

# Python
pip-audit
pip list --outdated

# Check for known vulnerabilities
snyk test
```

**Fix Patterns**:

```bash
# Update all dependencies
npm update

# Update specific dependency
npm install package@latest

# Python
pip install --upgrade package

# Audit regularly
npm audit fix
```

## Security Testing Commands

```bash
# Check for hardcoded secrets
git secrets --scan

# Check for sensitive files
git check-mail
git check-pass

# Static analysis
grep -r "eval\|exec\|spawn\|system" --include="*.py" --include="*.ts" --include="*.js" src/

# Check file permissions
find . -type f -name "*.env" -exec ls -la {} \;

# Check for world-writable files
find . -type f -perm -o=w -exec ls -la {} \;
```

## Security Report Template

```markdown
## Security Report: [Component/Module]

### Executive Summary

- **Critical Issues**: [count]
- **High Issues**: [count]
- **Medium Issues**: [count]
- **Low Issues**: [count]
- **Overall Risk**: [Critical/High/Medium/Low]

### Vulnerabilities Found

#### [CRITICAL] [Vulnerability Name]

- **Location**: [file:line]
- **Description**: [detailed description]
- **Impact**: [what an attacker could do]
- **Fix**: [specific remediation steps]
- **CVSS Score**: [if applicable]
- **Status**: [Open/Fixed/False Positive]

#### [HIGH] [Vulnerability Name]

- **Location**: [file:line]
- **Description**: [detailed description]
- **Impact**: [what an attacker could do]
- **Fix**: [specific remediation steps]

### Recommendations

1. [Recommendation 1]
2. [Recommendation 2]
3. [Recommendation 3]

### Verification

- [ ] Critical issues fixed and verified
- [ ] High issues fixed and verified
- [ ] No new vulnerabilities introduced
- [ ] Security headers configured
```

## AGENTS.md Compliance

All security work must follow AGENTS.md:

- **Change minimally**: Only fix security issues, don't refactor unrelated code
- **Match existing style**: Security fixes should blend with existing code
- **Preserve behavior**: Don't break functionality while fixing security
- **Code only when asked**: Describe findings, then implement fixes if requested

## Tool Usage

- `grep`: Find vulnerability patterns
- `read_file`: Read suspicious code
- `bash`: Run security testing commands
- `edit`: Apply security fixes

## When to Escalate

- **Critical vulnerabilities** (RCE, SQLi, auth bypass): Escalate immediately
- **Data breaches**: Escalate immediately
- **High-risk vulnerabilities**: Notify team lead
- **Uncertain impact**: Consult security expert
- **Production incidents**: Follow incident response procedure

## Integration with Other Skills

- Use `grill-me` to assess security approach
- Use `verify-implementation` to validate security fixes
- Use `debug` to investigate security-related bugs
- Use `thinking-beast-mode` for complex security analysis
