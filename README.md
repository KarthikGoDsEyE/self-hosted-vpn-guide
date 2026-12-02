[vpn-setup-guide.md](https://github.com/user-attachments/files/35740789/vpn-setup-guide.md)
# Self-Hosted L2TP/IPSec VPN Setup Guide
### Remote Access VPN on TP-Link Omada Router (ER605 / ER7206)

> **Why self-host?**  
> No monthly fees. No third-party servers. Direct, high-speed access to your own network. Full control — no data routed through an external provider.

---

## Table of Contents
1. [What You Need](#1-what-you-need)
2. [Network Overview](#2-network-overview)
3. [Step 1 — Port Forwarding on Your ISP Modem](#step-1--port-forwarding-on-your-isp-modem)
4. [Step 2 — Configure L2TP VPN on Omada Router](#step-2--configure-l2tp-vpn-on-omada-router)
5. [Step 3 — Create a VPN User](#step-3--create-a-vpn-user)
6. [Step 4 — Windows VPN Client Setup](#step-4--windows-vpn-client-setup)
7. [Step 5 — Windows Registry Fix (Required)](#step-5--windows-registry-fix-required)
8. [Step 6 — Testing the VPN](#step-6--testing-the-vpn)
9. [Troubleshooting](#troubleshooting)
10. [Benefits of Self-Hosted VPN](#benefits-of-self-hosted-vpn)

---

## 1. What You Need

| Item | Details |
|------|---------|
| ISP Modem/Router | Must support port forwarding |
| VPN Router | TP-Link Omada ER605 or ER7206 (or any Omada VPN router) |
| Public IP | Static preferred; dynamic works with DDNS |
| Windows PC (client) | Windows 10 / 11 |

> **Static vs Dynamic IP:** If your ISP provides a static public IP, use it directly. If dynamic, set up DDNS (e.g. No-IP) on your modem and use the hostname instead of the IP in Windows VPN settings.

---

## 2. Network Overview

```
[Internet] → [ISP Modem/Router] → [Omada VPN Router] → [Switch] → [Devices]
```

| Layer | Device | Role |
|-------|--------|------|
| WAN | ISP Modem/Router | Public IP, port forwarding |
| Core | Omada ER605/ER7206 | L2TP VPN server, firewall, NAT |
| LAN | Switch + Devices | Internal network clients |

---

## Step 1 — Port Forwarding on Your ISP Modem

L2TP/IPSec uses three UDP ports. Forward all three from your ISP modem to the **LAN IP of your Omada router**.

> **Find your Omada router's LAN IP:** Log into your ISP modem's DHCP client list and note the IP assigned to the Omada router. Example: `192.168.1.x`

**Where to set it:** `Application → Advanced NAT → Virtual Server` (menu varies by modem brand)

| Rule Name | Protocol | External Port | Internal IP | Internal Port |
|-----------|----------|---------------|-------------|---------------|
| IPSEC-IKE | UDP | 500 | `<OMADA-LAN-IP>` | 500 |
| IPSEC-NAT | UDP | 4500 | `<OMADA-LAN-IP>` | 4500 |
| L2TP | UDP | 1701 | `<OMADA-LAN-IP>` | 1701 |

Replace `<OMADA-LAN-IP>` with the actual LAN IP of your Omada router (e.g. `192.168.1.x`).

---

## Step 2 — Configure L2TP VPN on Omada Router

1. Log into the Omada router at its management IP (default: `192.168.0.1`)
2. Go to **VPN → L2TP → L2TP Server tab**
3. Enable the L2TP server and configure:

| Setting | Recommended Value |
|---------|-------------------|
| Status | Enabled |
| IP Pool | Create a new pool (e.g. `10.10.10.0/24`) — IPs assigned to VPN clients |
| Authentication | Local |
| Encryption | IPSec (recommended) |
| IPSec Pre-Shared Key | A strong random string (e.g. `MyStr0ng#PSK2024`) |
| Network Mode | Client-to-LAN |
| Max Connections | Set to minimum needed (e.g. 5) |

4. Click **Save**

**Global Config tab (optional):**

| Setting | Default Value |
|---------|--------------|
| L2TP Hello Interval | 60 seconds |
| PPP Hello Interval | 30 seconds |
| NetBIOS Passthrough | Disabled |

---

## Step 3 — Create a VPN User

1. Go to **VPN → L2TP → VPN Users tab**
2. Click **Add**
3. Set:

| Field | Value |
|-------|-------|
| Username | A unique name (avoid generic names like `admin`) |
| Password | Strong password (uppercase + lowercase + numbers + symbols) |
| Network Mode | Client-to-LAN |
| IP Pool | Select the pool created in Step 2 |

4. Click **Save**

---

## Step 4 — Windows VPN Client Setup

On the Windows device that will connect remotely:

1. Open **Settings → Network & Internet → VPN → Add VPN**
2. Fill in:

| Field | Value |
|-------|-------|
| VPN Provider | Windows (built-in) |
| Connection Name | Any name (e.g. `My Office VPN`) |
| Server Name or Address | Your public static IP — OR your DDNS hostname |
| VPN Type | L2TP/IPsec with pre-shared key |
| Pre-shared Key | The IPSec PSK you set in Step 2 |
| Username | The VPN username created in Step 3 |
| Password | The VPN password created in Step 3 |

3. Click **Save**

> **If your IP changes:** Only the **Server Name or Address** field in Windows needs to be updated. No changes are needed on the router.

---

## Step 5 — Windows Registry Fix (Required)

> ⚠️ **This step is mandatory.** Windows blocks L2TP/IPSec through NAT by default. Without this fix, the connection will fail with a *"security layer processing error"*.

### Fix A — PolicyAgent key

1. Press `Win + R`, type `regedit`, press Enter
2. Navigate to:
   ```
   HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PolicyAgent
   ```
3. Right-click an empty area → **New → DWORD (32-bit)**
4. Name it: `AssumeUDPEncapsulationContextOnSendRule`
5. Set value: `2`

> **Note:** This key does NOT exist by default — you must create it.

### Fix B — RasMan key

1. Navigate to:
   ```
   HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\RasMan\Parameters
   ```
2. Find `ProhibitIpSec` → double-click → set value to `0`

> **Note:** If `ProhibitIpSec` does not exist, right-click → **New → DWORD (32-bit)**, name it `ProhibitIpSec`, set value to `0`.

3. **Restart your PC** — the fix will not take effect until after a reboot.

---

## Step 6 — Testing the VPN

> ⚠️ **Important:** You **cannot** test the VPN from inside the same network. This always fails due to NAT hairpin limitations. Use a **mobile hotspot** or a completely separate internet connection.

1. Connect your test device to a **mobile hotspot**
2. Open **Settings → VPN → Click Connect** on your VPN connection
3. Enter username and password if prompted
4. If connected, open a browser and try accessing an internal resource (e.g. the router's management page)
5. On the Omada router: go to **VPN → L2TP → Tunnel List** — your active session should appear there

---

## Troubleshooting

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| Security layer processing error | Registry fix not applied | Apply Step 5 and restart PC |
| Connection timed out | Port forwarding missing or wrong IP | Re-check UDP 500/4500/1701 → Omada LAN IP |
| Wrong username or password | Credential mismatch | Re-check VPN user in Omada → VPN Users |
| Connects but no LAN access | Network Mode wrong | Set Network Mode to Client-to-LAN in user settings |
| Fails from same network | NAT hairpin not supported | Always test from external network or mobile hotspot |

---

## Benefits of Self-Hosted VPN

| Feature | Self-Hosted (L2TP/IPSec) | Third-Party VPN (NordVPN etc.) |
|---------|--------------------------|-------------------------------|
| Cost | Free (uses existing hardware) | Monthly subscription |
| Data routing | Direct to your own network | Through provider's servers |
| Speed | Full line speed | Limited by provider's servers |
| Privacy | Complete — you own the server | Dependent on provider's policy |
| Internal access | Full LAN access | Not possible |
| Dependency | None | Provider availability |

---

## Security Recommendations

- Use a strong, unique IPSec pre-shared key — change it every 6 months
- Use a strong VPN username and password — avoid generic names
- Limit max connections to the minimum required
- Periodically review active sessions under **VPN → L2TP → Tunnel List**
- If your IP is dynamic, set up DDNS to avoid manual updates

---

## References

- [TP-Link Omada ER605 Datasheet](https://www.tp-link.com/en/business-networking/vpn-router/er605/)
- [Microsoft L2TP/IPSec Registry Fix (KB926179)](https://support.microsoft.com/en-us/topic/926179)

---

*Guide written based on a real-world deployment. All organisation-specific details have been replaced with generic placeholders. Adapt values to your own network environment.*
