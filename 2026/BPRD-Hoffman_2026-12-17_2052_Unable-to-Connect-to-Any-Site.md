---
Date and Time: 2026-12-17 - 20:52 (UTC+07:00)
Affected Machine: BPRD-Hoffman
Symptoms: Unable to connect to any websites/services.
Status: Closed
---

# System Specifications

```bash
bbearington@BPRD-Hoffman
------------------------
OS: Fedora Linux 45 (Workstation Edition) x86_64
Host: 83JY (Yoga Slim 7 14AKP10)
Kernel: Linux 7.3.8-300.fc45.x86_64
Uptime: 1 day, 12 hours, 14 mins
Packages: 63 (flatpak), 3303 (rpm)
Shell: fish 4.9.3
Desktop Environment: GNOME 51.2
Window Manager: Mutter (Wayland)
Terminal: Ptyxis 50.1
CPU: AMD Ryzen AI 7 350 (16) @ 2.00 GHz
GPU: AMD Radeon 860M Graphics [Integrated]
Memory: 15.37 GiB / 27.18 GiB (57%)
Swap: 1.71 GiB / 8.00 GiB (21%)
Disk (/): 239.50 GiB / 443.31 GiB (54%) - ext4
Disk (/mnt/bprd): 165.80 GiB / 250.00 GiB (66%) - btrfs
Local IP (wlp192s0): 192.168.1.191/24
Locale: en_GB.UTF-8
```

# Problem Description

I was connecting to Discord VC on `BPRD-Hoffman`. But unable to connect, I didn't hear Discord "Connected" sound. Then I thought Discord went down.

I went to work on my University assignment, but I couldn't connect to `ecosia.org`, so then I tried `github.com` too, same result.

Then I tried to `ping google.com` got no result. I tried to `ping 1.1.1.1` which I got reply. Even `resolvectl query google.com` got me no result.

I knew this is DNS related issue, since it affect domain ping query, not IP ping query.

# Possible Root Cause

My system uses AdGuard DNS over TLS (DoT) for DNS resolution.

```bash
> resolvectl status
Global
         Protocols: LLMNR=resolve -mDNS +DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub
Current DNS Server: 94.140.14.14#dns.adguard-dns.com
       DNS Servers: 94.140.14.14#dns.adguard-dns.com 94.140.15.15#dns.adguard-dns.com
```

Interestingly, my phone was able to connect to the same Wi-Fi network, but it uses Cloudflare DNS over HTTPS (DoH) through [Rethink DNS mobile app](https://rethinkdns.com/).

When writing this report, I checked AdGuard DNS status page, and AdGuard confirms their Singapore DNS servers are having issues. For context, my geographical location is Indonesia.

![AdGuard DNS Status Page, showing DNS resolution issues in Singapore location.](Image/BPRD-Hoffman_2026-12-17_2052_Unable-to-Connect-to-Any-Site-1.png)

Checking the time—13:42 UTC—it does more-less correlate with the time I started having issues (which is in Western Indonesia Time/UTC+07:00, is 20:42).

# Remediation

Realizing the problem with single DNS architecture, I decided to add Cloudflare DoT to the Global Setting.

Fedora Linux 45 Workstation uses `systemd-resolved` for DNS resolving, and there's a [guide](https://wiki.archlinux.org/title/Systemd-resolved#DNS_over_TLS) on how to add DoT System Wide in `systemd-resolved`-based system.

For me, it means adding `1.1.1.1#one.one.one.one 1.0.0.1#one.one.one.one` to the existing entry which is located in `/etc/systemd/resolved.conf.d/dns_over_tls.conf`.

```bash
[Resolve]
DNS=94.140.14.14#dns.adguard-dns.com 94.140.15.15#dns.adguard-dns.com 1.1.1.1#one.one.one.one 1.0.0.1#one.one.one.one
DNSOverTLS=true
```

After that, restart systemd-resolved by using `sudo systemctl restart systemd-resolved` and confirm if Cloudflare DoT is in place by running `resolvectl status`. I can confirm it was added.

```bash
> resolvectl status
Global
         Protocols: LLMNR=resolve -mDNS +DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub
Current DNS Server: 1.1.1.1#one.one.one.one
       DNS Servers: 94.140.14.14#dns.adguard-dns.com 94.140.15.15#dns.adguard-dns.com 1.1.1.1#one.one.one.one 1.0.0.1#one.one.one.one
```

You can see that the DNS Server automatically switched to Cloudflare's, that's because `systemd-resolved` can't connect to the AdGuard one.

A final test is by `ping google.com` which I got a reply and testing services that failed earlier. **It works.**

# What I Learned?

DNS Servers are servers, and server can and will go wrong. As I learned from this, it's important to have a redundancy. In this case, I have AdGuard DNS + Cloudflare DNS, both running as DoT.

The catch is that the adblocking capability offered by AdGuard DNS may or not work. The better long term solution for blocking unwanted traffic are to use:

- AdGuard Home DNS server running as Localhost on `127.0.0.1` & `::1`
- or to use [Safing Portmaster](https://safing.io/), which is easier to configure.
