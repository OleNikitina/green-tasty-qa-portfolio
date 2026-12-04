# Green&Tasty — End-to-End QA Portfolio (Atlassian Jira & Confluence Cloud)

## 📌 Project Overview
This repository demonstrates a complete, production-grade Quality Assurance workflow for the **Green&Tasty** restaurant web application, managed within the unified **Atlassian Cloud (Jira & Confluence)** ecosystem.

The project showcases a **Shift-Left Testing** approach — identifying critical requirement ambiguities prior to development — alongside structured test design, test execution tracking, and bidirectional defect traceability within **Epic `GT-1` (Order Management)**.

* **Domain:** Hospitality / Restaurant Group Pre-ordering Web App
* **QA Methodology:** Shift-Left Testing, Requirements Analysis, Black-Box Test Design, Defect Lifecycle Management
* **Tools & Stack:** Atlassian Jira Cloud, Confluence Cloud, Figma, Chrome DevTools

---

## 🏗️ Epic & Backlog Architecture (`GT-1`)

Work items within the **Green&Tasty (`GT`)** Jira Space are organized hierarchically to separate product modules and track requirement iterations:

* **`[GT-1]` Epic: Order Management** — Parent initiative covering guest menu browsing and group pre-order management.
  * **`[GT-2]` Story: View Group Pre-order and Table Total** — Parallel feature within the epic handling shared table cart visibility and total bill calculation.
  * **`[GT-6]` Story (Draft / v1): US11_Guest Viewing Reservation Menu** — Initial raw specification analyzed during QA Requirements Review *(includes Child work item for review)*.
  * **`[GT-8]` Story (Final / v2): US11_Guest Viewing Menu with Up-to-Date Dish Details & Availability** — Refined, approved specification incorporating QA review resolutions and testable Acceptance Criteria.
  * **`[GT-9]`, `[GT-10]`... Defect Reports (Bugs)** — Issues identified during test execution against `GT-8`, linked via `relates to` relationships.

---

## 🔄 End-to-End QA Workflow

### 1. Shift-Left Requirements Analysis (`GT-6` → `GT-8`)
Before test execution, a dedicated requirements review task was performed on the initial draft (`GT-6`) and Figma UI mockups. **6 critical ambiguities and scope inconsistencies** were uncovered and resolved with stakeholders:
* **Scope Separation:** Decoupled "Add to Cart / Pre-order" ordering logic from read-only menu viewing, aligning ordering flows with `GT-2`.
* **Data Standardization:** Expanded serving size units beyond grams (`g`, `ml`, `l`, `pcs`) and enforced 2-decimal currency formatting.
* **Edge Cases & System States:** Defined explicit UI behaviors for missing dish images (default placeholder), "On Stop" unavailable items, loading indicators, empty menus, network retry errors, and inactive session states.

### 2. Test Plan & Test Design (Confluence Cloud)
* Authored a centralized **QA Overview & Test Plan** in Confluence integrating live **Jira Work Items** macros and Figma UI references.
* Designed comprehensive test suites covering scenarios mapped directly to `GT-8` Acceptance Criteria.

### 3. Defect Management & Bidirectional Traceability
* Logged detailed **Defect Reports** in Jira Cloud with environment details, step-by-step reproduction paths, actual vs. expected results, priority levels, and annotated screenshots.
* Established two-way traceability linking Jira Work Items (`GT-6`, `GT-8`, `Bugs`) with Confluence documentation pages (`QA Overview & Test Plan`, `Requirements Analysis & Review`, `Test Design & Test Cases`).

---

## 📊 QA Metrics Summary

| Metric | Value | Notes |
| :--- | :---: | :--- |
| **Epic Scope** | 1 Epic (`GT-1`) | Covers Menu Viewing (`GT-6`/`GT-8`) & Group Pre-order (`GT-2`) |
| **Requirements Reviewed** | 1 Draft Story (`GT-6`) | Expanded from 5 ambiguous ACs to 8 testable ACs in `GT-8` |
| **Spec Ambiguities Resolved** | 6 | 100% resolved prior to test execution |
| **Test Cases Created** | 7 | Mapped 1:1 to `GT-8` Acceptance Criteria & Figma specs |
| **Defects Reported** | 2 | Linked to `GT-8` in Jira and cross-referenced in Confluence |

---

## 📂 Repository Structure

All documentation and work items are exported directly from **Confluence Cloud** and **Jira Cloud** into organized folders following the SDLC/STLC sequence:

```text
green-tasty-qa-portfolio/
├── README.md                                                   # Project overview, architecture, and QA workflow summary
├── 01_Test_Plan_and_Overview/
│   └── GreenTasty_QA_Overview_Test_Plan.pdf                    # Confluence Test Plan export with scope & Jira table
├── 02_Requirements_Analysis/
│   ├── Requirements_Analysis_Review.pdf                        # Confluence Initial vs. Updated requirements & Q&A log
│   └── GT-6_[Draft]_US11_Guest_Viewing_Reservation_Menu.pdf    # Jira export of initial draft Story & review sub-task
├── 03_User_Story_and_AC/
│   ├── GT-2_View_Group_Pre-order_and_Table_Total.pdf           # Jira export of User Story & Acceptance Criteria
├── └── GT-8_US11_Guest_Viewing_Menu.pdf                        # Jira export of refined User Story & Acceptance Criteria
├── 04_Test_Cases/
│   └── Test_Design_and_Test_Cases.pdf                          # Confluence test suite export with statuses & defect links
└── 05_Defect_Reports/
    ├── GT-9_Defect_Report.pdf                                  # Jira Bug exports with steps, priority & evidence
    └── GT-10_Defect_Report.pdf