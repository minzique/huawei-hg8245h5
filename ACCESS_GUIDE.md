# Huawei HG8245H5 SLT Router - Complete Access Guide

## Quick Reference

### Working Credentials
| Method | Username | Password | Access Level |
|--------|----------|----------|--------------|
| **Telnet** | `root` | `adminHW` | Full CLI access |
| **Web (normal)** | `user` | (your password) | Limited settings |
| **Web (admin)** | `administrator` | Unknown (encrypted) | Full web access |

### Quick Connect
```bash
telnet 192.168.1.1
# Login: root
# Password: adminHW
# Then type: su
# You now have SU_WAP> superuser prompt
# Type: shell   # for BusyBox Linux shell
```

---

## How We Got Access

### The Problem
- WiFi only works with IPv6 enabled on Mac
- Disabling IPv6 (`networksetup -setv6off Wi-Fi` or `Link-Local Only`) breaks ALL connectivity
- Need router-level access to change WAN from IPv4/IPv6 to IPv4-only
- Web interface only shows `user` login with limited access

### Discovery Process

#### Step 1: Initial Reconnaissance
```bash
# Checked open ports
nmap -p 1-1000 192.168.1.1

# Results:
# 23/tcp - telnet (open)
# 53/tcp - dns (open)  
# 80/tcp - http (open)
# 22/tcp - ssh (FILTERED - not available)
```

#### Step 2: Web Interface Analysis
```bash
curl -s "http://192.168.1.1/" | grep -i "var "

# Found:
# var CfgMode ='SLT';           # ISP-managed config
# var UserNameNormal = 'user';
# var UserNameAdmin = 'administrator';
# var LockTime = '60';          # 60 second lockout after failed attempts
```

#### Step 3: Telnet Credential Discovery
Tried common Huawei ONT credentials via telnet:

| Username | Password | Result |
|----------|----------|--------|
| telecomadmin | admintelecom | FAILED |
| admin | slt@admin | FAILED |
| root | admin | FAILED |
| **root** | **adminHW** | **SUCCESS** |

#### Step 4: Successful Login
```bash
expect -c '
spawn telnet 192.168.1.1
expect "Login:"
send "root\r"
expect "Password:"
send "adminHW\r"
expect "WAP>"
send "su\r"
expect "SU_WAP>"
'

# Output:
# Welcome Visiting Huawei Home Gateway
# Copyright by Huawei Technologies Co., Ltd.
# Login:root
# Password:
# Password is default value, please modify it!
# WAP>su
# success!
# SU_WAP>
```

#### Step 5: Configuration Dump
```bash
# From SU_WAP> prompt:
display current-configuration

# Dumps entire router config as XML including:
# - All user credentials (encrypted)
# - PPPoE settings
# - IPv6 configuration
# - WLAN settings
# - TR-069 management server info
```

---

## Available CLI Commands (Partial List)

After `su` to get SU_WAP> prompt:

### Display Commands
```
display current-configuration    # Full config dump
display waninfo all             # WAN connection details
display wlan config             # WiFi settings
display ip route                # Routing table
display ip -6 route             # IPv6 routing
display sysinfo                 # System information
display version                 # Firmware version
```

### Configuration Commands
```
set userpasswd                  # Change passwords
set ssid                        # Change WiFi SSID
set wifi radio                  # WiFi radio settings
save data                       # Save configuration
reset                           # Factory reset (CAREFUL!)
```

---

## Key Findings from Config Dump

### WAN Connection (Internet)
```xml
<WANPPPConnectionInstance 
  Name="HSI"
  Username="94112750058@sltbbv6"
  X_HW_IPv4Enable="1"
  X_HW_IPv6Enable="1"           <!-- THIS IS THE PROBLEM -->
  X_HW_SERVICELIST="TR069_INTERNET"
  X_HW_VLAN="20"
  X_HW_BindPhyPortInfo="LAN1,LAN2,LAN3,SSID1"
/>
```

### Web Users (Encrypted Passwords)
```xml
<X_HW_WebUserInfo>
  <Instance UserName="user" UserLevel="1" />
  <Instance UserName="administrator" UserLevel="0" />
</X_HW_WebUserInfo>
```

### TR-069 Remote Management
```xml
<ManagementServer 
  EnableCWMP="0"                <!-- Currently disabled -->
  URL="http://acs.slt.lk"
  Username="acs@slt"
/>
```

---

## IPv6 Configuration Details

### Current IPv6 Status
From `display debug info dhcp6s`:
```
Server Enable   : 1
Pool Instance ID: 1
Prefix          : 2402:d000:8120:4bdf::/64
MinAddress      : 2402:d000:8120:4bdf::1
MaxAddress      : 2402:d000:8120:4bdf::100
DNS             : fe80::1
```

From `display dhcp client6 all`:
```
Interface: Internet
IP: 2402:d000:800f:8::12fb  (WAN IPv6 from ISP)
```

### Network Interfaces (from `ifconfig`)
- `ppp257` - PPPoE WAN interface with IPv4 (100.91.99.213) and IPv6 (2402:d000:800f:8::12fb)
- `br0` - LAN bridge (192.168.1.1) with link-local IPv6
- `wan1`, `wan2` - Physical WAN ports

## Next Steps to Disable IPv6

### Option 1: Via Telnet CLI (ATTEMPTED)
Commands tried but need correct syntax:
```
dhcp client6 detach interface Internet    # ERROR: Invalid parameters
ppp interface config interface 1 ipv6cpstatus disable  # ERROR
```

The interface name for DHCPv6 detach might need to be `ppp257` or an index number.

### Option 2: Via Web as Administrator
If we can crack/reset the `administrator` password, full web access should allow changing WAN IPv6 settings.

### Option 3: Contact SLT
Request them to:
1. Disable IPv6 on the WAN connection
2. Or provide administrator web credentials
3. Or change the WAN service type from IPv4/IPv6 to IPv4-only

### Option 4: Secondary Router (RECOMMENDED)
Place your own router behind the Huawei ONT:
1. Connect your router's WAN to Huawei LAN port
2. Disable IPv6 on YOUR router
3. All your devices connect to your router, not the Huawei

---

## Important Notes

1. **Telnet lockout**: After 3 failed attempts, locked for 60+ seconds
2. **TR-069**: ISP can remotely manage/reset router settings
3. **Config changes**: May be overwritten by TR-069 if enabled
4. **Passwords**: Stored with `$2` prefix = encrypted, not plaintext

---

## Files in This Folder
- `ACCESS_GUIDE.md` - This file (complete process documentation)
- `CREDENTIALS_AND_SETTINGS.md` - Quick reference for credentials
- `config_dump.xml` - Full router configuration export
