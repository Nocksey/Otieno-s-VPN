# Otieno's VPN

A secure network solution that protects individual devices when accessing any public network.

## Project Overview

This project creates a VPN (Virtual Private Network) that:
- Encrypts all traffic from your device
- Works on any network (home, public Wi-Fi, mobile hotspot)
- Protects your privacy and security
- Is modifiable and customizable for future needs

## Quick Start Guide

### Prerequisites
- Linux server (Ubuntu 20.04+ or similar)
- Python 3.8+ or Go 1.16+
- Basic networking knowledge
- sudo/root access on server

## Step 1: Server Setup

### Option A: WireGuard Server (Recommended - Simplest)

1. **Install WireGuard**
```bash
sudo apt update
sudo apt install wireguard wireguard-tools
```

2. **Generate Server Keys**
```bash
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
cat privatekey  # Save this - you'll need it
cat publickey   # Share with clients
```

3. **Create Server Configuration** (`/etc/wireguard/wg0.conf`)
```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <YOUR_SERVER_PRIVATE_KEY>
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -A FORWARD -o wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -D FORWARD -o wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```

4. **Enable IP Forwarding**
```bash
sudo sysctl -w net.ipv4.ip_forward=1
# Make permanent:
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

5. **Start WireGuard**
```bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

## Step 2: Client Setup

### Generate Client Keys
```bash
umask 077
wg genkey | tee client_privatekey | wg pubkey > client_publickey
```

### Add Client to Server

Edit `/etc/wireguard/wg0.conf` and add:
```ini
[Peer]
PublicKey = <CLIENT_PUBLIC_KEY>
AllowedIPs = 10.0.0.2/32
```

Reload:
```bash
sudo wg syncconf wg0 <(wg-quick strip wg0)
```

### Client Configuration File

Create `client.conf`:
```ini
[Interface]
PrivateKey = <CLIENT_PRIVATE_KEY>
Address = 10.0.0.2/24
DNS = 8.8.8.8, 8.8.4.4

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>
Endpoint = your-server-ip:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

### Connect on Client
```bash
# On Linux
sudo wg-quick up ./client.conf

# On Windows/Mac - use WireGuard app GUI
# Import the client.conf file
```

## Step 3: Test Your VPN

### Verify Connection
```bash
# Check if connected to VPN
curl https://ipinfo.io

# Should show your server's IP, not your real IP
```

### Check Speed
```bash
iperf3 -c your-server-ip
```

## Project Structure

```
Otieno-s-VPN/
├── README.md                 # This file
├── server/
│   ├── setup.sh             # Automated server setup script
│   ├── wireguard/
│   │   └── wg0.conf.template
│   └── config/
│       └── server.yaml
├── client/
│   ├── client.conf.template
│   └── connect.sh
├── scripts/
│   ├── add_user.sh          # Add new VPN users
│   ├── remove_user.sh       # Remove VPN users
│   └── monitor.sh           # Monitor VPN status
└── docs/
    ├── INSTALLATION.md
    ├── CONFIGURATION.md
    └── TROUBLESHOOTING.md
```

## What Makes This VPN Secure?

✅ **Encryption** - All data encrypted end-to-end
✅ **No Logging** - Optional: Can configure to not store connection logs
✅ **Simple** - Fewer lines of code = fewer vulnerabilities
✅ **Open Source** - Code can be audited by anyone
✅ **Works Anywhere** - Protects on any network (public Wi-Fi, mobile, etc.)

## Future Modifications

This basic setup can be modified for:
- **Multi-user management** - Automated user/client addition
- **Web dashboard** - Manage connections via browser
- **Mobile apps** - iOS/Android client apps
- **Geographic routing** - Route traffic through specific countries
- **Advanced logging** - Track usage analytics
- **Load balancing** - Multiple servers for redundancy
- **Docker deployment** - Easy cloud hosting

## Common Commands

```bash
# Check VPN status
sudo wg show

# View server config
sudo cat /etc/wireguard/wg0.conf

# Restart VPN
sudo systemctl restart wg-quick@wg0

# Monitor real-time traffic
sudo wg show wg0 transfer
```

## Security Best Practices

1. ✓ Change default ports (not just 51820)
2. ✓ Use strong server passwords
3. ✓ Keep system updated: `sudo apt update && sudo apt upgrade`
4. ✓ Enable firewall on server
5. ✓ Regularly rotate keys
6. ✓ Monitor connection logs
7. ✓ Use HTTPS for management interfaces

## Troubleshooting

### Can't connect?
```bash
# Check if WireGuard is running
sudo systemctl status wg-quick@wg0

# View logs
sudo journalctl -u wg-quick@wg0 -n 20
```

### Slow speeds?
- Check server bandwidth
- Verify no packet loss: `ping your-server-ip`
- Try different server locations

### DNS issues?
- Edit client config, change DNS servers
- Test: `nslookup google.com`

## Resources

- [WireGuard Official](https://www.wireguard.com/)
- [WireGuard Linux Kernel Module](https://git.zx2c4.com/wireguard-linux/)
- [OpenVPN Alternative Guide](https://openvpn.net/)

## License

Open source - modify as needed for your use case

## Support

For issues or questions, open an GitHub Issue in this repository.

---

**Next Steps**: 
1. Choose a server (DigitalOcean, AWS, Linode, or your own Linux machine)
2. Follow the setup steps above
3. Create client configurations
4. Test connection
5. Deploy modifications based on your needs
