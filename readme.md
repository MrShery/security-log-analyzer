<div align="center">

<img src="assets/hero-banner.gif" alt="Security Log Analyzer animated cybersecurity banner" width="100%">

</div>

<p align="center">
  <img alt="Release 1.0.0" src="https://img.shields.io/badge/RELEASE-1.0.0-2563EB?style=for-the-badge">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/PLATFORM-WINDOWS_10%20%7C%2011-0F172A?style=for-the-badge&amp;logo=windows&amp;logoColor=white">
  <img alt="32-bit MASM" src="https://img.shields.io/badge/BACKEND-32--BIT_MASM-7C3AED?style=for-the-badge">
  <img alt="Electron" src="https://img.shields.io/badge/FRONTEND-ELECTRON-47848F?style=for-the-badge&amp;logo=electron&amp;logoColor=white">
</p>

<p align="center">
  <img alt="Node.js" src="https://img.shields.io/badge/NODE.JS-RUNTIME-339933?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JAVASCRIPT-UI_LOGIC-F7DF1E?style=flat-square&amp;logo=javascript&amp;logoColor=000000">
  <img alt="GSAP" src="https://img.shields.io/badge/GSAP-ANIMATION-88CE02?style=flat-square">
  <img alt="electron-builder" src="https://img.shields.io/badge/ELECTRON_BUILDER-NSIS-4F46E5?style=flat-square">
</p>

<p align="center"><strong>Native Windows Event Analysis · Electron Investigation · Human-Centered Security Review</strong></p>

<p align="center">
  <a href="#01-project-introduction">Introduction</a> ·
  <a href="#03-key-capabilities">Capabilities</a> ·
  <a href="#05-system-architecture">Architecture</a> ·
  <a href="#10-installation-guide">Installation</a> ·
  <a href="#12-limitations">Limitations</a>
</p>

<img src="assets/section-divider.gif" alt="" width="100%">

## 01 · Project Introduction

**Security Log Analyzer** is a Windows desktop investigation tool that collects selected records from the local Windows Security Event Log and presents them through an interactive Electron dashboard.

Windows Event Viewer is a powerful source of account, privilege, process, and authentication telemetry, but repeated manual filtering is time-consuming. This project separates the work into two layers:

| Layer | Responsibility |
|:---|:---|
| **Native backend** | Queries the Security channel, retrieves matching events, renders XML, extracts category counts, and converts output for Electron |
| **Desktop frontend** | Executes the native tool, parses returned XML, updates summary cards, filters and paginates records, and displays the selected event |

The application performs **user-initiated, local-computer analysis**. It does not provide continuous monitoring, threat attribution, or confirmed incident verdicts.

> **Analytical boundary:** Count-based alerts are starting points for review. A failed login or privilege event can have legitimate explanations and must be interpreted with account, host, and process context.

## 02 · Project Identity

```text
SECURITY LOG ANALYZER
WINDOWS SECURITY EVENT ANALYSIS & THREAT DETECTION

MASM ASSEMBLY  ·  WINDOWS API  ·  ELECTRON
```

| Attribute | Current implementation |
|:---|:---|
| Version | `1.0.0` |
| Platform | Windows 10 and Windows 11 |
| Backend | 32-bit x86 MASM executable |
| Desktop runtime | Electron 35 |
| Frontend motion | GSAP 3.13.0 and ScrollTrigger |
| Installation target | NSIS through electron-builder 26 |

## 03 · Key Capabilities

| Capability | Implemented behavior |
|:---|:---|
| One-click collection | Calls the native executable through an isolated Electron IPC bridge |
| Summary metrics | Displays recognized event totals and category counts |
| Event classification | Separates successful logins, failed logins, privilege events, and process creation |
| Count-based alerts | Creates alerts when failed-login or privilege-event counts are greater than zero |
| Search | Filters Event ID, record ID, username, computer, logon type, IP address, process name, and timestamp |
| Pagination | Presents 25 matching events per page |
| Event details | Shows record metadata and complete raw XML |
| Execution output | Shows combined backend standard output and standard error text |
| Interface motion | Uses GSAP for entrance, scrolling, table, loading, toast, and interaction movement |

## 04 · Security Event Reference

| Event ID | Name | Investigation relevance |
|:---:|:---|:---|
| `4624` | Successful Logon | Records successful authentication and its associated logon context |
| `4625` | Failed Logon | Records a failed authentication attempt; useful for volume and account review |
| `4672` | Special Privileges Assigned | Records special privileges assigned to a logon session; relevant to administrative review |
| `4688` | Process Creation | Records creation of a new process and provides process context for investigation |

These records provide context for human analysis. They do not independently prove malicious activity.

<details>
<summary><strong>Event fields displayed by the frontend</strong></summary>

The renderer reads XML `<System>` metadata and selected `<Data>` elements. It extracts:

- Event ID
- Event record ID
- Computer name
- System timestamp
- Username candidates
- Logon type
- Source or client IP
- Process or application name
- Complete raw XML

</details>

## 05 · System Architecture

```mermaid
flowchart TD
    U["User Interaction"] --> R["Electron Renderer"]
    R --> P["Context-Isolated Preload"]
    P --> M["Electron Main Process"]
    M --> E["backend/SECURITY.exe"]
    E --> A["32-bit MASM Backend"]
    A --> W["Windows Event Log API"]

    subgraph COLLECTION["Native Collection"]
        W --> Q["EvtQuery"]
        Q --> N["EvtNext"]
        N --> X["EvtRender"]
        X --> C["Count Events"]
        C --> H["HeapAlloc / HeapFree"]
        C --> T["UTF-16 to UTF-8"]
    end

    T --> M
    M --> P
    P --> R
    R --> D["Dashboard · Search · Pagination · XML Details"]
```

The Electron process owns application and backend lifecycle management. The native executable owns Windows Event Log collection and low-level rendering. The renderer owns presentation and client-side record analysis.

## 06 · Technical Workflow

```mermaid
sequenceDiagram
    actor User
    participant UI as Electron Renderer
    participant Bridge as Preload Bridge
    participant Main as Electron Main
    participant Native as SECURITY.exe
    participant Windows as Security Channel

    User->>UI: Select Analyze Logs
    UI->>Bridge: runAnalysis()
    Bridge->>Main: invoke run-analysis
    Main->>Main: Verify SECURITY.exe exists
    Main->>Native: execFile with timeout and buffer limits
    Native->>Windows: EvtQuery
    Windows-->>Native: Matching event handles
    Native->>Windows: EvtNext
    Native->>Windows: EvtRender
    Native->>Native: Count events and mark XML blocks
    Native-->>Main: stdout and stderr
    Main-->>Bridge: { ok, error, output }
    Bridge-->>UI: Structured result
    UI->>UI: Parse XML and update dashboard
```

### Execution Sequence

1. The user selects **Analyze Logs** in the desktop dashboard.
2. `renderer-gsap.js` invokes `window.securityAPI.runAnalysis()`.
3. `preload.js` forwards the request to the main process through Electron IPC.
4. `main.js` verifies `backend/SECURITY.exe` before execution.
5. The main process launches the executable with a 120-second timeout and a 100 MB output limit.
6. The MASM backend queries the local Windows `Security` channel through `EvtQuery`.
7. `EvtNext` retrieves matching event records; `EvtRender` renders each record as XML.
8. The backend updates recognized event counters and encloses XML with `=== EVENT_XML_START ===` and `=== EVENT_XML_END ===` markers.
9. The renderer extracts XML blocks, parses metadata and named `<Data>` fields, and updates the dashboard.
10. Search and pagination operate in the renderer over the parsed event array.

## 07 · Technology Stack

### Backend and Windows Integration

| Technology | Responsibility |
|:---|:---|
| **32-bit x86 MASM** | Native executable implementation |
| **Windows Event Log API** | Security log querying and event access |
| **Win32 memory APIs** | Heap allocation and cleanup |
| **UTF conversion APIs** | UTF-16 to UTF-8 text conversion |

### Desktop and Frontend

| Technology | Responsibility |
|:---|:---|
| **Electron 35** | Desktop runtime and process integration |
| **Node.js** | Executable lifecycle and IPC handling |
| **HTML5** | Dashboard structure |
| **CSS3** | Application presentation |
| **JavaScript** | XML parsing, filtering, pagination, and state |
| **GSAP 3.13 / ScrollTrigger** | Interface entrance, scroll, and interaction motion |

### Packaging

| Technology | Responsibility |
|:---|:---|
| **electron-builder 26** | Application packaging |
| **NSIS** | Windows installer generation |

## 08 · Windows API Reference

<details>
<summary><strong>Native API functions used or identified in the implementation</strong></summary>

| Function | Project role |
|:---|:---|
| `EvtQuery` | Opens a query against the Windows `Security` event channel |
| `EvtNext` | Retrieves matching event records as Windows event handles |
| `EvtRender` | Converts event records into renderable XML text |
| `EvtClose` | Releases event handles after processing |
| `HeapAlloc` | Allocates native memory for backend processing |
| `HeapFree` | Releases native heap allocations during cleanup |
| `GetLastError` | Reports native Windows API failure context |
| `WideCharToMultiByte` | Converts UTF-16 text to UTF-8 for Electron output |

</details>

> The compiled executable contains `EvtQuery`, `EvtNext`, `EvtRender`, `EvtClose`, heap operations, `GetLastError`, and UTF conversion strings. The source file `security.asm` is not present in the inspected workspace.

## 09 · Project Directory Structure

```text
Security-Log-Analyzer/
├── assets/
│   ├── hero-banner.gif
│   └── section-divider.gif
├── backend/
│   └── SECURITY.exe
├── documentaion/
│   └── coal lab project documentation.docx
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
| `backend/SECURITY.exe` | Compiled native Security Log backend |
| `main.js` | BrowserWindow creation, IPC handling, and executable launch |
| `preload.js` | Exposes `window.securityAPI.runAnalysis()` |
| `index.html` | Dashboard markup and Content Security Policy |
| `renderer-gsap.js` | Active renderer, XML parsing, search, pagination, alerts, and GSAP behavior |
| `gsap-theme.css` | Active product interface styling |
| `renderer.js` | Alternative renderer implementation |
| `styles.css` | Alternative frontend stylesheet |
| `package.json` | Runtime dependencies, scripts, and NSIS packaging configuration |

## 10 · Security Implementation

| Control | Actual implementation |
|:---|:---|
| Context isolation | Enabled in `main.js` |
| Node integration | Disabled in the BrowserWindow |
| Controlled IPC surface | Preload exposes only `runAnalysis()` |
| Content Security Policy | HTML restricts resources to `self` |
| Native executable check | Missing backend executable produces a structured error |
| Execution timeout | 120 seconds |
| Output buffer limit | 100 MB |
| Event handle cleanup | `EvtClose` releases event handles |
| Memory cleanup | `HeapFree` releases allocated backend memory |
| Failure reporting | `GetLastError` supplies native failure context |
| Process display | `windowsHide` reduces native console visibility |

<details>
<summary><strong>Security interpretation</strong></summary>

These controls reduce the renderer's privilege, constrain backend exposure, and improve process cleanup. They do not grant remote monitoring, prove data integrity, authenticate the user, or replace operating-system authorization. The Security Event Log may still require elevated privileges in the local Windows environment.

</details>

## 11 · Installation Guide

### Prerequisites

- Windows 10 or Windows 11
- Node.js and npm
- Administrator access when the Security channel requires elevated permissions
- Existing `backend/SECURITY.exe`

<details>
<summary><strong>Backend rebuild context</strong></summary>

The repository currently contains the compiled backend but no visible `.asm` source file. Rebuilding the native executable requires the original Assembly source, Microsoft Visual Studio Build Tools with MASM support, and the Windows SDK.

</details>

### 1 · Install dependencies

```powershell
npm install
```

### 2 · Verify the backend

```text
backend/SECURITY.exe
```

### 3 · Start the application

```powershell
npm start
```

Use an elevated PowerShell session if the Security Event Log is inaccessible with normal permissions.

### 4 · Run an analysis

1. Open **Security Dashboard**.
2. Select **Analyze Logs**.
3. Review total and category counts.
4. Search the event table.
5. Change pages through the pagination controls.
6. Select an event to inspect metadata and raw XML.
7. Review backend output if execution diagnostics are needed.

### 5 · Generate the Windows installer

```powershell
npm run dist
```

This executes `electron-builder --win nsis` and creates an NSIS Windows installer package.

## 12 · Threat Alert Logic

| Condition | Dashboard behavior |
|:---|:---|
| Failed logins > 0 | Adds a Failed Login Events alert |
| Privilege events > 0 | Adds a Special Privilege Events alert |
| Both counts equal 0 | Displays “No count-based alerts detected.” |

> **Important:** A failed login can result from an incorrect password or account mistake. Privilege assignment can be normal administrative behavior. The dashboard does not establish brute force, malicious access, or a confirmed incident.

## 13 · Limitations

- Event collection is manual and initiated by the user.
- Continuous real-time monitoring is not implemented.
- Alerts are count-based rather than correlated or scored.
- The application analyzes the local Windows computer.
- Remote computer collection is not implemented.
- Large XML output can increase processing and memory cost.
- CSV and PDF export are not implemented.
- The Assembly source file is absent from the inspected repository layout.

## 14 · Roadmap

The items below are future possibilities, not implemented features:

| Planned area | Proposed capability |
|:---|:---|
| Continuous monitoring | Subscribe to or periodically poll Windows Security events |
| Authentication patterns | Detect repeated failures by account or source address |
| IP investigation | Compare source addresses and identify repeated activity |
| Filtering | Add Event ID and date-range controls |
| Reporting | Export filtered records to CSV or PDF |
| Correlation | Combine authentication, privilege, and process events |
| Remote analysis | Support approved remote Windows hosts |

## 15 · Project Objectives

- Demonstrate 32-bit Assembly integration with a modern desktop application.
- Apply Windows Event Log APIs to local security data collection.
- Separate native collection, Electron process control, and frontend presentation.
- Process rendered XML into an understandable investigation view.
- Implement secure preload boundaries and controlled backend execution.
- Communicate alert conditions without overstating detection accuracy.

## 16 · Conclusion

Security Log Analyzer combines low-level Windows system programming with a focused Electron security dashboard. It demonstrates native event collection, XML processing, desktop IPC, responsive filtering, pagination, and count-based investigation in one technically cohesive application.

<div align="center">

<img src="assets/section-divider.gif" alt="" width="100%">

### SECURITY LOG ANALYZER

**Native Assembly · Windows Security · Desktop Investigation**

<sub>Version 1.0.0 · Windows 10 / Windows 11 · Electron Desktop Tool</sub>

<sub>Developed by Shehriyar Shamsi</sub>

</div>

<!-- Legacy README source retained below for repository history; the complete redesigned content above is the rendered documentation.
````markdown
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

**Native Assembly. Windows Security. Desktop Investigation.**

Developed by **Shehriyar Shamsi**

`<sub>`{=html}Version 1.0.0 · Windows Desktop Security
Tool`</sub>`{=html}
:::

-->
