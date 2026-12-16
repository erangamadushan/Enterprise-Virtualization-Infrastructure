# CGNAT Bypass for TSplus (Web + `.exe`) via AWS EC2 & `frp`

When hosting Proxmox / TSplus behind an ISP using CGNAT (no router port forwarding), inbound connections are blocked. Running **Fast Reverse Proxy (`frp`)** over a public-IP cloud relay lets end users connect to both **TSplus Web (`80`/`443`)** and **TSplus Remote / Windows Client Generator `.exe` (`3389`)** with **no VPN software installed on client PCs**.

## Architecture

```
Client PC (Browser or TSplus .exe)
        │
        ▼
  No-IP DDNS (<your-host>.ddns.net)
        │
        ▼
  AWS EC2 Ubuntu Relay (<AWS_PUBLIC_IP>)
   └─ frps (bindPort: 7000, exposes: 80, 443, 3389)
        ▲
        │  Outbound TCP :7000
        │
  Windows Server (Proxmox VM)
   └─ frpc.exe (SYSTEM Scheduled Task at startup)
        │
        ▼
  Localhost TSplus (127.0.0.1:80, 443, 3389)
```

---

## 1. Relay Server Setup (Ubuntu on AWS EC2)

### Security Group Inbound Rules
Allow TCP from `0.0.0.0/0` (restrict `22` to admin IP when possible):
- `22` — SSH
- `80` — TSplus Web (HTTP)
- `443` — TSplus Web (HTTPS)
- `3389` — TSplus Remote / `.exe` (RDP)
- `7000` — `frps` control tunnel

### Install & Configure `frps`
```bash
VER=0.72.1
cd /tmp
curl -fsSLO "https://github.com/fatedier/frp/releases/download/v${VER}/frp_${VER}_linux_amd64.tar.gz"
tar -xzf "frp_${VER}_linux_amd64.tar.gz"
sudo install -m 0755 "frp_${VER}_linux_amd64/frps" /usr/local/bin/frps
sudo mkdir -p /etc/frp
```

`/etc/frp/frps.toml`:
```toml
bindPort = 7000
auth.method = "token"
auth.token = "<STRONG_RANDOM_TOKEN>"
allowPorts = [
  { single = 80 },
  { single = 443 },
  { single = 3389 },
]
```

`/etc/systemd/system/frps.service`:
```ini
[Unit]
Description=FRP Server (tsplus-relay)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/frps -c /etc/frp/frps.toml
Restart=always
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

Enable and verify:
```bash
sudo chmod 600 /etc/frp/frps.toml
sudo frps verify -c /etc/frp/frps.toml
sudo systemctl daemon-reload
sudo systemctl enable --now frps
sudo ss -tlnp | grep 7000
```

---

## 2. Windows Server Client Setup (`frpc.exe`)

Run in **PowerShell as Administrator** on the TSplus Windows Server:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
New-Item -ItemType Directory -Force -Path C:\frp | Out-Null
Invoke-WebRequest -UseBasicParsing "https://github.com/fatedier/frp/releases/download/v0.72.1/frp_0.72.1_windows_amd64.zip" -OutFile C:\frp\frp.zip
Expand-Archive C:\frp\frp.zip -DestinationPath C:\frp\tmp -Force
Copy-Item C:\frp\tmp\frp_0.72.1_windows_amd64\frpc.exe C:\frp\frpc.exe -Force
Remove-Item C:\frp\frp.zip, C:\frp\tmp -Recurse -Force

$toml = @"
serverAddr = "<AWS_PUBLIC_IP>"
serverPort = 7000
auth.method = "token"
auth.token = "<STRONG_RANDOM_TOKEN>"
log.to = "C:/frp/frpc.log"
log.maxDays = 3

[[proxies]]
name = "tsplus-rdp"
type = "tcp"
localIP = "127.0.0.1"
localPort = 3389
remotePort = 3389

[[proxies]]
name = "tsplus-http"
type = "tcp"
localIP = "127.0.0.1"
localPort = 80
remotePort = 80

[[proxies]]
name = "tsplus-https"
type = "tcp"
localIP = "127.0.0.1"
localPort = 443
remotePort = 443
"@
[IO.File]::WriteAllText("C:\frp\frpc.toml", $toml, (New-Object Text.UTF8Encoding $false))

$action = New-ScheduledTaskAction -Execute "C:\frp\frpc.exe" -Argument "-c C:\frp\frpc.toml" -WorkingDirectory "C:\frp"
$trigger = New-ScheduledTaskTrigger -AtStartup
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1) -ExecutionTimeLimit ([TimeSpan]::Zero)
Register-ScheduledTask -TaskName "frpc-tsplus-relay" -Action $action -Trigger $trigger -Settings $settings -User "SYSTEM" -RunLevel Highest -Force | Out-Null
Start-ScheduledTask -TaskName "frpc-tsplus-relay"
```

---

## 3. No-IP DDNS & Client Notes

- Point your **No-IP** hostname (`<your-host>.ddns.net`) to `<AWS_PUBLIC_IP>` (allocate an **Elastic IP** in EC2 if you want the IP to persist across instance Stop/Start).
- Disable **No-IP DUC** on the Windows Server behind CGNAT so it does not overwrite the DNS record with the ISP WAN IP or a virtual VPN IP.
- Because `frpc` forwards locally from `127.0.0.1`, ensure `127.0.0.1` is whitelisted in any TSplus brute-force protection.
