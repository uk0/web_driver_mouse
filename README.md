### Web Mouse Driver

Browser-based mouse driver via WebHID. No software installation required.

**Demo: https://mouse.wwwneo.com**

#### Supported Devices

| Brand | Device | Features |
|-------|--------|----------|
| Logitech | PRO X SUPERLIGHT | DPI, Polling Rate, Battery |
| Razer | Viper V3 Pro | DPI (X/Y), Polling Rate (up to 8000Hz), Battery, Rotation |

#### Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome / Edge / Chromium | Desktop WebHID requires version 89 or later. Device access also depends on the OS, browser security checks, and the exposed HID interfaces. |
| Firefox / Safari | No native WebHID support. |

**Razer on Windows:** Chromium 153 and later may block the control interface used
by affected Razer mice. OpenMouse reported the following same-device comparison;
these are reference results, not a compatibility guarantee for every mouse:

| Chromium version | Reported result |
|------------------|-----------------|
| 152.0.7977.83 | Razer control access worked in the published test. |
| 153.0.8010.37 | Razer control access failed after protected-collection filtering was fixed. |

See the [OpenMouse investigation](https://openmouse.app/blog/razer-windows-chrome-153).
Older builds relied on a security defect and are not recommended for daily use.
The WebHID minimum version above does not guarantee Razer compatibility on newer
browsers; switching to another Chromium-based browser is not a verified fix.

**Feature report errors:** Razer uses a 90-byte payload on report ID `0`.
`Feature report buffer too long (91 > 5)` means the browser counted the report ID
and rejected 91 bytes against a 5-byte interface limit, before sending the command.
`This device does not support feature reports` indicates no feature-report capacity
on the selected HID object. These errors are not evidence of a bad Razer checksum.

The [feature-report size check](https://issues.chromium.org/issues/505024593) is
separate from protected-collection filtering; `91 > 5` alone does not establish
that the Chromium 153 change caused a particular device's failure. Splitting or
truncating packets requires firmware support and is not a generic workaround.

No verified web-page-only fix is currently known for the affected setup.
[OpenMouse Bridge](https://openmouse.app/blog/openmouse-bridge) and
[ClickSync's Windows fix](https://github.com/Nuitfanee/ClickSync/pull/16) use a local
native HID helper. This project does not include that fallback. Reauthorizing the
site or installing it as a PWA does not increase an interface's report-size limit.

#### Screenshots

| Razer Viper V3 Pro | Logitech PRO X Wireless |
|---|---|
| ![Razer](images/img.png) | ![Logitech](images/img_1.png) |

#### Features

- Auto-detect device brand by Vendor ID
- Multi-profile config per device serial number
- Real-time battery monitoring (60s polling)
- Auto-apply saved config on reconnect
- Server-side config persistence

#### Tech Stack

- WebHID API (Chrome 89+ / Edge 89+)
- Logitech HID++ 2.0 protocol
- Razer 90-byte feature report protocol
- Docker + Nginx deployment

#### Usage

Open https://mouse.wwwneo.com → Click connect → Select your mouse → Done.
