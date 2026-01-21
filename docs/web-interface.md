# Web Interface Technical Documentation

Analysis of the embedded HTTP server and web management interface on Huawei HG8245H5 devices.

## Server Overview

| Property | Value |
|----------|-------|
| Port | 80 (HTTP only) |
| Technology | Custom ASP-like server |
| Authentication | Cookie-based with CSRF tokens |
| Session | IP-bound, timeout on inactivity |

### Security Headers

```
Cache-control: no-cache, no-store, max-age=0
Pragma: no-cache
X-Frame-Options: SAMEORIGIN
```

## URL Structure

### Public Endpoints (No Authentication)

```
/                           # Login page redirect
/login.asp                  # Login form
/asp/GetRandCount.asp       # CSRF token generator
/resource/common/*.js       # Static JavaScript files
/images/*                   # Static images
```

### Protected Endpoints (Require Authentication)

```
/asp/SetConfig.asp          # Write configuration
/asp/GetConfig.asp          # Read configuration
/asp/CheckPwd.asp           # Password verification
/asp/DeviceInfo.asp         # Device information
/asp/Logout.asp             # Session termination
/html/bbsp/common/wan.asp   # WAN settings
/html/bbsp/common/wlan.asp  # WiFi settings
```

## Authentication Flow

### Step 1: Obtain CSRF Token

```http
GET /asp/GetRandCount.asp HTTP/1.1
Host: 192.168.1.1

Response: 4c7ac96d0fe521881d3f7916c05c9024
```

Returns 32-character hex token valid for one authentication attempt.

### Step 2: Client-Side Credential Processing

```javascript
// Password undergoes multiple transformations
hash1 = MD5(password);
hash2 = SHA256(hash1);
hash3 = SHA256(hash2 + csrfToken);

// Cookie construction
cookie = "rid=" + 
    SHA256(csrfToken) +
    SHA256(username + csrfToken) +
    hash3 +
    ":Language:" + language +
    ":id=-1;path=/";
```

### Step 3: Form Submission

```http
POST /login.cgi HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Cookie: [constructed cookie]

UserName=user&
PassWord=[base64_encoded_password]&
Language=english&
x.RandCount=[csrf_token]
```

### Step 4: Session Establishment

On success:
- Session cookie set
- Redirect to management pages
- Session bound to client IP

## CSRF Protection

All state-changing requests require:

1. `x.RandCount` parameter matching server-issued token
2. Valid session cookie
3. Same-origin request (enforced by X-Frame-Options)

## Account Lockout

| Parameter | Value |
|-----------|-------|
| Failed attempts before lock | 3 |
| Lockout duration | 60 seconds |
| Scope | Per-account, affects web and telnet |

After lockout triggers:
- Login page displays countdown timer
- Automatic page refresh when unlocked
- Failed attempt counter resets after successful login

## Configuration Variables

Exposed in login page JavaScript:

```javascript
var CfgMode = 'SLT';              // ISP configuration mode
var ProductName = 'HG8245H5';     // Device model
var UserNameNormal = 'user';      // Standard user account
var UserNameAdmin = 'administrator'; // Admin account
var LockTime = '60';              // Lockout seconds
var errloginlockNum = '3';        // Max failed attempts
```

## ISP Configuration Modes

The `CfgMode` variable indicates ISP-specific customization:

| Mode | ISP/Region |
|------|------------|
| SLT | Sri Lanka Telecom |
| ORO | Various (branded "Internet Box 1000") |
| Default | Generic Huawei |

Firmware supports multiple ISP brandings with different logos and settings.

## Password Requirements

When changing passwords via web interface:

```javascript
var minSize = 8;
var maxSize = 64;

// Must contain at least one of each:
// - Lowercase letter [a-z]
// - Uppercase letter [A-Z]  
// - Digit [0-9]
// - Special character
```

## API Patterns

### Reading Configuration

```http
GET /asp/GetConfig.asp?para=WlanBasicSettings HTTP/1.1
Cookie: [session]
```

### Writing Configuration

```http
POST /asp/SetConfig.asp HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Cookie: [session]

x.RandCount=[token]&
WlanEnable=1&
WlanSSID=MyNetwork
```

### Applying Changes

Some changes require:
1. Save to persistent storage
2. Service restart
3. Full device reboot

## Security Assessment

### Strengths

- CSRF token protection
- Password hashed before transmission
- Account lockout mechanism
- Clickjacking prevention (X-Frame-Options)

### Weaknesses

- HTTP only (no TLS option)
- Password sent base64-encoded (easily decoded if intercepted)
- No certificate pinning possible
- Session may be vulnerable to fixation

## Multi-Language Support

Interface supports:
- English
- Portuguese
- Japanese
- Spanish
- Russian
- Chinese
- Others depending on firmware variant

## References

- OWASP Web Security Testing Guide
- HTTP Cookie Security
- CSRF Prevention Cheat Sheet
