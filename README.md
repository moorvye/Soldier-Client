Soldier Client  
English | فارسی

English  
A fast, lightweight Android VPN / proxy client based on v2rayNG, powered by Xray-core and additional cores for restricted networks.

Soldier extends the base client with extra protocols, Aether tunnels, scanners, OpenVPN / AmneziaWG, local SNI Spoof tools, and config helpers.

Inspired by 2dust/v2rayNG  
Thanks to the original v2rayNG and Xray-core developers.

Independent community project — not an official 2dust product.

Features

Core (Xray)  
VLESS / VMess / Trojan / Shadowsocks / SOCKS / HTTP / WireGuard / Hysteria2 / MASQUE  
Reality, TLS, gRPC, WebSocket, HTTP Upgrade, SplitHTTP, H2  
Subscriptions, routing rules, IPv6, per-app proxy  
Updated Xray core

Extra protocols  
FlowDriver · GooseRelay · Skirk · MasterDns · Sudoku  
Standalone Psiphon (Direct / CDN)  
OpenVPN  
AmneziaWG (`.conf`)

Aether  
Aether profiles for advanced tunnels (WireGuard, MASQUE, nested modes, gool / WARP-family paths)  
Psiphon only and Tor only as alternative paths under heavy filtering  
Handshake / region options and connection flow tuned for slow or restricted networks

Scanners & tools  
Tool | Description  
---|---  
SNI Spoof (local engine) | For special SNI Spoof configs that use local listen `127.0.0.1:40443`  
Soldier Scanner | Scan IP ranges and list healthy / usable IPs  
Tunnel Scanner | Scan edges for MASQUE H2 / H3, Warp, and WireGuard  
Spoof Scanner | Helper scanner for spoof-related workflows  
DNS Resolver Scanner | Probe DNS resolvers  
Internet Diagnostics | Basic connectivity checks  
IP Lookup | Enter a domain and list the IPs behind it  
Spoof Config Converter | Convert VLESS / Trojan / VMess links into local spoof-ready configs (`127.0.0.1:40443`)  
Config Encrypt / Decrypt | Encrypt or decrypt configs for safer sharing and storage

Notes  
- Aether WARP-family modes (WireGuard / MASQUE, …) typically exit via Cloudflare; Psiphon only / Tor only are for non-Cloudflare exit paths.  
- Local SNI Spoof tools are meant for configs designed around `127.0.0.1:40443`.  
- Standalone Psiphon and Aether Psiphon are separate paths; do not mix their settings casually.

Telegram  
Official channel for updates and guides:  
https://t.me/SoldierClient

Downloads  
Releases — APK files

Build  
Open the project in Android Studio or use the Gradle Wrapper.  
Do not commit keystores or local.properties.

Support the project  
If Soldier helps you, you can support development with TON:

UQBMVlH3ckVHZR4kr81UWHhO4tjFDnaWknuY4pGaqojxhjDB

Thank you for any support ❤️

License  
GPL-3.0 (compatible with upstream)

Independent community project — not an official 2dust product.

Disclaimer  
Use only in accordance with local laws and terms of service. The user is responsible for any misuse.

---

فارسی  
کلاینت اندروید سبک و سریع مبتنی بر v2rayNG با هسته Xray و هسته‌های کمکی برای شبکه‌های محدود.

Soldier پروتکل‌های بیشتر، تونل‌های Aether، اسکنرها، OpenVPN / AmneziaWG، ابزارهای SNI Spoof محلی و کمک‌ابزارهای کانفیگ را به کلاینت پایه اضافه می‌کند.

الهام‌گرفته از 2dust/v2rayNG  
با تشکر از توسعه‌دهندگان اصلی v2rayNG و Xray-core

پروژه مستقل جامعه — محصول رسمی 2dust نیست.

قابلیت‌ها

هسته (Xray)  
VLESS / VMess / Trojan / Shadowsocks / SOCKS / HTTP / WireGuard / Hysteria2 / MASQUE  
Reality، TLS، gRPC، WebSocket، HTTP Upgrade، SplitHTTP، H2  
سابسکریپشن، مسیریابی، IPv6، پروکسی بر اساس اپ  
هسته Xray به‌روزشده

پروتکل‌های اضافه  
FlowDriver · GooseRelay · Skirk · MasterDns · Sudoku  
Psiphon مستقل (Direct / CDN)  
OpenVPN  
AmneziaWG (فایل‌های `.conf`)

Aether  
پروفایل‌های Aether برای تونل‌های پیشرفته (WireGuard، MASQUE، حالت‌های ترکیبی، مسیرهای خانواده gool / WARP)  
حالت‌های Psiphon only و Tor only برای مسیر جایگزین در فیلترینگ سخت  
گزینه‌های Handshake / ریجن و اتصال مناسب شبکه‌های کند یا محدود

اسکنرها و ابزارها  
ابزار | توضیح  
---|---  
SNI Spoof (موتور محلی) | برای کانفیگ‌های مخصوص SNI Spoof با آدرس محلی `127.0.0.1:40443`  
Soldier Scanner | اسکن رنج IP و نمایش IPهای سالم / قابل‌استفاده  
Tunnel Scanner | اسکن لبه برای MASQUE H2 / H3، Warp و WireGuard  
Spoof Scanner | اسکنر کمکی مرتبط با اسپوف  
DNS Resolver Scanner | بررسی Resolverهای DNS  
Internet Diagnostics | تست‌های پایه اتصال  
IP Lookup | دامنه را وارد کنید؛ IPهای پشت آن را نشان می‌دهد  
مبدل کانفیگ اسپوف | تبدیل لینک‌های VLESS / Trojan / VMess به کانفیگ آماده اسپوف محلی (`127.0.0.1:40443`)  
رمزنگاری / رمزگشایی کانفیگ | رمزگذاری یا رمزگشایی کانفیگ برای اشتراک و نگهداری امن‌تر

نکات  
- حالت‌های خانواده WARP در Aether (مثل WireGuard / MASQUE) معمولاً از Cloudflare خارج می‌شوند؛ برای خروجی غیر Cloudflare از Psiphon only یا Tor only استفاده کنید.  
- ابزارهای اسپوف محلی برای کانفیگ‌هایی است که روی `127.0.0.1:40443` طراحی شده‌اند.  
- Psiphon مستقل و Psiphon داخل Aether دو مسیر جدا هستند؛ تنظیماتشان را قاطی نکنید.

تلگرام  
کانال رسمی برای آپدیت و آموزش:  
https://t.me/SoldierClient

دانلود  
بخش Releases — فایل‌های APK

ساخت (Build)  
پروژه را در Android Studio باز کنید یا با Gradle Wrapper بسازید.  
فایل keystore و local.properties را commit نکنید.

حمایت مالی  
اگر Soldier برایتان مفید بوده، می‌توانید از توسعه پروژه با TON حمایت کنید:

UQBMVlH3ckVHZR4kr81UWHhO4tjFDnaWknuY4pGaqojxhjDB

از حمایت شما سپاسگزاریم ❤️

لایسنس  
GPL-3.0 (هم‌راستا با پروژه اصلی)

پروژه مستقل جامعه — محصول رسمی 2dust نیست.

سلب مسئولیت  
فقط مطابق قوانین محل زندگی و شرایط ارائه‌دهنده اینترنت استفاده کنید. مسئولیت سوءاستفاده با کاربر است.
