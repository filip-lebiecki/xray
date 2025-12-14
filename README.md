# XRAY Privacy & Proxy Chaining Series

Companion repository for the YouTube series on network privacy, traffic analysis, and building secure proxy chains with XRAY-core.

## Overview

This repository contains all commands, configurations, and examples used in the video series demonstrating:
- Network traffic analysis and leak detection
- VPN vs Proxy architecture
- Deep Packet Inspection (DPI) evasion
- XRAY-core proxy setup and configuration
- ShadowSocks encrypted proxy tunnels
- Multi-hop proxy chaining

## Prerequisites

- Linux system (Ubuntu/Debian recommended)
- Root/sudo access
- Basic understanding of networking concepts
- curl, openssl, and standard network tools

## Episode 1: Traffic Leaks & ShadowSocks Basics

### Installation

#### Install XRAY-core

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

#### Install Network Analysis Tools

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y ngrep tshark tcpdump curl dnsutils

# Optional: Zeek network security monitor
# Follow instructions at: https://docs.zeek.org/en/master/install.html
```

### Part 1: Capturing HTTP vs HTTPS Traffic

#### HTTP Traffic Capture (Everything Visible)

```bash
# Start packet capture on port 80
ngrep -d any -q -W byline port 80

# In another terminal, make HTTP request
curl -4 http://example.com
```

#### HTTPS Traffic Capture (SNI Leak)

```bash
# Capture TLS handshake
tshark -i any -Y "tls.handshake.type"

# Capture encrypted traffic
ngrep -d any -q -W byline port 443

# Make HTTPS request
curl -4 https://example.com
```

**What you'll see:** Encrypted payload, but SNI field exposes the destination domain.

#### DNS Leak Detection

```bash
# Capture DNS queries on port 53/UDP
tshark -i any -f "udp port 53" -T fields -e frame.number -e dns.qry.name

# Make HTTPS request (triggers DNS lookup)
curl -4 https://example.com
```

### Part 2: VPN Testing with WireGuard

#### Sample WireGuard Configuration

Create `/etc/wireguard/wg0.conf`:

```ini
[Interface]
PrivateKey = YOUR_PRIVATE_KEY
Address = 10.0.0.2/24
DNS = 1.1.1.1

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = YOUR_SERVER_IP:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

#### Bring Up Tunnel

```bash
# Start WireGuard
wg-quick up wg0

# Check status
wg

# Verify IP assignment
ip -4 a

# Check routing
ip rule
ip route show table 51820
```

#### Test Traffic Through VPN

```bash
# Capture TLS handshake (nothing should be visible)
tshark -i eth0 -Y "tls.handshake.type"
curl -4 https://www.example.com

# Capture DNS queries (nothing should leak)
tshark -i eth0 -f "udp port 53" -T fields -e frame.number -e dns.qry.name
curl -4 https://www.example.com
```

#### Deep Packet Inspection Detection (Zeek)

```bash
# Check Zeek status
zeekctl status

# View connection logs
cd /opt/zeek/logs/current
cat conn.log | grep wire | jq
cat wireguard.log | jq
```

**What you'll see:** Zeek identifies WireGuard protocol signatures, proving VPN traffic is detectable.

### Part 3: XRAY Basic HTTP Proxy

#### Basic HTTP Proxy Configuration

Create `/usr/local/etc/xray/config.json`:

```json
{
  "inbounds": [
    {
      "port": 1080,
      "listen": "127.0.0.1",
      "protocol": "http",
      "settings": {
        "timeout": 0
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom"
    }
  ]
}
```

#### Start XRAY Service

```bash
systemctl restart xray
systemctl status xray
```

#### Test HTTP Proxy

```bash
# Capture proxy traffic
ngrep -d any -q -W byline port 1080

# Test HTTP connection through proxy
curl -4 -x http://127.0.0.1:1080 http://example.com

# Test HTTPS connection (CONNECT method)
curl -4 -x http://127.0.0.1:1080 https://example.com
```

### Part 4: Proxy Chaining

#### Remote Proxy Configuration (Cloud VM)

Same basic config on remote server `/usr/local/etc/xray/config.json`:

```json
{
  "inbounds": [
    {
      "port": 1080,
      "listen": "0.0.0.0",
      "protocol": "http",
      "settings": {
        "timeout": 0
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom"
    }
  ]
}
```

#### Local Proxy Configuration (Client)

Modify local `/usr/local/etc/xray/config.json`:

```json
{
  "inbounds": [
    {
      "port": 1080,
      "listen": "127.0.0.1",
      "protocol": "http",
      "settings": {
        "timeout": 0
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "http",
      "settings": {
        "servers": [
          {
            "address": "REMOTE_PROXY_IP",
            "port": 1080
          }
        ]
      }
    }
  ]
}
```

#### Test Proxy Chain

```bash
# Restart local proxy
systemctl restart xray

# Test without proxy (shows your IP)
curl -4 https://ifconfig.me

# Test through proxy chain (shows remote proxy IP)
curl -4 -x http://127.0.0.1:1080 https://ifconfig.me

# Capture traffic on both proxies
ngrep -d any -q -W byline port 1080  # on client
ngrep -d any -q -W byline port 443   # on remote proxy
```

### Part 5: ShadowSocks Encrypted Tunnel

#### Generate Encryption Key

```bash
# Generate 32-byte Base64 key
openssl rand -base64 32
```

#### Remote Proxy ShadowSocks Configuration

Create `/usr/local/etc/xray/config.json` on remote server:

```json
{
  "inbounds": [
    {
      "port": 8388,
      "listen": "0.0.0.0",
      "protocol": "shadowsocks",
      "settings": {
        "method": "chacha20-poly1305",
        "password": "YOUR_BASE64_KEY_HERE"
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom"
    }
  ]
}
```

#### Local Proxy ShadowSocks Configuration

Modify `/usr/local/etc/xray/config.json` on client:

```json
{
  "inbounds": [
    {
      "port": 1080,
      "listen": "127.0.0.1",
      "protocol": "http",
      "settings": {
        "timeout": 0
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "shadowsocks",
      "settings": {
        "servers": [
          {
            "address": "REMOTE_PROXY_IP",
            "port": 8388,
            "method": "chacha20-poly1305",
            "password": "YOUR_BASE64_KEY_HERE"
          }
        ]
      }
    }
  ]
}
```

#### Test ShadowSocks Tunnel

```bash
# Restart both proxies
systemctl restart xray  # on both client and remote

# Capture encrypted traffic
ngrep -d any -q -W byline port 8388

# Test connection
curl -4 -x http://127.0.0.1:1080 https://ifconfig.me
```

**What you'll see:** Fully encrypted, random-looking traffic with no protocol signatures.

## Security Notes

⚠️ **Important Security Considerations:**

- Always use strong, randomly generated passwords
- Keep XRAY and all tools updated
- Use `chacha20-poly1305` or `aes-256-gcm` encryption
- Don't expose proxy ports directly to the internet without authentication
- Review firewall rules carefully
- This is for educational purposes — understand your local laws

## Troubleshooting

### Check XRAY Logs

```bash
journalctl -u xray -f
```

### Verify XRAY is Running

```bash
systemctl status xray
```

### Test Connectivity

```bash
# Test if remote proxy is reachable
nc -zv REMOTE_PROXY_IP 8388

# Test local proxy
curl -x http://127.0.0.1:1080 http://example.com -v
```

### Permission Issues

```bash
# Ensure XRAY has proper permissions
sudo chown -R nobody:nogroup /usr/local/etc/xray/
```

## Coming Next

**Episode 2:** Advanced routing, UDP proxying, DNS configuration, fallback chains

**Episode 3:** VLESS, VISION, REALITY protocols for advanced DPI evasion

**Episode 4+:** Sing-Box, GUI tools (3X-UI, v2rayN), TOR integration

## Resources

- [XRAY-core Documentation](https://xtls.github.io/)
- [ShadowSocks Project](https://shadowsocks.org/)
- [3X-UI Panel](https://github.com/MHSanaei/3x-ui)
- [v2rayN Windows Client](https://github.com/2dust/v2rayN)

## License

MIT License - See LICENSE file for details

## Disclaimer

This repository is for educational and research purposes only. The techniques demonstrated are intended to help users understand network privacy, encryption, and censorship circumvention technologies. Users are responsible for complying with all applicable laws and regulations in their jurisdiction.

---

**Questions?** Open an issue or watch the video series for detailed explanations.
