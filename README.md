<div align="center">

<img src="./file_00000000520081f495854dd69870631c.png" width="180" alt="Winmop Logo">

# WINMOP

**Desktop Computing for Android**

*Classic Soul. Modern Core.*

![Status](https://img.shields.io/badge/ACTIVE_DEVELOPMENT-222222?style=flat-square&labelColor=111111)
![Platform](https://img.shields.io/badge/ANDROID-3DDC84?style=flat-square&labelColor=111111)
![Package](https://img.shields.io/badge/SINGLE_APK-9CA3AF?style=flat-square&labelColor=111111)

`Windows 7` · `Android` · `Linux`

[English](#english) / [فارسی](#persian)

</div>

---

<a id="english"></a>

## English

### 01 — Overview

**Winmop** is an independent desktop computing toolkit for Android, developed by **MOPS**.

It brings together a classic desktop interface, Windows application compatibility, local utilities, and a customizable workspace in a single APK.

Inspired by Windows 7, Android, and Linux, Winmop is designed to bridge the gap between mobile devices and desktop computing.

### 02 — Tool Suite

| Module | Function |
|---|---|
| **Core** | Shared services and module coordination |
| **Shell** | Desktop, taskbar, Start menu, and windows |
| **Runtime** | Windows EXE application compatibility |
| **Explorer** | File and folder management |
| **Terminal** | Local command-line workspace |
| **Control** | System and runtime configuration |
| **Monitor** | Resource usage and application activity |
| **Studio** | Themes, icons, and desktop customization |
| **Launcher** | Application library and launch profiles |
| **Settings** | Centralized user preferences |

### 03 — Desktop Experience

- Windows 7-inspired visual identity
- Aero-style glass surfaces
- Interactive taskbar and Start menu
- Movable and resizable windows
- Touch-friendly navigation
- Custom wallpapers and icon packs
- Light and dark themes
- Desktop shortcuts and session management

### 04 — Application Runtime

Winmop Runtime is designed to run compatible Windows applications within the Winmop workspace.

- EXE file detection
- Per-application launch profiles
- Display and input configuration
- Application library
- Runtime logs and diagnostics

Compatibility depends on the application, device architecture, and runtime. Not all EXE files are supported.

### 05 — Architecture

```text
┌─────────────────────────────────────┐
│          WINMOP WORKSPACE           │
├─────────────────────────────────────┤
│ Shell  ·  Explorer  ·  Studio       │
│ Control  ·  Monitor  ·  Launcher    │
├─────────────────────────────────────┤
│ Runtime  ·  Terminal  ·  Settings   │
├─────────────────────────────────────┤
│             WINMOP CORE             │
├─────────────────────────────────────┤
│           ANDROID PLATFORM          │
└─────────────────────────────────────┘
```

*Proposed architecture.*

### 06 — Design Principles

- **Modular** — Dedicated tools, one workspace.
- **Classic** — A visual identity inspired by Windows 7.
- **Mobile-first** — Desktop workflows adapted for touch.
- **Customizable** — User-controlled appearance and layout.
- **Unified** — One application package.

### 07 — Development Roadmap

- [x] Project initialization
- [x] Brand identity
- [ ] Core services
- [ ] Desktop shell
- [ ] Window manager
- [ ] File explorer
- [ ] Terminal integration
- [ ] Windows application runtime
- [ ] Resource monitor
- [ ] Theme engine
- [ ] Application launcher
- [ ] Android integration
- [ ] Compatibility testing
- [ ] Alpha APK
- [ ] Beta release
- [ ] Stable release

### 08 — Project Status

```yaml
project: Winmop
developer: MOPS
platform: Android
type: Desktop Computing Toolkit
status: Active Development
distribution: Single APK
public_release: Pending
```

The project has been created and is under active development. The modules and features listed here describe the planned scope of Winmop.

### 09 — Distribution

**Planned package:** `Winmop.apk`

Winmop is designed for single-file APK distribution. A public build is not yet available.

---

<a id="persian"></a>

## فارسی

<div dir="rtl">

### ۰۱ — معرفی

**وین‌موپ (Winmop)** یک مجموعه ابزار مستقل برای تجربه دسکتاپ روی اندروید است که توسط **MOPS** توسعه داده می‌شود.

این پروژه رابط کلاسیک ویندوز ۷، ابزارهای الهام‌گرفته از لینوکس و قابلیت‌های موبایلی اندروید را در یک محیط یکپارچه کنار هم قرار می‌دهد.

هدف وین‌موپ فراتر از اجرای فایل‌های EXE است؛ مدیریت فایل، اجرای برنامه‌های سازگار، ابزارهای محلی و شخصی‌سازی دسکتاپ نیز بخشی از این پلتفرم هستند.

### ۰۲ — مجموعه ابزارها

| ابزار | عملکرد |
|---|---|
| Core | هسته مرکزی و سرویس‌های مشترک |
| Shell | دسکتاپ، منوی استارت و مدیریت پنجره‌ها |
| Runtime | اجرای برنامه‌های EXE سازگار |
| Explorer | مدیریت فایل‌ها و پوشه‌ها |
| Terminal | محیط خط فرمان محلی |
| Control | کنترل و تنظیم محیط اجرا |
| Monitor | پایش منابع و فعالیت برنامه‌ها |
| Studio | طراحی پوسته و شخصی‌سازی دسکتاپ |
| Launcher | کتابخانه و مدیریت اجرای برنامه‌ها |
| Settings | تنظیمات یکپارچه |

### ۰۳ — قابلیت‌های برنامه‌ریزی‌شده

- دسکتاپ با الهام از ویندوز ۷
- افکت شیشه‌ای Aero
- منوی استارت و نوار وظیفه
- مدیریت چند پنجره
- اجرای برنامه‌های ویندوزی سازگار
- مدیریت فایل و پوشه
- ترمینال داخلی
- پایش حافظه و فضای ذخیره‌سازی
- پوسته‌ها و آیکون‌های اختصاصی
- کنترل لمسی و کیبورد مجازی
- نصب از طریق یک فایل APK

### ۰۴ — محیط اجرای EXE

محیط اجرای وین‌موپ برای اجرای برنامه‌های ویندوزی سازگار طراحی می‌شود.

- شناسایی فایل‌های EXE
- تنظیمات جداگانه برای هر برنامه
- مدیریت وضوح تصویر و ورودی‌ها
- کتابخانه برنامه‌ها
- گزارش اجرا و بررسی سازگاری

اجرای تمام فایل‌های EXE تضمین نمی‌شود. سازگاری به برنامه، معماری دستگاه و محیط اجرا بستگی دارد.

### ۰۵ — وضعیت توسعه

**پروژه ساخته شده و در حال توسعه فعال است.**

قابلیت‌های این سند، اهداف برنامه‌ریزی‌شده پروژه هستند. خروجی عمومی APK هنوز منتشر نشده است.

### ۰۶ — توسعه‌دهنده

**MOPS** — بنیان‌گذار و توسعه‌دهنده اصلی

</div>

---

## Project Notice

Winmop is an independent software project. It is not affiliated with or endorsed by Microsoft, Google, or the Linux Foundation.

All referenced trademarks belong to their respective owners.

---

<div align="center">

<img src="./file_00000000520081f495854dd69870631c.png" width="64" alt="Winmop">

**WINMOP**

*One APK. One Workspace.*

© 2026 MOPS

</div>
