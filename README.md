<div align="center">

# ⚡ GG Mouse Pro 3 Zero Delay (1000Hz Edition)

**System-level Magisk / KernelSU / APatch module engineered to eliminate mouse & keyboard input latency for GG Mouse Pro 3 (`com.zjx.ztezscreenshot`).**

![Version](https://shields.io)
![Root](https://shields.io)
![Android](https://shields.io)
![Polling](https://shields.io)
![License](https://shields.io)

</div>

---

## ✨ Why GG Zero Delay?

Standard Android builds buffer pointer events for VSYNC curve prediction, allow USB OTG ports to enter micro-sleep between packets, and schedule input threads onto low-power efficiency cores. **GG Zero Delay** removes those bottlenecks automatically whenever **GG Mouse Pro 3** (`com.zjx.ztezscreenshot`) or its root daemon (`com.zjx.gamebox`) is active—and restores normal power-saving states as soon as you exit.

---

## 🧰 Features

- **🎯 Zero Input Resampling (`system.prop`)** — Disables Android `InputTransport` look-ahead buffering (`ro.input.resampling=0` & `debug.input.normalizetouch=0`) for raw 1:1 mouse trajectory without rubbery swipe lag.
- **🖱️ Native 1000Hz USB HID Polling** — Configures Linux `usbhid` parameters (`mousepoll=1`, `kbpoll=1`) and locks USB OTG hub power states (`control=on`, `autosuspend_delay_ms=-1`) while active.
- **⚡ Real-Time Input Pipeline (`SCHED_FIFO`)** — Pins Android's native `InputReader` and `InputDispatcher` threads inside `system_server` to Big/Prime CPU cores (`CPU 4–7`) with real-time priority (`chrt -f 55`).
- **🔌 USB Host IRQ Affinity** — Routes `xhci` / `dwc3` USB controller hardware interrupts directly to performance cores (`CPU 4–6`) so 1ms mouse packets never stall on efficiency cores.
- **🚀 Daemon & Overlay Priority** — Pins `com.zjx.ztezscreenshot` and `com.zjx.gamebox` to Big/Prime cores (`chrt -f 50`), sets `uclamp.min=1024` + `latency_sensitive=1` on `top-app`, and whitelists the app from Doze throttling.
- **🛡️ Bootloop-Safe & Battery-Smart** — Includes a 15-second post-boot grace period and automatically resets `uclamp` when GG Mouse Pro closes.

---

## 📦 Installation

### Requirements
* A **rooted** Android device (**Android 11+**)
* One supported root manager:

| Root Manager | Min Version | Notes |
| :--- | :--- | :--- |
| **Magisk** | `v24.0+` | Standard installation |
| **KernelSU / SukiSU** | `v0.6.6+` | Standard installation |
| **APatch** | `v0.10.0+` | Standard installation |

### Steps
1. Download **`gg_zero_lag_v1.zip`** from [**Releases**](https://github.com).
2. Open your root manager → **Modules → Install from storage → select `gg_zero_lag_v1.zip`**.
3. **Reboot** your device.
4. *(Recommended)* In Android **Settings → System → Mouse & Trackpad**, disable **Pointer acceleration**, and inside **GG Mouse Pro 3**, turn off extra FPS/Ping HUD plugins and set **Mouse Smoothing** to **0**.

---

## ❓ FAQ

**🤔 Does this work with 1000Hz gaming mice?**  
Yes. It forces `usbhid.mousepoll=1` and boosts `InputReader`/`InputDispatcher` with `SCHED_FIFO` so 1000Hz packets drain without queueing.

**🔋 Does it drain battery when I'm not gaming?**  
No. The background watchdog sits idle until `com.zjx.ztezscreenshot` or `com.zjx.gamebox` starts, and resets `uclamp` back to `0` as soon as you close the app.

---

<div align="center">

**Made with ❤ by [MrRzeks](https://github.com)**  
If this module made your aim smoother, drop a ⭐ on GitHub!

</div>
