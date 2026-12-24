> **Direct Report Access:** [Open Full PDF Report (36 Pages)](./CampPulse_AI_Project_Report.pdf) | [Download Original DOCX](./CampPulse_AI_Project_Report.docx)

<div align="center">

# CampPulse AI

### A PROJECT REPORT
for
### Robotic Agentic Automation (CA212E)
**Academic Session 2026–27**

**Submitted by**<br>
Mudassar Quraishi (`202510116100147`)<br>
Ayush Kumar (`202510116100060`)<br>
Faisal Khan (`202510116100094`)<br>
Nikhil Mittal (`202510116100153`)

### Master of Computer Applications (MCA)

Under the Supervision of<br>
**Dr. Ankit Verma**<br>
**Associate Professor**

<img src="./images/kiet_logo.png" alt="KIET Group of Institutions Logo" width="420" />

**Department of Computer Applications**<br>
**(An Autonomous Institute)**<br>
Affiliated to<br>
**DR. A.P.J. ABDUL KALAM TECHNICAL UNIVERSITY, LUCKNOW**<br>
**(December 2026)**

</div>

---

## Certificate

Certified that Mudassar Quraishi (Roll No. 202510116100147), Ayush Kumar (Roll No. 202510116100060), Faisal Khan (Roll No. 202510116100094), and Nikhil Mittal (Roll No. 202510116100153) have carried out the project work titled "CampPulse AI" under Robotic Agentic Automation (CA212E) for Master of Computer Application from KIET Group of Institutions (an Autonomous college) under Dr. A.P.J. Abdul Kalam Technical University (AKTU), Lucknow under my supervision. The project report embodies original work, and studies are carried out by the students themselves, and the contents of the project report do not form the basis for the award of any other degree to the candidates or to anybody else from this or any other University/Institution.

| Field | Details |
| --- | --- |
| Supervisor's Name: | Dr. Ankit Verma |
| Designation: | Associate Professor |
| Signature of Supervisor: | ______________________________ |
| Date: | ______________________________ |

---

## Acknowledgement

We are grateful to everyone who supported us while building our project, "CampPulse AI." This work would not have been completed smoothly without their steady help and guidance.

First, we sincerely thank our project guide, Dr. Ankit Verma, Associate Professor, Department of Computer Applications, for his clear guidance, helpful feedback, and encouragement throughout this course in Robotic Agentic Automation (CA212E).

We also thank Dr. Sachin Malhotra, Professor and Dean, Department of Computer Applications, KIET Group of Institutions, Ghaziabad, for providing a supportive academic environment and the lab facilities needed to develop and test this project.

Finally, we thank our parents, family members, and friends for their patience, motivation, and help during every stage of development and report preparation.

**Submitted By:**

| Student | Roll Number | Signature |
| --- | --- | --- |
| Name of Student: Mudassar Quraishi | Roll Number: 202510116100147 | Signature: ________________ |
| Name of Student: Ayush Kumar | Roll Number: 202510116100060 | Signature: ________________ |
| Name of Student: Faisal Khan | Roll Number: 202510116100094 | Signature: ________________ |
| Name of Student: Nikhil Mittal | Roll Number: 202510116100153 | Signature: ________________ |

**Department of Computer Applications**

**KIET Group of Institutions, Ghaziabad**

---

## Table of Contents

| S. No. | Title | Page No. |
| --- | --- | --- |
| 1. | [Introduction](#1-introduction) | 1 |
| 2. | [Project Description](#2-project-description) | 3 |
| 3. | [Objectives of the Project](#3-objectives-of-the-project) | 5 |
| 4. | [Requirement Analysis](#4-requirement-analysis) | 7 |
| 4.1 | [Feasibility Analysis](#41-feasibility-analysis) | 7 |
| 4.2 | [Functional Requirements](#42-functional-requirements) | 8 |
| 4.3 | [Non-Functional Requirements](#43-non-functional-requirements) | 9 |
| 4.4 | [Tools & Technologies Used](#44-tools--technologies-used) | 10 |
| 5. | [System Design](#5-system-design) | 11 |
| 5.1 | [ER-Diagram](#51-er-diagram) | 11 |
| 5.2 | [DFD (Data Flow Diagrams)](#52-dfd-data-flow-diagrams) | 12 |
| 5.3 | [Schema Design](#53-schema-design) | 14 |
| 5.4 | [Website & System Architecture](#54-website--system-architecture) | 15 |
| 6. | [Implementation](#6-implementation) | 17 |
| 7. | [Testing](#7-testing) | 23 |
| 7.1 | [Test Cases & Verification Results](#71-test-cases--verification-results) | 23 |
| 8. | [Screenshots & Output](#8-screenshots--output) | 25 |
| 9. | [Future Scope](#9-future-scope) | 30 |
| 10. | [References & Bibliography](#10-references--bibliography) | 32 |

---

## 1. Introduction

Community and rural health camps help thousands of people get primary medical care, including blood pressure checks, diabetes tests, eye screenings, and basic medicines. Even though doctors and volunteers work very hard at these camps, most outreach drives still use paper registers, separate Excel sheets, and handwritten slips. Because everything is handled manually, staff face delays, missing entries, and confusion during camp hours.

The first problem starts right at the camp entrance during registration. People visiting local health camps often speak Hindi, English, or mixed Hinglish, and filling out long web forms on a phone or computer is difficult for them. When volunteers type patient names, phone numbers, and symptoms quickly in a busy crowd, spelling errors, wrong 10-digit phone numbers, and repeat entries happen easily. Long queues build up outside doctor rooms before consultations even start.

A second problem is that camp organizers and NGOs still need Excel workbooks (such as registrations.xlsx) for district reporting and audits. Copying website records into Excel by hand takes hours. If two people open the same file or forget to copy rows, the spreadsheet becomes incomplete and stops matching the web portal.

The third major problem happens after the patient returns home. Doctors write short medical codes like OD, BD, TDS, HS, or SOS on paper prescriptions. Many patients do not remember what each medicine is for, whether it should be taken before or after meals, or when to take the next dose. Without simple instructions and reliable reminders, patients often miss doses or stop their medicines early.

CampPulse AI—with the tagline 'From Registration to Recovery'—is built to solve these problems in one easy-to-use platform. Created for Robotic Agentic Automation (CA212E), it brings together a React 19 website, a FastAPI backend with 79 API endpoints, a PostgreSQL 18.6 database with 36 core tables, voice and image AI helpers, daily APScheduler medicine reminders, and real UiPath robotic automation.

One important design rule in CampPulse AI is keeping AI helpers strictly within safe boundaries. Critical checks—such as Indian phone validation, stopping repeat signups for the same camp, creating signed QR health passes, checking user permissions, and syncing Excel records—are always run by reliable Python code and database rules. AI models are used only where they help people most, such as listening to Hindi or English speech and reading uploaded prescriptions.

To support many users at the same time without data conflicts, the project uses PostgreSQL 18.6 instead of a lightweight file database like SQLite. Every camp registration, queue token, consultation note, digital prescription, and reminder alert is linked cleanly by foreign keys so reports always stay accurate.

Altogether, CampPulse AI turns disconnected camp paperwork into one reliable workflow. Organizers save time through automated Excel updates and one-click summary downloads, doctors view clear patient histories and issue readable prescriptions quickly, and patients receive clear step-by-step guidance from registration day through home recovery.

---

## 2. Project Description

CampPulse AI works through three dedicated portals inside one clean website: a Patient Portal, a Doctor Portal, and an Admin Portal. Every user signs in with their own account and only sees screens allowed for their role. A shared navigation bar lets anyone switch the page between English and Hindi, turn on larger text for easy reading, switch light or dark mode, check notifications, and open a small AI help button in the bottom-right corner.

On the home page, users can view live health camps and their dates. The backend automatically checks camp dates against Indian Standard Time (Asia/Kolkata) using camp_lifecycle.py, so only open camps allow new registrations. Logged-in patients open /register and choose either voice/chat intake or a regular manual form. Profile details like name, age, gender, phone, and address fill in automatically, while a live Registration Passport checks all eight required intake fields.

As soon as the patient submits their form, FastAPI saves the record in PostgreSQL, blocks duplicate signups for that same camp, and adds a job to the automation_jobs table. A live UiPath robot running on Windows claims this job, adds a clean row inside registrations.xlsx, reads the Excel sheet back to verify that the row was really saved, and sends confirmation back to the server.

At the end of registration, the patient receives a Digital Health Pass with a signed CP2 QR code and a PDF copy. No private medical notes are stored inside the QR text. At the camp desk, Doctors or Admins scan the QR code with a webcam or upload the pass PDF/image, assign a department token number, and update the patient's live queue position on their Home dashboard.

### 2.1 End-to-End Care Flow (From Registration to Recovery)

During Camp Consultation: Doctors open their queue list, review the patient's reported symptoms and allergy notes, write diagnosis details and a follow-up date, and create a digital prescription. As soon as the doctor saves the visit, the medicines show up immediately in the patient's Home screen and Prescription Vault.

Outside Prescriptions & Vault: If a patient already has a paper or PDF prescription from elsewhere, they can drag and drop it (up to 10 MB) into their private vault. Gemini Vision, PDF text extraction, and built-in Windows OCR read the medicine names clearly and link them to simple usage guides, food advice, and safety warnings.

Home Reminders & Progress: From any prescription, patients confirm daily alert times saved in PostgreSQL using APScheduler. Patients mark each dose as Taken, Missed, or Snoozed, and both patients and doctors can see 30-day adherence charts calculated fairly over past and due doses.

Table 2.0 lists all eight required intake details checked live by the Registration Passport before saving to PostgreSQL.

| Intake Field | Validation & Purpose |
| --- | --- |
| 1. Full Name | Patient's legal name (pre-filled from account profile if saved) |
| 2. Age | Numeric age between 1 and 100 validated before submission |
| 3. Gender | Selected as Male, Female, or Other |
| 4. Mobile Number | 10-digit Indian mobile number matching ^[6-9]\d{9}$ |
| 5. Address / Locality | Village, town, sector, or residential street details |
| 6. Selected Health Camp | Must be a camp currently open for intake (REGISTRATION_OPEN) |
| 7. Reported Symptoms | Short description of why the patient is visiting the camp |
| 8. Allergies & Consent | Known drug allergies or medical history plus intake consent confirmation |

Table 2.1 shows what each user role can do across the three portals of CampPulse AI.

| Feature / Screen | PATIENT | DOCTOR | ADMIN |
| --- | --- | --- | --- |
| View Health Camps & Open Status | View Only | View Only | Create & Update Camps |
| AI Voice & Chat Camp Registration (/register) | Yes (Patient Only) | No | No |
| Cancel Own Registration & Clean Excel Row | Yes (Own) | No | Yes (Any Record) |
| Digital QR Health Pass & PDF Download | Yes (Own Pass) | Scan Pass | Scan & Audit |
| Webcam (jsQR) / PDF Check-In & Live Queue | View Token Position | Manage Queue | Manage Queue |
| Doctor Consultation & Digital Prescription | View Own Rx | Create & Edit | View Only |
| Upload Prescription Image/PDF & Delete Own | Yes (Self Only) | View Patient | View Audit |
| Daily Medicine Reminders & 30-Day Tracker | Set & Log Doses | View History | View Overall Stats |
| UiPath RPA Mission Control & Lock Recovery | No | No | Full Control |
| Download PDF, 7-Sheet Excel & CSV Reports | No | Analytics View | Full Download |
| Manage Users, Roles & Security Audit Logs | No | No | Full Control |
| Bottom-Right AI Assistant (FloatingAssistant) | Patient Help | Doctor Help | Admin Help |

---

## 3. Objectives of the Project

The main goal of CampPulse AI is to create a reliable, simple health camp platform that joins voice/chat AI, patient care portals, doctor consultation tools, and real UiPath automation into one connected workflow from camp registration to home recovery.

1. Easy Bilingual Voice & Chat Registration: Let patients register naturally in Hindi, English, or Hinglish using Groq Whisper voice recognition, LLaMA field extraction, and Edge-TTS male voice guidance. Always check 10-digit Indian phone numbers and stop duplicate bookings in the same camp.

2. Real UiPath Excel Automation: Connect PostgreSQL directly to a compiled UiPath robot (AI.HealthCamp.Registration.2.0.0.nupkg running on UiRobot.exe v27). The bot claims jobs one by one, writes clean rows into registrations.xlsx, checks the file back to prove the row was saved, compares database vs Excel records, and handles file locks without duplicate writes.

3. Fast QR Check-In & Clean Queue Tracking: Provide every registered patient with a signed CP2 QR Health Pass and downloadable PDF. Let camp staff scan QR codes through a live webcam or uploaded pass files so queues stay fast and fair.

4. Safe & Clear Prescription Reading: Support both doctor-made digital prescriptions and patient-uploaded paper/PDF copies using Gemini Vision, PDF stream decoding, and Windows WinRT OCR. Show plain-language medicine details and warnings without guessing blurred drug names or diagnosing diseases.

5. Restart-Safe Reminders & One-Click Admin Reports: Store daily reminder alarms in PostgreSQL via APScheduler so alerts keep working after server restarts. Keep SOS/PRN medicines optional, compute 30-day adherence over due/past doses only, and let admins download PDF, 7-sheet Excel, and CSV reports anytime.

6. Live Resettable Academic Verification: Keep the codebase easy to reset and verify during live demonstrations using helper scripts (reset_demo.py, run_ese_demo.py, and verify_uipath_execution.py), paired with full automated backend and frontend test coverage.

Table 3.1 connects our core project goals with the practical engineering milestones checked during final review.

| Project Milestone | Verified Implementation in CampPulse AI |
| --- | --- |
| 1. Complete End-to-End Flow | Camp creation, voice intake, UiPath Excel sync, QR check-in, digital Rx, OCR vault, reminders & exports work together smoothly. |
| 2. Testing & Error Handling | Bad phone/camp inputs rejected safely, 409 duplicate check, blurry Rx notices, Business vs System RPA retries & 35 automated tests. |
| 3. Clean Code & RPA Quality | Modular FastAPI routers, 180s robot job leases, Excel read-back checks, CWE-1236 sanitization & 15 reusable XAML modules. |
| 4. Accessibility & Reliability | English/Hindi toggle, large-text mode, dark/light themes, role-scoped AI assistant & PostgreSQL APScheduler surviving restarts. |
| 5. Easy Live Verification | One-click reset script (reset_demo.py) and live test scripts (run_ese_demo.py, verify_uipath_execution.py) for clean demos. |

---

## 4. Requirement Analysis

Before coding, we checked whether the project could run comfortably on standard Windows hardware, listed the features required for each user role, defined privacy and medical safety rules, and selected reliable open-source and enterprise tools.

### 4.1 Feasibility Analysis

Technical Feasibility: All chosen tools run reliably on Windows. Python 3.14 and FastAPI serve API requests fast; PostgreSQL 18.6 manages 36 relational tables cleanly without file lock errors; React 19 with Vite gives a smooth web UI; and UiRobot.exe v27 runs our compiled .nupkg workflows on .NET 8.

Operational Feasibility: Staff can keep their familiar Excel sheets because UiPath updates registrations.xlsx automatically in the background. Meanwhile, English/Hindi language toggles, voice chat, large text mode, and clear medicine summaries make the website easy for volunteers and patients of all ages.

Economic Feasibility: Software costs stay low for NGOs and college health drives because PostgreSQL, FastAPI, React, Tailwind CSS, APScheduler, OpenCV, Windows OCR, ReportLab, and OpenPyXL are completely free. When external Groq or Gemini APIs hit limits or go offline, built-in local checks and Windows OCR keep essential steps working.

Privacy & Safety Feasibility: CampPulse AI never replaces a doctor. It never prescribes medicines or diagnoses illnesses on its own. Every upload folder, QR token, and patient record stays behind login checks and explicit patient consent.

#### Environment Settings & Configuration

All secret keys and folder paths live safely in backend/.env (templated in backend/.env.example) so credentials never leak into browser code. Table 4.0 summarizes the main configuration groups used at startup.

| Setting Group | Environment Variables | Role at Runtime |
| --- | --- | --- |
| AI Providers | GROQ_API_KEY, GROQ_MODEL, GEMINI_API_KEY, GEMINI_VISION_MODEL | Connects Groq LLaMA/Whisper and Gemini 2.5 Flash Vision APIs |
| Database & Timezone | DATABASE_URL, CAMPPULSE_TIMEZONE=Asia/Kolkata | Connects PostgreSQL 18 and aligns camp dates and dose schedules to IST |
| Security Keys | JWT_SECRET_KEY, ROBOT_API_KEY, PASS_QR_SIGNING_KEY | Signs HS256 user tokens, UiPath robot requests, and CP2 QR passes |
| UiPath & File Storage | UIPATH_EXE_PATH, UIPATH_PACKAGE_PATH, PRIVATE_STORAGE_PATH | Points to UiRobot.exe, .nupkg package, registrations.xlsx & data/vault |
| Upload & Notifications | UPLOAD_MAX_SIZE_MB=10, optional SMTP_* / FCM_* / WHATSAPP_* | Caps prescription uploads at 10 MB; tags local alert mode if keys absent |

### 4.2 Functional Requirements

Accounts & Camp Controls: Users can register a patient account and sign in with salted scrypt passwords and revocable login tokens. Admins can manage user roles, change camp status (UPCOMING, REGISTRATION_OPEN, REGISTRATION_CLOSED, CANCELLED), and inspect security audit logs.

Voice/Chat Registration & RPA Sync: Only logged-in Patients can visit /register. The chat screen fills known profile fields, converts voice clips into text, extracts spoken details without guessing, checks eight required fields, prevents repeat same-camp entries (HTTP 409), allows booking cancellation synced with Excel, and starts a UiPath sync job.

QR Pass, Check-In & Consultations: Confirmed signups generate a signed CP2 QR card and PDF download. Doctors and Admins scan passes via camera or file upload, assign queue numbers, record diagnosis notes and follow-ups, and send digital prescriptions straight to the patient's portal.

Prescription Vault, Reminders & Copilot: Patients upload JPG/PNG/PDF files, view plain-language medicine guides and audio playback, delete only self-uploaded records (doctor prescriptions return HTTP 403), confirm APScheduler reminders, log doses, ask the hovering chatbot questions, reconcile Excel vs DB records, and export PDF, Excel, and CSV reports.

### 4.3 Non-Functional Requirements

Because healthcare apps handle personal records, every API request goes through centralized checks in backend/security.py and fixed medicine safety rules.

Table 4.1 shows the eight security protections built into CampPulse AI.

| Security Risk | How CampPulse AI Protects Users | Code Location |
| --- | --- | --- |
| Password Theft | Passwords use salted scrypt hashing and safe constant-time comparison. | hash_password / verify_password in security.py |
| Stolen or Old Tokens | HS256 JWT tokens include token_version; logging out invalidates old tokens. | create_access_token / get_current_user |
| Viewing Others' Data | IDOR checks confirm the logged-in user owns the profile before returning files or doses. | assert_can_access_patient_profile |
| Fake QR Codes | QR codes store signed CP2.<data>.<hmac> strings without any private medical details. | sign_qr_payload / verify_qr_payload |
| Direct File Access | Vault files in data/vault/ open only via signed temporary links or owner checks. | /api/v1/prescriptions/documents/{id} |
| Excel Formula Attacks | Spreadsheet text starting with =, +, -, or @ gets a leading apostrophe (CWE-1236). | sanitize_excel_cell in excel_service.py |
| Too Many Requests | Rate limiters stop spam on login (40/min), uploads (25/min), and AI routes (60/min). | SlidingWindowRateLimiter |
| Unsafe AI Prompts | Uploaded OCR text never runs as SQL; the chatbot uses fixed safe SQLAlchemy queries. | vision_extractor.py & copilot_service.py |

Four Fixed Medicine Safety Rules: (1) AI never diagnoses diseases, changes doctor dosages, or advises doubling a missed dose. (2) Unclear or blurry medicine names stay blank with advice to check with a doctor rather than guessing. (3) As-needed (SOS/PRN) medicines never enforce daily alarms. (4) 30-day adherence percentage counts only due and past doses so upcoming doses do not distort results.

### 4.4 Tools & Technologies Used

PostgreSQL 18.6 was chosen instead of SQLite because web users, APScheduler background reminders, and UiPath workers write to the database at the same time. PostgreSQL prevents file locks and protects links across all 36 tables. Table 4.2 lists every tool and version used.

| System Part | Tools & Exact Versions | Role in Project |
| --- | --- | --- |
| Frontend Web UI | react ^19.1.0, vite ^6.3.5, react-router-dom ^7.18.8 | Fast multi-role web pages and guarded navigation |
| Styling, Forms & Camera | tailwindcss ^4.3.5, lucide-react, zod ^4.6.7, jsqr ^1.4.0 | Clean UI design, input checks & live webcam QR scanner |
| Frontend Data & Tests | @tanstack/react-query ^5.108.9, vitest ^5.1.2, jsdom | Fast data fetching & 18 automated frontend tests |
| Backend Server | Python 3.14.7, fastapi 0.165.0, uvicorn 0.54.0, pydantic | 79 REST API endpoints running on port 8001 |
| Database & Migrations | PostgreSQL 18.6, SQLAlchemy 2.1.10, alembic 1.20.1, psycopg | 36 relational tables & clean schema updates |
| Reminder Scheduler | APScheduler 3.11.4 + SQLAlchemyJobStore | Daily Asia/Kolkata medicine alerts saved in PostgreSQL |
| Voice & Chat AI | groq 1.7.0 (llama-3.1-8b-instant, whisper-large-v3-turbo) | Hindi/English speech recognition & field extraction |
| Male Voice Audio (TTS) | edge-tts 7.3.1 (hi-IN-MadhurNeural, en-IN-PrabhatNeural) | Natural Hindi & English audio guidance (+ gTTS backup) |
| Prescription Reading | google-genai 1.20.0 (gemini-2.5-flash), OpenCV 5.1, WinRT OCR | Clarity check, PDF text extraction & built-in Windows OCR |
| UiPath Enterprise RPA | UiRobot.exe v27.0.208, Excel/System/WebAPI Activities | 15 VB.NET XAML workflows for Excel sync & lock recovery |
| PDF, Excel & Security | reportlab 5.1.0, openpyxl 3.1.5, qrcode 8.3.1, PyJWT 2.15.1 | PDF passes, 7-sheet Excel exports, JWTs & QR signing |
| Backend Testing | pytest 9.2.0, httpx >=0.27.0 | 17 automated backend tests across all modules |

---

## 5. System Design

CampPulse AI keeps its design modular across the web screens, backend APIs, AI readers, PostgreSQL storage, and UiPath workers so each part can be tested and maintained easily.

### 5.1 ER-Diagram

The Entity-Relationship diagram shows how user logins and patient profiles link cleanly to health camps, registrations, check-in queue tokens, doctor consultations, digital and uploaded prescriptions, medicine reminder schedules, daily dose logs, and UiPath robot jobs.

![Figure 5 1 Er Diagram](./images/figure_5_1_er_diagram.png)

*Figure 5.1: Core Relational ER Diagram (PostgreSQL 18)*

Foreign keys connect every camp registration, queue token, consultation, prescription, medicine dose, and UiPath automation job inside PostgreSQL.

### 5.2 DFD (Data Flow Diagrams)

Data Flow Diagrams trace how data enters, moves through, and exits the platform. The Level 0 DFD shows Patients, Doctors, Admins, and the UiPath Robot interacting with the CampPulse AI system.

![Figure 5 2 Dfd Level 0](./images/figure_5_2_dfd_level_0.png)

*Figure 5.2: Level 0 Context Data Flow Diagram*

Context diagram showing information flowing between human users, UiPath robots, and the central CampPulse AI server.

In the Level 0 view, each user interacts strictly through role-checked channels: Patients send registration messages and prescription photos and receive digital passes and reminders; Doctors view arrived patient queues and issue digital prescriptions; Admins manage camp dates, security logs, and Excel audits; and UiPath robots poll approved jobs and verify Excel persistence.

The Level 1 DFD expands the platform into seven internal steps: (1.0) Login & Access Control handles user passwords and role tokens; (2.0) AI Voice Registration collects bilingual patient intake and generates QR passes; (3.0) UiPath Excel Sync writes verified patient rows to registrations.xlsx; (4.0) QR Check-In & Queue scans passes and issues token numbers; (5.0) Doctor Rx & Vault OCR manages doctor digital prescriptions and uploaded paper/PDF extraction; (6.0) Reminders & Adherence triggers PostgreSQL dose alerts and tracks Taken/Missed logs; and (7.0) Analytics & Exports generates charts, reconciliation audits, and downloadable files.

![Figure 5 3 Dfd Level 1](./images/figure_5_3_dfd_level_1.png)

*Figure 5.3: Level 1 Detailed Data Flow Diagram*

Level 1 view showing how all seven processes read and save records in PostgreSQL and keep Excel sheets updated.

### 5.3 Schema Design

PostgreSQL 18.6 contains 36 core application tables defined in backend/db_models.py and tracked cleanly with Alembic migrations, plus two runtime tables (apscheduler_jobs and alembic_version), giving 38 tables in total. Important columns include unique registration request IDs, SHA-256 document hashes so duplicate images are not stored twice, prescription source tags (DOCTOR_DIGITAL vs PATIENT_UPLOAD), and 180-second robot job leases. Table 5.1 groups all tables clearly.

| Group (Count) | Table Names | Main Purpose |
| --- | --- | --- |
| Login, Roles & Logs (6) | users, roles, permissions, role_permissions, audit_logs, consent_records | Encrypted passwords, revocable tokens, role rules & security logs |
| Patients & Family (3) | patient_profiles, family_permissions, follow_up_appointments | Unique UHID, age/gender, allergies & family consent flags |
| Camps & Queue (6) | health_camps, camp_departments, staff_assignments, registrations, check_ins, queue_tokens | Camp dates/status, CP2 QR tokens, excel_verified & queue tokens |
| Doctor & Pharmacy (5) | consultations, medicine_catalog, inventory_batches, inventory_transactions, dispensing_records | Diagnosis notes, vetted medicine guide & safe stock tracking |
| Prescription Vault (6) | prescriptions, prescription_documents, prescription_extraction_jobs, prescription_medicines, prescription_revisions, medicine_info_sources | Source enum (DOCTOR_DIGITAL / PATIENT_UPLOAD), SHA-256 & blur score |
| Reminders & Doses (5) | medication_schedules, scheduled_doses, adherence_records, notifications, notification_attempts | Custom daily times, Taken/Missed/Snoozed logs & delivery tracking |
| UiPath RPA (5) | rpa_robots, automation_jobs, automation_execution_logs, platform_exceptions, application_settings | 180s lease locking, retry counters, robot heartbeats & error logs |
| System Runtime (2) | apscheduler_jobs, alembic_version | Saved APScheduler reminder triggers & migration revision state |

Table 5.1B lists the key columns stored inside the busiest core tables to support IDOR privacy checks, duplicate prevention, OCR auditing, and fault-tolerant robot execution.

| Core Table | Important Columns | How Used in Operations |
| --- | --- | --- |
| registrations | request_id, camp_id, patient_profile_id, symptoms, qr_token, rpa_status, excel_verified | Links each patient to a camp, holds signed CP2 QR token, and tracks Excel verification |
| prescriptions | source_type (DOCTOR_DIGITAL / PATIENT_UPLOAD), extraction_status, verification_status | Keeps doctor-issued prescriptions separate from self-uploaded patient files |
| prescription_documents | file_hash_sha256, storage_path, blur_score, rotation_deg | Prevents duplicate vault storage and records image clarity and rotation |
| prescription_medicines | medicine_name, generic_name, strength, dosage, frequency, duration_days, meal_instruction | Stores clean parsed or doctor-entered medicine instructions without guessing |
| automation_jobs | job_uid, job_type, status, lease_expires_at, retry_count, idempotency_key | Controls safe 180-second robot claiming, retries, and duplicate prevention |
| notification_attempts | idempotency_key, provider_name, attempt_number | Prevents sending duplicate medicine reminders for the same scheduled dose |

### 5.4 Website & System Architecture

CampPulse AI runs in five layers: (1) React 19 browser portals, (2) FastAPI REST routes and security checks, (3) AI voice and prescription OCR helpers, (4) PostgreSQL database, private document vault, and APScheduler jobs, and (5) UiPath Windows robot workflows.

![Figure 5 4 System Architecture](./images/figure_5_4_system_architecture.png)

*Figure 5.4: Five-Layer System Architecture*

Five clean layers connect React user portals, FastAPI security and API routes, AI/OCR tools, PostgreSQL storage, and UiRobot.exe.

Website Routes & Access Guards: Inside frontend/src/App.jsx, public routes (/ and /login) are open to all visitors, while portal screens check the logged-in user's role. Table 5.2 shows every website URL and its purpose.

| Page URL | Who Can Open | Screen Purpose |
| --- | --- | --- |
| / & /login | Public | Landing page with active camps and Login / Signup form |
| /register | PATIENT Only | 5-step bilingual voice/chat registration and manual form |
| /portal/patient | PATIENT | Home summary with live queue position and today's medicine doses |
| /portal/camps & /portal/passes | PATIENT | Browse open camps, view QR Health Pass, download PDF, or cancel |
| /portal/prescriptions & /medicines | PATIENT | Upload prescriptions, read usage warnings, and ask Medicine Q&A |
| /portal/adherence & /follow-ups | PATIENT | Set daily reminder times, log doses, and view 30-day adherence % |
| /portal/queue & /portal/doctor | DOCTOR / ADMIN | Check in patients via camera/PDF and issue digital prescriptions |
| /portal/camps-admin & /portal/rpa | ADMIN | Create camps, watch UiPath robots, reconcile Excel, run lock test |
| /portal/analytics & /admin-users | ADMIN (+DOCTOR Analytics) | View charts, download PDF/XLSX/CSV reports, and manage users |

---

## 6. Implementation

The complete system connects four main engineering parts: the FastAPI backend with 79 endpoints, the voice and prescription reading modules, the 15-file UiPath Enterprise RPA project, and the React 19 frontend.

### 6.1 Backend Routers & REST API Endpoints

All Python backend routes live under backend/ and are split cleanly across main.py and five router files in backend/routers/. On startup, main.py verifies settings, connects to PostgreSQL, launches APScheduler in Asia/Kolkata time, creates demo data if needed, and checks for UiRobot.exe. Tables 6.1A and 6.1B list the key endpoints across all six API files (79 OpenAPI endpoints total).

| Endpoint (Core, Auth & Camps) | Role | What It Handles |
| --- | --- | --- |
| GET / & /api/v1/health | Public | Checks PostgreSQL connection, APScheduler & UiPath executable |
| POST /api/chat & /voice/transcribe | Patient/Intake | Transcribes WebM voice (Whisper) & runs bilingual LLaMA intake |
| GET /api/voice/tts & POST /registration/submit | Patient | Generates male Hindi/English audio & saves registration + RPA job |
| POST /api/v1/auth/register & /login | Public | Creates Patient account and returns revocable HS256 JWT login token |
| POST /api/v1/auth/logout & GET/PATCH /auth/me | Logged-In | Revokes active JWT via token_version and updates profile fields |
| GET /api/v1/users, /role, /status & /audit | Admin | Lists users, changes roles/active flags & shows Security Audit Trail |
| GET/POST/PATCH /api/v1/camps | Public / Admin | Lists active camps and lets Admins open, close, or cancel camps |
| GET/POST/DELETE /api/v1/registrations | Patient / Admin | Blocks duplicate camp signups (409); cleans Excel row on cancel |
| GET /pass & /pass.pdf | Owner / Staff | Generates signed CP2 QR card and printable ReportLab PDF Health Pass |
| POST /check-ins/scan & /scan-upload | Doctor / Admin | Scans live camera or uploaded PDF pass & assigns queue token |

| Endpoint (Clinical, Rx & RPA) | Role | What It Handles |
| --- | --- | --- |
| GET /patients & POST /patients/family | Staff / Patient | Views IDOR-protected patient records and consented family profiles |
| GET/POST /api/v1/consultations & /follow-ups | Doctor / Owner | Saves clinical notes, diagnosis & publishes digital prescriptions |
| GET/POST /api/v1/pharmacy/inventory & /dispense | Doctor / Admin | Tracks medicine batches and records non-negative dispensing logs |
| GET/DELETE /api/v1/prescriptions | Owner / Staff | Lists vault Rx; blocks deleting doctor Rx (403); deletes self-uploads |
| POST /prescriptions/upload & /extract | Patient / Robot | Validates clarity, stores SHA-256 vault file & runs Vision/WinRT OCR |
| GET /medicines/lookup & POST /medicines/assistant | Patient | Shows vetted medicine usage guides and safe Q&A grounded in own Rx |
| POST /medication-schedules/confirm & /test-reminder | Owner | Saves daily reminder times to PostgreSQL APScheduler & tests alerts |
| GET /adherence/dashboard & POST /doses/{id}/action | Owner / Staff | Logs Taken/Missed/Snoozed doses & calculates fair 30-day % score |
| POST /rpa/jobs/claim, /result, /logs & /heartbeat | UiPath Robot | Handles 180s robot leases, verification flags, logs & heartbeats |
| POST /rpa/demo-workbook-lock-test & GET /rpa/reconcile | Admin | Tests Excel lock recovery safely and audits PostgreSQL vs Excel |
| GET /reports/camp.pdf, /camp.xlsx & /registrations.csv | Admin | Streams summary PDF, 7-sheet chart workbook & CSV export |
| POST /api/v1/portal-assistant/ask & /copilot/ask | Any / Admin | Powers the hovering role-scoped chatbot using safe read-only SQL |

### 6.2 Bilingual Voice Registration & Clean Audio Playback

During voice intake, recorded WebM audio is transcribed by Groq Whisper (whisper-large-v3-turbo). Next, Groq LLaMA 3.1 (llama-3.1-8b-instant) extracts only fields clearly spoken by the patient across the eight required inputs (name, age, gender, mobile, address, open camp, symptoms, and allergy/history notes) without inventing missing data. A deterministic _merge_fields function validates 10-digit Indian phone numbers and updates the Registration Passport.

Audio playback stays clear and natural: Edge-TTS uses consistent male voices (hi-IN-MadhurNeural for Hindi and en-IN-PrabhatNeural for English) with gTTS as backup, waits briefly during pauses so voice input is not cut short, and stops audio immediately via AbortController when leaving a screen.

### 6.3 Prescription Reading, Persistent Reminders & Floating Assistant

Uploaded prescriptions pass file-type validation, SHA-256 duplicate checks, and an OpenCV blur check before entering data/vault/. Tier 1 calls Gemini 2.5 Flash Vision. When Gemini is unavailable or a PDF contains text, Tier 2 unpacks FlateDecode and ASCII85Decode streams cleanly without garbled symbols. For scanned image PDFs, Tier 3 runs native Windows WinRT OCR (win_ocr.ps1).

Matched medicines load plain-language usage guides and warnings from MedicineCatalog. Patients adjust daily alert times (OD at 08:00, BD at 08:00/20:00, TDS three times daily; SOS/PRN remains optional) and save persistent PostgreSQL APScheduler jobs. Across all logged-in pages, FloatingAssistant offers four bilingual quick questions per role powered by safe, read-only SQLAlchemy queries scoped strictly to the signed-in user.

### 6.4 UiPath RPA Dispatcher & 15 XAML Workflows

Packaged as AI.HealthCamp.Registration.2.0.0.nupkg using UiPath.Excel.Activities (3.5.1), System (26.8.2), and WebAPI (2.5.2), Main.xaml follows the REFramework cycle (Init Settings -> Get Next Job -> Process Workflow -> Handle Exception -> Clean Shutdown). Instead of brittle UI mouse clicks, the bot uses authenticated HTTP endpoints (X-Robot-Key) and verifies every row added to registrations.xlsx by reading the sheet back. Table 6.2 describes all 15 XAML files.

| XAML File | Role | What It Does |
| --- | --- | --- |
| Main.xaml | Main Dispatcher | Loads settings, sends heartbeats, polls jobs, routes 7 workflows, handles retries & shutdown |
| Framework/InitAllSettings.xaml | Settings Loader | Loads backend URL, robot ID, Excel file path & polling limits into a dictionary |
| Framework/GetNextJob.xaml | Job Poller | Claims the next QUEUED job safely via POST /api/v1/rpa/jobs/claim with X-Robot-Key |
| Framework/UpdateJobStatus.xaml | Result Sender | Sends final success status, verified flags, or error details back to FastAPI |
| Framework/HandleException.xaml | Error Classifier | Separates non-retryable Business errors from retryable System lock/network errors |
| Utilities/CallBackendAPI.xaml | API Helper | Makes HTTP calls with automatic retry (RetryCount=2) and X-Robot-Key header |
| Utilities/ValidatePayload.xaml | Data Checker | Checks required fields, age 1..100 & Indian mobile pattern ^[6-9]\d{9}$ |
| Utilities/WriteExecutionLog.xaml | Log Writer | Writes local UiPath logs and sends live execution steps to PostgreSQL |
| Workflows/RegisterPatient.xaml | Excel Sync Bot | Checks duplicates in registrations.xlsx, adds sanitized row & reads back to verify |
| Workflows/ProcessPrescription.xaml | Rx Helper Bot | Checks file path, triggers prescription extraction & cleans temporary files |
| Workflows/LookupMedicine.xaml | Medicine Helper | Fetches plain-language medicine usage and warning details from the catalog API |
| Workflows/SendMedicationReminder.xaml | Reminder Worker | Coordinates reminder jobs with idempotency keys to avoid duplicate alerts |
| Workflows/GenerateCampReport.xaml | Report Bot | Downloads live camp statistics and helps create summary Excel and PDF reports |
| Workflows/ReconcileRecords.xaml | Audit Bot | Compares PostgreSQL registrations with registrations.xlsx to spot missing rows |

### 6.5 Workspace Folder Structure & Local Execution

Table 6.3 maps the project folder layout across backend, frontend, UiPath automation, and local data storage. Starting the full application on Windows takes one click via run.bat, which launches Uvicorn on port 8001 and Vite on port 5173 after PostgreSQL 18 migrations are applied.

| Folder / File | Engineering Contents & Purpose |
| --- | --- |
| backend/main.py & routers/ | FastAPI server startup, voice/chat intake, and 5 modular API routers (79 endpoints) |
| backend/db_models.py & migrations/ | 36 SQLAlchemy PostgreSQL ORM models and Alembic migration scripts |
| backend/services/ | 9 service modules: camp_lifecycle, copilot, excel, medication_scheduler, medicine_knowledge, pdf, qr_decode, rpa_queue, vision_extractor |
| backend/scripts/ & tests/ | Setup/demo scripts (win_ocr.ps1, reset_demo.py, run_ese_demo.py) & 17 Pytest suites |
| frontend/src/ & pages/ | React 19 app, AuthContext, translations.js (EN/HI), LayoutShell, FloatingAssistant & portals |
| uipath/ & packages/ | AI.HealthCamp.Registration.2.0.0.nupkg package, Main.xaml, Framework, Workflows & Utilities |
| data/ & run.bat | Target registrations.xlsx file, private data/vault/ storage & one-click Windows launcher |

From the Analytics screen, Admins download a summary PDF (camp.pdf, 59,348 bytes), a seven-sheet Excel report (camp.xlsx, 11,729 bytes) with an Overview bar chart, and a CSV file—all sanitized against formula injection.

### 6.6 Camp Lifecycle Rules & Bilingual Role Assistant

Camp availability is controlled through clear status stages managed by camp_lifecycle.py using Asia/Kolkata dates. Admins switch camps manually between UPCOMING, REGISTRATION_OPEN, REGISTRATION_CLOSED, and CANCELLED, while the system advances dates automatically to IN_PROGRESS on camp day and COMPLETED afterward. Only camps in REGISTRATION_OPEN show a Register button, and duplicate bookings for the same camp return HTTP 409 Conflict.

Every logged-in screen includes the hovering FloatingAssistant icon in the bottom-right corner. Patients can tap quick presets to check their upcoming camp, active medicines, today's dose schedule, or registration steps; Doctors can check waiting patients, recent prescriptions, and follow-ups; and Admins can ask about daily registration counts, UiPath job health, Excel sync status, and camp capacity. All answers come from live PostgreSQL queries for the active user only.

### 6.7 Dosage Abbreviations & Scheduled Dose Rules

Doctors and clinics routinely write short dosage codes on prescriptions that many patients find confusing. Inside medication_scheduler.py, CampPulse AI translates common abbreviations into clear proposed daily alert times that patients can edit before saving: OD becomes once daily at 08:00 AM, BD becomes twice daily at 08:00 AM and 08:00 PM, TDS becomes three times daily at 08:00 AM, 02:00 PM, and 08:00 PM, QID becomes four times daily, and HS sets a bedtime reminder at 10:00 PM. By contrast, SOS or PRN medicines (taken only when symptoms appear) are marked non-mandatory so patients are never forced to take unnecessary daily doses.

### 6.8 Local Startup, Database Migrations & Demo Verification

Running CampPulse AI on Windows requires starting PostgreSQL 18, applying Alembic migrations (alembic upgrade head), launching FastAPI on port 8001, and starting React Vite on port 5173—all automated in run.bat. For demos, /login provides Quick Demo buttons for Patient, Doctor, and Admin accounts, and reset_demo.py resets clean test data anytime.

### 6.9 Backend Services & Frontend Component Modules

All reusable business logic on the server is organized into nine dedicated Python modules under backend/services/ so routes stay clean and easy to test. Table 6.4 lists each service module.

| Service Module | Responsibility Inside Backend |
| --- | --- |
| camp_lifecycle.py | Updates camp status dates (UPCOMING / IN_PROGRESS / COMPLETED) against Asia/Kolkata |
| excel_service.py | Sanitizes cells against CWE-1236, updates registrations.xlsx & exports 7-sheet camp.xlsx |
| medication_scheduler.py | Converts OD/BD/TDS codes into time slots and manages PostgreSQL APScheduler jobs |
| medicine_knowledge.py | Matches drug names to plain-language usage guides, food advice, and warnings |
| pdf_service.py | Generates printable ReportLab PDF Health Passes, Prescription summaries & Camp reports |
| rpa_queue.py | Manages atomic job creation, 180s robot leases, retries, heartbeats & DB-Excel audit |
| vision_extractor.py | Runs OpenCV blur checks, Gemini Vision, PDF stream decompression & Windows WinRT OCR |

On the frontend (frontend/src/), state and networking are handled cleanly through AuthContext.jsx (JWT login state, role tracking, and English/Hindi switching), services/api.js (authenticated fetch wrapper), and translations.js (complete EN and Hindi UI labels). Shared interface components include LayoutShell.jsx (fixed sidebar, search box, language/theme/font controls, and bell notifications), FloatingAssistant.jsx (bottom-right role chatbot), and eight registration stage components listed in Table 6.5.

| Frontend Component | UI Role in Patient & Portal Workflow |
| --- | --- |
| WelcomeStage.jsx | Displays chosen open camp banner and starts voice or manual registration |
| ChatAndPassportStage.jsx | Runs live Hindi/English AI intake chat paired with the 8-field passport |
| ChatBox.jsx & Message.jsx | Renders scrollable user and assistant chat bubbles with audio controls |
| RegistrationSummary.jsx | Shows real-time Captured vs Pending status for all eight required fields |
| ReviewStage.jsx | Lets patient double-check demographics, symptoms & allergies before submit |
| ConfirmationStage.jsx | Displays confirmed Registration ID and CP2 QR pass preview |
| RpaProgressStage.jsx | Polls live UiPath queue status until Excel persistence is verified |
| FloatingAssistant.jsx | Provides quick preset help buttons scoped safely to the active user |

---

## 7. Testing

CampPulse AI was verified through automated backend tests, database migration checks, frontend UI tests, production bundle builds, and live end-to-end runs on PostgreSQL 18.6, Uvicorn, Vite, and UiRobot.exe.

Table 7.1 summarizes the exact automated verification commands and observed test results.

| Test Check | Command Run | Verified Output |
| --- | --- | --- |
| Backend Tests | .\venv\Scripts\python.exe -m pytest tests -v | 17 passed, 0 failed in 16.89s (Auth, IDOR, Duplicates, QR/PDF, OCR, Schedules, Adherence, RPA Recovery) |
| Database Check | .\venv\Scripts\python.exe -m alembic check | No unapplied migrations found across all 36 domain tables on PostgreSQL 18.6 |
| Frontend Tests | npx vitest run | 18 passed (18) in 4.75s checking Landing, Login, /register Guard, Portals, Assistant & Accessibility |
| Production Build | npm run build | 2,278 modules compiled cleanly via Vite v6.4.3 in 7.79s with zero errors |
| Live End-to-End Check | Running Backend (8001) + Frontend (5173) | Verified UiRobot.exe detection, DB-Excel reconciliation, camp.pdf, camp.xlsx, 79 API routes & HTTP 200 UI |

### 7.1 Test Cases & Verification Results

Table 7.2 lists fifteen detailed test cases covering login security, intake checks, doctor prescriptions, OCR extraction, persistent reminders, and UiPath lock recovery.

| ID | Test Case | Test Steps | Verified Result | Status |
| --- | --- | --- | --- | --- |
| TC-01 | Patient Signup & Login | Sign up with valid details and log in via /auth/login | Returns JWT token and creates profile | PASS |
| TC-02 | Cross-Patient Privacy | Patient A tries to open Patient B's prescription or schedule | Blocked with HTTP 403 Forbidden | PASS |
| TC-03 | Logout Token Block | Log out via /auth/logout, then reuse old JWT token | Rejected with HTTP 401 Unauthorized | PASS |
| TC-04 | Registration Role Check | Doctor, Admin, or logged-out visitor opens /register | Blocked unless logged in as PATIENT | PASS |
| TC-05 | Same-Camp Duplicate Block | Same patient registers twice for the same open camp | Blocked with HTTP 409; other camps allowed | PASS |
| TC-06 | Cancel & Excel Cleanup | Patient deletes an active registration | Deletes DB row + removes Excel row | PASS |
| TC-07 | QR Check-In & PDF Scan | Scan tampered QR, then upload valid Health Pass PDF | Fake rejected (400); valid PDF issues queue token | PASS |
| TC-08 | Doctor Digital Prescription | Doctor saves consultation diagnosis & Pan-40 / Dolo-650 | Prescription shows immediately in Patient portal | PASS |
| TC-09 | PDF & Photo OCR Reading | Upload handwritten photo & compressed PDF prescription | Reads medicine names cleanly without garbled text | PASS |
| TC-10 | Delete Protection on Doctor Rx | Patient tries deleting doctor-created vs self-uploaded Rx | Doctor Rx blocked (403); self-upload deleted | PASS |
| TC-11 | Restart-Safe Reminders | Confirm daily + SOS plan, then restart backend server | Daily jobs stay active in PostgreSQL; SOS optional | PASS |
| TC-12 | Accurate Adherence Score | Mark morning dose TAKEN while evening doses are future | Counts due/past doses only for fair percentage | PASS |
| TC-13 | UiPath Excel Sync & Verify | Submit registration -> UiRobot claims job -> writes Excel | Post-write read-back marks excel_verified=true | PASS |
| TC-14 | Excel Lock Recovery Test | Admin clicks Test Lock Recovery Fixture in RPA screen | Logs fault, retries safely, writes 0 duplicates | PASS |
| TC-15 | Full Automated Suites | Run pytest (17), vitest (18), alembic check & vite build | All 35 tests pass with zero build errors | PASS |

### 7.2 End-to-End Live Demonstration Checklist

For final live evaluation, the project includes built-in verification scripts in backend/scripts/. Running run_ese_demo.py and verify_uipath_execution.py checks the full journey end-to-end: (1) patient signup and bilingual voice intake in /register, (2) real UiRobot.exe claiming the queued job and verifying the written row in registrations.xlsx, (3) QR Health Pass check-in assigning a doctor queue token, (4) digital prescription publishing plus uploaded prescription OCR extraction, and (5) persistent PostgreSQL dose reminders, DB-versus-Excel audit check, and 7-sheet Excel export.

### 7.3 Design Choices & Practical Trade-Offs

Three practical choices make the system dependable in real camps. First, medicine lookups and chatbot answers query verified PostgreSQL tables directly instead of an approximate vector search database so AI can never invent wrong dosages. Second, UiPath talks over FastAPI HTTP endpoints and native Excel activities rather than brittle screen clicks. Third, we kept the three user portals focused on essential daily tasks—leaving pharmacy inventory and exception center APIs active in the backend without crowding the main sidebar.

---

## 8. Screenshots & Output

The seven key screenshots below show CampPulse AI running live across all major workflows: camp discovery, voice registration, UiPath RPA control, doctor prescribing, patient prescription upload, daily medicine reminders, and analytics reports.

### Screen 1: CampPulse AI Home Page & Active Health Camps

![Figure 8 1 Home Camps](./images/figure_8_1_home_camps.jpg)

*Figure 8.1: CampPulse AI Home Page & Active Health Camps*

The home screen introduces the four main tools of CampPulse AI (Voice Registration, UiPath RPA Sync, Prescription Reader, and Medicine Reminders) along with a live list of open and upcoming health camps loaded from PostgreSQL.

Operational Note: On first visit, citizens and staff see only live open or upcoming camps without needing technical knowledge, ensuring smooth navigation before logging in.

### Screen 2: Bilingual AI Registration Chat & Live Registration Passport

![Figure 8 2 Voice Registration](./images/figure_8_2_voice_registration.jpg)

*Figure 8.2: Bilingual AI Registration Chat & Live Registration Passport*

Patients speak or type in English, Hindi, or Hinglish to register for an open camp. The Registration Passport tracks all eight required fields live.

Operational Note: FastAPI validates every field and queues a job so UiRobot.exe updates Excel right away.

### Screen 3: UiPath RPA Mission Control & Live Job Queue

![Figure 8 3 Rpa Mission Control](./images/figure_8_3_rpa_mission_control.jpg)

*Figure 8.3: UiPath RPA Mission Control & Live Job Queue*

The Admin RPA screen shows the UiRobot.exe path, bot package, registrations.xlsx file, robot status, job logs, and Excel check buttons.

Operational Note: Heartbeats expire after 120 seconds, so Admins always see true robot availability.

### Screen 4: Doctor Consultation Screen & Digital Prescription Builder

![Figure 8 4 Doctor Consultation](./images/figure_8_4_doctor_consultation.jpg)

*Figure 8.4: Doctor Consultation Screen & Digital Prescription Builder*

Doctors select checked-in patients, enter diagnosis notes and follow-up dates, and create a digital prescription that appears in the patient's portal.

Operational Note: Medicine lines link to MedicineCatalog, so patients see dosage timing and warnings.

### Screen 5: Patient Prescription Upload & Medicine Information Vault

![Figure 8 5 Prescription Vault](./images/figure_8_5_prescription_vault.jpg)

*Figure 8.5: Patient Prescription Upload & Medicine Information Vault*

Patients upload prescription photos or PDFs. The system reads medicine names, explains their use, shows warnings, and offers a summary PDF.

Operational Note: Uploads use Gemini Vision, PDF extraction, and Windows OCR, with signed private file links.

### Screen 6: Medicine Reminder Schedule & 30-Day Adherence Tracker

![Figure 8 6 Medication Schedule](./images/figure_8_6_medication_schedule.jpg)

*Figure 8.6: Medicine Reminder Schedule & 30-Day Adherence Tracker*

Patients adjust alert times, turn on PostgreSQL-saved reminders, and view doses taken, missed, or snoozed over the last 30 days.

Operational Note: Timezone-aware triggers in PostgreSQL keep reminders reliable after restarts.

### Screen 7: Operations & Analytics Dashboard with Report Downloads

![Figure 8 7 Analytics Dashboard](./images/figure_8_7_analytics_dashboard.jpg)

*Figure 8.7: Operations & Analytics Dashboard with Report Downloads*

Admins and Doctors view live figures for registrations, attendance, adherence, services, and RPA success, with PDF, Excel, and CSV downloads.

Operational Note: Excel exports sanitize formula characters (CWE-1236) and include a service bar chart.

### 8.1 Summary of Verified Output Screens

Table 8.1 summarizes what each output screen demonstrates in real time from the shared PostgreSQL database across Patient, Doctor, and Admin roles.

| Screenshot Figure | Portal Access | Key Behavior Verified on Screen |
| --- | --- | --- |
| Figure 8.1 (Home & Camps) | Public / All Roles | Displays active/upcoming camps synced with Asia/Kolkata dates and main capabilities |
| Figure 8.2 (AI Voice Intake) | Patient Only | Groq Whisper/LLaMA bilingual intake with live 8-field Registration Passport |
| Figure 8.3 (RPA Mission Control) | Admin Only | Live UiRobot.exe detection, .nupkg path, robot heartbeats & DB-Excel check |
| Figure 8.4 (Doctor Workspace) | Doctor Only | Queue token review, diagnosis entry & instant digital prescription creation |
| Figure 8.5 (Prescription Vault) | Patient Only | Upload JPG/PNG/PDF prescriptions, read usage warnings & export summary PDF |
| Figure 8.6 (Schedule & Adherence) | Patient Only | Editable APScheduler reminder slots & fair 30-day due-dose adherence tracker |
| Figure 8.7 (Analytics & Exports) | Admin & Doctor | Camp registration charts, service breakdown & PDF/Excel/CSV report exports |

---

## 9. Future Scope

CampPulse AI already delivers an end-to-end system connecting patient registration, camp check-in, doctor consultation, prescription understanding, and home dose reminders. In future releases, several useful additions can expand its impact even further.

1. Integration with National Health IDs (ABDM / ABHA): With patient consent, camp health passes and digital prescriptions can connect to India's Ayushman Bharat Health Account (ABHA) so patients keep one lifelong record across clinics and hospitals.

2. Offline Support for Low-Network Villages: Remote camps often face temporary mobile signal drops. Adding offline local browser storage (IndexedDB) will allow volunteers to save camp registrations offline and automatically push them to PostgreSQL and Excel once internet returns.

3. WhatsApp, SMS & Voice Call Reminders: Because CampPulse AI already tracks reminder attempts in notification_attempts, connecting approved WhatsApp Business messages, SMS alerts, and automated Hindi phone calls will help elderly patients on basic keypad phones take doses on time.

4. Multi-Camp Medicine Stock Forecasting: By reviewing attendance and ailment trends across multiple camps over several months, scheduled UiPath bots can warn organizers early when common tablets or test strips are running low before a new camp starts.

5. Support for Additional Regional Languages: Currently the interface and voice prompts support English, Hindi, and Hinglish. Because UI labels and TTS voices are cleanly separated inside translations.js and voice helpers, regional languages such as Marathi, Tamil, or Bengali can be added later without changing backend database logic.

### 9.1 Project Conclusion

CampPulse AI shows how artificial intelligence and enterprise robotic automation can solve real problems in community healthcare without adding complexity for doctors, volunteers, or patients. By keeping critical checks inside PostgreSQL and FastAPI, using bilingual voice and vision AI only where they genuinely save time, and letting UiRobot.exe handle legacy Excel updates automatically, the platform delivers a smooth, dependable experience from initial camp registration through continuous home recovery.

Across 35 automated backend and frontend tests, database schema checks, and live UiPath lock-recovery tests, every module demonstrated high accuracy and strong role privacy. CampPulse AI stands as a practical, well-tested solution ready for academic evaluation and real outreach deployments.

Table 9.2 recaps the completed deliverables verified across all components of CampPulse AI.

| Project Deliverable | Verified Achievement |
| --- | --- |
| Web Portals (React 19 + Vite) | 3 role portals (Patient, Doctor, Admin) with English/Hindi switch & accessibility mode |
| Backend API (FastAPI) | 79 REST endpoints across 5 routers secured by scrypt, HS256 JWT & IDOR checks |
| Database & Scheduler | 36 relational PostgreSQL 18 tables + persistent APScheduler dose alerts |
| AI & OCR Pipeline | Groq Whisper/LLaMA bilingual intake, Edge-TTS male voice & Gemini/PDF/WinRT OCR |
| UiPath Enterprise RPA | 15 VB.NET XAML workflows syncing registrations.xlsx with read-back & lock recovery |
| Automated Test Coverage | 17 Pytest backend tests + 18 Vitest frontend tests passing cleanly (100% pass) |

---

## 10. References & Bibliography

[1] Tiangolo, S. (2025). FastAPI Modern Python Web Framework Documentation. Retrieved from https://fastapi.tiangolo.com/

[2] PostgreSQL Global Development Group. (2025). PostgreSQL 18 Relational Database Documentation. Retrieved from https://www.postgresql.org/docs/

[3] SQLAlchemy Authors. (2025). SQLAlchemy 2.0 ORM and Alembic Migration Guide. Retrieved from https://docs.sqlalchemy.org/

[4] Meta Open Source & Vite Contributors. (2025). React 19 UI Library and Vite 6 Build System Guide. Retrieved from https://react.dev/

[5] UiPath Inc. (2025). UiPath Studio, Robot and REFramework Enterprise Automation Guide. Retrieved from https://docs.uipath.com/

[6] Groq Inc. (2025). LLaMA 3.1 Structured Inference and Whisper Speech-to-Text API Reference. Retrieved from https://console.groq.com/docs/

[7] Google AI / Google DeepMind. (2025). Gemini 2.5 Flash Vision API Documentation. Retrieved from https://ai.google.dev/

[8] Microsoft Corporation. (2025). Windows Runtime (WinRT) PdfDocument and OcrEngine Documentation & Neural Edge-TTS Voices.

[9] Agricola, A., & APScheduler Contributors. (2025). Advanced Python Scheduler (APScheduler 3.x) SQLAlchemyJobStore Reference.

[10] OWASP Foundation. (2024). Formula Injection Prevention (CWE-1236) and IDOR Security Cheat Sheets.

[11] ReportLab Inc. & OpenPyXL Authors. (2025). ReportLab PDF Generation and OpenPyXL Workbook Guides.

[12] World Health Organization (WHO). (2024). Digital Adaptation Kit for Primary Healthcare and Medication Adherence.
