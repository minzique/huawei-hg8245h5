# Password Encryption Analysis

Technical analysis of the proprietary password encryption scheme used in Huawei HG8245H5 GPON ONT devices.

## Format Overview

Stored passwords follow this structure:

```
$2{encrypted_content}$
```

### Components

| Component | Description |
|-----------|-------------|
| Prefix | `$2` - Fixed identifier |
| Content | Variable-length encrypted data |
| Suffix | `$` - Terminator |
| Salt | 24 hex characters (12 bytes), stored separately |
| Mode | `EncryptMode` (CLI) or `PassMode` (Web) |

## Encryption Modes

### EncryptMode="2" (CLI Passwords)

Used for telnet/console user passwords:
- 24-byte salt (hex encoded)
- Output contains printable ASCII and special characters
- Shorter output length

### PassMode="3" (Web Passwords)

Used for web interface user passwords:
- 24-byte salt (hex encoded)
- Longer encrypted output
- Different algorithm variant

## Algorithm Analysis

### What It Is NOT

1. **Not bcrypt**: Despite the `$2` prefix resembling bcrypt format (`$2a$10$...`), the structure differs significantly

2. **Not base64**: Encrypted content includes characters outside the base64 alphabet (`[`, `]`, `{`, `}`, `|`, etc.)

3. **Not simple hashing**: Variable-length output suggests encryption rather than fixed-length hash

### Probable Algorithms

Based on Huawei's documented practices in similar devices:

1. **AES-128/256** with salt as IV
2. **3DES** encryption
3. **Custom XOR-based scheme** with key derivation
4. **Proprietary Huawei algorithm**

### Evidence for Encryption (Not Hashing)

- Variable output length correlates with input length
- Salt stored alongside (typical for encryption, not password hashing)
- Known plaintext attacks theoretically possible
- Router can verify passwords (requires decryption or re-encryption)

## Web Authentication Hashing

The web login uses a different process for transmission (not storage):

```javascript
// Client-side authentication flow
step1 = MD5(password)
step2 = SHA256(step1)
step3 = SHA256(step2 + csrf_token)
cookie = SHA256(token) + SHA256(user + token) + step3
```

This is separate from how passwords are stored in the configuration.

## Potential Attack Vectors

### Known Plaintext Attack

If default credentials are known:
1. Extract encrypted password and salt
2. Analyze relationship between plaintext and ciphertext
3. Attempt to derive encryption key or algorithm

### Firmware Analysis

1. Extract filesystem from firmware update
2. Locate encryption library (likely in `/lib/` or embedded)
3. Reverse engineer algorithm from binary

### Memory Analysis

1. Access `/dev/mem` or process memory via shell
2. Locate decrypted passwords in runtime memory
3. May expose master encryption key

## Security Implications

### Weaknesses

1. **Reversible encryption**: Unlike proper password hashing (bcrypt, argon2), encrypted passwords can theoretically be decrypted
2. **Shared algorithm**: Same encryption across all devices means one break affects all
3. **Salt predictability**: Unknown if salt generation is cryptographically secure

### Mitigations (User)

1. Change default passwords immediately
2. Use strong, unique passwords
3. Restrict physical and network access to device
4. Monitor for unauthorized configuration changes

## Related Research

Similar encryption schemes have been analyzed in:
- Huawei HG8245 series (various models)
- Huawei ONT firmware across multiple generations
- Other TR-069 managed CPE devices

## References

- GPON Security Research
- Huawei CPE Security Advisories
- TR-069 Protocol Specification
