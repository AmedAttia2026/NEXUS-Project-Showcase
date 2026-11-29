<p align="center">
  <img src="images/nexus-logo.png" alt="NEXUS logo" width="140">
</p>

<h1 align="center">NEXUS</h1>

<p align="center">
  <strong>A secure examination and lab management platform, built and operated at Borg Al Arab Technological University.</strong>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-Server%20%2B%20Socket.IO-000000?style=for-the-badge&logo=flask&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white">
  <img alt="Desktop" src="https://img.shields.io/badge/Desktop-Windows%20Agent-0078D6?style=for-the-badge&logo=windows&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/Status-In%20Production-2ea44f?style=for-the-badge">
</p>

<p align="center">
  <img alt="OSPF" src="https://img.shields.io/badge/OSPF-Multi--Area-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="EIGRP" src="https://img.shields.io/badge/EIGRP-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="BGP" src="https://img.shields.io/badge/BGP-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="VLAN" src="https://img.shields.io/badge/VLAN-802.1Q-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="STP" src="https://img.shields.io/badge/STP-PortFast_%2B_UplinkFast-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="EtherChannel" src="https://img.shields.io/badge/EtherChannel-LACP-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="FHRP" src="https://img.shields.io/badge/FHRP-HSRP_%C2%B7_VRRP_%C2%B7_GLBP-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="DHCP" src="https://img.shields.io/badge/DHCP-Snooping_%2B_DAI-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="Security" src="https://img.shields.io/badge/Security-ACL_%C2%B7_AAA_%C2%B7_VPN-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
</p>

---

## What is NEXUS?

NEXUS is the platform that runs the daily workflow of the university's computer labs. It is four connected systems sharing one server and one database:

1. **Secure Examination System** - cheat-resistant exams delivered to every workstation, graded automatically, with full reporting.
2. **Attendance System** - seat-based check-in locked to each student's device.
3. **Live Screen** - the instructor's screen broadcast to the whole lab, with a moderated live chat.
4. **Lab Control Center** - remote administration of every lab machine: screens, mouse and keyboard, power, USB, network access, and file distribution.

The source code is private by design (it powers real exams). This repository documents the systems: what they do, how they look, and the network they run on. Every screenshot below uses dummy data.

Everything starts from one home screen. The main console ties the four systems together and shows the platform state at a glance:

<p align="center"><img src="images/lab-control-home.png" alt="NEXUS main console home" width="1000"></p>

## The network behind it

NEXUS runs on infrastructure that I designed and set up for the university's labs:

![CLI configuration of the campus switch fabric](images/cli-configuration.png)

*CLI session on the switching fabric: lab and service VLANs (lab networks, voice, cameras, management, servers) provisioned and verified on the wire.*

- **3 Cisco routers** and **38 switches**
- **6 labs** with **120 workstations**
- **VLAN segmentation** between labs and services
- **Multi-area OSPF** routing
- **Network security** policies controlling traffic between segments

The platform's access control layer sits directly on top of this segmentation: the same subnets that isolate the labs on the wire also decide who can open the exam pages, who can reach the admin settings, and which devices receive files.

---

## 1. Secure Examination System

The core of NEXUS. Paper exams, printed answer sheets, and manual proctoring are replaced by a locked-down digital exam that the server delivers, watches, and grades by itself.

### The exam, as the student sees it

Students sign in with their name and 7-digit academic ID before anything else:

<p align="center"><img src="images/exam-signin.png" alt="Exam system sign-in page" width="1000"></p>

- The exam runs in a **locked fullscreen mode**. Leaving fullscreen, switching to another application, or reaching for the internet during the exam raises a **violation**, recorded with its reason.
- **Three violations and the exam is over**: the server auto-submits the paper and flags the student record as cheating, so the attempt is preserved exactly as it happened instead of silently discarded.
- Each exam is **generated from per-section rules** (how many questions from each topic sheet), so papers are randomized per student and two neighbors never work on the same set.
- Two timer modes: a **unified timer** started by the server for the whole room, or an **individual timer** per student.
- **Separate scoring weights** for MCQ and True/False questions, set from the admin panel.

The question page, with the live timer and exam progress always on screen:

<p align="center"><img src="images/exam-secure-mode.png" alt="Secure exam mode: question page with timer" width="1000"></p>

The moment a paper is submitted it is **graded automatically**, and the student gets a **short, time-limited review** of the result: the final grade, and the correct answer highlighted under every mistake, before the page locks itself:

<p align="center"><img src="images/result-details.png" alt="Student result with mistakes review" width="1000"></p>

Students register with their name and 7-digit academic ID, and confirm their details inside a short edit window before the record locks:

<p align="center"><img src="images/registration-confirmation.png" alt="Registration confirmation" width="1000"></p>

### Question management

- Question sheets organized by section, with the MCQ and True/False counts of each sheet visible at a glance.
- **Bulk import from DOCX files or pasted text**, with smart parsing of questions, options, and correct answers - a full exam bank loads in seconds.
- Append or replace modes per section, plus manual editing of any question.

<p align="center"><img src="images/question-management.png" alt="Question management" width="1000"></p>

### Reports and grading

Everything the system records can be turned into a document the department actually uses:

- **Automatic grading** the moment a paper is submitted, with the full answer history stored per student.
- **Mistake review**: the student's result view highlights the correct answer under every mistake, and the admin side of the same review lets the instructor inspect any student's paper question by question.
- **One-click Excel export**: a formatted grade sheet ("Marks out of 10") with styled headers, frozen panes, and the same column layout as the university's official mark sheets - Academic ID, Name, Group, Class, Team/lab, Mark - so the export drops straight into the existing workflow. Cheat-flagged records export as a zero.
- **Formal cheat reports**: the admin can file a report with a reason on any student record; it is stored as a permanent security-violation entry on that record.

<p align="center"><img src="images/mistakes-review.png" alt="Admin mistakes review" width="1000"></p>

### Administration and access control

- The **admin dashboard** handles registration, session control, export, and cleanup from one page.
- **Network ACL rules per lab subnet** (allow/deny) decide which labs - or the hotspot - can reach the exam server at all, so entire labs can be enabled or cut off in one move.
- Admin pages and settings are only reachable from admin subnets.

<p align="center"><img src="images/admin-dashboard.png" alt="Admin dashboard" width="1000"></p>

<p align="center"><img src="images/network-access-control.png" alt="Network access control" width="1000"></p>

---

## 2. Attendance System

Students check in from their own seats with their name and academic ID; each workstation is locked to the student using it, so attendance doubles as the device registry the other systems rely on.

---

## 3. Live Screen

The instructor's window into the room during a practical session, run from the admin console.

- **One click starts broadcasting** the instructor's screen to every connected student - slides, a Packet Tracer demo, or a live walkthrough, with no projector and no crowding around one monitor.
- **Moderated live chat** with named messages, student IDs, admin badges, replies, sound control, and a chat lock when the room needs to focus.
- **Session statistics** live on the admin panel: how many students are online and how many messages were sent.
- **Exportable session reports** in formatted Excel: a students-only sheet (names, IDs, attendance) or the full report with the complete message log - every message with its sender, time, and reply context, styled and ready to archive.

Students join by name and academic ID:

<p align="center"><img src="images/live-screen-welcome.png" alt="Live screen welcome" width="1000"></p>

The admin console mid-broadcast: the lecture slide streaming to the room, session stats and controls on the left, the moderated chat on the right:

<p align="center"><img src="images/live-screen-active.png" alt="Live screen admin console while broadcasting" width="1000"></p>

The same console before the broadcast starts, ready to go live:

<p align="center"><img src="images/live-screen-console.png" alt="Live screen console, ready to start" width="1000"></p>

---

## 4. Lab Control Center

The admin console for the machines themselves, running on the instructor's workstation with a client agent on every lab PC. Think of it as Group Policy for the whole lab, plus eyes and hands on every machine, all in one window.

### Monitoring

**Live screen grid**: every workstation's screen, streaming into one dashboard, with per-device actions (manage apps, rename, shut down). The global policy bar across the top blocks or allows Windows Settings, USB ports, and Wi-Fi/Ethernet on every lab machine with one button each:

<p align="center"><img src="images/lab-monitor-grid.png" alt="Lab monitor grid with policy toggles" width="1000"></p>

### Application control and policies

- **Manage apps per device**: pull the live list of running applications from any machine, kill any of them remotely, and lock or unlock the device.
- **Application whitelist**: lock the entire network to a selected set of allowed applications in one move - the lab-software equivalent of a Group Policy software restriction, applied from this console instead of a domain controller.
- **Per-lab power actions**: shut down an entire lab at once, behind an admin password.

<p align="center"><img src="images/lab-manage-apps.png" alt="Manage running apps on a lab PC" width="1000"></p>

<p align="center"><img src="images/lab-app-whitelist.png" alt="Network-wide application whitelist" width="1000"></p>

### Remote control

Focus any machine and **take over its mouse and keyboard** directly from the console - the instructor fixes the student's problem without leaving his seat:

<p align="center"><img src="images/lab-remote-control.png" alt="Remote mouse and keyboard control of a lab machine" width="1000"></p>

### Secure file sharing

Share a file to specific devices or the whole network; targeted shares are verified against each machine's unchangeable hardware ID, so only the intended machines can download:

<p align="center"><img src="images/lab-file-sharing.png" alt="Secure file sharing" width="1000"></p>

---

## Device identity across the platform

Every machine that touches NEXUS is bound to a **hardware ID (HWID)**. When a device changes hands, the system does not assume - it asks: a **pending approval queue** shows the admin exactly which device is requesting access, from which IP, and which student was using it before, with one-tap approve or deny.

<p align="center"><img src="images/pending-approvals.png" alt="Pending device approvals" width="1000"></p>

## Tech Stack

- **Backend:** Python, Flask, Flask-SocketIO, SQLite
- **Desktop:** pywebview (server console), Windows client agents for device control
- **Frontend:** vanilla HTML/CSS/JavaScript
- **Reporting:** pandas + openpyxl Excel exports
- **Network:**
  - **Switching:** VLANs and SVI inter-VLAN routing, 802.1Q trunking, STP/RSTP with PortFast and UplinkFast, EtherChannel (LACP/PAgP), DTP/VTP
  - **Routing:** multi-area OSPF, static and default routing, EIGRP, RIP, BGP fundamentals
  - **Services:** DHCP, DNS, redundant gateways (HSRP, VRRP, GLBP), Windows Server (AD DS, GPO, DNS/DHCP)
  - **Security:** extended ACLs, port security with MAC-sticky learning, DHCP snooping and Dynamic ARP Inspection, AAA, VPN, IPS/IDS
  - **Tools:** Cisco IOS CLI, Linux (RHEL, Ubuntu, Kali), Wireshark

## Privacy

All screenshots in this repository use dummy data. No real student names, IDs, results, or credentials appear anywhere in this repo. The source code is intentionally private because the system runs live university exams.

## Author

**Ahmed Attia Mohamed**
Teaching Assistant, Borg Al Arab Technological University
GitHub: [@AmedAttia2026](https://github.com/AmedAttia2026)
