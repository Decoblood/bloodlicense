<div align="center">

# BloodLicense

**Licensing and secure delivery for Minecraft plugins**

![Platform](https://img.shields.io/badge/Platform-e0142f?style=flat-square) ![2026](https://img.shields.io/badge/2026-2a2b31?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-18181c?style=flat-square) ![Fastify](https://img.shields.io/badge/Fastify-18181c?style=flat-square) ![Prisma](https://img.shields.io/badge/Prisma-18181c?style=flat-square) ![React](https://img.shields.io/badge/React-18181c?style=flat-square) ![TanStack Query](https://img.shields.io/badge/TanStack%20Query-18181c?style=flat-square)

</div>

> [!NOTE]
> This is a **showcase repository**. The source code is private; this page describes what the project does and how it is built, with real screenshots.

## About

BloodLicense has three parts built around one goal: making plugin theft hard. The Fastify backend encrypts uploaded JARs with AES-256-GCM, keeps licence keys only as hashes and records every sensitive action in an audit log. The React dashboard lets developers manage plugins, keys, servers, API keys and statistics in Persian or English. On the game server, a small Paper plugin asks the API whether the licence is valid, downloads the encrypted build, verifies it and loads it through a custom class loader without writing it to disk.

## Highlights

- If a sign-in token is stolen and reused, every session descended from it is revoked.
- Stored builds use envelope encryption with versioned keys, so keys can be rotated.
- The plugin runs from memory through a custom class loader, after its integrity is checked.
- Layered server security: security headers, rate limiting, CORS, hardened cookies and a typed audit log.

## How it is built

- Backend split into routes, services, crypto, storage and middleware, with Zod validation at every boundary.
- The Prisma schema covers developers, plugins, versions, licences, servers, API keys, sessions and security events.
- Java loader split into licence client, cache, update manager, integrity verifier and class loader.

## By the numbers

| | |
|---|---|
| **115** | backend tests |
| **7.9k** | lines of TypeScript |
| **3** | parts: API, dashboard, loader |

## Stack

`TypeScript` · `Fastify` · `Prisma` · `React` · `TanStack Query` · `Zod` · `Argon2` · `Vitest` · `Java 21` · `Paper API`

<details>
<summary><b>فارسی</b></summary>

<div dir="rtl">

### BloodLicense

**سیستم لایسنس و تحویل امن پلاگین‌های ماینکرفت**

BloodLicense سه بخش دارد که همه با یک هدف طراحی شده‌اند: سخت کردن دزدی پلاگین. بک‌اند (Fastify) فایل‌های آپلودشده را با AES-256-GCM رمز می‌کند، از کلیدهای لایسنس فقط هش نگه می‌دارد و هر کار حساسی را در لاگ ثبت می‌کند. داشبورد React به توسعه‌دهنده اجازه می‌دهد پلاگین‌ها، لایسنس‌ها، سرورها، کلیدهای API و آمار را به فارسی یا انگلیسی مدیریت کند. روی سرور بازی هم یک پلاگین کوچک Paper از API می‌پرسد که لایسنس معتبر است یا نه، نسخهٔ رمزشده را دانلود می‌کند، سالم بودنش را بررسی می‌کند و بدون نوشتن روی دیسک اجرایش می‌کند.

- اگر یک توکن ورود دزدیده و دوباره استفاده شود، همهٔ نشست‌های مرتبط با آن باطل می‌شوند.
- فایل‌های ذخیره‌شده دو لایه رمز دارند و کلیدها نسخه‌بندی می‌شوند تا بشود عوضشان کرد.
- پلاگین با یک class loader اختصاصی مستقیم از حافظه اجرا می‌شود و قبلش سالم بودن فایل بررسی می‌شود.
- امنیت چندلایه در سرور: هدرهای امنیتی، محدودیت تعداد درخواست، CORS، کوکی‌های امن و لاگ کامل رویدادها.

</div>
</details>

---

Made by [Amirabbas Mehdipour (Decoblood)](https://github.com/Decoblood) · Telegram [@decoblood](https://t.me/decoblood)
