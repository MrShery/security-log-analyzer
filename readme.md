<div align="center">

<img src="assets/security-log-analyzer-banner.gif" alt="Security Log Analyzer animated cybersecurity banner" width="100%">

### Windows Security Log Analysis &amp; Threat Detection

**Native 32-bit MASM backend. Electron desktop investigation.**

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=20&amp;duration=2800&amp;pause=900&amp;color=60A5FA&amp;center=true&amp;vCenter=true&amp;width=760&amp;lines=Native+MASM+Assembly+Backend;Windows+Event+Log+Analysis;Electron+Desktop+Application;Security+Event+Investigation" alt="Security Log Analyzer animated typing text">

<br>

<img alt="Version 1.0.0" src="https://img.shields.io/badge/Version-1.0.0-2563EB?style=for-the-badge">
<img alt="Platform Windows" src="https://img.shields.io/badge/Platform-Windows-0F766E?style=for-the-badge&amp;logo=windows&amp;logoColor=white">
<img alt="Backend MASM x86" src="https://img.shields.io/badge/Backend-MASM_x86-7C3AED?style=for-the-badge">
<img alt="Electron" src="https://img.shields.io/badge/Desktop-Electron-47848F?style=for-the-badge&amp;logo=electron&amp;logoColor=white">

<img alt="Node.js" src="https://img.shields.io/badge/Node.js-Electron_Runtime-339933?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=flat-square&amp;logo=javascript&amp;logoColor=000000">
<img alt="GSAP" src="https://img.shields.io/badge/GSAP-Interface_Motion-88CE02?style=flat-square">
<img alt="electron-builder" src="https://img.shields.io/badge/Packager-electron--builder-4F46E5?style=flat-square">

</div>

<p align="center">
  <a href="#project-overview">Overview</a> ·
  <a href="#core-features">Features</a> ·
  <a href="#system-architecture">Architecture</a> ·
  <a href="#installation-and-execution">Installation</a> ·
  <a href="#current-limitations">Limitations</a>
</p>

<img src="assets/section-divider.gif" alt="" width="100%">

## Project Overview

**Security Log Analyzer** is a Windows desktop application that performs user-initiated scans of selected records from the local Windows Security Event Log. A compiled 32-bit MASM executable retrieves and formats matching events, while an Electron interface presents summaries, searchable event records, count-based alerts, raw XML, and backend output.

The application focuses on reviewing security events on the computer where it runs. It does **not** provide continuous monitoring or confirmed threat classification.

| Interface | Responsibility |
|:---|:---|
| **Native backend** | Uses the Windows Event Log API to query, retrieve, render, count, and format event data |
| **Electron main process** | Creates the desktop window and executes `backend/SECURITY.exe` |
| **Preload bridge** | Exposes one controlled `runAnalysis()` API through context isolation |
| **Active renderer** | Parses XML, updates dashboard counts, searches records, paginates results, and displays details |
| **GSAP interface** | Provides dashboard, table, progress, and detail-panel motion inside the desktop app |

> **Security context:** Log data is investigative evidence, not a final determination of malicious intent. Counts and alerts require human review.

## Core Features

| Capability | Implementation |
|:---|:---|
| One-click analysis | Invokes the native executable from the Electron main process |
| Summary dashboard | Displays recognized event totals and category counts returned by the backend |
| Event categorization | Separates Event IDs 4624, 4625, 4672, and 4688 |
| Count-based alerts | Highlights failed logon and special privilege counts when greater than zero |
| Search | Filters Event ID, record ID, username, computer, IP address, logon type, process name, and timestamp |
| Pagination | Displays 25 matching event records per page |
| Event inspection | Shows metadata and complete raw XML for the selected event |
| Backend output | Presents raw standard output and standard error text |
| Desktop motion | Uses GSAP and ScrollTrigger for entrance, scroll, and interaction motion |

## Windows Security Events Analyzed

| Event ID | Classification | Meaning |
|:---:|:---|:---|
| `4624` | Successful Logon | A user or system account logged on successfully |
| `4625` | Failed Logon | An authentication attempt failed |
| `4672` | Special Privileges Assigned | A logon session received special privileges |
| `4688` | Process Creation | A new process was created |

Each event is represented by its complete XML block in the investigation view. An isolated event may reflect normal administrative activity or a mistaken credential entry.

## System Architecture

```mermaid
flowchart LR
    U["User"] --> R["Electron Renderer"]
    R --> P["Context-Isolated Preload"]
    P --> M["Electron Main Process"]
    M --> E["backend/SECURITY.exe"]
    E --> A["32-bit MASM Backend"]
    A --> W["Windows Security Event Log"]

    W --> Q["EvtQuery"]
    Q --> N["EvtNext"]
    N --> X["EvtRender"]
    X --> C["Count and Format Events"]
    C --> O["UTF-16 to UTF-8 Output"]
    O --> M
    M --> R
    R --> D["Dashboard, Search, Pagination and XML Details"]
```

## Technical Workflow

```mermaid
sequenceDiagram
    participant User
    participant Renderer
    participant Preload
    participant Main as Electron Main
    participant Backend as SECURITY.exe
    participant Windows as Security Log

    User->>Renderer: Click Analyze Logs
    Renderer->>Preload: window.securityAPI.runAnalysis()
    Preload->>Main: invoke run-analysis
    Main->>Main: Verify executable exists
    Main->>Backend: Execute with a 120-second timeout
    Backend->>Windows: Query Security channel
    Windows-->>Backend: Event handles
    Backend->>Backend: Retrieve, render, count and format XML
    Backend-->>Main: UTF-8 output and errors
    Main-->>Preload: Return structured result
    Preload-->>Renderer: Return result
    Renderer->>Renderer: Parse XML and update the dashboard
```

### Analysis Sequence

1. The renderer calls `window.securityAPI.runAnalysis()`.
2. The preload bridge forwards `run-analysis` to the Electron main process.
3. The main process verifies `backend/SECURITY.exe` and executes it.
4. The native backend queries the local Windows `Security` channel.
5. `EvtNext` retrieves matching event handles in batches.
6. `EvtRender` converts event records into XML.
7. The backend extracts IDs and category counts, marks XML boundaries, and converts text from UTF-16 to UTF-8.
8. Electron returns the result to the renderer.
9. The renderer updates the summary, alert panel, event table, and details view.

## Technology Stack

| Technology | Purpose |
|:---|:---|
| 32-bit x86 MASM | Native Windows event collection and processing backend |
| Windows Event Log API | Security log query and event retrieval |
| Electron 35 | Desktop runtime and main-renderer process integration |
| Node.js | Main-process execution and backend process management |
| HTML5 / CSS3 | Application structure and visual presentation |
| JavaScript | XML parsing, filtering, pagination, and UI state |
| GSAP / ScrollTrigger | Entrance motion, scroll motion, and interface interactions |
| electron-builder / NSIS | Windows application packaging and installer creation |

## Windows API Functions

<details>
<summary><strong>Backend API reference</strong></summary>

| Function | Implemented Role |
|:---|:---|
| `EvtQuery` | Opens a query against the Windows `Security` event channel |
| `EvtNext` | Retrieves matching event handles |
| `EvtRender` | Renders event information as XML |
| `EvtClose` | Releases event handles |
| `HeapAlloc` / `HeapFree` | Allocates and releases backend memory |
| `GetLastError` | Supplies native Windows API failure context |
| `WideCharToMultiByte` | Converts rendered UTF-16 output to UTF-8 |

</details>

> The repository contains the compiled `backend/SECURITY.exe`. The MASM `.asm` source file is not currently present in the workspace, so rebuilding instructions depend on obtaining or restoring the original source.

## Project Directory Structure

```text
Security-Log-Analyzer/
├── assets/
│   ├── security-log-analyzer-banner.gif
│   └── section-divider.gif
├── backend/
│   └── SECURITY.exe
├── index.html
├── main.js
├── preload.js
├── renderer-gsap.js
├── gsap-theme.css
├── renderer.js
├── styles.css
├── package.json
├── package-lock.json
├── fake login command.txt
└── README.md
```

| File | Responsibility |
|:---|:---|
| `backend/SECURITY.exe` | Compiled native MASM backend |
| `main.js` | Creates the BrowserWindow and executes the backend |
| `preload.js` | Exposes the controlled `runAnalysis()` bridge |
| `index.html` | Desktop dashboard structure and CSP declaration |
| `renderer-gsap.js` | Active GSAP renderer, XML parsing, search, pagination, and details |
| `gsap-theme.css` | Active application styling |
| `renderer.js` / `styles.css` | Alternative non-GSAP frontend implementation |
| `package.json` | Dependencies, scripts, Electron, and NSIS packaging configuration |

## Security and Error Handling

- **Process isolation:** Electron enables `contextIsolation` and disables `nodeIntegration`.
- **Controlled bridge:** The renderer receives only the exposed `runAnalysis()` function.
- **Content Security Policy:** The application HTML declares a restrictive self-only CSP.
- **Executable validation:** The main process checks for `backend/SECURITY.exe` before execution.
- **Execution limits:** Backend execution has a two-minute timeout and 100 MB output buffer.
- **Native cleanup:** The backend closes event handles and releases heap allocations.
- **API diagnostics:** Native failures report context through `GetLastError`.
- **Error propagation:** Missing executables and backend failures are returned to the interface.

## Installation Requirements

| Requirement | Notes |
|:---|:---|
| Windows 10 or 11 | The backend uses Windows Event Log APIs |
| Node.js and npm | Required to install dependencies and run Electron |
| Administrator privileges | May be required to access the local Security event channel |
| `backend/SECURITY.exe` | Must remain in the backend directory for execution |

<details>
<summary><strong>What is required to rebuild the native backend?</strong></summary>

The workspace includes a compiled executable but no visible MASM source file. Rebuilding requires the original `.asm` source, Microsoft Visual Studio Build Tools with MASM support, and the Windows SDK. Without the source, only the supplied executable can be used by the Electron application.

</details>

## Installation and Execution

### 1. Install dependencies

```powershell
npm install
```

### 2. Verify the backend

```text
backend/SECURITY.exe
```

Launch the application from an elevated PowerShell session when required:

```powershell
npm start
```

### 3. Run the analysis

1. Open **Security Dashboard**.
2. Select **Analyze Logs**.
3. Review category counts and alert indicators.
4. Search or filter the event table.
5. Select a record to inspect metadata and raw XML.

### 4. Build the Windows installer

```powershell
npm run dist
```

This runs `electron-builder --win nsis` and creates an NSIS Windows installer target.

## Threat Alert Logic

The current implementation uses only count thresholds:

| Condition | Dashboard Behavior |
|:---|:---|
| Failed logins greater than zero | Shows the failed-login event count and an alert |
| Special privilege events greater than zero | Shows the privilege-event count and a review alert |
| Both counts equal zero | Reports that no count-based alerts were detected |

> **Interpretation:** A failed login may be accidental, and special privileges may belong to normal administrative or Windows activity. These indicators are investigation starting points, not confirmed attack findings.

## Current Limitations

- Event collection is manual; continuous real-time monitoring is not implemented.
- Alerts do not establish brute-force campaigns or malicious IP behavior.
- The scope is the local computer; remote hosts are not queried.
- Alert logic does not correlate Event IDs over time.
- Full XML rendering can increase processing and output size for large scans.
- The dashboard does not provide CSV or PDF export.
- The MASM source file is not present in the currently inspected workspace.

## Future Development

The following items are potential enhancements and are **not currently implemented**:

- Real-time Windows Security Event monitoring
- Repeated failed-login pattern analysis
- Source IP and account-based correlation
- Event ID and date-range filters
- CSV and PDF report export
- Improved alert scoring and correlation
- Optional remote-computer scope

## Project Objectives

- Demonstrate native x86 Assembly integration with a desktop application.
- Exercise Windows Event Log APIs for local security investigation.
- Present structured XML event data in an interactive dashboard.
- Separate low-level collection from Electron presentation logic.
- Apply secure preload boundaries and controlled process execution.
- Communicate security findings with clear count-based interpretation.

## Conclusion

Security Log Analyzer combines native Windows system programming with a modern Electron investigation interface. It demonstrates practical integration across MASM, Windows APIs, Node.js, and frontend technologies while keeping the scope transparent: event collection is user-initiated, alerts are count-based, and security conclusions remain dependent on analyst review.

<div align="center">

<img src="assets/section-divider.gif" alt="" width="100%">

### SECURITY LOG ANALYZER

**Native Assembly · Windows Security · Desktop Investigation**

<sub>Version 1.0.0 · Windows Desktop Security Tool</sub>

</div>
