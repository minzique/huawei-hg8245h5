# Huawei HG8245H5 Router Reverse Engineering

Research and documentation of the Huawei HG8245H5 GPON ONT (SLT Sri Lanka).

## Purpose

This repository documents findings from reverse engineering a Huawei HG8245H5 fiber router to:
1. Understand why disabling IPv6 breaks IPv4 connectivity
2. Document access methods and credentials
3. Analyze password encryption scheme
4. Map the web interface and configuration system

## ⚠️ Disclaimer

This research is for educational purposes on personally-owned equipment. Do not use these techniques on devices you don't own.

---

## Quick Access

### Telnet (CLI)
```bash
telnet 192.168.1.1
# Username: root
# Password: adminHW
# Then type: su (for superuser)
```

### Web Interface
- URL: http://192.168.1.1
- User: `user` (limited) or `administrator` (full)
- Administrator password is unknown (encrypted in config)

---

## Device Information

| Property | Value |
|----------|-------|
| Model | HG8245H5 |
| Manufacturer | Huawei Technologies Co., Ltd |
| Firmware | V5R019C00S125 |
| Kernel | Linux 3.10.53-HULK2 |
| RAM | 128 MB |
| Flash | 128 MB |
| WiFi Chip | Hi1151v210 |
| Connection | GPON Fiber |

---

## Repository Structure

```
.
├── README.md                    # This file
├── ACCESS_GUIDE.md              # How to access the router
├── SESSION_LOG.md               # Detailed exploration session
├── PASSWORD_ENCRYPTION.md       # Password encryption analysis
├── WEB_INTERFACE.md             # Web server documentation
├── CREDENTIALS_AND_SETTINGS.md  # Quick credential reference
├── config_dump.xml              # Full router configuration (~294KB)
├── kernel_boot_log.txt          # Kernel boot messages
├── wan_info.txt                 # WAN connection details
├── ipv6_disable_attempt.txt     # IPv6 disable attempts
└── .claude/
    └── IDENTITY.md              # Agent context for session continuity
```

---

## Key Findings

### 1. IPv6 Issue
- WAN configured for dual-stack (IPv4/IPv6)
- Disabling IPv6 on client breaks ALL connectivity
- Root cause likely in router's network stack or ISP configuration
- TR-069 remote management may enforce settings

### 2. Access Methods
- **Telnet**: `root` / `adminHW` (full access)
- **Web**: Limited without administrator password
- **SSH**: Disabled (port filtered)

### 3. Password Encryption
- Format: `$2{encrypted_content}$`
- Uses salt (24 hex chars)
- Modes: EncryptMode="2" (CLI), PassMode="3" (Web)
- Not standard bcrypt despite `$2` prefix
- See [PASSWORD_ENCRYPTION.md](PASSWORD_ENCRYPTION.md)

### 4. ISP Management
- TR-069 enabled (ACS: http://acs.slt.lk)
- ISP can remotely configure device
- Some settings may be locked

---

## Useful CLI Commands

```bash
# After telnet login and 'su':

display current-configuration    # Full config dump
display waninfo all              # WAN connections
display version                  # Firmware info
display sysinfo                  # CPU/memory
display tr069 info               # Remote management
display debug info dhcp6s        # DHCPv6 server
ifconfig                         # Network interfaces
```

---

## Security Notes

- Default telnet password is well-known
- Passwords encrypted (not hashed) - potentially reversible
- Web interface HTTP only (no TLS)
- Consider disabling telnet after configuration

---

## Contributing

This is personal research documentation. If you have findings about:
- The `$2` encryption algorithm
- Methods to disable IPv6 on WAN
- Administrator password recovery

Feel free to open an issue.

---

## License

This research is provided as-is for educational purposes.
