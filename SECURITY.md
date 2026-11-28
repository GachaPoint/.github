# Security Policy

## Supported Versions

Security fixes and data-pipeline updates are provided for the latest release series only.

| Version | Supported |
| --- | --- |
| `0.3.x` | Yes |
| `< 0.3.0` | No |

## Architecture & Privacy Model

GachaPoint is designed around strict minimization of network exposure and user data:

* **No account access:** The app never asks for, stores, or transmits HoYoverse credentials, cookies, tokens, or PowerShell/URL auth keys.
* **Local-only storage:** User progress, counters, and settings remain exclusively on the device (local SQLite/Room database).
* **Read-only static sync:** Network requests are limited to fetching static JSON datasets and image assets over HTTPS from [`GachaPoint/GachaPoint-Data`](https://github.com/GachaPoint/GachaPoint-Data).
* **No tracking:** No ads, closed-source telemetry, or third-party analytics SDKs are bundled.

## Official Distribution & Verification

Official Android builds (`ru.menshovanton.gachapoint`) are published **only** through:
* [GitHub Releases](https://github.com/GachaPoint/GachaPoint/releases)
* [RuStore](https://www.rustore.ru/catalog/app/ru.menshovanton.gachapoint)

Do not install APKs from unofficial mirrors or reposted channels.

## Reporting a Vulnerability

If you discover a security issue in the Android application, data scrapers, or CI/CD workflows, **please do not disclose it in a public Issue or pull request**.

1. Go to the **Security** tab of the affected repository (`GachaPoint` or `GachaPoint-Data`).
2. Select **Advisories → Report a vulnerability** (GitHub Private Vulnerability Reporting).
3. Provide a clear description, affected version, reproduction steps, and potential impact.

Reports are reviewed by the maintainer as promptly as possible, and confirmed issues will be patched before public disclosure.