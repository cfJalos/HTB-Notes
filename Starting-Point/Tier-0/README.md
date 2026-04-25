# HTB Starting Point — Tier 0 Complete
### Personal Lab Notes | April 2026

---

## Meow — Telnet / Default Credentials

| | |
|---|---|
| **Port** | 23 (Telnet) |
| **Vuln Class** | Unauthenticated / Default Credentials |
| **How** | Connected via telnet, logged in as root with no password |
| **MITRE** | T1078.001 — Default Accounts |
| **Real World** | Legacy network devices (routers, switches, IoT) still running telnet |
| **Defender sees** | Cleartext telnet session, root login from external IP |

---

## Fawn — FTP Anonymous Access

| | |
|---|---|
| **Port** | 21 (FTP) |
| **Vuln Class** | Anonymous FTP access |
| **How** | Connected with `anonymous` login, downloaded flag |
| **MITRE** | T1083 — File & Directory Discovery, T1005 — Data from Local System |
| **Real World** | Misconfigured FTP servers exposing sensitive files |
| **Defender sees** | Anonymous FTP login, file download from external IP |

---

## Dancing — SMB Null Session

| | |
|---|---|
| **Port** | 445 (SMB) |
| **Vuln Class** | SMB null session / open share |
| **How** | Connected without credentials, browsed shares, grabbed flag |
| **MITRE** | T1135 — Network Share Discovery, T1039 — Data from Network Shared Drive |
| **Real World** | Misconfigured Windows file shares on internal networks |
| **Defender sees** | Null session SMB connection, unauthenticated share enumeration |

---

## Redeemer — Unauthenticated Redis

| | |
|---|---|
| **Port** | 6379 (Redis) |
| **Vuln Class** | Unauthenticated database access |
| **How** | Connected with `redis-cli`, dumped keys |
| **MITRE** | T1190 — Exploit Public Facing Application, T1213 — Data from Information Repositories |
| **Real World** | Redis exposed to internet with no auth — extremely common finding |
| **Defender sees** | External IP querying Redis directly, no auth events |

---

## Explosion — RDP Default Credentials

| | |
|---|---|
| **Port** | 3389 (RDP) |
| **Vuln Class** | Default/weak credentials on RDP |
| **How** | Connected via xfreerdp with default credentials |
| **MITRE** | T1078.001 — Default Accounts, T1021.001 — Remote Desktop Protocol |
| **Real World** | Exposed RDP is one of the most targeted services on the internet |
| **Defender sees** | RDP login from external IP, failed attempts before success |

---

## Preignition — Web Dir Enumeration + Default Creds

| | |
|---|---|
| **Port** | 80 (HTTP / nginx) |
| **Vuln Class** | Hidden admin panel + default credentials |
| **How** | Gobuster found `/admin.php`, logged in with `admin/admin` |
| **MITRE** | T1083 — File & Directory Discovery, T1078.001 — Default Accounts |
| **Real World** | Exposed CMS admin panels with unchanged default creds |
| **Defender sees** | Rapid 404s then 200 hit on admin page, login from external IP |
| **Tools** | `gobuster dir -u http://$IP -w /usr/share/wordlists/dirb/common.txt -x php -o web/gobuster.txt` |

---

## Mongod — Unauthenticated MongoDB

| | |
|---|---|
| **Port** | 27017 (MongoDB) |
| **Vuln Class** | Unauthenticated database access |
| **How** | Connected with legacy `mongo` shell, queried `sensitive_information.flag` |
| **MITRE** | T1190 — Exploit Public Facing Application, T1213 — Data from Information Repositories |
| **Real World** | MongoDB with no auth exposed to internet — caused major breaches |
| **Defender sees** | External connection to 27017, unauthenticated DB queries |
| **Tools** | MongoDB 3.6 legacy binary — version matching matters |

**Key Commands:**
```bash
# Download legacy mongo shell
wget http://downloads.mongodb.org/linux/mongodb-linux-x86_64-3.6.23.tgz
tar -xzf mongodb-linux-x86_64-3.6.23.tgz
cd mongodb-linux-x86_64-3.6.23/bin

# Connect
./mongo --host $IP --port 27017

# Enumerate
show dbs
use sensitive_information
show collections
db.flag.find()
```

---

## Synced — Anonymous Rsync Access

| | |
|---|---|
| **Port** | 873 (rsync) |
| **Vuln Class** | Unauthenticated rsync share |
| **How** | Listed shares, downloaded everything with `rsync -av` |
| **MITRE** | T1083 — File & Directory Discovery, T1048 — Exfiltration Over Alternative Protocol |
| **Real World** | Exposed backup/deployment rsync shares leaking configs, keys, dumps |
| **Defender sees** | Anonymous rsync connection, bulk file transfer from external IP |

**Key Commands:**
```bash
# List available shares
rsync --list-only rsync://$IP/

# List contents of a share
rsync --list-only rsync://$IP/public

# Download everything
rsync -av rsync://$IP/public ./loot
```

---

## Tier 0 — Key Takeaways

1. **Default credentials are everywhere** — always try them first
2. **Authentication is optional on many services by default** — MongoDB, Redis, rsync, FTP anonymous
3. **Port = service = attack surface** — know your common ports cold
4. **Enumeration before exploitation** — every time, no exceptions
5. **Old software versions matter** — they hint at misconfigs and compatibility issues

---

## Common Ports Reference

| Port | Service | Common Issue |
|------|---------|--------------|
| 21 | FTP | Anonymous access |
| 23 | Telnet | No encryption, default creds |
| 80/443 | HTTP/HTTPS | Dir busting, default creds, web vulns |
| 445 | SMB | Null sessions, weak creds |
| 873 | Rsync | Anonymous access |
| 3389 | RDP | Default/weak creds, brute force |
| 6379 | Redis | No auth by default |
| 27017 | MongoDB | No auth by default |

---

## Recon Methodology Checklist

```
[ ] Export IP variable: export IP=<target>
[ ] Create lab directory structure
[ ] Full port scan: nmap -p- --min-rate 5000 -oA nmap/full-ports $IP
[ ] Service scan: nmap -sV -sC -p <ports> -oA nmap/tcp $IP
[ ] Identify services and versions
[ ] Check for default credentials
[ ] Check for unauthenticated access
[ ] Enumerate web directories if HTTP is open
[ ] Save all output to appropriate directories
```
