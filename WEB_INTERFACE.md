# Huawei HG8245H5 Web Interface Analysis

## Overview

The router runs an embedded HTTP server on port 80 serving ASP pages and static resources.

---

## Server Details

- **Port**: 80 (HTTP only, no HTTPS)
- **Technology**: Custom ASP-like server
- **Authentication**: Cookie-based session with CSRF tokens
- **Headers**:
  ```
  Cache-control: no-cache, no-store, max-age=0
  Pragma: no-cache
  X-Frame-Options: SAMEORIGIN
  ```

---

## URL Structure

### Login Page
```
http://192.168.1.1/         → Main login page
http://192.168.1.1/login.asp → Login form
http://192.168.1.1/login.cgi → Login handler (redirects)
```

### ASP Endpoints
```
/asp/GetRandCount.asp       → Returns CSRF token (32 char hex)
/asp/SetConfig.asp          → Configuration changes
/asp/GetConfig.asp          → Read configuration  
/asp/CheckPwd.asp           → Password verification
/asp/CheckAdminPwd.asp      → Admin password check
/asp/CheckAdminPwdNotLogin.asp → Admin password check (no session)
/asp/Logout.asp             → Session logout
/asp/DeviceInfo.asp         → Device information
```

### Static Resources
```
/resource/common/md5.js           → MD5 implementation
/resource/common/RndSecurityFormat.js → SHA-256 implementation
/resource/common/jquery.min.js    → jQuery library
/resource/common/safelogin.js     → Login helper functions
/Cuscss/login.css                 → Login page styles
/images/                          → Logo images
```

---

## Authentication Flow

### 1. Get CSRF Token
```bash
curl -s "http://192.168.1.1/asp/GetRandCount.asp"
# Returns: 4c7ac96d0fe521881d3f7916c05c9024 (example)
```

### 2. Build Authentication Cookie
JavaScript on login page:
```javascript
var cookie2 = "Cookie=" + "rid=" + 
  RndSecurityFormat("" + cnt) +                              // SHA256(counter)
  RndSecurityFormat(Username.value + cnt) +                  // SHA256(username + counter)
  RndSecurityFormat(RndSecurityFormat(MD5(Password.value)) + cnt) +  // SHA256(SHA256(MD5(password)) + counter)
  ":" + "Language:" + Language + 
  ":" + "id=-1;path=/";
```

### 3. Submit Login Form
```javascript
Form.addParameter('UserName', Username.value);
Form.addParameter('PassWord', base64encode(Password.value));  // Base64 encoded
Form.addParameter('Language', Language);
Form.addParameter('x.RandCount', cnt);  // CSRF token
// Plus additional lock-related fields
```

### 4. Session Established
- Cookie set on successful login
- Session tied to IP address
- Timeout after inactivity

---

## CSRF Protection

Every form submission requires:
1. `x.RandCount` - Token from GetRandCount.asp
2. Cookie containing hashed credentials
3. Same-origin request (X-Frame-Options enforced)

---

## Configuration Variables (from login page)

```javascript
var CfgMode = 'SLT';                    // ISP configuration mode
var ProductName = 'HG8245H5';           // Device model
var UserNameNormal = 'user';            // Normal user account
var UserNameAdmin = 'administrator';     // Admin account
var ModifyPasswordFlagNormal = '1';     // User can change password
var ModifyPasswordFlagAdmin = '0';      // Admin cannot change password (ISP locked?)
var LockTime = '60';                    // Lockout duration (seconds)
var errloginlockNum = '3';              // Failed attempts before lock
var Ssid1 = 'MINSARA-WIFI';             // Current SSID
```

---

## Lockout Mechanism

After 3 failed login attempts:
1. Account locked for 60 seconds
2. `LockLeftTime` countdown displayed
3. Page auto-refreshes when unlocked
4. Affects both web and telnet

---

## ISP Configuration Mode

```javascript
var CfgMode = 'SLT';
```

Detected ISP modes in login page:
- SLT (Sri Lanka Telecom)
- ORO (different branding: "Internet Box 1000")
- Various logo images suggest multi-ISP firmware:
  - Singtel, PLDT, TM, Viettel, NOS, Digicel, etc.

---

## Password Complexity Check

From login.js:
```javascript
// Password requirements (when changing)
var minSize = 8;
var maxSize = 64;
// Must contain: lowercase, uppercase, digit, special char
var lower_reg = /^.*([a-z])+.*$/;
var upper_reg = /^.*([A-Z])+.*$/;
var digit_reg = /^.*([0-9])+.*$/;
var specia_Reg = /^.*[`~!@#\$%\^&\*\(\)_\+\-=\[\]\{\}\'\;\,\./:\"\?><\\\|]{1,}.*$/;
```

---

## Interesting Endpoints (Require Authentication)

```
/html/bbsp/common/wan.asp       → WAN configuration
/html/bbsp/common/wlan.asp      → WiFi settings
/html/bbsp/common/security.asp  → Security settings
/html/ssmp/sysmanage/           → System management
```

---

## Security Observations

### Positives
1. CSRF token protection
2. Password hashed before transmission
3. Account lockout after failed attempts
4. X-Frame-Options prevents clickjacking

### Weaknesses
1. HTTP only (no TLS) - credentials visible on network
2. Password also sent base64 encoded (easily decoded)
3. No rate limiting beyond lockout
4. Session fixation possible?

---

## Tested Unauthenticated Endpoints

| Endpoint | Result |
|----------|--------|
| `/asp/GetRandCount.asp` | Returns token (no auth needed) |
| `/resource/common/*.js` | Accessible (static files) |
| `/images/*.gif` | Accessible (static files) |
| `/asp/SetConfig.asp` | Redirects to login |
| `/html/bbsp/*` | Redirects to login |
| `/ctree.xml` | Redirects to login |
| `/config.xml` | Redirects to login |

---

## How Config Changes Work

Based on code analysis:

1. **Read config**: GET `/asp/GetConfig.asp?para=value`
2. **Write config**: POST `/asp/SetConfig.asp` with parameters
3. **Apply changes**: Some changes require reboot
4. **Save to flash**: `save data` (from CLI) or equivalent ASP call

---

## Multi-Language Support

Available languages detected in login page:
- English
- Portuguese (Palavra-passe)
- Japanese (パスワード)
- Spanish (Contraseña)
- Russian (Пароль)
- Chinese (密码)

---

## Related Files

- `PASSWORD_ENCRYPTION.md` - Password encryption analysis
- `SESSION_LOG.md` - Full exploration session
- `config_dump.xml` - Configuration data
