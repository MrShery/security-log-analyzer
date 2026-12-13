::: {align="center"}
`<img src="assets/security-log-analyzer-banner.gif" alt="Security Log Analyzer animated banner" width="100%">`{=html}

### Windows Security Log Analysis & Threat Detection

**A native MASM backend meets a modern Electron desktop application.**

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Release-1.0.0-2563EB?style=for-the-badge" alt="Version 1.0.0">`{=html}
`<img src="https://img.shields.io/badge/Platform-Windows-0F766E?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">`{=html}
`<img src="https://img.shields.io/badge/Backend-MASM%20x86-7C3AED?style=for-the-badge" alt="MASM x86">`{=html}
`<img src="https://img.shields.io/badge/Desktop-Electron-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron">`{=html}
```{=html}
</p>
```
[Overview](#-overview) · [Features](#-features) ·
[Architecture](#-system-architecture) · [Installation](#-installation) ·
[Limitations](#-current-limitations)
:::

------------------------------------------------------------------------

## ◈ Overview

**Security Log Analyzer** is a Windows desktop application that collects
and presents selected Windows Security Event Log records through an
interactive dashboard.

Windows records important activities such as successful logons, failed
logons, special privilege assignments, and process creation. Reviewing
these records manually in Event Viewer can be time-consuming. This
project streamlines that review by combining:

-   **MASM x86 Assembly backend** --- queries Windows Security Event
    Logs, renders event XML, and calculates event counts.
-   **Electron desktop frontend** --- launches the backend and presents
    searchable event data, summaries, alerts, and detailed records.

The application is designed for local, user-initiated security log
analysis. It does not claim to provide continuous real-time monitoring.

## ◈ Features

  -----------------------------------------------------------------------
  Capability                          What it does
  ----------------------------------- -----------------------------------
  One-click analysis                  Starts a scan of selected Windows
                                      Security events

  Summary dashboard                   Displays total recognized events
                                      and category counts

  Event categorization                Separates successful logons, failed
                                      logons, privilege events, and
                                      process creation

  Count-based alerts                  Highlights failed logons and
                                      special privilege events when their
                                      counts are above zero

  Search                              Searches event records by Event ID,
                                      username, computer, IP address,
                                      logon type, process name, or date

  Pagination                          Displays 25 records per page

  Event inspection                    Shows record metadata and the
                                      complete raw XML for a selected
                                      event

  Backend output                      Displays the raw text returned by
                                      the MASM executable

  Animated interface                  Uses GSAP for dashboard and
                                      interface animations
  -----------------------------------------------------------------------

## ◈ Windows Events Analyzed

  ------------------------------------------------------------------------
              Event ID             Event               Meaning
  -------------------------------- ------------------- -------------------
               `4624`              Successful Logon    A user or system
                                                       account logged on
                                                       successfully

               `4625`              Failed Logon        An authentication
                                                       attempt failed

               `4672`              Special Privileges  A logon session
                                   Assigned            received special
                                                       privileges

               `4688`              Process Creation    A new process was
                                                       created
  ------------------------------------------------------------------------

These event records provide useful investigation context. An event by
itself is not proof of malicious activity.

## ◈ System Architecture

The application uses a native backend and a separated Electron renderer.

``` mermaid
flowchart TD
    A["User clicks Analyze Logs"] --> B["Electron Renderer"]
    B --> C["Preload Bridge"]
    C --> D["Electron Main Process"]
    D --> E["SECURITY.exe"]
    E --> F["MASM x86 Backend"]
    F --> G["Windows Event Log API"]
    G --> H["Query Event IDs 4624, 4625, 4672, 4688"]
    H --> I["Retrieve events in batches"]
    I --> J["Render XML and count events"]
    J --> K["Convert UTF-16 to UTF-8"]
    K --> L["Return backend output"]
    L --> M["Parse XML in renderer"]
    M --> N["Dashboard, alerts and event table"]
    N --> O["Search, pagination and event details"]
```

### Analysis sequence

1.  The user starts analysis from the dashboard.
2.  The renderer calls `window.securityAPI.runAnalysis()` through
    `preload.js`.
3.  The Electron main process checks for `backend/SECURITY.exe` and
    executes it.
4.  The MASM backend queries the Windows `Security` channel using
    `EvtQuery`.
5.  Matching records are retrieved in batches through `EvtNext`.
6.  `EvtRender` obtains the XML representation of each event.
7.  The backend extracts event IDs, updates counters, and converts
    output from UTF-16 to UTF-8.
8.  Electron returns the output to `renderer-gsap.js`.
9.  The renderer parses XML blocks and updates the dashboard and
    investigation views.

## ◈ Technology Stack

  -----------------------------------------------------------------------
  Technology                          Role
  ----------------------------------- -----------------------------------
  MASM (32-bit x86)                   Native Assembly backend

  Windows Event Log API               Event querying, retrieval,
                                      rendering, and handle management

  Windows API / `kernel32`            Memory allocation, cleanup, error
                                      handling, and text conversion

  Electron                            Windows desktop application runtime

  Node.js                             Main-process execution and
                                      application integration

  HTML5                               Dashboard structure

  CSS3                                Interface styling

  JavaScript                          Parsing, search, pagination, and UI
                                      logic

  GSAP / ScrollTrigger                Interface animations and visual
                                      transitions

  electron-builder                    Windows NSIS installer packaging
  -----------------------------------------------------------------------

### Windows API functions

  Function                   Purpose
  -------------------------- -----------------------------------------
  `EvtQuery`                 Queries event records
  `EvtNext`                  Retrieves matching records
  `EvtRender`                Renders event XML
  `EvtClose`                 Closes event handles
  `HeapAlloc` / `HeapFree`   Allocates and releases memory
  `GetLastError`             Retrieves Windows API error information
  `WideCharToMultiByte`      Converts UTF-16 text to UTF-8

## ◈ Project Structure

``` text
Security-Log-Analyzer/
│
├── backend/
│   └── SECURITY.exe
│
├── security.asm
├── main.js
├── preload.js
├── index.html
│
├── renderer-gsap.js
├── gsap-theme.css
│
├── renderer.js
├── styles.css
│
├── package.json
├── package-lock.json
└── README.md
```

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `security.asm`                      MASM source for querying and
                                      processing Windows events

  `backend/SECURITY.exe`              Compiled Assembly backend

  `main.js`                           Creates the Electron window and
                                      runs the backend

  `preload.js`                        Exposes the controlled
                                      `runAnalysis()` bridge

  `index.html`                        Dashboard markup

  `renderer-gsap.js`                  Active renderer logic, XML parsing,
                                      search, pagination, and GSAP
                                      animations

  `gsap-theme.css`                    Active dashboard stylesheet

  `renderer.js` / `styles.css`        Alternative non-GSAP frontend files

  `package.json`                      Project metadata, scripts,
                                      dependencies, and packaging
                                      configuration
  -----------------------------------------------------------------------

## ◈ Security & Resource Handling

The implementation includes several safeguards:

-   **Memory cleanup:** Backend allocations are released with
    `HeapFree`.
-   **Event handle cleanup:** Windows event handles are closed with
    `EvtClose`.
-   **API error handling:** Windows API failures are reported using
    error information from `GetLastError`.
-   **Electron isolation:** `contextIsolation` is enabled and
    `nodeIntegration` is disabled.
-   **Controlled bridge:** The renderer accesses backend execution
    through the preload API.
-   **Content Security Policy:** The application defines a CSP in
    `index.html`.
-   **Execution checks:** The main process checks whether the backend
    executable exists before launching it.
-   **Execution limits:** Backend execution has a two-minute timeout and
    a 100 MB output buffer.

## ◈ Installation

### Requirements

-   Windows 10 or Windows 11.
-   Node.js and npm.
-   Administrator privileges to access the Windows Security Event Log.
-   The compiled `backend/SECURITY.exe` file.

To rebuild the Assembly backend from source, Microsoft Visual Studio
Build Tools with MASM and the Windows SDK are required.

### 1. Clone the repository

``` bash
git clone https://github.com/MrShery/security-log-analyzer.git
cd security-log-analyzer
```

### 2. Install dependencies

``` bash
npm install
```

### 3. Verify the backend

Make sure this file exists:

``` text
backend/SECURITY.exe
```

### 4. Run the application

Open a terminal with the required permissions in the project directory:

``` bash
npm start
```

### 5. Build the Windows installer

``` bash
npm run dist
```

The project uses `electron-builder` with the NSIS target for Windows
installer packaging.

## ◈ Threat Alert Logic

The current dashboard uses simple count-based conditions:

  -----------------------------------------------------------------------
  Condition                           Dashboard result
  ----------------------------------- -----------------------------------
  Failed logins \> 0                  Displays the failed-login event
                                      count

  Special privilege events \> 0       Displays the privilege-event count
                                      and a review suggestion

  Both counts are 0                   Displays that no count-based alerts
                                      were detected
  -----------------------------------------------------------------------

> **Interpretation note:** A failed login can result from a mistyped
> password, and special privilege activity can be normal administrative
> or Windows activity. Alerts are investigation starting points, not
> confirmed attack findings.

## ◈ Current Limitations

-   **Manual scanning:** Events are collected when the user initiates a
    scan; continuous real-time monitoring is not implemented.
-   **Basic alert rules:** Current alerts are count-based and do not
    establish brute-force patterns or malicious IP activity.
-   **Local computer scope:** The application reads logs from the
    computer on which it runs.
-   **Large output:** Rendering full XML for many matching events can
    increase processing time.

### Future development

-   Real-time Windows Security Event monitoring.
-   Repeated failed-login pattern analysis.
-   IP-based suspicious activity investigation.
-   Event ID and date-range filters.
-   CSV and PDF report export.
-   Enhanced alert correlation.

## ◈ Project Purpose

This project demonstrates the integration of low-level and desktop
application technologies:

-   x86 Assembly Language Programming.
-   Windows system API interaction.
-   Windows Security Event Log analysis.
-   Native executable integration with Electron.
-   Controlled communication between Electron processes.
-   XML parsing and event processing.
-   Interactive dashboard development and GSAP animation.

------------------------------------------------------------------------

::: {align="center"}
### SECURITY LOG ANALYZER

**Native Assembly. Windows Security. Desktop Investigation.**

Developed by **Shehriyar Shamsi**

`<sub>`{=html}Version 1.0.0 · Windows Desktop Security
Tool`</sub>`{=html}
:::
