\<!-- ========================================================= -->

\<!--              SECURITY LOG ANALYZER README                -->

\<!-- ========================================================= -->

\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=venom&height=260&text=SECURITY%20LOG%20ANALYZER&fontSize=48&fontColor=00FFC6&animation=fadeIn&stroke=00FFC6&strokeWidth=1&color=0:090D18,50:101B2D,100:090D18&desc=WINDOWS%20SECURITY%20MONITORING%20%7C%20THREAT%20DETECTION&descSize=14&descAlignY=70&descColor=A8B8C8](https://capsule-render.vercel.app/api?type=venom\&height=260\&text=SECURITY%20LOG%20ANALYZER\&fontSize=48\&fontColor=00FFC6\&animation=fadeIn\&stroke=00FFC6\&strokeWidth=1\&color=0:090D18,50:101B2D,100:090D18\&desc=WINDOWS%20SECURITY%20MONITORING%20%7C%20THREAT%20DETECTION\&descSize=14\&descAlignY=70\&descColor=A8B8C8)" width="100%" alt="Security Log Analyzer"/>

\<br/>

\<img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2500&pause=900&color=00FFC6&center=true&vCenter=true&width=700&lines=MONITOR+WINDOWS+SECURITY+EVENTS;ANALYZE+AUTHENTICATION+ACTIVITIES;IDENTIFY+SUSPICIOUS+BEHAVIOUR;VISUALIZE+SYSTEM+SECURITY+EVENTS](https://readme-typing-svg.demolab.com?font=JetBrains+Mono\&weight=600\&size=18\&duration=2500\&pause=900\&color=00FFC6\&center=true\&vCenter=true\&width=700\&lines=MONITOR+WINDOWS+SECURITY+EVENTS;ANALYZE+AUTHENTICATION+ACTIVITIES;IDENTIFY+SUSPICIOUS+BEHAVIOUR;VISUALIZE+SYSTEM+SECURITY+EVENTS)" alt="Animated typing introduction"/>

\<br/>

\<a href="[https://github.com/MrShery/security-log-analyzer](https://github.com/MrShery/security-log-analyzer)"> \<img src="[https://img.shields.io/badge/PROJECT-SECURITY%20LOG%20ANALYZER-00FFC6?style=for-the-badge&labelColor=101827](https://img.shields.io/badge/PROJECT-SECURITY%20LOG%20ANALYZER-00FFC6?style=for-the-badge\&labelColor=101827)" /> \</a> \<img src="[https://img.shields.io/badge/RELEASE-v1.0.0-7C5CFF?style=for-the-badge&labelColor=101827](https://img.shields.io/badge/RELEASE-v1.0.0-7C5CFF?style=for-the-badge\&labelColor=101827)"/> \<img src="[https://img.shields.io/badge/PLATFORM-WINDOWS-00B8D9?style=for-the-badge&labelColor=101827](https://img.shields.io/badge/PLATFORM-WINDOWS-00B8D9?style=for-the-badge\&labelColor=101827)"/> \<img src="[https://img.shields.io/badge/STATUS-STABLE-00C896?style=for-the-badge&labelColor=101827](https://img.shields.io/badge/STATUS-STABLE-00C896?style=for-the-badge\&labelColor=101827)"/>

\<br/>\<br/>

**An advanced desktop-based Windows security event analysis tool built with MASM Assembly Language and Electron.js.**

*Turning raw Windows security logs into understandable security insights.*

\<br/>

[**Explore Features**](#-core-capabilities) · [**Installation**](#-installation) · [**Architecture**](#-system-architecture) · [**Releases**](https://github.com/MrShery/security-log-analyzer/releases)

\</div>

---

## ◈ SYSTEM OVERVIEW

```text
┌──────────────────────────────────────────────────────────────┐
│                  SECURITY LOG ANALYZER                       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   WINDOWS SECURITY EVENT LOG                                 │
│              │                                               │
│              ▼                                               │
│   ┌──────────────────────────────┐                           │
│   │     EVENT COLLECTION         │                           │
│   │     Windows Event API        │                           │
│   └──────────────┬───────────────┘                           │
│                  │                                           │
│                  ▼                                           │
│   ┌──────────────────────────────┐                           │
│   │     MASM ASSEMBLY ENGINE     │                           │
│   │     Event Processing         │                           │
│   │     String Handling          │                           │
│   │     File I/O & Counters      │                           │
│   └──────────────┬───────────────┘                           │
│                  │                                           │
│                  ▼                                           │
│   ┌──────────────────────────────┐                           │
│   │      ELECTRON APPLICATION    │                           │
│   │      Data Presentation       │                           │
│   │      Event Statistics        │                           │
│   │      Interactive Dashboard   │                           │
│   └──────────────┬───────────────┘                           │
│                  │                                           │
│                  ▼                                           │
│   ┌──────────────────────────────┐                           │
│   │       SECURITY INSIGHTS      │                           │
│   │       Event Details          │                           │
│   │       Activity Summaries     │                           │
│   └──────────────────────────────┘                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## ◈ ABOUT THE PROJECT

**Security Log Analyzer** is a Windows desktop application developed to collect, process, and analyze Windows Security Event Logs.

The application combines low-level programming with a modern desktop interface to make security event analysis easier and more accessible.

Its backend uses **MASM Assembly Language**, while **Electron.js** provides the graphical user interface.

The system focuses on important Windows security activities, including:

- Successful and unsuccessful authentication attempts.
- Special privilege assignments.
- Process creation activities.
- Security event statistics and detailed event inspection.

The goal is to provide a centralized interface where users can examine important security activities without manually navigating through large volumes of Windows Event Viewer records.

---

## ◈ CORE CAPABILITIES

\<div align="center">

| \<img src="[https://img.shields.io/badge/01-00FFC6?style=flat-square](https://img.shields.io/badge/01-00FFC6?style=flat-square)"/> | **SYSTEM LOG COLLECTION**                                    |
| ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
|                                                                                                                                    | Collect security events directly from the Windows Event Log. |

| \<img src="[https://img.shields.io/badge/02-00FFC6?style=flat-square](https://img.shields.io/badge/02-00FFC6?style=flat-square)"/> | **LOG FILE ANALYSIS**                            |
| ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
|                                                                                                                                    | Analyze previously collected security log files. |

| \<img src="[https://img.shields.io/badge/03-00FFC6?style=flat-square](https://img.shields.io/badge/03-00FFC6?style=flat-square)"/> | **AUTHENTICATION MONITORING**                   |
| ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
|                                                                                                                                    | Examine successful and failed login activities. |

| \<img src="[https://img.shields.io/badge/04-00FFC6?style=flat-square](https://img.shields.io/badge/04-00FFC6?style=flat-square)"/> | **PRIVILEGE MONITORING**                                 |
| ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
|                                                                                                                                    | Inspect events related to special privilege assignments. |

| \<img src="[https://img.shields.io/badge/05-00FFC6?style=flat-square](https://img.shields.io/badge/05-00FFC6?style=flat-square)"/> | **PROCESS ACTIVITY MONITORING**  |
| ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
|                                                                                                                                    | Examine process creation events. |

| \<img src="[https://img.shields.io/badge/06-00FFC6?style=flat-square](https://img.shields.io/badge/06-00FFC6?style=flat-square)"/> | **EVENT ANALYTICS**                                            |
| ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
|                                                                                                                                    | Present event counts, summaries, and individual event details. |

\</div>

## ◈ WINDOWS SECURITY EVENT INTELLIGENCE

The application focuses on four important Windows Security Event IDs.

\<div align="center">

|                                                                  EVENT ID                                                                  | EVENT CATEGORY              | SECURITY SIGNIFICANCE                         |
| :----------------------------------------------------------------------------------------------------------------------------------------: | --------------------------- | --------------------------------------------- |
| \<img src="[https://img.shields.io/badge/4624-00C896?style=for-the-badge](https://img.shields.io/badge/4624-00C896?style=for-the-badge)"/> | Successful Logon            | Records successful authentication.            |
| \<img src="[https://img.shields.io/badge/4625-FF5252?style=for-the-badge](https://img.shields.io/badge/4625-FF5252?style=for-the-badge)"/> | Failed Logon                | Records unsuccessful authentication attempts. |
| \<img src="[https://img.shields.io/badge/4672-9B7CFF?style=for-the-badge](https://img.shields.io/badge/4672-9B7CFF?style=for-the-badge)"/> | Special Privileges Assigned | Records assignment of special privileges.     |
| \<img src="[https://img.shields.io/badge/4688-00B8D9?style=for-the-badge](https://img.shields.io/badge/4688-00B8D9?style=for-the-badge)"/> | Process Creation            | Records creation of new processes.            |

\</div>

> **Security Note:** These events provide useful visibility into system activity. Their presence alone does not establish that a security incident has occurred.

---

## ◈ SYSTEM ARCHITECTURE

```mermaid
flowchart TD
    A["Windows Operating System"] --> B["Windows Security Event Log"]
    B --> C["Windows Event Logging API"]
    C --> D["MASM Assembly Backend"]
    D --> E["Event Processing"]
    E --> F["Electron Main Process"]
    F --> G["Preload Layer"]
    G --> H["Renderer Interface"]
    H --> I["Security Dashboard"]
    H --> J["Event Statistics"]
    H --> K["Detailed Event Inspection"]

    style A fill:#101827,stroke:#00FFC6,color:#ffffff
    style B fill:#101827,stroke:#00FFC6,color:#ffffff
    style C fill:#101827,stroke:#00B8D9,color:#ffffff
    style D fill:#101827,stroke:#9B7CFF,color:#ffffff
    style E fill:#101827,stroke:#9B7CFF,color:#ffffff
    style F fill:#101827,stroke:#00B8D9,color:#ffffff
    style G fill:#101827,stroke:#00B8D9,color:#ffffff
    style H fill:#101827,stroke:#00FFC6,color:#ffffff
    style I fill:#101827,stroke:#00FFC6,color:#ffffff
    style J fill:#101827,stroke:#00FFC6,color:#ffffff
    style K fill:#101827,stroke:#00FFC6,color:#ffffff
```

### Processing Workflow

1. **Collection:** Security events are obtained from the Windows Event Logging interface or supplied log files.
2. **Processing:** The Assembly backend processes event information.
3. **Communication:** The Electron application handles the desktop application workflow.
4. **Presentation:** The renderer interface displays event information and statistics.
5. **Inspection:** Users can examine individual events and their details.

---

## ◈ TECHNOLOGY ECOSYSTEM

\<div align="center">

\<img src="[https://skillicons.dev/icons?i=windows,electron,js,html,css&theme=dark](https://skillicons.dev/icons?i=windows,electron,js,html,css\&theme=dark)" alt="Technology icons"/>

\<br/>\<br/>

\<img src="[https://img.shields.io/badge/MASM-Assembly%20Language-00FFC6?style=flat-square](https://img.shields.io/badge/MASM-Assembly%20Language-00FFC6?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/Electron-Desktop%20Framework-9B7CFF?style=flat-square](https://img.shields.io/badge/Electron-Desktop%20Framework-9B7CFF?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/JavaScript-Application%20Logic-F7DF1E?style=flat-square](https://img.shields.io/badge/JavaScript-Application%20Logic-F7DF1E?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/HTML5-Interface-E34F26?style=flat-square](https://img.shields.io/badge/HTML5-Interface-E34F26?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/CSS3-Visual%20Design-1572B6?style=flat-square](https://img.shields.io/badge/CSS3-Visual%20Design-1572B6?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/Windows%20API-Event%20Logging-00B8D9?style=flat-square](https://img.shields.io/badge/Windows%20API-Event%20Logging-00B8D9?style=flat-square)"/>

\</div>

| Technology                | Role                                              |
| ------------------------- | ------------------------------------------------- |
| MASM Assembly             | Backend event processing and low-level operations |
| Windows Event Logging API | Accessing Windows event records                   |
| Electron.js               | Desktop application framework                     |
| JavaScript                | Application logic and communication               |
| HTML5                     | User interface structure                          |
| CSS3                      | Interface design and visual styling               |

---

## ◈ INSTALLATION

### Method 01 — Windows Installer

The easiest way to use the application is through the Windows installer.

\<div align="center">

\<a href="[https://github.com/MrShery/security-log-analyzer/releases](https://github.com/MrShery/security-log-analyzer/releases)">
\<img src="[https://img.shields.io/badge/DOWNLOAD-WINDOWS%20RELEASE-00FFC6?style=for-the-badge&logo=windows&logoColor=101827](https://img.shields.io/badge/DOWNLOAD-WINDOWS%20RELEASE-00FFC6?style=for-the-badge\&logo=windows\&logoColor=101827)"/>
\</a>

\</div>

1. Open the [Releases Page](https://github.com/MrShery/security-log-analyzer/releases).
2. Download the Windows setup file for version `1.0.0`.
3. Run the installer.
4. Complete the installation process.
5. Launch Security Log Analyzer.

### Method 02 — Run from Source

**Requirements**

- Windows 10 or Windows 11.
- Node.js and npm.
- Git.
- Required Windows permissions for accessing Security Event Logs.

**1. Clone the repository**

```bash
git clone https://github.com/MrShery/security-log-analyzer.git
```

**2. Open the project directory**

```bash
cd security-log-analyzer
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the application**

```bash
npm start
```

> Some Windows Security Event Log operations may require elevated permissions or an appropriate security audit policy.

---

## ◈ PROJECT STRUCTURE

```text
Security-Log-Analyzer/
│
├── backend/
│   └── SECURITY.exe
│
├── documentation/
│   └── coal lab project documentation.docx
│
├── index.html
│
├── main.js
├── preload.js
│
├── renderer.js
├── renderer-gsap.js
├── gsap-theme.css
├── styles.css
│
├── package.json
├── package-lock.json
│
├── readme.md
└── .gitignore
```

---

## ◈ SECURITY & PERMISSIONS

Security Log Analyzer interacts with Windows Security Event Logs. Access to these records may depend on Windows permissions, audit configuration, and system policies.

Recommended practices:

- Run the application with only the permissions required for the selected operation.
- Use authorized Windows systems.
- Protect sensitive log information.
- Avoid sharing logs containing usernames, IP addresses, or other private information.
- Verify suspicious activities using additional evidence before treating them as confirmed threats.

---

## ◈ ROADMAP

The following items represent potential future improvements, not necessarily implemented features.

- [ ] Enhanced real-time monitoring.
- [ ] Advanced suspicious activity correlation.
- [ ] Custom security alerts.
- [ ] Advanced event filtering.
- [ ] Exportable security reports.
- [ ] Additional Windows Security Event IDs.
- [ ] Improved event search and investigation workflows.

---

## ◈ RELEASE INFORMATION

\<div align="center">

\<img src="[https://img.shields.io/badge/CURRENT%20VERSION-1.0.0-00FFC6?style=for-the-badge&labelColor=101827](https://img.shields.io/badge/CURRENT%20VERSION-1.0.0-00FFC6?style=for-the-badge\&labelColor=101827)"/>

### Security Log Analyzer — Initial Release

The initial release provides the core desktop application for Windows Security Event Log collection, processing, and analysis.

\<a href="[https://github.com/MrShery/security-log-analyzer/releases](https://github.com/MrShery/security-log-analyzer/releases)">
\<img src="[https://img.shields.io/badge/VIEW%20ALL%20RELEASES-7B61FF?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/VIEW%20ALL%20RELEASES-7B61FF?style=for-the-badge\&logo=github\&logoColor=white)"/>
\</a>

\</div>

---

## ◈ DEVELOPER

\<div align="center">

\<img src="[https://github.com/MrShery.png](https://github.com/MrShery.png)" width="130" style="border-radius:50%;" alt="Developer GitHub avatar"/>

### Shehriyar Shamsi

**Cyber Security Student | Security Tool Developer**

Building practical security tools by combining system-level programming with modern application development.

\<a href="[https://github.com/MrShery](https://github.com/MrShery)">
\<img src="[https://img.shields.io/badge/GITHUB-MrShery-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GITHUB-MrShery-181717?style=for-the-badge\&logo=github)"/>
\</a>

\<a href="[https://github.com/MrShery/security-log-analyzer](https://github.com/MrShery/security-log-analyzer)">
\<img src="[https://img.shields.io/badge/PROJECT-REPOSITORY-00FFC6?style=for-the-badge&logo=github&logoColor=101827](https://img.shields.io/badge/PROJECT-REPOSITORY-00FFC6?style=for-the-badge\&logo=github\&logoColor=101827)"/>
\</a>

\</div>

---

\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:00FFC6,50:101827,100:7B61FF&height=150&section=footer&animation=fadeIn](https://capsule-render.vercel.app/api?type=waving\&color=0:00FFC6,50:101827,100:7B61FF\&height=150\&section=footer\&animation=fadeIn)" width="100%"/>

### `MONITOR  •  ANALYZE  •  UNDERSTAND  •  SECURE`

**Security Log Analyzer v1.0.0**

\<sub>Built with Assembly Language, Electron.js, and a passion for Cyber Security.\</sub>

\</div>
