# Software Requirements Specification (SRS)
# Standalone On-Duty (OD) Management Portal
**Saveetha Engineering College**

---

**Document Version:** 1.0  
**Date:** October 23, 2025  
**Prepared By:** Student Tech Society / Development Team  
**Status:** Draft for Review

---

## Document Revision History

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | Oct 23, 2025 | Development Team | Initial SRS document creation |

---

## Table of Contents

1. [Introduction](#1-introduction)
   - 1.1 Purpose
   - 1.2 Document Conventions
   - 1.3 Intended Audience
   - 1.4 Project Scope
   - 1.5 References

2. [Overall Description](#2-overall-description)
   - 2.1 Product Perspective
   - 2.2 Product Functions
   - 2.3 User Classes and Characteristics
   - 2.4 Operating Environment
   - 2.5 Design and Implementation Constraints
   - 2.6 Assumptions and Dependencies

3. [System Features and Requirements](#3-system-features-and-requirements)
   - 3.1 Functional Requirements
   - 3.2 Non-Functional Requirements

4. [System Architecture](#4-system-architecture)
   - 4.1 High-Level Architecture
   - 4.2 Component Description
   - 4.3 Data Flow Diagrams
   - 4.4 Database Schema Design

5. [External Interface Requirements](#5-external-interface-requirements)
   - 5.1 User Interfaces
   - 5.2 Hardware Interfaces
   - 5.3 Software Interfaces
   - 5.4 Communication Interfaces

6. [Other Requirements](#6-other-requirements)
   - 6.1 Internationalization Requirements
   - 6.2 Legal and Regulatory Requirements

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document provides a complete description of the **Standalone On-Duty (OD) Management Portal** for Saveetha Engineering College. 

**The portal aims to:**
- Digitize and automate the complete OD approval workflow
- Eliminate manual paperwork and physical signature collection
- Provide real-time tracking and transparency to students and faculty
- Integrate with existing MyCamu ERP system for final attendance updates only
- Reduce OD processing time from 1-3 weeks to 24-72 hours
- Enforce accountability through proof submission and verification
- Provide analytics and audit trails for administrative oversight

**This document is intended for:**
- Development team (students/freelancers building the system)
- College administration and faculty (stakeholders and end users)
- IT department (for MyCamu integration and infrastructure support)
- Quality assurance team (for testing and validation)
- Future maintainers and system administrators

**Scope of this document:**
This SRS covers all functional and non-functional requirements for the Phase 1 MVP (Minimum Viable Product) of the OD Portal. Future enhancements like biometric integration, AI-powered document verification, and native mobile apps are mentioned but not detailed in this version.

---

### 1.2 Document Conventions

**IEEE Standard:** This document follows IEEE 830-1998 SRS standard structure.

**Requirement Priority Levels:**
- **High (Critical):** Must be implemented for MVP launch. System cannot function without this.
- **Medium (Important):** Should be implemented for complete functionality but system can operate without it temporarily.
- **Low (Nice-to-have):** Desirable features that enhance user experience but are not critical for launch.

**Modal Verbs:**
- **"Shall"** indicates mandatory requirement (must be implemented)
- **"Should"** indicates desirable requirement (recommended)
- **"May"** indicates optional requirement (can be deferred)

**Key Acronyms and Abbreviations:**
- **OD:** On-Duty (approved absence from classes for valid reasons)
- **SRS:** Software Requirements Specification
- **API:** Application Programming Interface
- **REST:** Representational State Transfer
- **JWT:** JSON Web Token (authentication mechanism)
- **HOD:** Head of Department
- **ERP:** Enterprise Resource Planning
- **PWA:** Progressive Web Application
- **RBAC:** Role-Based Access Control
- **MVC:** Model-View-Controller architecture
- **HTTPS:** Hypertext Transfer Protocol Secure
- **TLS:** Transport Layer Security
- **SMS:** Short Message Service
- **GDPR:** General Data Protection Regulation
- **RPO:** Recovery Point Objective
- **RTO:** Recovery Time Objective
- **CDN:** Content Delivery Network

---

### 1.3 Intended Audience

**Primary Users:**

1. **Students** (~2000 users)
   - Apply for On-Duty leave
   - Track application status in real-time
   - Upload participation proof after event
   - View OD history and remaining quota
   - Receive notifications about approvals/rejections
   - **Technical Expertise:** Basic (smartphone/computer literacy)
   - **Usage Frequency:** Occasional (2-5 times per semester)

2. **Faculty/Mentors/Class Coordinators** (~150 users)
   - Review OD applications from assigned students
   - Approve or reject with comments
   - View student attendance history
   - Verify participation proof after event
   - **Technical Expertise:** Moderate
   - **Usage Frequency:** Frequent (daily during peak OD periods)

3. **Heads of Department (HOD)** (~15 users)
   - Approve OD requests exceeding 3 days
   - View department-wise OD statistics
   - Bulk approval for group events
   - **Technical Expertise:** Moderate
   - **Usage Frequency:** Regular (2-3 times per week)

4. **Principal** (1 user)
   - Final approval for special cases (>7 days, international)
   - Executive dashboard view
   - Policy decision support
   - **Technical Expertise:** Moderate
   - **Usage Frequency:** Occasional

5. **Administrative Staff** (~5 users)
   - System configuration and settings
   - User management (add/edit/deactivate)
   - Analytics and reporting
   - Audit log review
   - MyCamu integration monitoring
   - **Technical Expertise:** High
   - **Usage Frequency:** Daily

**Secondary Users:**

6. **Parents** (~2000 users - one per student)
   - Receive SMS notifications when student OD approved/rejected
   - View OD status through shared link (optional)
   - **Technical Expertise:** Low to Basic
   - **Usage Frequency:** Passive (receive notifications only)

7. **IT Department Staff** (~3-5 users)
   - System deployment and maintenance
   - Database management
   - MyCamu API integration
   - Server monitoring
   - Security updates
   - **Technical Expertise:** Expert
   - **Usage Frequency:** Regular maintenance

---

### 1.4 Project Scope

#### **In Scope (Phase 1 - MVP)**

**Core Functionality:**
1. Complete OD application workflow from submission to final approval
2. Multi-level approval hierarchy (Mentor → HOD → Principal) with conditional routing
3. Document upload and secure cloud storage (certificates, invitations, participation proof)
4. Real-time notifications via Email, SMS, and In-app notification center
5. Post-OD proof submission workflow with 7-day deadline
6. OD quota management (10 days per subject per semester - configurable)
7. One-way integration with MyCamu ERP for attendance updates
8. Comprehensive audit logging for all user actions
9. Analytics dashboard for admin with reports and insights
10. Mobile-responsive Progressive Web Application (PWA)
11. Role-based access control (Student, Faculty, HOD, Principal, Admin)
12. User authentication and profile management
13. Real-time status tracking for students ("Pending with Dr. X since Y hours")
14. Approval bottleneck identification and escalation alerts

**Technical Implementation:**
- Web-based application (no installation required)
- Frontend: React.js 18+ with TypeScript and Material-UI
- Backend: Node.js with Express.js REST API
- Database: PostgreSQL OR MongoDB (cloud-hosted)
- File Storage: AWS S3 OR Cloudflare R2
- Caching: Redis (optional for Phase 1)
- Authentication: JWT with bcrypt password hashing
- Deployment: Cloud infrastructure (AWS/Azure/DigitalOcean)
- CI/CD: GitHub Actions for automated deployment

#### **Out of Scope (Future Phases)**

The following features are acknowledged as valuable but are **not included in Phase 1**:

1. **Complete Attendance Management System**
   - Daily attendance marking
   - Biometric device integration
   - Attendance reports for all classes
   - *Reason:* This portal focuses solely on OD workflow; general attendance remains in MyCamu

2. **Native Mobile Applications**
   - iOS app (App Store)
   - Android app (Play Store)
   - *Reason:* PWA provides mobile functionality; native apps are Phase 2

3. **Automated Document Verification**
   - OCR scanning of certificates
   - AI-powered fake certificate detection
   - Automatic cross-verification with event organizers
   - *Reason:* Requires ML infrastructure; manual verification sufficient for Phase 1

4. **Integration with Biometric Devices**
   - Real-time attendance data from fingerprint scanners
   - Automatic OD attendance marking via biometric system
   - *Reason:* Requires vendor-specific APIs; Phase 2 enhancement

5. **Blockchain-Based Certificate Verification**
   - Immutable OD certificate storage
   - QR code verification with blockchain
   - *Reason:* Nice-to-have but not critical for MVP

6. **Student Fee Management**
   - Fee payment tracking
   - Fine calculations
   - *Reason:* Different module, handled by MyCamu

7. **Academic Performance Tracking**
   - Grade management
   - Internal marks
   - *Reason:* Different module, handled by MyCamu

8. **Timetable Management**
   - Class scheduling
   - Faculty assignment
   - *Reason:* Different module, handled by MyCamu

9. **Multi-Language Support**
   - Tamil language interface
   - Hindi language interface
   - *Reason:* English sufficient for engineering college; Phase 2 if needed

10. **Advanced Analytics with Machine Learning**
    - Predictive modeling of OD abuse
    - Anomaly detection
    - *Reason:* Requires data collection over time; Phase 2

#### **Project Boundaries**

**What this system IS:**
- A **specialized workflow automation tool** for OD management
- A **frontend interface** with better UX than MyCamu
- An **integration layer** that pushes final data to MyCamu

**What this system IS NOT:**
- A replacement for MyCamu ERP
- A complete attendance management system
- A student information system
- A learning management system

---

### 1.5 References

1. **IEEE 830-1998:** IEEE Recommended Practice for Software Requirements Specifications
2. **MyCamu ERP Documentation** (to be provided by college IT department)
3. **Best Practices from Top Universities:** 
   - Stanford OD Process Documentation
   - MIT Leave Management System
   - Oxford Student Administration System
4. **Technology Documentation:**
   - React.js Official Documentation (https://react.dev)
   - Node.js Official Documentation (https://nodejs.org/docs)
   - PostgreSQL Documentation (https://www.postgresql.org/docs)
   - JWT Standard (RFC 7519)
5. **Security Standards:**
   - OWASP Top 10 Web Security Risks
   - Indian IT Act 2000
   - GDPR Compliance Guidelines
6. **Design References:**
   - Material Design Guidelines (Google)
   - Web Content Accessibility Guidelines (WCAG 2.1)

---

## 2. Overall Description

### 2.1 Product Perspective

The **OD Portal** is a **standalone web application** that operates independently but integrates with the existing MyCamu ERP system at a single point: **final attendance update after OD approval**.

#### **System Context Diagram**

```
┌─────────────────────────────────────────────────────────┐
│                  External Systems                        │
│                                                          │
│  ┌────────────┐   ┌────────────┐   ┌────────────┐     │
│  │  MyCamu    │   │    SMS     │   │   Email    │     │
│  │    ERP     │   │  Gateway   │   │  Service   │     │
│  │  (Saveetha)│   │  (MSG91)   │   │(SendGrid)  │     │
│  └──────┬─────┘   └──────┬─────┘   └──────┬─────┘     │
└─────────┼────────────────┼────────────────┼───────────┘
          │                │                │
          │ REST API       │ API            │ API
          │ (One-way)      │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────┐
│              OD Portal (This System)                     │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │  Frontend Layer (React PWA)                     │    │
│  │  - Student Interface                            │    │
│  │  - Faculty Dashboard                            │    │
│  │  - Admin Panel                                  │    │
│  └──────────────────┬─────────────────────────────┘    │
│                     │ HTTPS                              │
│  ┌──────────────────▼─────────────────────────────┐    │
│  │  API Gateway & Security Layer                   │    │
│  │  - JWT Authentication                           │    │
│  │  - Rate Limiting                                │    │
│  │  - CORS Handler                                 │    │
│  └──────────────────┬─────────────────────────────┘    │
│                     │                                    │
│  ┌──────────────────▼─────────────────────────────┐    │
│  │  Business Logic Layer (Node.js Services)        │    │
│  │  - User Management Service                      │    │
│  │  - OD Management Service                        │    │
│  │  - Approval Workflow Engine                     │    │
│  │  - Notification Service                         │    │
│  │  - MyCamu Integration Service                   │    │
│  └──────────────────┬─────────────────────────────┘    │
│                     │                                    │
│  ┌──────────────────▼─────────────────────────────┐    │
│  │  Data Layer                                      │    │
│  │  - PostgreSQL/MongoDB (Primary Database)        │    │
│  │  - Redis (Cache & Job Queue)                    │    │
│  │  - AWS S3/Cloudflare R2 (File Storage)         │    │
│  └──────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
          │                                    │
          ▼                                    ▼
   ┌──────────────┐                    ┌──────────────┐
   │  Monitoring  │                    │   Backup     │
   │   Services   │                    │   Services   │
   │  (Sentry,    │                    │  (Automated  │
   │   PM2)       │                    │   Daily)     │
   └──────────────┘                    └──────────────┘
```

#### **Key Integration Points**

1. **MyCamu ERP (One-Way Integration)**
   - **Direction:** OD Portal → MyCamu (push only)
   - **Method:** REST API call
   - **Data Pushed:** Approved OD details (student ID, dates, subjects, certificate URL)
   - **Frequency:** Immediately after OD final approval (asynchronous background job)
   - **Failure Handling:** 3 retry attempts with exponential backoff; admin alert on failure
   - **Critical Dependency:** YES - System must have MyCamu API access

2. **SMS Gateway (MSG91/Twilio)**
   - **Purpose:** Send SMS notifications for approvals, rejections, reminders
   - **Integration:** REST API
   - **Frequency:** Event-driven (on approval/rejection/deadline)
   - **Critical Dependency:** MEDIUM - System functional without SMS but notifications delayed

3. **Email Service (SendGrid/AWS SES)**
   - **Purpose:** Send email notifications and verification links
   - **Integration:** SMTP or REST API
   - **Frequency:** Event-driven
   - **Critical Dependency:** MEDIUM - System functional without email but user experience degraded

4. **Cloud Storage (AWS S3/Cloudflare R2)**
   - **Purpose:** Store uploaded documents securely
   - **Integration:** SDK (AWS SDK or S3-compatible API)
   - **Frequency:** On-demand (file upload/download)
   - **Critical Dependency:** HIGH - Document upload is core feature

---

### 2.2 Product Functions

The OD Portal provides the following major functions:

#### **F1. User Management**
- Student registration with Saveetha email validation (@saveetha.ac.in)
- Role-based authentication (Student, Faculty, HOD, Principal, Admin)
- Password management (reset, change)
- Profile management (update phone, parent phone)
- Auto-assignment of mentor based on department and section

#### **F2. OD Application Management**
- Submit OD request with comprehensive details:
  - OD Type (Conference, Sports, Medical, Cultural, Workshop, Other)
  - Title and detailed description
  - Start and end dates
  - Affected subjects
  - Supporting documents upload (certificates, invitations)
- Real-time validation:
  - Quota availability check (10 days per subject per semester)
  - Date conflict detection (exams, holidays)
  - Weekend/holiday exclusion from OD days calculation
- Track application status with detailed timeline
- Cancel pending applications
- View complete application history

#### **F3. Approval Workflow**
- Automatic intelligent routing based on rules:
  - ≤3 days: Mentor approval only
  - >3 days: Mentor → HOD
  - >7 days OR International: Mentor → HOD → Principal
- Faculty approval dashboard with:
  - Pending approvals queue
  - Student attendance history
  - Previous OD records
  - Uploaded documents viewer
- Three approval actions:
  - Approve (with optional comments)
  - Reject (with mandatory reason)
  - Request Clarification (sends notification to student)
- Bulk approval capability for group events (sports team, cultural troupe)
- SLA-based escalation (automated reminder if no action in 24 hours)
- Complete approval history with timestamps and comments

#### **F4. Document Management**
- Secure cloud storage of all documents
- Supported formats: PDF, JPG, PNG (max 5MB per file)
- Signed URLs with 1-hour expiration for security
- Post-OD proof submission workflow:
  - 7-day deadline from OD end date
  - Automated reminder notifications (Day 3, Day 6, Day 7)
  - Mentor verification of submitted proof
  - OD revocation if proof not submitted/verified
- Digital OD certificate generation with QR code (optional Phase 1 feature)

#### **F5. Notification System**
- Multi-channel notifications:
  - **Email:** Detailed updates with links
  - **SMS:** Critical actions (approval, rejection)
  - **In-app:** Notification bell with unread count
- Notification triggers:
  - OD submission confirmation
  - Routed to approver
  - Approval/rejection with comments
  - Proof submission reminder
  - Escalation alerts
- Parent notifications:
  - SMS to parent phone on approval/rejection
  - Simple status message

#### **F6. Quota Management**
- Enforce configurable OD quota (default: 10 days per subject per semester)
- Real-time quota tracking:
  - Used days calculation on approval
  - Remaining days display to student
  - Quota exceeded prevention
- Automatic quota restoration if OD revoked
- Admin override capability for special cases
- Per-semester quota reset

#### **F7. MyCamu Integration**
- Push approved OD data to MyCamu attendance system
- Data synchronization:
  - Student ID, OD dates, affected subjects
  - OD type and certificate URL
  - Approval chain (who approved)
- Background job processing (asynchronous):
  - Queued immediately after approval
  - Student sees "Approved" instantly
  - MyCamu sync happens in background (5-10 seconds)
- Robust error handling:
  - 3 retry attempts with exponential backoff (5s, 25s, 125s)
  - Detailed error logging
  - Admin alert if all retries fail
  - Manual retry trigger in admin panel
- Sync status tracking:
  - `mycamu_synced` flag in database
  - Sync timestamp logging
  - Admin dashboard showing sync success rate

#### **F8. Analytics and Reporting**
- Admin analytics dashboard with metrics:
  - Total ODs this month/semester
  - Pending approvals by approver
  - Average approval time
  - Department-wise OD distribution
  - OD type breakdown (pie chart)
  - Approval vs rejection rate
  - Quota utilization statistics
- Bottleneck identification:
  - Approvers with high pending count
  - Long-pending applications (>48 hours)
  - Frequent rejection patterns
- Exportable reports (PDF, Excel):
  - Monthly OD summary
  - Department-wise report
  - Student-wise OD history
  - Custom date range reports
- Filters: Date range, department, OD type, status

#### **F9. Audit and Compliance**
- Comprehensive activity logging:
  - All user actions (submit, approve, reject, update)
  - Timestamp and IP address
  - User agent (browser/device info)
  - Action details in JSON format
- Audit log viewer for admin:
  - Search by user, action, date
  - Filter by event type
  - Export audit logs
- Compliance features:
  - Data export for students (GDPR compliance)
  - Account deletion with data anonymization
  - 2-year audit log retention
- System settings changelog:
  - Track who changed what setting when
  - Rollback capability

#### **F10. System Administration**
- User management:
  - Add/edit/deactivate users
  - Assign/reassign mentors
  - Bulk user import from CSV
- System configuration:
  - OD quota limits (per subject, per semester)
  - Holiday calendar management
  - Exam schedule configuration
  - Notification templates customization
- System health monitoring:
  - API uptime status
  - Database connection status
  - MyCamu sync success rate
  - Storage usage metrics
- Broadcast announcements to all users
- System maintenance mode toggle

---

### 2.3 User Classes and Characteristics

| User Class | Count | Technical Expertise | Usage Frequency | Key Needs | Priority |
|------------|-------|---------------------|-----------------|-----------|----------|
| **Students** | ~2000 | Basic (smartphone literacy) | Occasional (2-5 times/semester) | Easy submission, real-time tracking, mobile access, transparent process | **High** |
| **Faculty/Mentors** | ~150 | Moderate | Frequent (daily during peak) | Quick approval, student history visibility, mobile access, minimal clicks | **High** |
| **Heads of Department (HOD)** | ~15 | Moderate | Regular (2-3 times/week) | Batch approval, department analytics, email notifications | **High** |
| **Principal** | 1 | Moderate | Occasional (special cases only) | Executive dashboard, final authority, summary reports | **Medium** |
| **Administrative Staff** | ~5 | High | Daily (system management) | System configuration, analytics, audit logs, user management | **High** |
| **Parents** | ~2000 | Low to Basic | Passive (receive notifications) | SMS notifications, simple status messages | **Low** |
| **IT Department** | ~3-5 | Expert | Regular (maintenance) | Server access, database management, API integration, logs | **Medium** |

---

### 2.4 Operating Environment

#### **Hardware Requirements**

**Client Side (Users):**
- **Desktop/Laptop:** Any modern computer (2015 or newer)
  - Minimum RAM: 4GB
  - Processor: Dual-core 1.6GHz or better
  - Screen Resolution: 1024×768 minimum (1920×1080 recommended)
- **Mobile Devices:** Smartphones with minimum 2GB RAM
  - Android 8.0+ or iOS 13+
  - Minimum Screen: 360px width (modern smartphones)
- **Internet Connection:** Minimum 2G (512 kbps) - 3G or better recommended

**Server Side (Hosting):**
- **Application Server:**
  - Minimum: 2GB RAM, 2 vCPU, 50GB SSD
  - Recommended: 4GB RAM, 2 vCPU, 100GB SSD (for 2000 users)
  - Scalable to 8GB RAM, 4 vCPU for peak loads
- **Database Server:**
  - Option 1: Same as application server (cost-effective for MVP)
  - Option 2: Dedicated managed database (AWS RDS, MongoDB Atlas)
  - Storage: 20GB minimum, auto-scaling
- **Storage:** Cloud object storage (AWS S3/Cloudflare R2) - 50GB initial allocation

#### **Software Environment**

**Client Side:**
- **Web Browsers (Supported):**
  - Google Chrome 90+ (Recommended)
  - Mozilla Firefox 88+
  - Apple Safari 14+ (macOS/iOS)
  - Microsoft Edge 90+
  - *(Note: Internet Explorer not supported)*
- **Operating Systems:**
  - Desktop: Windows 10+, macOS 10.14+, Ubuntu 20.04+
  - Mobile: Android 8+, iOS 13+
- **No Installation Required:** Browser-based access only

**Server Side:**
- **Operating System:** Ubuntu 22.04 LTS (Linux) - preferred
  - Alternatives: Debian 11, CentOS 8, Amazon Linux 2
- **Runtime Environment:**
  - Node.js 20 LTS (long-term support)
  - npm 10+ (Node Package Manager)
- **Database:**
  - **Option A:** PostgreSQL 14+ (recommended for complex queries)
  - **Option B:** MongoDB 6+ (flexible schema, faster development)
- **Cache/Job Queue:** Redis 7+ (optional but recommended)
- **Web Server:** Nginx 1.24+ (reverse proxy, load balancer, SSL termination)
- **Process Manager:** PM2 5+ (Node.js process management, auto-restart)
- **SSL Certificate:** Let's Encrypt (free, auto-renewal via Certbot)

**Development Tools:**
- Version Control: Git with GitHub/GitLab
- CI/CD: GitHub Actions or GitLab CI
- Monitoring: Sentry (error tracking), PM2 (process monitoring)
- Uptime Monitoring: Better Uptime or UptimeRobot

#### **Network Environment**

- **Internal Access:** College campus WiFi and mobile data
- **External Access:** Public internet for off-campus access (students at hostel, faculty from home)
- **Bandwidth Requirements:**
  - Server: Minimum 10 Mbps upload/download
  - Client: Minimum 512 kbps (works on 2G, 3G+ recommended)
- **Protocols:**
  - HTTPS (TLS 1.3) for web traffic
  - WebSocket (WSS) for real-time notifications (optional Phase 1)
- **Firewall:** Open ports 80 (HTTP - redirect to HTTPS), 443 (HTTPS), 22 (SSH - restricted to admin IPs)

#### **Integration Environment**

- **MyCamu ERP:** REST API over HTTPS
  - Requires API key from college IT department
  - Base URL: `https://mycamu-api.saveetha.ac.in` (example)
- **SMS Gateway (MSG91/Twilio):** REST API, API key authentication
- **Email Service (SendGrid/AWS SES):** SMTP or REST API
- **File Storage (AWS S3/Cloudflare R2):** S3-compatible SDK

---

### 2.5 Design and Implementation Constraints

#### **C1. Technical Constraints**

**C1.1** The system **shall** use web technologies only (HTML, CSS, JavaScript) - no desktop application or browser plugin installation required.

**C1.2** The system **shall** be compatible with MyCamu ERP's existing API structure and authentication methods (to be determined from MyCamu documentation).

**C1.3** The system **shall not** directly access MyCamu's database for security and data integrity reasons - API-only integration.

**C1.4** The system **should** support Internet Explorer 11 only if explicitly required by college administration (not recommended due to security concerns).

**C1.5** File uploads **shall** be limited to:
- Maximum 5MB per file
- Maximum 20MB total per OD application (4-5 files)
- Supported formats: PDF, JPG, JPEG, PNG only

**C1.6** The system **shall** handle minimum 100 concurrent users without performance degradation (response time <3 seconds for 95% of requests).

**C1.7** The system **shall** use RESTful API architecture for all client-server communication.

**C1.8** The frontend **shall** be built as a Progressive Web Application (PWA) for mobile-like experience without app store deployment.

#### **C2. Security Constraints**

**C2.1** All passwords **shall** be hashed using bcrypt with minimum 10 salt rounds - **no plain-text storage**.

**C2.2** API authentication **shall** use JWT (JSON Web Tokens) with maximum 7-day expiration.

**C2.3** All client-server communication **shall** be over HTTPS only - no HTTP allowed in production.

**C2.4** Student data **shall** be isolated - students cannot view other students' OD details (enforced at database query level).

**C2.5** File storage **shall** use signed URLs with maximum 1-hour expiration for security.

**C2.6** The system **shall** implement rate limiting: maximum 100 API requests per minute per user to prevent abuse.

**C2.7** API endpoints **shall** validate all inputs to prevent SQL injection, XSS, and CSRF attacks.

**C2.8** Sensitive configuration (API keys, database passwords) **shall** be stored in environment variables, not in source code.

**C2.9** The system **shall** implement role-based access control (RBAC) with proper authorization checks on every protected endpoint.

**C2.10** Database backups **shall** be encrypted at rest and during transfer.

#### **C3. Regulatory and Policy Constraints**

**C3.1** The system **shall** comply with Indian IT Act 2000 for data protection and privacy.

**C3.2** The system **should** provide GDPR-compliant data export functionality (students can download their data in JSON/CSV format).

**C3.3** The system **shall** maintain audit logs for minimum **2 years** for compliance and dispute resolution.

**C3.4** Student email addresses **shall** be validated to end with `@saveetha.ac.in` - external emails not allowed for registration.

**C3.5** OD quota limits **shall** be configurable by administrator (default: 10 days per subject per semester) to align with college policies.

**C3.6** The system **shall** implement "right to be forgotten" - students can request account deletion after graduation.

#### **C4. Business Constraints**

**C4.1** Development budget: Maximum **₹50,000** ($600 USD) if outsourced to freelancers.
- If built by student team: Development cost = ₹0

**C4.2** Operational (hosting) cost: Maximum **₹2,000/month** ($24/month) to ensure sustainability.

**C4.3** Development timeline: **3-4 months** for MVP (minimum viable product) launch.

**C4.4** The system **shall** be maintainable by college IT team or student Tech Society post-deployment (no vendor lock-in).

**C4.5** The system **shall** use open-source technologies where possible to minimize licensing costs.

#### **C5. Deployment and Infrastructure Constraints**

**C5.1** The system **shall** be deployable on cloud infrastructure (AWS, Azure, DigitalOcean, or similar) - no on-premise server requirement initially.

**C5.2** The system **shall** support both production and staging environments for testing before releases.

**C5.3** Database backups **shall** be automated (daily minimum) with 30-day retention.

**C5.4** System downtime for planned maintenance **shall not** exceed 2 hours per month, preferably during off-peak hours (after 10 PM).

**C5.5** The system **shall** support blue-green deployment or rolling updates to minimize downtime during updates.

**C5.6** The deployment process **shall** be documented with step-by-step instructions for future administrators.

#### **C6. Usability Constraints**

**C6.1** Students **shall** be able to submit an OD application within 5 minutes (first-time users with no prior training).

**C6.2** Faculty **shall** be able to approve/reject an OD within 1 minute from notification.

**C6.3** The system UI **shall** follow Material Design or equivalent modern design guidelines for consistency.

**C6.4** Error messages **shall** be user-friendly (avoid technical jargon) and actionable (tell user what to do next).

**C6.5** The system **should** provide contextual help/tooltips for complex form fields.

**C6.6** The mobile interface **shall** be optimized for one-hand use (buttons within thumb reach on smartphones).

---

### 2.6 Assumptions and Dependencies

#### **Assumptions**

**A1.** MyCamu ERP has a documented REST API for attendance updates. If not, college IT department can provide database access or create API endpoints.

**A2.** College IT department will provide MyCamu API credentials (API key, base URL, documentation) within 1 week of project kickoff.

**A3.** All students have access to:
- Saveetha University email (@saveetha.ac.in)
- A mobile phone number for SMS notifications
- Internet connectivity (college WiFi or mobile data)

**A4.** Faculty members check their Saveetha emails at least once per day during working hours.

**A5.** College has stable WiFi infrastructure across campus with minimum 2 Mbps speed in academic buildings and hostels.

**A6.** Students have smartphones or computers capable of running modern web browsers (Chrome, Firefox, Safari, Edge).

**A7.** MyCamu student database contains accurate and up-to-date information:
- Student IDs
- Department and section assignments
- Mentor assignments
- Parent contact numbers

**A8.** College academic calendar (holidays, exam schedules) is available in digital format and updated termly.

**A9.** At least **10-20 students** from each department will be available for pilot testing (2-week pilot phase).

**A10.** At least **one faculty member** from each department will act as early adopter and provide feedback during pilot.

**A11.** College administration supports digitization initiatives and will provide necessary approvals for pilot and rollout.

**A12.** Existing OD processes can run in parallel with the portal during transition phase (1-2 months) until full migration.

#### **Dependencies**

**Critical Dependencies (Project Cannot Proceed Without These):**

**D1. MyCamu ERP API availability and stability (CRITICAL)**
- Impact if unavailable: Cannot update attendance automatically
- Mitigation: Fall back to manual CSV export if API unavailable; push college IT to create API

**D2. College administration approval for pilot launch (CRITICAL)**
- Impact if unavailable: Cannot test with real students
- Mitigation: Build demo with mock data; present to management for buy-in

**D3. IT department cooperation for MyCamu integration (CRITICAL)**
- Impact if unavailable: Integration blocked
- Mitigation: Escalate to Principal; demonstrate working prototype to show value

**High Dependencies (Significant Impact):**

**D4. SMS gateway uptime (MSG91/Twilio) - HIGH**
- Impact if unavailable: No SMS notifications (fallback to email only)
- Mitigation: Use multiple SMS providers; queue messages for retry

**D5. Email service uptime (SendGrid/AWS SES) - HIGH**
- Impact if unavailable: No email notifications
- Mitigation: Use backup email service; self-hosted SMTP as last resort

**D6. Cloud storage service (AWS S3/Cloudflare R2) availability - HIGH**
- Impact if unavailable: Cannot upload documents
- Mitigation: Temporary file storage on server; sync to cloud when available

**D7. College network infrastructure and internet connectivity - HIGH**
- Impact if unavailable: System inaccessible from campus
- Mitigation: System accessible from external internet (mobile data); notify IT for network issues

**D8. Faculty willingness to adopt new system - HIGH**
- Impact if unavailable: Approval process blocked
- Mitigation: Training sessions; emphasize time savings; show approval from phone

**Medium Dependencies (Manageable Impact):**

**D9. Domain registration and DNS propagation - MEDIUM**
- Impact if unavailable: Delay in public access
- Mitigation: Use IP address temporarily; CloudFlare for fast DNS

**D10. SSL certificate renewal process - MEDIUM**
- Impact if unavailable: HTTPS warning in browsers
- Mitigation: Let's Encrypt auto-renewal; monitor expiration dates

**D11. Third-party library updates and security patches - MEDIUM**
- Impact if unavailable: Security vulnerabilities over time
- Mitigation: Monthly dependency updates; automated security scanning

**D12. Student participation in testing and feedback - MEDIUM**
- Impact if unavailable: Poor UX in production
- Mitigation: Incentivize testing (certificates, recognition); iterate based on feedback

**Low Dependencies (Minor Impact):**

**D13. Parent phone number accuracy in database - LOW**
- Impact if unavailable: Parents don't receive notifications
- Mitigation: Students can update parent phone in profile

**D14. Historical OD data migration from old system - LOW**
- Impact if unavailable: No historical reference
- Mitigation: Start fresh; historical data remains in MyCamu

---

## 3. System Features and Requirements

### 3.1 Functional Requirements

*[Full 82 functional requirements detailed in separate CSV - see attached file: `functional_requirements.csv`]*

**Summary of Functional Requirements:**

| FR ID | Requirement Category | Total Requirements | Priority High | Priority Medium | Priority Low |
|-------|---------------------|--------------------|--------------|-----------------|-||||
| FR1 | User Management | 8 | 6 | 2 | 0 |
| FR2 | OD Application Submission | 12 | 8 | 3 | 1 |
| FR3 | Approval Workflow | 11 | 7 | 3 | 1 |
| FR4 | Document Management | 8 | 5 | 2 | 1 |
| FR5 | Notification System | 8 | 4 | 3 | 1 |
| FR6 | Quota Management | 6 | 4 | 2 | 0 |
| FR7 | MyCamu Integration | 8 | 6 | 2 | 0 |
| FR8 | Analytics and Reporting | 8 | 0 | 4 | 4 |
| FR9 | Audit and Compliance | 6 | 2 | 2 | 2 |
| FR10 | System Administration | 7 | 2 | 3 | 2 |
| **TOTAL** | **10 Categories** | **82** | **44** | **26** | **12** |

**Key Functional Requirements (Top 10 Must-Haves for MVP):**

1. **FR1.1:** Student registration with Saveetha email validation
2. **FR1.4:** Login with email/student ID and password
3. **FR2.1:** OD submission form with all required fields
4. **FR2.5:** OD quota availability check before submission
5. **FR3.1:** Automatic routing to mentor as first approver
6. **FR3.6:** Approve/reject with comments
7. **FR4.1:** Secure cloud storage for documents
8. **FR5.3:** Email and SMS notification on approval
9. **FR7.1:** Push approved OD to MyCamu via API
10. **FR7.4:** Retry mechanism for MyCamu sync failures

---

### 3.2 Non-Functional Requirements

*[Full 49 non-functional requirements detailed in separate CSV - see attached file: `non_functional_requirements.csv`]*

**Summary of Non-Functional Requirements:**

| Category | Total Requirements | Priority High | Priority Medium | Priority Low |
|----------|--------------------|--------------|-----------------|--------------||
| Performance | 6 | 3 | 3 | 0 |
| Security | 10 | 9 | 1 | 0 |
| Reliability | 6 | 4 | 2 | 0 |
| Usability | 7 | 3 | 2 | 2 |
| Maintainability | 6 | 2 | 4 | 0 |
| Scalability | 3 | 0 | 2 | 1 |
| Compatibility | 4 | 3 | 1 | 0 |
| Compliance | 3 | 2 | 1 | 0 |
| Backup & Recovery | 4 | 3 | 1 | 0 |
| **TOTAL** | **49** | **29** | **17** | **3** |

**Critical Non-Functional Requirements (Top 10):**

1. **NFR-P1:** Support 100 concurrent users (< 2s response time)
2. **NFR-S1:** Bcrypt password hashing (10+ salt rounds)
3. **NFR-S2:** HTTPS with TLS 1.2+ for all communication
4. **NFR-S4:** Rate limiting (100 requests/min per user)
5. **NFR-S8:** Role-based access control (RBAC)
6. **NFR-R1:** 99% uptime (excluding planned maintenance)
7. **NFR-R3:** Daily automated database backups
8. **NFR-U1:** Mobile-responsive design (Google Mobile-Friendly ≥90)
9. **NFR-M3:** Comprehensive API documentation (Swagger/OpenAPI)
10. **NFR-BR1:** Automated daily backups with 30-day retention

---

## 4. System Architecture

### 4.1 High-Level Architecture

The OD Portal follows a **5-layer architecture** with clear separation of concerns:

**Architecture Diagram:**

![System Architecture](Chart showing 5-layer architecture - see generated chart)

**Layers:**

1. **Presentation Layer (Client-Side)**
   - React.js 18+ with TypeScript
   - Material-UI component library
   - Progressive Web App (PWA) capabilities
   - Responsive design (mobile-first)

2. **API Gateway & Security Layer**
   - Nginx reverse proxy
   - JWT authentication middleware
   - Rate limiting (100 req/min per user)
   - CORS handling
   - Request/response logging

3. **Business Logic Layer (Application Services)**
   - **User Service:** Authentication, authorization, profile management
   - **OD Management Service:** Submission, validation, status tracking
   - **Approval Workflow Service:** Routing, approval/rejection, escalation
   - **Notification Service:** Email, SMS, in-app notifications
   - **Integration Service:** MyCamu sync, retry logic, error handling

4. **Data Layer**
   - **Primary Database:** PostgreSQL/MongoDB (user data, OD applications, approvals)
   - **Cache Layer:** Redis (session store, job queue)
   - **File Storage:** AWS S3/Cloudflare R2 (documents, certificates)

5. **External Integration Layer**
   - **MyCamu ERP API:** Attendance updates (one-way push)
   - **SMS Gateway:** MSG91/Twilio
   - **Email Service:** SendGrid/AWS SES
   - **Monitoring:** Sentry (errors), PM2 (processes)

---

### 4.2 Component Description

*[Full component details in technology stack CSV - see attached file: `od_portal_tech_stack.csv`]*

**Key Components:**

**Frontend Components:**
- React Router for navigation
- Redux Toolkit for state management
- Axios for API calls
- Material-UI (MUI) for UI components
- React Hook Form for form validation

**Backend Components:**
- Express.js web framework
- JWT authentication (jsonwebtoken library)
- bcrypt for password hashing
- Multer for file upload handling
- Bull/BullMQ for background job queues
- Node-cron for scheduled tasks

**Database Components:**
- PostgreSQL/MongoDB as primary database
- Sequelize ORM (PostgreSQL) or Mongoose ODM (MongoDB)
- Redis for caching and job queues
- Database migration tools (Sequelize migrations / MongoDB Migrate)

---

### 4.3 Data Flow Diagrams

**DFD Level 0 (Context Diagram):**

```
                    ┌──────────────┐
                    │   Student    │
                    └───────┬──────┘
                            │
                            ▼
        ┌───────────────────────────────────┐
        │                                    │
        │      OD Portal System             │
        │                                    │
        └──┬──────────┬──────────┬──────────┘
           │          │          │
           ▼          ▼          ▼
      ┌────────┐ ┌────────┐ ┌──────────┐
      │Faculty │ │ Admin  │ │ MyCamu   │
      └────────┘ └────────┘ └──────────┘
```

**DFD Level 1 (OD Submission Process):**

```
Student
  │
  │ 1. Submit OD Request
  ▼
┌──────────────────────┐
│ Validate OD Request  │ ◄─── Holiday Calendar
└──────────┬───────────┘      Exam Schedule
           │                   Quota Data
           │ 2. Store OD
           ▼
┌──────────────────────┐
│  Store Documents     │ ◄─── AWS S3/R2
└──────────┬───────────┘
           │ 3. Route to Approver
           ▼
┌──────────────────────┐
│ Approval Workflow    │ ──┬──► Notify Faculty
└──────────┬───────────┘   │
           │               └──► Notify Student
           │ 4. Approved
           ▼
┌──────────────────────┐
│ Update Attendance    │ ───► MyCamu API
└──────────────────────┘
```

---

### 4.4 Database Schema Design

*[Complete database schema with 8 tables - see attached file: `od_portal_database_schema.csv`]*

**Entity Relationship Diagram (ERD) - Text Format:**

```
┌─────────────────────┐
│       users         │
├─────────────────────┤
│ id (PK)             │
│ student_id (UNIQUE) │
│ email (UNIQUE)      │
│ password_hash       │
│ full_name           │
│ department          │
│ year                │
│ section             │
│ phone               │
│ parent_phone        │
│ mentor_id (FK)      │──┐
│ role (ENUM)         │  │
│ is_active           │  │
│ created_at          │  │
│ updated_at          │  │
└──────────┬──────────┘  │
           │             │
           │ Mentor      │
           │ (self-ref)  │
           └──────────────┘
           │
           │ Creates
           ▼
┌──────────────────────────┐
│   od_applications        │
├──────────────────────────┤
│ id (PK)                  │
│ student_id (FK) ────────►│
│ od_type (ENUM)           │
│ title                    │
│ description              │
│ start_date               │
│ end_date                 │
│ total_days               │
│ affected_subjects (JSON) │
│ status (ENUM)            │
│ rejection_reason         │
│ proof_submitted          │
│ proof_verified           │
│ proof_deadline           │
│ mycamu_synced            │
│ mycamu_sync_at           │
│ submitted_at             │
│ approved_at              │
│ created_at               │
│ updated_at               │
└────────┬─────────────────┘
         │
         │ Has
         ▼
┌──────────────────────┐
│     documents        │
├──────────────────────┤
│ id (PK)              │
│ od_application_id(FK)│──►
│ document_type (ENUM) │
│ file_name            │
│ file_url             │
│ file_size            │
│ mime_type            │
│ uploaded_by (FK)     │
│ uploaded_at          │
└──────────────────────┘

┌──────────────────────┐
│     approvals        │
├──────────────────────┤
│ id (PK)              │
│ od_application_id(FK)│──►
│ approver_id (FK)     │──► users
│ approver_role (ENUM) │
│ approval_level (INT) │
│ status (ENUM)        │
│ comments             │
│ action_taken_at      │
│ created_at           │
└──────────────────────┘

┌──────────────────────┐
│   notifications      │
├──────────────────────┤
│ id (PK)              │
│ user_id (FK)         │──► users
│ od_application_id(FK)│──►
│ type (ENUM)          │
│ channel (ENUM)       │
│ title                │
│ message              │
│ is_read              │
│ sent_at              │
└──────────────────────┘

┌──────────────────────┐
│     od_quotas        │
├──────────────────────┤
│ id (PK)              │
│ student_id (FK)      │──► users
│ semester             │
│ subject_code         │
│ total_allowed        │
│ used_days            │
│ remaining_days       │
│ created_at           │
│ updated_at           │
└──────────────────────┘

┌──────────────────────┐
│    audit_logs        │
├──────────────────────┤
│ id (PK)              │
│ user_id (FK)         │──► users
│ od_application_id(FK)│──►
│ action               │
│ details (JSON)       │
│ ip_address           │
│ user_agent           │
│ created_at           │
└──────────────────────┘

┌──────────────────────┐
│  system_settings     │
├──────────────────────┤
│ id (PK)              │
│ key (UNIQUE)         │
│ value                │
│ description          │
│ updated_by (FK)      │──► users
│ updated_at           │
└──────────────────────┘
```

**Key Indexes for Performance:**
- `users.student_id`, `users.email` (UNIQUE)
- `od_applications.student_id`, `od_applications.status`
- `approvals.approver_id`, `approvals.status`
- `notifications.user_id`, `notifications.is_read`
- `audit_logs.user_id`, `audit_logs.created_at`

---

## 5. External Interface Requirements

### 5.1 User Interfaces

**General UI Principles:**
- **Mobile-First Design:** Optimized for smartphones (360px+), scales to desktop (1920px)
- **Material Design Guidelines:** Consistent with Google Material Design 3
- **Accessibility:** WCAG 2.1 Level AA compliance (color contrast, keyboard navigation)
- **Responsive:** Single codebase adapts to all screen sizes
- **Progressive Web App (PWA):** Installable, works offline (limited), fast loading

**User Interface Screens:**

#### **5.1.1 Student Interface**

**Login/Registration Screen**
- Email input (validated for @saveetha.ac.in)
- Password input with show/hide toggle
- "Remember Me" checkbox
- "Forgot Password" link
- "Register" link for new users
- Google reCAPTCHA (to prevent bots)

**Student Dashboard**
- **Header:** Logo, user name, notification bell, logout button
- **Summary Cards:** Total ODs submitted, Approved, Pending, Rejected, Remaining quota
- **Quick Actions:** "Apply for OD" prominent button
- **Recent ODs Table:** Latest 5 ODs with status badges (Pending/Approved/Rejected)
- **Navigation:** Home, Apply OD, My ODs, Profile, Notifications

**OD Application Form**
- **Step 1: Basic Details**
  - OD Type dropdown (Conference/Sports/Medical/Cultural/Workshop/Other)
  - Event Title (text input, max 200 chars)
  - Description (textarea, min 50 chars, max 1000 chars)
- **Step 2: Dates & Subjects**
  - Start Date (date picker)
  - End Date (date picker)
  - Total Days (auto-calculated, excluding weekends/holidays)
  - Affected Subjects (multi-select checkboxes or dropdown)
  - Quota Display: "You have X days remaining out of 10"
- **Step 3: Documents**
  - File upload area (drag-and-drop or click to browse)
  - File list with remove option
  - Max 5MB per file, 20MB total
  - Supported formats: PDF, JPG, PNG
- **Step 4: Review & Submit**
  - Summary of all entered data
  - Edit buttons for each section
  - Submit button (disabled until all required fields filled)

**OD Status Tracking Page**
- List view of all OD applications (paginated, 10 per page)
- Filters: Status (All/Pending/Approved/Rejected), Date Range
- Each OD card shows:
  - OD ID, Title, Dates, Status badge
  - Current stage: "Pending with Dr. Kumar (Mentor) since 18 hours"
  - Timeline visualization (Submitted → Mentor → HOD → Principal → Approved)
  - View Details button
- **Detail View Modal:**
  - All OD information
  - Uploaded documents (clickable to view/download)
  - Approval history with comments
  - Upload Proof button (if approved and within 7 days)

**Notification Center**
- Dropdown from bell icon
- List of notifications (latest 10)
- Unread count badge
- Click to mark as read
- Link to full notification history page

#### **5.1.2 Faculty Interface**

**Faculty Dashboard**
- **Header:** Logo, faculty name, notification bell, logout
- **Summary Cards:** Pending Approvals, Approved Today, Total ODs This Month
- **Pending Approvals Queue:**
  - Table/card view of ODs awaiting approval
  - Student name, OD type, dates, duration
  - Aging indicator (e.g., "Submitted 6 hours ago" - green if <24hrs, orange if 24-48hrs, red if >48hrs)
  - Quick Actions: Approve, Reject, View Details buttons
- **Navigation:** Dashboard, Pending Approvals, History, Profile

**OD Review Modal (Detailed View)**
- **Left Panel: OD Details**
  - Student information (name, student ID, department, year, section)
  - Student's current attendance percentage (if available)
  - OD request details (type, title, description, dates, subjects)
  - Uploaded documents viewer (embedded PDF/image viewer)
- **Right Panel: History & Actions**
  - Student's previous OD history (last 5 ODs)
  - Comments box (optional for approval, mandatory for rejection)
  - Three prominent buttons:
    - **Approve** (green) - "I approve this OD request"
    - **Reject** (red) - "I reject this request" (requires reason)
    - **Request Info** (blue) - "Ask student for more information"

**Proof Verification Page**
- List of approved ODs awaiting proof verification
- Similar layout to pending approvals
- Proof documents displayed
- Verify (checkmark) or Reject Proof (cross) buttons

#### **5.1.3 Admin Interface**

**Admin Dashboard**
- **Header:** Logo, admin name, logout
- **Key Metrics (Large Cards):**
  - Total ODs This Month
  - Pending Approvals (with count by role: Mentor X, HOD Y, Principal Z)
  - Average Approval Time (hours)
  - MyCamu Sync Success Rate (%)
- **Charts:**
  - OD Submissions Trend (line chart - last 6 months)
  - OD Type Distribution (pie chart)
  - Department-Wise OD Count (bar chart)
  - Approval Rate (gauge chart)
- **Recent Activity Feed:** Latest 20 actions (submitted, approved, rejected)
- **Navigation:** Dashboard, Users, OD Management, Analytics, Settings, Audit Logs

**User Management Page**
- Table with: Student ID, Name, Email, Department, Role, Status (Active/Inactive)
- Search and filter (by department, role, status)
- Actions: Add User, Edit, Deactivate, Assign Mentor
- Bulk Import from CSV button

**Analytics Page**
- Filter Bar: Date Range, Department, OD Type, Status
- Export Report button (PDF, Excel)
- Detailed tables and charts based on filters

**System Settings Page**
- Configuration options:
  - OD Quota per Semester (input field, default 10)
  - Approval SLA Time (hours, default 24)
  - Email/SMS notification toggle
  - Holiday Calendar Upload
  - Exam Schedule Upload
- MyCamu Integration Settings:
  - API Base URL
  - API Key (masked, editable)
  - Test Connection button

**Audit Logs Viewer**
- Table: Timestamp, User, Action, OD ID, IP Address, Details
- Search and filter (by user, action, date range)
- Export CSV button

---

### 5.2 Hardware Interfaces

**The OD Portal is a web application with no direct hardware interfaces.**

**Indirect Hardware Dependencies:**
- **Server Hardware:** Cloud VM running Linux (managed by hosting provider)
- **Storage Hardware:** Cloud object storage (AWS S3/Cloudflare R2) for file storage
- **Client Devices:** Accessed via standard web browsers on any hardware (PC, laptop, smartphone, tablet)

**No specialized hardware required** (no card readers, biometric scanners in Phase 1).

---

### 5.3 Software Interfaces

#### **5.3.1 MyCamu ERP System**

**Interface Type:** REST API (One-way: OD Portal → MyCamu)

**Purpose:** Push approved OD data to update student attendance records

**Communication Method:**
- Protocol: HTTPS
- Authentication: API Key (provided by college IT)
- Data Format: JSON

**API Endpoint Example:**
```
POST https://mycamu-api.saveetha.ac.in/api/attendance/od-update
Headers:
  Authorization: Bearer <API_KEY>
  Content-Type: application/json
Body:
{
  "student_id": "21BCE1001",
  "start_date": "2025-10-25",
  "end_date": "2025-10-27",
  "od_type": "conference",
  "subjects": ["CSE101", "CSE102", "CSE103"],
  "certificate_url": "https://od-portal-files.s3.amazonaws.com/certificate_12345.pdf",
  "approved_by": "Dr. Kumar (Mentor), Dr. Singh (HOD)",
  "approved_at": "2025-10-23T15:30:00Z"
}
```

**Response Format:**
```json
{
  "success": true,
  "message": "Attendance updated successfully",
  "student_id": "21BCE1001",
  "affected_dates": ["2025-10-25", "2025-10-26", "2025-10-27"]
}
```

**Error Handling:**
- 401 Unauthorized: Invalid API key → Alert admin
- 400 Bad Request: Invalid data format → Log error, retry with corrected data
- 500 Server Error: MyCamu downtime → Retry 3 times with exponential backoff
- Network Timeout: Queue for retry

**Frequency:** Triggered immediately after final OD approval (async background job)

**Retry Logic:** 3 attempts with delays: 5s, 25s, 125s

---

#### **5.3.2 SMS Gateway (MSG91/Twilio)**

**Interface Type:** REST API

**Purpose:** Send SMS notifications to students and parents

**Provider:** MSG91 (primary) or Twilio (backup)

**Communication Method:**
- Protocol: HTTPS
- Authentication: API Key
- Data Format: JSON

**API Endpoint Example (MSG91):**
```
POST https://api.msg91.com/api/v5/flow/
Headers:
  authkey: <MSG91_AUTH_KEY>
  Content-Type: application/json
Body:
{
  "flow_id": "OD_APPROVAL_TEMPLATE_ID",
  "sender": "SAVEOD",
  "mobiles": "919876543210",
  "VAR1": "John Doe",
  "VAR2": "Oct 25-27, 2025",
  "VAR3": "IEEE Conference"
}
```

**SMS Templates:**
- **OD Approved:** "Your OD for [dates] ([event]) has been APPROVED. Check portal for details."
- **OD Rejected:** "Your OD for [dates] has been REJECTED. Reason: [reason]. Contact mentor."
- **Proof Reminder:** "Upload participation proof for OD ([dates]) within 3 days to avoid revocation."
- **Parent Notification:** "Your ward [name] granted OD for [dates] for [event]."

**Cost Consideration:** ₹0.15 per SMS (India domestic)

---

#### **5.3.3 Email Service (SendGrid/AWS SES)**

**Interface Type:** SMTP or REST API

**Purpose:** Send email notifications with detailed information and links

**Provider:** SendGrid (primary) or AWS SES (backup)

**Communication Method:**
- Protocol: SMTP (Port 587/465) or HTTPS (REST API)
- Authentication: API Key or SMTP credentials

**Email Templates:**
- **OD Submission Confirmation:** Subject, OD details, tracking link
- **Approval Notification:** Subject, approver name, comments, certificate link
- **Rejection Notification:** Subject, rejection reason, contact information
- **Approver Alert:** Subject, student details, approval link, one-click approve button
- **Proof Reminder:** Subject, deadline, upload link

**Email Format:** HTML emails with responsive design (readable on mobile)

---

#### **5.3.4 Cloud File Storage (AWS S3 / Cloudflare R2)**

**Interface Type:** SDK (AWS SDK for JavaScript) or S3-compatible API

**Purpose:** Store and serve uploaded documents (certificates, proofs)

**Communication Method:**
- Protocol: HTTPS
- Authentication: Access Key ID + Secret Access Key
- Storage: Object storage (files stored as objects with unique keys)

**File Operations:**
1. **Upload:** `PUT /bucket/od-documents/student_id/od_id/filename.pdf`
2. **Generate Signed URL:** Temporary URL valid for 1 hour for secure access
3. **Delete:** Remove files when OD deleted or after retention period

**Security:** Files not publicly accessible; only via signed URLs

---

### 5.4 Communication Interfaces

#### **Client-Server Communication**

**Protocol:** HTTPS (HTTP over TLS 1.3)

**API Architecture:** RESTful API

**Request/Response Format:** JSON

**Example API Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/login | User login |
| GET | /api/od/my-applications | Get student's ODs |
| POST | /api/od/submit | Submit new OD |
| POST | /api/approvals/:id/approve | Approve OD |
| GET | /api/admin/analytics | Get analytics data |

**Authentication:** JWT tokens in HTTP-only cookies or Authorization header

**Error Response Format:**
```json
{
  "success": false,
  "error": {
    "code": "QUOTA_EXCEEDED",
    "message": "You have exhausted your OD quota (10/10 days used)",
    "details": {
      "remaining_days": 0,
      "total_allowed": 10
    }
  }
}
```

**Status Codes:**
- 200 OK: Success
- 201 Created: Resource created
- 400 Bad Request: Invalid input
- 401 Unauthorized: Not logged in
- 403 Forbidden: No permission
- 404 Not Found: Resource doesn't exist
- 429 Too Many Requests: Rate limit exceeded
- 500 Internal Server Error: Server error

---

#### **Real-Time Communication (Optional Phase 1)**

**Protocol:** WebSocket (WSS) over HTTPS

**Purpose:** Real-time updates for approval status (notifications appear without page refresh)

**Library:** Socket.IO (Node.js + React)

**Events:**
- `od_approved`: Sent when OD approved
- `od_rejected`: Sent when OD rejected
- `new_approval`: Sent to faculty when new OD routed to them

---

## 6. Other Requirements

### 6.1 Internationalization Requirements

**Phase 1:** English language only

**Future Phases:** Support for regional languages
- Tamil (local language)
- Hindi (national language)

**Implementation Strategy:**
- Use i18n library (react-i18next)
- All UI text externalized to language files
- Date and time formatting locale-aware

---

### 6.2 Legal and Regulatory Requirements

**L1. Indian IT Act 2000 Compliance**
- Personal data protection
- No unauthorized access to student data
- Secure storage and transmission

**L2. GDPR-Inspired Data Rights**
- Right to access: Students can view all their data
- Right to export: Download data in JSON/CSV format
- Right to be forgotten: Account deletion with data anonymization

**L3. College Policy Compliance**
- OD quota limits as per college rules (configurable)
- Approval hierarchy as per college structure
- Documentation requirements as per college standards

**L4. Intellectual Property**
- All code and design owned by college (unless built by external vendor with contract)
- Open-source libraries used under their respective licenses (MIT, Apache, etc.)

---

## Appendices

### Appendix A: Glossary

**On-Duty (OD):** Approved absence from regular classes for valid reasons such as:
- Attending academic conferences, workshops, seminars
- Participating in sports competitions (inter-college, state, national, international levels)
- Cultural events and competitions
- Medical emergencies requiring hospitalization
- University-mandated activities (NSS, NCC, placements)

**MyCamu:** College ERP system (Enterprise Resource Planning) by Camu Digital Campus used for student information management, attendance tracking, fee management, etc.

**JWT (JSON Web Token):** Industry-standard method for secure authentication. User logs in once, receives a token, uses token for subsequent API requests.

**Progressive Web App (PWA):** Web application that behaves like a native mobile app - installable on home screen, works offline (partially), fast loading, push notifications.

**SLA (Service Level Agreement):** Expected time for action completion. Example: Faculty must respond to OD within 24 hours.

**Signed URL:** Temporary URL with embedded authentication token, valid for limited time (e.g., 1 hour). Used to securely serve private files from cloud storage.

---

### Appendix B: Acronyms

- **API:** Application Programming Interface
- **AWS:** Amazon Web Services
- **CORS:** Cross-Origin Resource Sharing
- **CRUD:** Create, Read, Update, Delete
- **CSP:** Content Security Policy
- **CSV:** Comma-Separated Values
- **ERP:** Enterprise Resource Planning
- **GDPR:** General Data Protection Regulation
- **HOD:** Head of Department
- **HTTPS:** Hypertext Transfer Protocol Secure
- **IT:** Information Technology
- **JWT:** JSON Web Token
- **MVP:** Minimum Viable Product
- **OD:** On-Duty
- **PWA:** Progressive Web Application
- **RBAC:** Role-Based Access Control
- **REST:** Representational State Transfer
- **RPO:** Recovery Point Objective (max data loss tolerable)
- **RTO:** Recovery Time Objective (max downtime tolerable)
- **SDK:** Software Development Kit
- **SLA:** Service Level Agreement
- **SMS:** Short Message Service
- **SRS:** Software Requirements Specification
- **SSL/TLS:** Secure Sockets Layer / Transport Layer Security
- **UI/UX:** User Interface / User Experience
- **URL:** Uniform Resource Locator
- **UUID:** Universally Unique Identifier
- **WCAG:** Web Content Accessibility Guidelines
- **XSS:** Cross-Site Scripting

---

### Appendix C: References to Attached Files

This SRS document is accompanied by the following detailed CSV files:

1. **`functional_requirements.csv`** - Complete list of 82 functional requirements
2. **`non_functional_requirements.csv`** - Complete list of 49 non-functional requirements
3. **`od_portal_database_schema.csv`** - Database schema with all 8 tables and 86 fields
4. **`od_portal_tech_stack.csv`** - Technology stack details for all 20 components
5. **`od_portal_cost_breakdown.csv`** - Detailed cost analysis with 38 line items

All files available for download and reference.

---

## Document Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **Prepared By** | Student Tech Society / Development Team | ____________ | Oct 23, 2025 |
| **Reviewed By** | IT Department Head | ____________ | _________ |
| **Approved By** | Principal | ____________ | _________ |
| **Approved By** | Dean (Academic) | ____________ | _________ |

---

**End of SRS Document**

**Version:** 1.0  
**Status:** Draft for Review  
**Next Review Date:** 2 weeks from approval

---
