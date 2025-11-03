# 📱 mReporting APK Testing Documentation

## 🧩 Overview
This repository contains detailed QA documentation, test execution records, and release validation for multiple **mobile applications** developed and maintained under **Transcom Limited**.  
The focus is on ensuring functional accuracy, database integrity, and seamless release tracking for all Android builds across pharmaceutical and distribution clients.

---

## 🚀 Applications Covered

| No | Application | Description / Focus |
|----|--------------|--------------------|
| 1️⃣ | **mReporting SKF Pharma** | Sales & reporting mobile app for field force management |
| 2️⃣ | **mReporting AHD** | Automation for field-level healthcare activity tracking |
| 3️⃣ | **Novo (Prottoy100)** | Reporting & performance analytics system |
| 4️⃣ | **SKF Oncology (Onc)** | Specialized reporting platform for oncology division |
| 5️⃣ | **Servier** | Pharma field-force data tracking and reporting module |
| 6️⃣ | **DA System** | Complete manual testing coverage from APK development to release |
| 7️⃣ | **CBD** | User manual created for mobile version (web excluded) |
| 8️⃣ | **KioskC** | Order management and process validation testing |
| 9️⃣ | **Seen RX** | Mobile app functionality validation & feature list documentation |

---

## 🧪 QA Process Summary

Each release cycle follows the below test flow:

1. **Test Planning**
   - Requirement review from MIS/Finance teams
   - Feature listing & module identification
   - Environment setup and test data preparation

2. **Test Execution**
   - Manual testing of APK builds
   - Regression test after every release and bug fix
   - Smoke and sanity checks before client delivery
   - Cross-device validation for Android builds

3. **Bug Tracking & Reporting**
   - Issues logged in Excel-based tracker per release
   - Categorized by module, severity, and build version
   - Fixed/retested/closed cycle validated before production push

4. **Release Validation**
   - Confirmed builds are marked “PASS” in the release sheet
   - Auto-cron jobs checked via **CPanel** and DB validation

---

## 🧰 Tools & Technologies Used

| Category | Tools/Tech |
|-----------|------------|
| **Database** | SQL (Basic Queries for Validation) |
| **Reporting** | Looker Studio, SSRS |
| **Version Control** | GitHub |
| **Testing Management** | Excel Test Book, Manual Checklists |
| **Backend Operations** | CPanel User & Cron Management |
| **Development Exposure** | Python, JavaScript, C (Basic Level) |
| **Data Validation** | Excel Formulas, Demo DB Crosschecks |

---

## 🧠 Learned & Applied

- Validated **Looker Reports** against live database
- Edited **Field Force Upload Process** via Excel preprocessing
- Solved **Customer Invoice mismatches** using demo DB alignment
- Supported **CPanel operations:** user create/delete/update, cron flag fix
- Created and tested **DA System APK** from early-stage builds
- Participated in **meetings with SKF MIS, Finance, and Accounts** for requirement gathering and MOM documentation
- Handled **mobile/company data uploads** through CPanel
- Analyzed **auto-cron flags**, report duplication, and user update issues
- Documented **APK links, release notes, and feature overviews**

---

## 🧾 RTM (Requirement Traceability Matrix)

| ID | Requirement | Test Case(s) | Status | Release |
|----|--------------|--------------|---------|----------|
| RTM-01 | Login & Authentication | TC-01 to TC-05 | ✅ Passed | v1.0.0 |
| RTM-02 | Order Upload Process | TC-06 to TC-12 | ⚙️ Retesting | v1.0.1 |
| RTM-03 | Invoice Data Sync | TC-13 to TC-20 | ✅ Passed | v1.1.0 |
| RTM-04 | Report Generation | TC-21 to TC-26 | 🚧 Pending | v1.2.0 |
| RTM-05 | Cron Job Automation | TC-27 to TC-32 | ✅ Passed | v1.2.0 |

> Full RTM available in `RTM_Sheet.xlsx` inside this repository.

---

## 📅 Test & Release Schedule

| Release Version | Test Type | Result | Date |
|------------------|------------|---------|------|
| v1.0.0 | Smoke + Regression | ✅ Passed | 2025-06-01 |
| v1.0.1 | Regression | ⚙️ Retesting | 2025-07-12 |
| v1.1.0 | Full Functional | ✅ Passed | 2025-08-25 |
| v1.2.0 | UAT + Final Validation | 🚧 Pending | 2025-10-15 |

---

## 👥 Contributors
- **Samanta Mostafiz** — QA Engineer / Application Support  
- **Transcom IT Team** — Development & Deployment  
- **Client Teams** — SKF, DA, TDCL, AHD

---

## 🏁 Key Outcome
All major mobile APKs under Transcom have been **validated for production deployment**, ensuring:
- Clean database mapping  
- Accurate field reporting  
- Zero-crash releases  
- Optimized CPanel automation  

---

## 🧭 Next Steps
- Automate regression suites (Cypress or Appium plan)
- Integrate RTM → Jira mapping  
- Add SQL-based validation scripts for Looker reports  
- Migrate Excel-based release sheet into a web QA dashboard

---

> _Maintained by Samanta Mostafiz — SQA & Application Support @ Transcom Limited_

