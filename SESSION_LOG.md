# Huawei HG8245H5 Router Exploration Session Log

**Date**: 2026-01-20
**Router**: Huawei HG8245H5 (SLT Sri Lanka)
**Firmware**: V5R019C00S125

---

## Session Summary

This document logs all exploration findings from the router reverse engineering session.

---

## 1. Access Discovery

### Working Credentials
| Access Method | Username | Password | Notes |
|--------------|----------|----------|-------|
| Telnet (port 23) | `root` | `adminHW` | Full CLI access |
| Web (limited) | `user` | (user-set) | Normal user |
| Web (admin) | `administrator` | (encrypted) | Full admin - password unknown |

### Access Levels
1. **WAP>** - Basic CLI after login
2. **SU_WAP>** - Superuser CLI (after `su` command)
3. **WAP(Dopra Linux) #** - BusyBox shell (after `shell` command) - heavily restricted

### Ports Scan Results
```
23/tcp  - telnet (OPEN)
53/tcp  - dns (OPEN)
80/tcp  - http (OPEN)
22/tcp  - ssh (FILTERED/disabled)
443/tcp - https (CLOSED)
```

---

## 2. System Information

### Hardware/Software Versions
```
Hardware Version:     150D.A
Main Software:        V5R019C00S125
Standby Software:     V5R019C00S125
U-Boot Version:       2017.07
Inner Version:        V500R019C00SPC125B920
Kernel:               Linux 3.10.53-HULK2
BusyBox:              v1.26.2
WiFi Chip:            Hi1151v210
```

### System Stats
```
CPU Used:  2%
Mem Used:  68%
```

---

## 3. Network Configuration

### WAN Connections
```
Index  Name      Enable  Service Type      Protocol    IP Mode
1      VOIP      Enable  VOIP              IPv4        DHCP
2      Internet  Enable  TR069_INTERNET    IPv4&IPv6   PPPoE(IPv4)/AutoConfigured(IPv6)
```

### PPPoE Details
- Username: `94112750058@sltbbv6`
- WAN IP: `100.91.99.213` (CGNAT)
- IPv6: `2402:d000:800f:8::12fb`

### Network Interfaces (from ifconfig)
- `br0` - LAN bridge (192.168.1.1)
- `ppp257` - PPPoE WAN (100.91.99.213 + IPv6)
- `wan1`, `wan2` - Physical WAN ports
- `vap0`, `vap1`, `vap2` - WiFi virtual APs
- `ssid0`, `ssid1`, `ssid2` - WiFi SSIDs

---

## 4. TR-069 Remote Management

```
Enable:                    true
ACS URL:                   http://acs.slt.lk
ACS Username:              acs@slt
Periodic Inform:           true (every 1800 seconds)
Connection Request User:   00259E-48575443126007A8
Connection Request Path:   6a5dfee80f340dbab8400409442ce45b
Connection Request Port:   7547
CPE OUI:                   00259E
CPE ProductClass:          HG8245H5
CPE SerialNumber:          48575443126007A8
```

**Note**: TR-069 allows ISP to remotely manage/reset router settings.

---

## 5. DHCPv6 Server Configuration

```
Server Enable:    1 (enabled)
Pool Instance:    1
Prefix:           2402:d000:8120:4bdf::/64
Min Address:      2402:d000:8120:4bdf::1
Max Address:      2402:d000:8120:4bdf::100
Preferred Life:   172800 seconds
Valid Life:       259200 seconds
DNS:              fe80::1
```

---

## 6. Password Encryption Analysis

### Encrypted Password Format
All passwords in config use `$2` prefix format:
```
$2O}VlHn-EQ=|6NGSLM7H3$iy<Py-FvNE7.n'h4&XO$
```

Structure appears to be:
- `$2` - Algorithm identifier
- Content between `$2` and final `$` - Encrypted data
- Possible base64-like encoding with special characters

### Examples from config dump:
```xml
<!-- Root CLI password -->
Password="$2}VBvU;l'`00.@><n+X,Wh3w!.>y}-+hzp"2|F^+Ye^K)/9b.YI3m&K=k2Se#V$#(F<<$/AlyYyD\rDdRu1fJ"yqr3~:(l<2'h[CF$"

<!-- Web user password -->
Password="$2q>`xH&)SfA2nm(INYt$T,x,~<fFrh$Y9NL<\NPH&K^sN<A\DD@45g$;L)y[.&Eg.V`Sbo6|^N;'EMNKNy"]tC']F'RYdMCRGiso*$"

<!-- Web administrator password -->
Password="$23*j$=/nF*Tt1*c4-te{(wGAEI>]*18nV-'OU$(D;Mq.L4a[F:6C1YM-j)M*IYq)48Jxa)76}5|Vi@(a'u/[+KhbdS839wHVk)rA@$"
```

### Salt Values
Each user has a salt stored alongside:
```xml
Salt="c0140a045694223d5d6a00d7"  <!-- root CLI -->
Salt="bb123606ad2cef706a292a94"  <!-- web user -->
Salt="a57f86df2c9f03a526542e69"  <!-- web administrator -->
```

PassMode="3" indicates the encryption mode used.

---

## 7. Available CLI Commands

### Key Display Commands
```
display current-configuration    - Full XML config dump
display waninfo all             - WAN connection summary
display pppoe client all        - PPPoE connection details
display dhcp client6 all        - DHCPv6 client info
display debug info dhcp6s       - DHCPv6 server config
display tr069 info              - TR-069 management status
display version                 - Firmware versions
display inner version           - Internal version info
display sysinfo                 - CPU/memory stats
display startup info            - Kernel boot log
display ip route                - IPv4 routing table
display ip -6 route             - IPv6 routing table
ifconfig                        - Network interfaces
```

### Configuration Commands (USE WITH CAUTION)
```
save data                       - Save config to flash
set userpasswd                  - Change user passwords
dhcp client6 detach interface   - Detach DHCPv6 client
ppp interface config            - PPP interface settings
reset                           - Factory reset (DANGEROUS)
restore manufactory             - Factory restore (DANGEROUS)
```

### Shell Access
```
shell                           - Enter BusyBox shell (restricted)
```

---

## 8. IPv6 Configuration Details

### The Problem
- WAN is configured for dual-stack (IPv4/IPv6)
- Setting: `X_HW_IPv6Enable="1"` in config
- Clients receive IPv6 via SLAAC from router
- Disabling IPv6 on Mac breaks ALL connectivity (even IPv4)

### IPv6 Flow
1. Router gets IPv6 prefix via DHCPv6-PD from ISP
2. Router advertises prefix to LAN via Router Advertisement
3. Clients auto-configure IPv6 addresses
4. Some dependency exists that breaks IPv4 when IPv6 disabled on client

### Attempted Fixes (Failed)
```
dhcp client6 detach interface Internet  - Invalid parameters
ppp interface config interface 1 ipv6cpstatus disable - Invalid parameters
```

---

## 9. Kernel Boot Analysis

Key findings from boot log:
- **Kernel**: Linux 3.10.53-HULK2
- **Architecture**: ARM
- **Filesystem**: UBI/JFFS2 on flash
- **WiFi Driver**: Hi1151 (Huawei proprietary)
- **GPON**: SD511X chip
- **VoIP**: LE964x SLIC chip

### Boot Sequence
1. U-Boot loads kernel
2. Kernel initializes hardware (USB, PCI, GPON)
3. WiFi calibration
4. Network interfaces created
5. BBSP (Broadband Service Platform) starts
6. DHCPv6/DHCPv4 servers start
7. TR-069 client connects to ACS

---

## 10. Security Observations

### Positive
- Telnet locked after 3 failed attempts (60 second lockout)
- Passwords stored encrypted (not plaintext)
- SSH disabled by default

### Concerns
- Default root password (`adminHW`) well-known
- Telnet unencrypted
- TR-069 allows remote ISP control
- Web interface has separate admin account

---

## 11. Files Saved

| File | Description |
|------|-------------|
| `README.md` | Project overview and quick reference |
| `ACCESS_GUIDE.md` | How to access the router |
| `SESSION_LOG.md` | This file |
| `PASSWORD_ENCRYPTION.md` | Analysis of $2 encryption format |
| `WEB_INTERFACE.md` | HTTP server and authentication analysis |
| `CREDENTIALS_AND_SETTINGS.md` | Quick credential reference |
| `config_dump.xml` | Full router configuration (293KB) |
| `kernel_boot_log.txt` | Kernel boot messages |
| `wan_info.txt` | WAN connection details |
| `ipv6_disable_attempt.txt` | IPv6 disable attempts log |
| `.claude/IDENTITY.md` | Agent context for session continuity |

---

## 12. Completed Tasks

- [x] Gain telnet access (root/adminHW)
- [x] Dump full configuration
- [x] Explore filesystem and system info
- [x] Analyze web interface structure
- [x] Document password encryption format
- [x] Create comprehensive documentation
- [x] Commit all changes to git (3 commits)

## 13. Pending Tasks

- [ ] Push to GitHub (blocked by network - see below)
- [ ] Research `$2` password decryption algorithm
- [ ] Find command to disable IPv6 on WAN
- [ ] Test `set userpasswd` command for admin password reset
- [ ] Analyze firmware binary for encryption keys

---

## 14. Network Issues During Session

**Observation**: IPv4 connectivity to internet broken, IPv6 works.
- `ping 8.8.8.8` - No route to host
- `curl http://ip.me` - Returns IPv6 address (works)
- GitHub unreachable (IPv4 only)

This confirms the IPv6/IPv4 dependency issue the user reported.

---

## 15. How to Push to GitHub (When Network Restored)

```bash
cd ~/developer/huawei_hg8245h5_slt

# Create private repo and push
gh repo create huawei_hg8245h5_slt --private --source=. --push \
  --description "Huawei HG8245H5 SLT router reverse engineering"

# Or manually:
git remote add origin git@github.com:minzique/huawei_hg8245h5_slt.git
git push -u origin main
```

---

## 16. Session Statistics

- **Duration**: ~2 hours
- **Commits**: 3
- **Files created**: 11
- **Config size**: 294 KB
- **Lines of documentation**: ~1500+
