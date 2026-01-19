# Huawei HG8245H5 - SLT Sri Lanka Router

## Access Credentials

### Telnet Access (WORKING)
- **Username**: `root`
- **Password**: `adminHW`
- After login, type `su` to get superuser shell (SU_WAP>)

### Web Interface Users
| Username | Level | Notes |
|----------|-------|-------|
| `user` | 1 (normal) | Your current login |
| `administrator` | 0 (admin) | Full access - password encrypted in config |

### PPPoE Credentials (Internet)
- **Username**: `94112750058@sltbbv6`
- **Password**: Encrypted in config

## IPv6 Configuration (THE PROBLEM)

From the config dump:
```xml
X_HW_IPv4Enable="1" 
X_HW_IPv6Enable="1"   <!-- IPv6 is ENABLED on WAN -->
```

The WAN connection `1_TR069_INTERNET_R_VID_20` has **both IPv4 and IPv6 enabled**.

### To Disable IPv6 via Telnet

1. Connect: `telnet 192.168.1.1`
2. Login: `root` / `adminHW`
3. Elevate: `su`
4. Commands to try:
   - `display waninfo all` - see current WAN config
   - `display current-configuration` - full config dump
   
**Note**: Changing WAN settings may require ISP-level access or TR-069 will reset it.

## Router Info
- Model: HG8245H5
- Firmware: V5R019C00S125
- WAN IP: 100.91.99.213 (CGNAT)
- Config Mode: SLT (ISP managed)
- TR-069 ACS: http://acs.slt.lk

## Files in this folder
- `config_dump.xml` - Full router configuration dump
- `CREDENTIALS_AND_SETTINGS.md` - This file
