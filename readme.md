# 🛡️ Security Log Analyzer

<h3 align="center">Windows Security Monitoring & Threat Detection System</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=00F5A0&center=true&vCenter=true&width=650&lines=Monitor+Windows+Security+Events;Analyze+Suspicious+Activities;Detect+Potential+Security+Threats;Stay+Aware.+Stay+Secure." alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-00C896?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Windows-7B61FF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-MASM%20Assembly-FFB000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Interface-Electron-9B59B6?style=for-the-badge" />
</p>

<p align="center">
  <b>A Windows desktop application for collecting, analyzing, and monitoring security events to identify suspicious activities and potential threats.</b>
</p>

---

## ⚡ Overview

**Security Log Analyzer** is a Windows-based security monitoring application developed using MASM Assembly Language and Electron.js.

It collects and analyzes Windows Security Event Logs, helping users understand system authentication activities, failed login attempts, privilege assignments, and process creation events through a centralized graphical interface.

The project combines low-level Assembly programming with a modern desktop interface to make Windows security log analysis more accessible.

## ✨ Key Features

| Feature | Description |
|---|---|
| 📥 System Log Collection | Collect Windows Security Event Logs. |
| 📂 Log File Analysis | Analyze existing security log files. |
| 🔐 Login Monitoring | Identify successful login activities. |
| 🚨 Failed Login Detection | Monitor unsuccessful authentication attempts. |
| 👑 Privilege Monitoring | Identify special privilege assignments. |
| ⚙️ Process Monitoring | Track process creation events. |
| 📊 Event Statistics | Display event counts and summaries. |
| 🔍 Event Details | Inspect individual security events. |
| 🖥️ Desktop Dashboard | Access security information through a graphical interface. |

## 🔎 Supported Windows Event IDs

The application focuses on the following Windows Security Events:

| Event ID | Event Name | Purpose |
|---|---|---|
| `4624` | Successful Logon | Detect successful login activities. |
| `4625` | Failed Logon | Identify unsuccessful login attempts. |
| `4672` | Special Privileges Assigned | Monitor privileged account activity. |
| `4688` | Process Creation | Track newly created processes. |

## 🧰 Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=windows,electron,js,html,css" alt="Technology Stack" />
</p>

- **MASM Assembly Language** – Core security log processing.
- **Electron.js** – Desktop application framework.
- **JavaScript** – Application logic and interface interaction.
- **HTML5** – Application structure.
- **CSS3** – Interface styling and animations.
- **Windows Event Logging API** – Access to Windows event records.

## 🏗️ Project Architecture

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
├── main.js
├── preload.js
├── renderer.js
├── renderer-gsap.js
├── gsap-theme.css
├── styles.css
│
├── package.json
├── package-lock.json
├── readme.md
└── .gitignore
```

## 🚀 Installation & Setup

### Option 1: Download the Installer

1. Visit the [Releases](https://github.com/MrShery/security-log-analyzer/releases) page.
2. Download **Security Log Analyzer Setup 1.0.0.exe**.
3. Run the installer.
4. Follow the installation instructions.
5. Launch Security Log Analyzer.

### Option 2: Run from Source

**Prerequisites**
- Windows 10/11
- Node.js and npm
- Required project dependencies

**Clone the repository**

```bash
git clone https://github.com/MrShery/security-log-analyzer.git
```

**Navigate to the project**

```bash
cd security-log-analyzer
```

**Install dependencies**

```bash
npm install
```

**Start the application**

```bash
npm start
```

## 📸 Application Preview

> Add your actual application screenshots here.

```md
![Dashboard](screenshots/dashboard.png)
![Security Events](screenshots/events.png)
![Event Details](screenshots/event-details.png)
```

## 🎯 Project Objectives

- Simplify Windows Security Event Log analysis.
- Monitor important authentication activities.
- Identify suspicious login behavior.
- Provide visibility into privileged activities.
- Present security events through an understandable desktop interface.
- Demonstrate the integration of Assembly Language with modern desktop application development.

## 🔮 Future Improvements

- Advanced suspicious activity detection.
- Real-time event monitoring improvements.
- Custom alerting and notifications.
- Advanced event filtering and searching.
- Exportable security reports.
- Additional Windows Security Event IDs.

## 👨‍💻 Developer

**Shehriyar Shamsi**

Cyber Security Student | Security Tool Developer

<p align="left">
  <a href="https://github.com/MrShery">
    <img src="https://img.shields.io/badge/GitHub-MrShery-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://github.com/MrShery/security-log-analyzer">
    <img src="https://img.shields.io/badge/Repository-Security%20Log%20Analyzer-00C896?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00F5A0,50:7B61FF,100:171923&height=120&section=footer" />
</p>

<p align="center">
  <b>Monitor Smart. Detect Early. Stay Secure. 🛡️</b>
</p>