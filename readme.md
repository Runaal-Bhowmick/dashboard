# ESP RainMaker Web Dashboard

A sleek, dark-themed, single-page web interface designed for managing Espressif RainMaker IoT devices. This dashboard provides a responsive "Room-based" masonry layout to monitor and control switches, lights, and other smart home components.

## 🚀 Features

* **Single-File Architecture**: Everything including HTML, CSS, and JS is contained in one file for easy deployment.
* **Smart Grouping**: Automatically organizes devices based on your RainMaker "Rooms" and "Groups".
* **Real-Time Synchronization**: 
    * **5-Second Auto-Polling**: Keeps device states (On/Off) in sync with the cloud automatically.
    * **Interactive Toggles**: Optimizes the UI to prevent state-flickering while you are interacting with a device.
* **Dynamic Theming**: 
    * Custom "DM Sans" and "DM Mono" typography for a modern aesthetic.
    * A high-contrast dark UI with status-specific accent colors (Amber for On, Blue for Loading, and Green for Online).
* **Comprehensive Debugging**: Includes an integrated, toggleable debug log to monitor API calls (GET/PUT) and JSON payloads in real-time.
* **Security**: Uses the official Espressif RainMaker API (v1) with full MFA (Multi-Factor Authentication) support. 
    * *Note: Credentials are used only for session tokens and are never stored locally.*

## 🛠 Tech Stack

* **Frontend**: Vanilla JavaScript (ES5 compatible).
* **Styling**: CSS3 utilizing CSS Variables for easy color customization.
* **API**: Official Espressif RainMaker REST API.
* **Icons**: Dynamic emoji-based icon mapping for different Room types (e.g., Living Room, Kitchen) and Device types (e.g., Fan, Lightbulb).

## 📂 Installation & Usage

1. **Download**: Save your HTML file (e.g., `ESP_Rainmaker_Web_Dashboard_V9.html`) to your local machine.
2. **Open**: Double-click the file to open it in any modern web browser.
3. **Login**: Use your official **ESP RainMaker** credentials.
    * If MFA is enabled, the dashboard will prompt you for the verification code sent to your email.
4. **Control**: Toggle devices directly from the cards or view node connectivity stats in the sidebar.

## ⚙️ Configuration

The dashboard is pre-configured to work with the global RainMaker endpoint:
* **API Endpoint**: `https://api.rainmaker.espressif.com`.
* **Polling Interval**: 5 seconds (can be adjusted in the `startParamPolling` function).

---
*Developed for use with the Espressif RainMaker IoT Ecosystem.*