# SecureVPN (Los Angeles)

A one-button Windows VPN client written in Python and Tkinter. It routes your traffic through a free US server over OpenVPN, shows your current IP and city, and has a kill switch that cuts the internet if the tunnel drops so your real IP doesn't leak.

## What it does

- Click the big button to connect. It turns green once OpenVPN reports "Initialization Sequence Completed".
- Your public IP and location are shown underneath (from ipinfo.io), so you can confirm you're in LA.
- If OpenVPN dies while you're connected, the app blocks all outbound traffic with the Windows firewall and says so on screen. Click the button again to disconnect and get your internet back.
- Closing the window also disconnects and lifts the kill switch, so you never get stuck offline.

## Setup

1. Install [Python](https://www.python.org) (tick "Add to PATH") and the [OpenVPN community client](https://openvpn.net/community-downloads). The app expects it at `C:\Program Files\OpenVPN\bin\openvpn.exe`, which is the default.
2. Download a US `.ovpn` config and put it in this folder. Free options: [VPNBook](https://www.vpnbook.com/) (pick a US server) or [ProtonVPN](https://protonvpn.com/) free tier.
3. Copy `pass.example.txt` to `pass.txt`. Line 1 is the username, line 2 the password. For VPNBook the username is `vpnbook` and the password is shown on their site as an image.
4. Right-click `run.bat` and choose **Run as administrator**. Admin rights are needed for the kill switch.

`pass.txt` and `*.ovpn` are git-ignored, so your login and server config stay on your machine.

## Keeping it working

VPNBook changes its password every so often. When the app says CONNECTION FAILED, open vpnbook.com, copy the new password into line 2 of `pass.txt`, and connect again.

## Kill switch by hand

From an administrator Command Prompt.

Block all traffic (what the app does when the VPN drops):

```cmd
netsh advfirewall set allprofiles firewallpolicy blockinbound,blockoutbound
```

Restore normal internet (Windows' default policy):

```cmd
netsh advfirewall set allprofiles firewallpolicy blockinbound,allowoutbound
```

Force-stop OpenVPN:

```cmd
taskkill /F /IM openvpn.exe
```

## Files

| File | Purpose |
|---|---|
| `vpn.py` | the app |
| `run.bat` | installs `requests` and starts the app from this folder |
| `pass.example.txt` | template for `pass.txt` |
| `requirements` | Python dependencies |

## Contact

Questions or setup trouble: open an issue. I usually reply between 9 AM and 10 PM IST.
