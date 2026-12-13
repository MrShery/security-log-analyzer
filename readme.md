# Security Log Analyzer

**Windows Security Log Analysis & Threat Detection System (MASM Backend + Electron Desktop App)**  
*Version 1.0.0*

Security Log Analyzer is a Windows desktop application that reads, parses, and analyzes Windows Security Event Logs. Instead of manually sifting through thousands of records in Windows Event Viewer, this tool combines a high-speed **32-bit x86 Assembly (MASM)** backend with a modern **Electron** dashboard to provide one-click scanning, instant summary metrics, basic threat alerts, and full forensic XML inspection.

---

## Key Features

- **One-Click Log Scan:** Click **Analyze Logs** to query the local Windows Security Event Log immediately.
- **Summary Dashboard Cards:** Displays animated counts for **Total Recognized Events**, **Successful Logins**, **Failed Logins**, and **Privilege Events**.
- **Event Category Breakdown:** View distribution counts across all four tracked security event categories, including **Process Creation**.
- **Automated Threat Alerts:** Highlights count-based security warnings when failed logins or special privilege assignments are detected.
- **Real-Time Search & Pagination:** Filter events by Event ID, Record ID, username, computer name, logon type, source IP, process name, or timestamp. Results are paginated at **25 events per page** for fast rendering.
- **Forensic Event Details & Raw XML:** Click any row in the event table to inspect parsed fields alongside the complete raw XML payload.
- **Backend Execution Log:** View the exact raw console output returned by the MASM backend (`SECURITY.exe`).

---

## Tracked Security Events

The backend filters the Windows `Security` event channel for four high-priority Event IDs:

| Event ID | Event Name | Description |
| :--- | :--- | :--- |
| **4624** | Successful Logon | A user or system account logged into the computer successfully. |
| **4625** | Failed Logon | A logon attempt failed (e.g., incorrect password or unknown user). |
| **4672** | Special Privileges Assigned | A user logged in with special administrator-level privileges. |
| **4688** | Process Creation | A new program or process was created on the system. |

---

## System Requirements

- **Operating System:** Microsoft Windows 10 or Windows 11 (x86 or x64)
- **Memory:** Minimum 4 GB RAM
- **Permissions:** **Administrator privileges are required** to read the Windows Security Event Log.
- **Runtime:** [Node.js](https://nodejs.org/) and `npm`
- **Optional (To Recompile Backend):** Microsoft Visual Studio Build Tools with MASM (`ml.exe`) and the Windows SDK (`kernel32.lib`, `wevtapi.lib`)

---

## Project Structure

```text
security-log-analyzer/
├── backend/
│   └── SECURITY.exe        # Compiled 32-bit x86 MASM backend executable
├── security.asm            # MASM Assembly source code for querying Windows Event Logs
├── main.js                 # Electron main process (window setup & backend execution)
├── preload.js              # Secure IPC bridge exposing window.securityAPI.runAnalysis()
├── index.html              # Dashboard UI layout and Content Security Policy (CSP)
├── renderer-gsap.js        # Active frontend logic (XML parsing, search, pagination, GSAP animations)
├── gsap-theme.css          # Active stylesheet for the dashboard UI
├── renderer.js             # Alternative non-GSAP frontend logic
├── styles.css              # Alternative non-GSAP stylesheet
├── package.json            # Dependencies, npm scripts, and electron-builder config
└── fake login command.txt  # Helper commands for generating test failed login events
```

---

## Installation & Setup

1. **Open an Elevated Terminal (Run as Administrator):**
   Reading the Windows Security Event Log requires Administrator rights. You can open PowerShell as Administrator directly from your current project directory using:
   ```powershell
   Start-Process powershell -Verb RunAs -ArgumentList "-NoExit", "-Command", "Set-Location '$PWD'"
   ```

2. **Install Dependencies:**
   In the Administrator terminal, install Electron, GSAP, and other required packages:
   ```bash
   npm install
   ```

3. **Verify the Backend Executable:**
   Ensure that the compiled `SECURITY.exe` file is located inside the `backend/` folder (`backend/SECURITY.exe`).

4. **Launch the Application:**
   ```bash
   npm start
   ```

---

## How to Use the Application

1. **Run a Scan:**  
   Click the **Analyze Logs** button in the top-right corner of the dashboard. The app will execute `backend/SECURITY.exe` in the background (with a 2-minute timeout and 100 MB output buffer).
2. **Review Summary & Categories:**  
   Once the scan completes, the top cards and **Event Categories** panel will populate with counts for all recognized events.
3. **Check Threat Alerts:**  
   Inspect the **Threat Alerts** panel:
   - **Failed Login Events:** Triggered when Event ID `4625` count > 0.
   - **Special Privilege Events:** Triggered when Event ID `4672` count > 0.
   - *Note: Alerts are investigation indicators, not definitive proof of an attack.*
4. **Search & Browse Events:**  
   Scroll to the **Security Events** table. Use the search bar to filter by Event ID, username, IP address, computer name, or date, and use the **Previous / Next** buttons to navigate pages.
5. **Inspect Full Event Details:**  
   Click any row in the table to populate the **Complete Event Details** section (Event ID, Record ID, Username, Computer, Logon Type, Source IP, Process Name, Date & Time) and view the **Complete Raw XML**.
6. **View Backend Output:**  
   Scroll to the **Backend Output** panel at the bottom to inspect the raw UTF-8 text returned by `SECURITY.exe`.

---

## Testing Threat Detection (Generating Test Failed Logins)

If your system currently has `0` failed logins and you want to test Event ID `4625` detection and the **Threat Alerts** panel, you can safely simulate failed login attempts using Command Prompt (`cmd`):

```cmd
for /L %i in (1,1,10) do runas /user:FakeUser cmd
```

When prompted for a password, enter an incorrect password (or press Enter) to generate failed logon records. Afterward, click **Analyze Logs** in the Security Log Analyzer dashboard to see the new `4625` events and threat alert appear.

---

## Building the Windows Installer (Optional)

To package the application into a standalone Windows NSIS installer (`.exe`):

```bash
npm run dist
```

This uses `electron-builder` (configured in `package.json`) to generate the installer package.

---

## How It Works Under the Hood

1. **Frontend Trigger:** Clicking **Analyze Logs** calls `window.securityAPI.runAnalysis()` via `preload.js`.
2. **IPC Execution:** `main.js` verifies `backend/SECURITY.exe` exists and spawns it safely using `child_process.execFile`.
3. **Native Windows API Query:** `SECURITY.exe` uses `wevtapi.lib` (`EvtQuery`) with an XPath filter to query Event IDs `4624`, `4625`, `4672`, and `4688` from the `Security` channel.
4. **Batch Processing & XML Rendering:** Events are read in batches of 10 (`EvtNext`), rendered to UTF-16 XML (`EvtRender`), counted, and converted to UTF-8 (`WideCharToMultiByte`).
5. **Structured Output:** Each event is printed between `=== EVENT_XML_START ===` and `=== EVENT_XML_END ===` markers, followed by the summary counts.
6. **UI Parsing:** `renderer-gsap.js` extracts the summary metrics, parses each XML block using `DOMParser`, and renders the searchable table and alerts.

---

## Security & Stability

- **Electron Hardening:** `contextIsolation` is enabled, `nodeIntegration` is disabled, and `index.html` enforces a strict Content Security Policy (`default-src 'self'`).
- **Safe Memory Management:** The MASM backend frees all dynamically allocated buffers (`HeapAlloc` / `HeapFree`) and closes all event handles (`EvtClose`).
- **Error Reporting:** Windows API failures are caught via `GetLastError` and printed with their error codes in the Backend Output panel.

---

## Troubleshooting

- **`SECURITY.exe not found in backend folder.`**  
  Verify that `SECURITY.exe` is placed directly inside the `backend/` directory.
- **Access Denied / Error Code 5 in Backend Output:**  
  You did not launch the application with Administrator privileges. Close the app, open your terminal as **Administrator**, and run `npm start` again.
- **No Events Loaded:**  
  Check the **Backend Output** panel at the bottom of the dashboard for any Windows API error messages.

---

## Known Limitations & Future Ideas

- **Local Machine Only:** Currently scans only the local Windows Security log (no remote/network log collection).
- **On-Demand Scanning:** Scans historical logs when triggered rather than monitoring events in real time.
- **Planned Enhancements:** Date-range and Event ID pre-filters, brute-force pattern detection (by IP/username), CSV/PDF report exports, and real-time event alerting.