 <div align="center">

<!-- Animated Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:09090B,50:172554,100:2563EB&height=190&section=header&text=SECURITY%20LOG%20ANALYZER&fontSize=38&fontColor=FFFFFF&fontAlignY=38&desc=Windows%20Security%20Log%20Analysis%20%26%20Threat%20Detection&descAlignY=60&descSize=14&animation=fadeIn" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3000&pause=900&color=60A5FA&center=true&vCenter=true&width=650&lines=Native+MASM+Assembly+Backend;Windows+Event+Log+Analysis;Electron+Desktop+Application;Security+Event+Investigation" alt="Typing SVG" />

<br/>

![Version](https://img.shields.io/badge/VERSION-1.0.0-2563EB?style=for-the-badge)
![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS-0F766E?style=for-the-badge&logo=windows&logoColor=white)
![Backend](https://img.shields.io/badge/BACKEND-MASM_ASSEMBLY-7C3AED?style=for-the-badge)
![Frontend](https://img.shields.io/badge/FRONTEND-ELECTRON-47848F?style=for-the-badge&logo=electron&logoColor=white)

<br/>

**A Windows Desktop Security Analysis Tool**

*Bringing low-level Assembly programming and modern desktop technology together to simplify Windows Security Event investigation.*

</div>

---

## 01. Project Overview

**Security Log Analyzer** is a Windows desktop security monitoring and analysis application developed using **32-bit x86 MASM Assembly Language** and **Electron**.

Windows automatically records security-related activities, including successful logins, failed authentication attempts, privilege assignments, and process creation. However, manually investigating these records through Windows Event Viewer can become time-consuming when dealing with large numbers of events.

Security Log Analyzer simplifies this process by combining a native Assembly-based backend with a modern desktop dashboard.

The application reads selected Windows Security Events, extracts their XML information, calculates event statistics, and presents the results through a searchable and interactive interface.

### Core Architecture

| Component | Technology | Responsibility |
|:---|:---|:---|
| Backend Engine | MASM x86 Assembly | Windows Security Event collection and processing |
| Operating System Interface | Windows API | Memory management and system operations |
| Event Collection | Windows Event Log API | Querying and rendering security events |
| Desktop Runtime | Electron | Application window and backend execution |
| User Interface | HTML, CSS, JavaScript | Dashboard, search, pagination and event details |
| Animation Engine | GSAP | Interface transitions and visual animations |

---

## 02. Key Features

### Security Event Collection
- One-click Windows Security Log analysis.
- Native Assembly-based event collection.
- Filtered collection of four selected Windows Event IDs.
- XML rendering of individual security records.

### Interactive Security Dashboard
- Total recognized event statistics.
- Successful and failed login summaries.
- Special privilege event monitoring.
- Process creation event statistics.
- Basic count-based threat alerts.

### Event Investigation
- Search by Event ID.
- Search by username and computer name.
- Search by source IP address.
- Filter through logon type and process name.
- Search using event date information.
- Pagination with 25 records per page.

### Detailed Event Inspection
- Individual event record inspection.
- Record ID and username information.
- Computer and logon type details.
- Source IP and process information.
- Complete raw XML event data.
- Raw backend execution output.

### User Experience
- Modern Electron desktop interface.
- GSAP-powered interface animations.
- Animated dashboard statistics.
- Smooth visual transitions.
- Interactive event investigation workflow.

---

## 03. Security Events Analyzed

The application focuses on four important Windows Security Event IDs.

| Event ID | Event Name | Security Significance |
|:---:|:---|:---|
| `4624` | Successful Logon | Records successful user or system account authentication. |
| `4625` | Failed Logon | Records unsuccessful authentication attempts. |
| `4672` | Special Privileges Assigned | Identifies logon sessions assigned special privileges. |
| `4688` | Process Creation | Records the creation of a new process. |

These events provide useful information for reviewing authentication activity, privileged sessions, and process execution.

---

## 04. System Architecture

The project follows a backend-to-frontend execution model.

The MASM backend communicates directly with the Windows Event Log API, while Electron manages application execution and transfers the collected information to the dashboard.

### Processing Workflow

```mermaid
flowchart TD
    A([User Launches Application]) --> B[Electron Desktop Application]
    B --> C[Analyze Logs Button]
    C --> D[Preload Secure Bridge]
    D --> E[Electron Main Process]
    E --> F[Execute SECURITY.exe]
    F --> G[MASM Assembly Backend]
    G --> H[Windows Event Log API]
    H --> I[Query Selected Event IDs]
    I --> J[Read Events in Batches]
    J --> K[Render Full XML Data]
    K --> L[Analyze and Count Events]
    L --> M[Convert UTF-16 to UTF-8]
    M --> N[Return Backend Output]
    N --> O[Parse XML in Renderer]
    O --> P[Update Dashboard]
    P --> Q[Search, Pagination and Investigation]
```

### Execution Sequence

1. The user clicks **Analyze Logs**.
2. The dashboard calls `runAnalysis()` through the preload bridge.
3. Electron executes the compiled `SECURITY.exe` backend.
4. MASM queries the Windows Security Event Log.
5. Selected events are retrieved in batches.
6. Event information is rendered into XML.
7. The backend calculates event counts and converts output to UTF-8.
8. Electron returns the collected information to the frontend.
9. The renderer parses the XML and updates dashboard statistics, alerts, and event records.

---

## 05. Technology Stack

<div align="center">

| Technology | Purpose |
|:---:|:---|
| ![Assembly](https://img.shields.io/badge/MASM-512BD4?style=flat-square) | Native x86 backend development |
| ![Windows](https://img.shields.io/badge/Windows_API-0078D4?style=flat-square&logo=windows) | System-level functionality |
| ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron) | Desktop application runtime |
| ![Node](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) | Backend process execution |
| ![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) | Dashboard structure |
| ![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) | Interface styling |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | Application logic |
| ![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black) | UI animations |

</div>

### Important Windows APIs

| API / Procedure | Purpose |
|:---|:---|
| `EvtQuery` | Queries Windows Event Log records |
| `EvtNext` | Retrieves event records in batches |
| `EvtRender` | Renders event information into XML |
| `EvtClose` | Closes event handles |
| `HeapAlloc` | Allocates memory |
| `HeapFree` | Releases allocated memory |
| `GetLastError` | Retrieves Windows error information |
| `WideCharToMultiByte` | Converts UTF-16 data into UTF-8 |

---

## 06. Project Structure

```text
Security-Log-Analyzer/
│
├── backend/
│   └── SECURITY.exe
│
├── security.asm
│
├── main.js
├── preload.js
│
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
│
└── README.md
```

### Important Files

| File | Description |
|:---|:---|
| `security.asm` | MASM source code for the native backend. |
| `SECURITY.exe` | Compiled Assembly executable. |
| `main.js` | Electron main process and backend execution. |
| `preload.js` | Controlled communication bridge. |
| `index.html` | Dashboard structure. |
| `renderer-gsap.js` | Frontend logic and GSAP animations. |
| `gsap-theme.css` | Active dashboard styling. |
| `renderer.js` | Alternative standard renderer. |
| `styles.css` | Alternative standard stylesheet. |
| `package.json` | Dependencies, scripts and packaging configuration. |

---

## 07. Security and Error Handling

Security and resource management are important parts of the implementation.

**Backend Resource Management**
- Allocated memory is released using `HeapFree`.
- Windows event handles are closed using `EvtClose`.
- Windows API failures are checked through error codes.

**Electron Security**
- Context isolation is enabled.
- Node integration is disabled in the renderer.
- A controlled preload bridge exposes the required functionality.
- Content Security Policy is configured in the application.

**Execution Protection**
- Backend executable existence is checked before execution.
- Backend execution uses a two-minute timeout.
- Output buffer is limited to 100 MB.
- Execution errors are returned for investigation.

---

## 08. Installation and Setup

### Prerequisites

| Requirement | Specification |
|:---|:---|
| Operating System | Windows 10 / Windows 11 |
| Runtime | Node.js and npm |
| Permissions | Administrator privileges for Security Log access |
| Backend | `SECURITY.exe` |
| Optional Development Tools | Visual Studio Build Tools, MASM and Windows SDK |

### Step 1 — Clone Repository

```bash
git clone https://github.com/MrShery/security-log-analyzer.git
```

### Step 2 — Enter Project Directory

```bash
cd security-log-analyzer
```

### Step 3 — Install Dependencies

```bash
npm install
```

### Step 4 — Verify Backend

Ensure that the compiled Assembly executable exists:

```text
backend/SECURITY.exe
```

### Step 5 — Launch Application

Open the terminal as Administrator and execute:

```bash
npm start
```

### Step 6 — Build Windows Installer

To generate the Windows installer:

```bash
npm run dist
```

The installer is configured through `electron-builder` using the NSIS target.

---

## 09. Threat Alert Logic

The application currently uses straightforward count-based alert rules.

| Condition | Dashboard Response |
|:---|:---|
| Failed Logins greater than 0 | Displays failed login alert |
| Special Privileges greater than 0 | Displays privilege activity alert |
| Both counts equal 0 | Displays no count-based alerts |

**Important:** These alerts indicate activities that may require investigation. They do not independently confirm malicious activity or prove that a system has been compromised.

---

## 10. Current Limitations

The current version has the following limitations:

- **Manual Scanning:** Security events are collected when the user initiates a scan, not through continuous real-time monitoring.
- **Basic Detection Rules:** Alerts are based on event counts rather than advanced behavioral analysis.
- **Local Analysis:** The application analyzes the local computer's Security Event Log.
- **Output Processing:** Processing and displaying large amounts of raw XML data may take additional time.

### Future Development

Potential improvements include:

- Real-time Windows Security Event monitoring.
- Repeated failed-login pattern detection.
- IP-based suspicious activity analysis.
- Custom event ID and date-range filtering.
- CSV and PDF report generation.
- Enhanced security alert correlation.

---

## 11. Project Objectives

The project demonstrates the practical integration of:

- Low-level Assembly Language Programming.
- Windows system programming and API interaction.
- Windows Security Event Log investigation.
- Native executable integration with Electron.
- Secure communication between desktop processes.
- XML-based event parsing and processing.
- Interactive dashboards and GSAP animations.

---

## 12. Conclusion

Security Log Analyzer demonstrates how low-level system programming can be integrated with modern desktop application development.

By implementing the backend in **32-bit x86 MASM Assembly**, the application directly interacts with Windows Event Log APIs to retrieve and process selected security records.

The Electron frontend transforms this backend output into an accessible dashboard where users can examine authentication events, privilege assignments, and process creation activity.

The project provides a practical example of combining Assembly Language Programming, Windows APIs, and modern JavaScript-based desktop technologies into one functional security analysis system.

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,50:172554,100:09090B&height=110&section=footer" />

**SECURITY LOG ANALYZER**

*Built with Assembly, Windows APIs and Electron.*

**Developed by Shehriyar Shamsi**

</div>