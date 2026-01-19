# Huawei HG8245H5 Password Encryption Analysis

## Overview

The Huawei HG8245H5 uses a proprietary password encryption scheme with the following characteristics:
- Prefix: `$2`
- Suffix: `$`
- Salt: 24 character hex string
- Mode indicators: `PassMode` or `EncryptMode`

---

## Password Format

### Structure
```
$2{encrypted_content}$
```

### Example (Root CLI User)
```xml
<X_HW_CLIUserInfoInstance 
  Username="root" 
  Userpassword="$2}VBvU;l'`00.@><n+X,Wh3w!.>y}-+hzp"2|F^+Ye^K)/9b.YI3m&K=k2Se#V$#(F<&lt;$/AlyYyD\rDdRu1fJ"yqr3~:(l<2'h[CF$" 
  EncryptMode="2" 
  Salt="c0140a045694223d5d6a00d7"
/>
```

**Known plaintext**: `adminHW`

---

## Discovered Users and Encrypted Passwords

### CLI Users (Telnet)

| Username | EncryptMode | Salt | Known Plaintext |
|----------|-------------|------|-----------------|
| `root` | 2 | `c0140a045694223d5d6a00d7` | `adminHW` |

### Web Users

| Username | UserLevel | PassMode | Salt | Known Plaintext |
|----------|-----------|----------|------|-----------------|
| `user` | 1 (normal) | 3 | `bb123606ad2cef706a292a94` | (user-set) |
| `administrator` | 0 (admin) | 3 | `a57f86df2c9f03a526542e69` | **UNKNOWN** |

---

## Encryption Modes

### EncryptMode="2" (CLI)
- Used for telnet/console passwords
- 24-byte salt (hex encoded)
- Encrypted content contains printable ASCII + special chars

### PassMode="3" (Web)
- Used for web interface passwords
- 24-byte salt (hex encoded)
- Longer encrypted output than EncryptMode="2"

---

## Analysis of Encryption Scheme

### Observations

1. **Not standard bcrypt**: Despite `$2` prefix resembling bcrypt, the format differs:
   - bcrypt: `$2a$10$salthere...hashhere`
   - Huawei: `$2{random_looking_content}$`

2. **Not base64**: Content includes characters outside base64 alphabet (`[`, `]`, `{`, `}`, `|`, etc.)

3. **Salt format**: 24 hex characters = 12 bytes of actual salt data

4. **Variable length output**: Encrypted passwords vary in length, suggesting possible:
   - Padding scheme
   - Encrypted (not hashed) passwords
   - Custom encoding

### Possible Algorithms

Based on Huawei's common practices in other devices:
1. **AES encryption** with salt as IV
2. **3DES encryption** 
3. **Custom XOR-based obfuscation**
4. **SHA-256 based custom hash** (seen in web interface JS)

### Web Login Authentication

From the JavaScript analysis:
```javascript
// Login cookie construction
var cookie2 = "Cookie=" + "rid=" + 
  RndSecurityFormat("" + cnt) + 
  RndSecurityFormat(Username.value + cnt) + 
  RndSecurityFormat(RndSecurityFormat(MD5(Password.value)) + cnt) + 
  ":" + "Language:" + Language + ":" + "id=-1;path=/";

// Form submission
Form.addParameter('PassWord', base64encode(Password.value));
```

**Authentication flow**:
1. Password is MD5 hashed
2. MD5 hash is SHA-256 hashed (RndSecurityFormat = SHA-256)
3. Combined with random counter (CSRF token)
4. Also sent as base64 encoded plaintext

---

## Stored Password Samples

### Root (known: adminHW)
```
Encrypted: $2}VBvU;l'`00.@><n+X,Wh3w!.>y}-+hzp"2|F^+Ye^K)/9b.YI3m&K=k2Se#V$#(F<</AlyYyD\rDdRu1fJ"yqr3~:(l<2'h[CF$
Salt: c0140a045694223d5d6a00d7
Mode: EncryptMode="2"
```

### Administrator (unknown)
```
Encrypted: $23*j$=/nF*Tt1*c4-te{(wGAEI>]*18nV-'OU$(D;Mq.L4a[F:6C1YM-j)M*IYq)48Jxa)76}5|Vi@(a'u/[+KhbdS839wHVk)rA@$
Salt: a57f86df2c9f03a526542e69
Mode: PassMode="3"
```

### PPPoE Password
```
Encrypted: $2%:<u4ab8@145Ux4E}TH)"RgOEJvT=7D\fU~$qr%%$
(No salt visible in same element)
```

---

## Decryption Approaches (NOT TESTED)

### Option 1: Known Plaintext Attack
Since we know `root`/`adminHW`:
- Compare encrypted output with salt
- Attempt to reverse engineer algorithm
- Would require binary analysis of router firmware

### Option 2: Firmware Analysis
- Extract firmware from flash
- Reverse engineer encryption library
- Find hardcoded keys or algorithm

### Option 3: Memory Dump
- Access /dev/mem or /proc if available
- Dump running process memory
- Find decrypted passwords in memory

### Option 4: Reset via CLI
If `set userpasswd` command exists:
```
set userpasswd username administrator password newpassword
```
(Not tested - could lock out access)

---

## Related Files on Router

Based on kernel boot log and config:
- `/mnt/jffs2/hw_ctree.xml` - Main configuration file (likely)
- `/var/` - Runtime files
- Flash is unlocked (`display flashlock status` returns 0)

---

## Security Assessment

### Weaknesses
1. Telnet enabled by default (unencrypted)
2. Default root password (`adminHW`) is well-known
3. Passwords appear to be encrypted (reversible) not hashed
4. TR-069 allows ISP remote access

### Mitigations
1. Change default passwords
2. Disable telnet if not needed
3. Use firewall rules to restrict access

---

## TODO

- [ ] Analyze firmware binary for encryption algorithm
- [ ] Test `set userpasswd` command syntax
- [ ] Check if passwords are decrypted in memory
- [ ] Research other HG8245H5 encryption analysis

---

## References

- Router Model: Huawei HG8245H5
- Firmware: V5R019C00S125 (V500R019C00SPC125B920)
- Web JS uses: MD5 + SHA-256 (RndSecurityFormat)
