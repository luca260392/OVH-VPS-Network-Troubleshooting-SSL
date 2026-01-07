# 🛡️ Advanced Troubleshooting: SSL Deployment on Restricted OVH VPS

![Nginx](https://img.shields.io/badge/Server-Nginx-green) ![Ubuntu](https://img.shields.io/badge/OS-Ubuntu_20.04-orange) ![OVH](https://img.shields.io/badge/Provider-OVH_Cloud-blue) ![SSL](https://img.shields.io/badge/Security-Let's_Encrypt-success) ![Status](https://img.shields.io/badge/Status-Solved-brightgreen)

## 📋 Project Overview
This case study documents the resolution of a critical networking and configuration issue on an OVH Virtual Private Server (VPS). The objective was to secure a legacy WordPress site (`ceda-ristrutturare.it`) with Let's Encrypt SSL. 

The task evolved from a standard installation into a complex **network diagnostics** and **custom stack reconfiguration** challenge due to upstream firewall blocks and a non-standard server architecture.

---

## 🚧 The Challenge
Initial attempts to deploy SSL via standard procedures (`certbot --nginx`) failed immediately. The project presented three distinct layers of failure:

1.  **Total Network Isolation:** The server was unreachable via SSH (Port 22), and outbound traffic was blocked (unable to run `apt update`), despite the server running correctly internally.
2.  **Misconfigured Upstream Firewall:** The issue was not on the server level (UFW/IPTables) but on the provider's infrastructure.
3.  **Non-Standard Architecture:** The web server utilized a custom "TurboLab WebStackUp" distribution of Nginx, which broke standard automation tools that rely on default paths like `/etc/nginx/sites-enabled/`.

---

## 🛠️ Step-by-Step Resolution

### Phase 1: Diagnostics & Network Recovery
**Problem:** Connection to SSH port 22 timed out.
**Tools Used:** Nmap, OVH KVM Console.

1.  **External Scan:** An `nmap` scan revealed port 22 status as `filtered`, indicating packet dropping by an intermediate firewall, not a server-side rejection.
2.  **Emergency Access:** I bypassed the network block using the **OVH KVM Console** to access the shell directly.
3.  **Internal Verification:** verified SSH was active:
    ```bash
    systemctl status ssh
    # Active: active (running)
    ```
4.  **Outbound Test:** Attempted to update repositories, which failed with `Network is unreachable`.
    ![Network Error]
    *> Evidence of total outbound isolation.*

**✅ The Fix:** Identified and disabled the **OVH Edge Network Firewall** via the cloud control panel. This immediately restored bidirectional connectivity.

---

### Phase 2: Package Deployment & Automation
With connectivity restored, I proceeded to install the ACME client for certificate management.

```bash
apt update
apt install certbot python3-certbot-nginx -y

```

I initiated the certificate generation:

```bash
certbot --nginx

```

**Outcome:** Certificates were successfully generated at `/etc/letsencrypt/live/sitoesempio.it/`, but the **auto-installer failed** to update the Nginx configuration.

---

### Phase 3: Custom Stack Reconfiguration

**Problem:** Certbot could not find the Nginx virtual host files.
**Analysis:** I traced the Nginx configuration to understand the directory structure.

```bash
nginx -t

```

**Finding:** The server did not use the standard `/etc/nginx/` structure. Instead, it used a custom path:
📂 `/usr/local/turbolab.it/webstackup/config/nginx/`

**✅ The Fix (Manual Injection):**
I located the active configuration file `20_https_enable.conf` and used `nano` to manually inject the SSL directives, pointing Nginx to the new certificates.

**Modified Configuration (`/usr/local/turbolab.it/webstackup/config/nginx/20_https_enable.conf`):**

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;

    # ... existing configuration ...

    # 🟢 MANUALLY INJECTED SSL DIRECTIVES
    ssl_certificate /etc/letsencrypt/live/sitoesempio.it/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/sitoesempio.it/privkey.pem;
    
    # ... rest of configuration ...
}

```

---

### Phase 4: Verification & Sustainability

After editing the configuration, I validated the syntax and reloaded the service.

```bash
nginx -t                 # Syntax OK
systemctl restart nginx  # Service Reload

```

**Final Tests:**

1. **Browser Validation:** Confirmed valid certificate chain and secure connection (Padlock icon).
2. **Auto-Renewal Test:** Verified that the renewal hook works despite the custom config.
```bash
certbot renew --dry-run

```


*> Result: "Congratulations, all renewals succeeded"*

---

## 🧠 Key Takeaways

This project demonstrated that successful engineering requires more than running standard commands:

* **Infrastructure Awareness:** When local logs are clean but traffic fails, always investigate upstream protection (Edge Firewalls/Anti-DDoS).
* **Adaptability:** Standard tools (like Certbot) often fail on custom stacks. The ability to manually read `nginx -t` output and edit configuration files is essential.
* **Emergency Protocols:** Proficiency with KVM/Console access is critical when remote SSH access is severed.

---
