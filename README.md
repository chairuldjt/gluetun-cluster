# Gluetun VPN Proxy Cluster

Multiple HTTP & SOCKS5 proxy servers powered by Docker + Gluetun + VPN Jantit (free).

## Quick Start

```bash
# 1. Clone repo
git clone https://github.com/chairuldjt/gluetun-cluster.git
cd gluetun-cluster

# 2. Setup VPN configs
cp vpn1/config.ovpn.example vpn1/config.ovpn
cp vpn1/auth.txt.example vpn1/auth.txt
# Edit vpn1/config.ovpn with your .ovpn file from VPN Jantit
# Edit vpn1/auth.txt with your username & password
# IMPORTANT: Replace hostname in "remote" line with IP address!
#   dig +short your-server.vpnjantit.com

# 3. Start
docker compose up -d

# 4. Check logs
docker compose logs -f
```

## Proxy Ports

| Proxy | Type   | Port | Location  |
|-------|--------|------|-----------|
| VPN1  | HTTP   | 8001 | Singapore |
| VPN1  | SOCKS5 | 9001 | Singapore |
| VPN2  | HTTP   | 8002 | Japan     |
| VPN2  | SOCKS5 | 9002 | Japan     |

## Test

```bash
# HTTP Proxy
curl -s -x http://127.0.0.1:8001 https://ifconfig.me
curl -s -x http://127.0.0.1:8002 https://ifconfig.me

# SOCKS5 Proxy
curl -s --socks5-hostname 127.0.0.1:9001 https://ifconfig.me
curl -s --socks5-hostname 127.0.0.1:9002 https://ifconfig.me
```

## Add More VPNs

1. Create folder `vpn3/`
2. Add `config.ovpn` and `auth.txt`
3. Copy a service block in `docker-compose.yml`
4. Change container name, volume path, and ports
5. `docker compose up -d`

## Maintenance

VPN Jantit free accounts expire every 3-7 days.

```bash
# Update credentials
nano vpn1/auth.txt
docker restart gluetun_vpn_1

# Update .ovpn file
nano vpn1/config.ovpn
docker restart gluetun_vpn_1
```

## Requirements

- Docker & Docker Compose
- VPN Jantit account (free): https://www.vpnjantit.com
