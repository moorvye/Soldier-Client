# Soldier Client

**[English](#english)** · **[فارسی](#فارسی)**

---

<a id="english"></a>
## English

A fast, lightweight Android VPN / proxy client based on v2rayNG, powered by Xray-core and additional cores for restricted networks.

Soldier extends the base client with extra protocols, Aether tunnels, scanners, OpenVPN / AmneziaWG, local SNI Spoof tools, and config helpers.

Inspired by [2dust/v2rayNG](https://github.com/2dust/v2rayNG)  
Thanks to the original v2rayNG and Xray-core developers.

> Independent community project — not an official 2dust product.

### Features

#### Core (Xray)
- VLESS / VMess / Trojan / Shadowsocks / SOCKS / HTTP / WireGuard / Hysteria2 / MASQUE  
- Reality, TLS, gRPC, WebSocket, HTTP Upgrade, SplitHTTP, H2  
- Subscriptions, routing rules, IPv6, per-app proxy  
- Updated Xray core  

#### Extra protocols
- FlowDriver · GooseRelay · Skirk · MasterDns · Sudoku  
- Standalone Psiphon (Direct / CDN)  
- OpenVPN  
- AmneziaWG (`.conf`)

#### Aether
- Advanced tunnels: WireGuard, MASQUE, nested modes, gool / WARP-family paths  
- Psiphon only and Tor only for heavy filtering  
- Handshake / region options and flow tuned for slow or restricted networks  

#### Scanners & tools

| Tool | Description |
|------|-------------|
| **SNI Spoof** (local engine) | For special SNI Spoof configs on `127.0.0.1:40443` |
| **Soldier Scanner** | Scan IP ranges and list healthy / usable IPs |
| **Tunnel Scanner** | Scan edges for MASQUE H2 / H3, Warp, WireGuard |
| **Spoof Scanner** | Helper scanner for spoof workflows |
| **DNS Resolver Scanner** | Probe DNS resolvers |
| **Internet Diagnostics** | Basic connectivity checks |
| **IP Lookup** | Domain → list of IPs |
| **Spoof Config Converter** | VLESS / Trojan / VMess → local spoof configs |
| **Config Encrypt / Decrypt** | Safer sharing and storage |

### Notes
- Aether WARP-family modes usually exit via Cloudflare; use Psiphon only / Tor only for non-Cloudflare exits.  
- Local SNI Spoof is for configs built around `127.0.0.1:40443`.  
- Standalone Psiphon and Aether Psiphon are separate paths.

### Telegram
Official channel: [https://t.me/SoldierClient](https://t.me/SoldierClient)

### Downloads
[Releases](../../releases) — APK files

### Build
Open in Android Studio or use the Gradle Wrapper.  
Do not commit keystores or `local.properties`.

### Support
If Soldier helps you, support development with **TON**:

`UQBMVlH3ckVHZR4kr81UWHhO4tjFDnaWknuY4pGaqojxhjDB`

Thank you ❤️

### License
GPL-3.0 (compatible with upstream)

### Disclaimer
Use only in accordance with local laws and terms of service. The user is responsible for any misuse.

---

<a id="فارسی"></a>
## فارسی

کلاینت اندروید سبک و سریع مبتنی بر v2rayNG با هسته Xray و هسته‌های کمکی برای شبکه‌های محدود.

Soldier پروتکل‌های بیشتر، تونل‌های Aether، اسکنرها، OpenVPN / AmneziaWG، ابزارهای SNI Spoof محلی و کمک‌ابزارهای کانفیگ را اضافه می‌کند.

الهام‌گرفته از [2dust/v2rayNG](https://github.com/2dust/v2rayNG)  
با تشکر از توسعه‌دهندگان اصلی v2rayNG و Xray-core

> پروژه مستقل جامعه — محصول رسمی 2dust نیست.

### قابلیت‌ها

#### هسته (Xray)
- VLESS / VMess / Trojan / Shadowsocks / SOCKS / HTTP / WireGuard / Hysteria2 / MASQUE  
- Reality، TLS، gRPC، WebSocket، HTTP Upgrade، SplitHTTP، H2  
- سابسکریپشن، مسیریابی، IPv6، پروکسی بر اساس اپ  
- هسته Xray به‌روزشده  

#### پروتکل‌های اضافه
- FlowDriver · GooseRelay · Skirk · MasterDns · Sudoku  
- Psiphon مستقل (Direct / CDN)  
- OpenVPN  
- AmneziaWG (فایل‌های `.conf`)

#### Aether
- تونل‌های پیشرفته: WireGuard، MASQUE، حالت‌های ترکیبی، مسیرهای gool / خانواده WARP  
- حالت‌های Psiphon only و Tor only برای فیلترینگ سخت  
- گزینه‌های Handshake / ریجن و اتصال مناسب شبکه‌های کند یا محدود  

#### اسکنرها و ابزارها

| ابزار | توضیح |
|------|--------|
| **SNI Spoof** (موتور محلی) | برای کانفیگ‌های اسپوف روی `127.0.0.1:40443` |
| **Soldier Scanner** | اسکن رنج IP و نمایش IPهای سالم |
| **Tunnel Scanner** | اسکن لبه برای MASQUE H2 / H3، Warp، WireGuard |
| **Spoof Scanner** | اسکنر کمکی اسپوف |
| **DNS Resolver Scanner** | بررسی Resolverهای DNS |
| **Internet Diagnostics** | تست پایه اتصال |
| **IP Lookup** | دامنه ← لیست IP |
| **مبدل کانفیگ اسپوف** | تبدیل VLESS / Trojan / VMess به کانفیگ اسپوف محلی |
| **رمزنگاری / رمزگشایی کانفیگ** | اشتراک و نگهداری امن‌تر |

### نکات
- حالت‌های خانواده WARP در Aether معمولاً از Cloudflare خارج می‌شوند؛ برای خروجی غیر Cloudflare از Psiphon only یا Tor only استفاده کنید.  
- اسپوف محلی برای کانفیگ‌های طراحی‌شده روی `127.0.0.1:40443` است.  
- Psiphon مستقل و Psiphon داخل Aether دو مسیر جدا هستند.

### تلگرام
کانال رسمی: [https://t.me/SoldierClient](https://t.me/SoldierClient)

### دانلود
[Releases](../../releases) — فایل‌های APK

### ساخت
پروژه را در Android Studio باز کنید یا با Gradle Wrapper بسازید.  
`keystore` و `local.properties` را commit نکنید.

### حمایت
اگر Soldier مفید بوده، می‌توانید با **TON** حمایت کنید:

`UQBMVlH3ckVHZR4kr81UWHhO4tjFDnaWknuY4pGaqojxhjDB`

سپاسگزاریم ❤️

### لایسنس
GPL-3.0 (هم‌راستا با پروژه اصلی)

### سلب مسئولیت
فقط مطابق قوانین محل زندگی و شرایط سرویس استفاده کنید. مسئولیت سوءاستفاده با کاربر است.
