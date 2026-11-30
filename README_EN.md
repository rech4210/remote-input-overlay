<p align="right"><a href="README.md">🇰🇷 한국어</a> | 🇺🇸 <b>English</b></p>

![Remote Input Overlay](assets/banner.jpg)

# Remote Input Overlay

A free **floating touch controller overlay for Android** that sends real keyboard, mouse, and gamepad inputs to your Windows PC — designed to sit cleanly on top of **Parsec, Moonlight, Sunshine, Steam Link, or Remote Desktop**.

Connect in 30 seconds over **Bluetooth (zero PC software)**, play from anywhere over **Tailscale (with Unicode Quick Chat)**, or plug in a cable for **<1ms USB Wired mode** while charging.

---

## 🎬 Demo Preview

[![Watch Full Demo Video (4m 28s MP4)](assets/demo_preview.gif)](https://github.com/rech4210/remote-input-overlay/releases/download/v1.4.3/demo.mp4)

> [▶ Watch Full HD Demo (4m 28s · MP4)](https://github.com/rech4210/remote-input-overlay/releases/download/v1.4.3/demo.mp4)

---

## ⚡ Three Connection Modes

| Mode | Best For | PC Software | Highlights |
|:---:|:---|:---:|:---|
| **🔵 Bluetooth HID** *(Easiest)* | Home / Nearby PC (Android 9+) | **None (0 installs)** | Phone acts as a native **Bluetooth Keyboard, Mouse & Gamepad** · No firewall or admin needed |
| **🌐 Tailscale Remote** | Away on 5G/LTE | `RemoteInputServer.exe` | **1-tap QR connect** · Unicode Quick Chat · WireGuard encrypted (`100.64.0.0/10` only) |
| **🔌 USB Wired** | Desk / No Wi-Fi | `RemoteInputServer.exe` | **<1ms wired latency** · Charges while playing · No Wi-Fi or VPN required |

<table>
  <tr>
    <td align="center" width="180">
      <img src="assets/qr_apk_download.png" width="145" alt="Scan QR to download Android APK" /><br/>
      <b>📱 Scan for Android APK</b>
    </td>
    <td>
      <b>Quick Download</b><br/><br/>
      <a href="https://github.com/rech4210/remote-input-overlay/releases/latest/download/RemoteInputOverlay-latest.apk"><img src="https://img.shields.io/badge/Android-Download_APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" /></a><br/>
      <a href="https://github.com/rech4210/remote-input-overlay/releases/latest/download/RemoteInputServer.exe"><img src="https://img.shields.io/badge/Windows_(Tailscale_·_USB)-RemoteInputServer.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows EXE" /></a><br/>
      <a href="https://github.com/rech4210/remote-input-overlay/releases/latest"><img src="https://img.shields.io/badge/All_Releases-GitHub-24292F?style=for-the-badge&logo=github&logoColor=white" alt="View All Releases" /></a>
    </td>
  </tr>
</table>

---

## 🔵 Option A · PC-less Bluetooth HID Mode (30-Second Setup)

> [!TIP]
> No Windows `.exe`, no Tailscale, no firewall rules, no antivirus warnings. Works with any Windows 10/11 PC with Bluetooth *(requires Android 9+)*.

1. Install the **Android APK** → tap **`🔵 Bluetooth (No PC App)`** → tap **`Grant Overlay Permission`**
2. Tap **`📡 Prepare Pairing`**
3. On Windows, open **Settings → Bluetooth & devices → Add device** and pair your phone *(if already paired earlier, remove it once and re-pair while Prepare Pairing is active)*
4. Back in the app, tap **`🔄 Refresh List`** → select your PC (`💻`) → tap **`Start Overlay`** at the top (`BT●` green dot = ready!)

---

## 🌐 Option B · Tailscale / 🔌 USB Wired Mode (System Tray + QR Popup)

Run **`RemoteInputServer.exe`** on Windows only if you want **Tailscale Remote** or **USB Wired** mode.  
Starting with `v1.5.0`, it runs quietly in your **Windows System Tray** (no black console window). Click the tray icon to open a crisp **QR Code popup**, enable **Start on Boot**, or trigger **USB Wired (`adb reverse`)** in one click.

```mermaid
flowchart LR
    A["1. Run PC Server<br/>(Starts in System Tray)"] --> B["2. Click Tray → Show QR<br/>(Or click USB Connect)"]
    B --> C["3. Scan QR in Android App<br/>(Auto-fills IP & Token)"]
    C --> D["4. Tap [Start Overlay]<br/>(Green TS● / USB● = Ready)"]
```

---

## 🎮 Controls & Highlights

| Control | Function |
|:---:|:---|
| **`⠿` / `🔒`** | Drag to reposition *(saved separately for Portrait & Landscape; draggable even when collapsed)* |
| **`✎`** | Toggle Edit Mode right on the overlay *(move, resize, rename, hold, clone, icons, timers, **🔗 Key Groups**)* |
| **`⚙`** | **2-Tab Control Panel** (`⚡ Quick Control`: 1-tap Preset 1–5 chips, Guider, Quick Chat / `🛠 Advanced`: Themes, Sizes, Joystick, Tools) |
| **`–` / `+`** | **💊 Compact Pill Collapse** *(shrinks to `⠿ + TS●` and stays draggable)* |
| **`●`** | Connection indicator *(Green=Connected · Yellow=Reconnecting · Red=Disconnected · Tap to reconnect)* |

<details>
<summary><b>v2.0.0 Features in Detail (Click to expand)</b></summary>

- **⚡ Top-First 1-Tap Start & Quick Settings Tile**: Big **`Start Overlay`** button right at the top, auto-hidden permission button once granted, collapsible manual IP/port/token fields, notification quick actions (`Reconnect / Collapse / Stop`), and an Android **Quick Settings Tile** (`Remote Overlay`).
- **🔗 Key Grouping (`✎ → Multi-Select → Group`)**: Group related buttons to drag them together like a magnet and align horizontally/vertically — with **0% difference** in Play Mode.
- **🎮 Console Gamepad & Dual Sticks**: True Bluetooth HID Gamepad (dual analog sticks + ABXY/shoulders) plus a PC Keyboard/Mouse compatible console preset with right-stick smooth mouse camera look.
- **🕹 Zero-Gap Haptic D-PAD**: Slide across D-PAD edges without dropping movement, with subtle haptic ticks on every direction change.
- **📱 Dedicated Controller Canvas (DeX / Monitor)**: Fullscreen OLED dark canvas (`FLAG_KEEP_SCREEN_ON`) plus `PrtSc`, Middle-Click, Volume, and Han/Eng keys.
- **🖱 2-Finger Trackpad Scroll & `✊Grab` Drag Lock**: Natural 2-finger vertical scroll wheel over both Bluetooth HID and Tailscale/USB, plus 1-finger L-Click, 2-finger R-Click, and drag lock.
- **🔁 2-Stage Keys, ⏱ 60-Min Timers, 🎯 2D Skill Grid, 🎨 6 Themes & Live Peek, 💬 Quick Chat, ☁️ Live Presets**.

</details>

---

## 💬 Feedback & Preset Sharing

- **💬 Feedback / Bug Report (No login required)**: https://forms.gle/gepva2zctACe9hUK8
- **📤 Submit a Community Preset**: https://forms.gle/TFwHwKtfB8uzeE1U8

---

## ⚠️ Disclaimer & Privacy

> [!WARNING]
> This tool is provided for personal remote-input convenience. You are solely responsible for how you use it.

- **Privacy-first**: Anonymous usage stats (app version, screen size, transport mode, connection success) can be disabled anytime via the toggle on the main screen. **Keystrokes, chat text, IPs, and tokens are never collected.**
- Some games or security modules may restrict virtual input; the developer is not responsible for any issues or restrictions imposed by third-party software.
