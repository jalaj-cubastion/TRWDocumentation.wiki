# Basic Road Statistics (BRS) Portal — User Manual

**Application:** TRW Basic Road Statistics (BRS) Portal  
**Department:** Transport Research Wing (TRW), Ministry of Road Transport & Highways (MoRTH), Government of India  

---

## Table of Contents

1. [Introduction & Core Concepts](#1-introduction--core-concepts)
   - [1.1 Organisational Hierarchy & Governing Rule](#11-organisational-hierarchy--governing-rule)
   - [1.2 Roles vs. Position (Two-Half Access Model)](#12-roles-vs-position-two-half-access-model)
   - [1.3 Signing In, Email OTP, Password Policy & Accessibility](#13-signing-in-email-otp-password-policy--accessibility)
2. [How Submission & Approval Windows Work](#2-how-submission--approval-windows-work)
   - [2.1 The Three Gates Controlling Submission](#21-the-three-gates-controlling-submission)
   - [2.2 How the Approval Window & Review Cycle Work](#22-how-the-approval-window--review-cycle-work)
   - [2.3 Form & Financial Year Status Reference](#23-form--financial-year-status-reference)
   - [2.4 Supplementary Returns (Mid-Year Category Assignments)](#24-supplementary-returns-mid-year-category-assignments)
3. [Part 1: Head of Department (HOD / TRW Central) User Guide](#3-part-1-head-of-department-hod--trw-central-user-guide)
   - [3.1 Role Scope & Navigation](#31-role-scope--navigation)
   - [3.2 Home Dashboard (`/`)](#32-home-dashboard-)
   - [3.3 Category Dashboard (`/category-dashboard`)](#33-category-dashboard-category-dashboard)
   - [3.4 Approval (`/approval`)](#34-approval-approval)
   - [3.5 Office Management (`/offices` & `/offices/{OfficeId}`)](#35-office-management-offices--officesofficeid)
   - [3.6 Analytics (`/analytics`)](#36-analytics-analytics)
   - [3.7 Masters Administration (`/masters`)](#37-masters-administration-masters)
4. [Part 2: Sub-Office User Guide (Reviewing & Reporting Offices)](#4-part-2-sub-office-user-guide-reviewing--reporting-offices)
   - [4.1 Types of Sub-Offices & Navigation](#41-types-of-sub-offices--navigation)
   - [4.2 Home Dashboard (`/`)](#42-home-dashboard-)
   - [4.3 Category Dashboard (`/category-dashboard`)](#43-category-dashboard-category-dashboard)
   - [4.4 Submission (`/submissions`) — Filing & Consolidating Returns](#44-submission-submissions--filing--consolidating-returns)
   - [4.5 Approval (`/approval`) — For Reviewing Sub-Offices](#45-approval-approval--for-reviewing-sub-offices)
   - [4.6 Office Management (`/offices`) — For Reviewing Sub-Offices](#46-office-management-offices--for-reviewing-sub-offices)
5. [Appendix: Field Reference & Common Troubleshooting](#5-appendix-field-reference--common-troubleshooting)

---

## 1. Introduction & Core Concepts

The **Basic Road Statistics (BRS) Portal** replaces manual spreadsheet collection with a unified, auditable workflow for collecting, reviewing, consolidating, and publishing annual road-length statistics (in kilometres, as on **31 March** of the closing financial year) across road-owning agencies in India.

### 1.1 Organisational Hierarchy & Governing Rule

The portal models two independent hierarchies:

1. **Office Hierarchy (Reporting Chain):**
   - **L1 — TRW Head (`TRW Central`)**: Top of the chain; files no return of its own.
   - **L2 — TRW Division** (e.g., TRW Division 1, TRW Division 2)
   - **L3 — State Nodal** (Chief Nodal Officer offices; requires Responsible Organization)
   - **L4 — Nodal**
   - **L5 — Sub Nodal L1**
   - **L6 — Sub Nodal L2**
   *(Note: Hierarchy tiers are skippable—for example, an L5 office may report directly to an L3 office.)*

2. **Category Hierarchy:**
   - Top-level road sections (e.g., *National Highways*, *State Highways*, *District Roads*, *Rural Roads*, *Urban Roads*, *Project Roads*) and their sub-categories (zones, ports, agencies, State-scoped nodes, and *Service Roads*).
   - **Assignments** link an office to the categories it is responsible for reporting or consolidating.

> **Governing Rule:** A road-length figure counts toward consolidated dashboards, Analytics, and official Annexures **only when every office between the reporter and the viewer has accepted it** along the reporting chain—never merely when typed into a draft or submitted.

### 1.2 Roles vs. Position (Two-Half Access Model)

Access in the portal is governed by two independent checks:
- **Role (Features):** Determines *which screens and actions* you can use (24 configurable features across 8 modules: Home, Category Dashboard, Submission, Approval, Office Management, Analytics, Annexures, and Masters).
- **Position (Office Subtree):** Determines *whose data* you can see or act on—strictly your own office and active offices beneath it in the reporting chain.

### 1.3 Signing In, Email OTP, Password Policy & Accessibility

#### Signing In (`/login`)
| Field | Requirement | Notes |
|---|---|---|
| **User id** `*` | Required | Your registered email address (e.g., `name@gov.in`). |
| **Password** `*` | Required | Account password issued by your parent office (or updated by you). |
| **Email verification code** `*` | Required when Email MFA is active | 6-digit numeric OTP sent to your email address. Valid for **5 minutes**; **Resend code** becomes available after a **60-second** countdown. |

- **Lockout & Rate Limiting:** **5 consecutive failed** password attempts (or 5 failed OTP attempts) lock the account for **15 minutes**. Repeated requests from the same IP are also rate-limited (20 attempts per minute).
- **First Login / Password Reset:** If your account has a temporary password, you are automatically redirected to `/change-password` upon signing in and must set a new password before continuing.

#### Changing Your Password (`/change-password`)
Access **Change password** from the account menu (top-right masthead) or mobile navigation footer.
- **Fields:** **Current password** (or *Current temporary password*) `*`, **New password** `*`, **Confirm new password** `*`.
- **Password Policy Rules:**
  - Length: **12 to 128 characters**.
  - Must contain at least **1 uppercase letter**, **1 lowercase letter**, **1 digit**, and **1 symbol** (e.g., `!`, `@`, `#`, `-`).
  - Cannot contain your user ID (email prefix), parts of your full name (4+ characters), or common forbidden words (`password`, `admin@123`, `admin123`, `welcome`, `qwerty`, `123456`, `trw`, `roadstats`, `morth`).
- If you forget your password or get locked out, contact your parent office or the portal administrator (`admin@gov.in`), who can trigger an email password reset.

#### Accessibility & Masthead Controls
- **Text size (`−A`, `A`, `+A`):** Decrease, reset, or increase portal font size.
- **High contrast:** Toggles high-contrast mode for accessibility.
- **Sign out:** Ends your session cleanly and invalidates the session stamp.

---

## 2. How Submission & Approval Windows Work

Understanding the timing and state rules for **Submission** and **Approval** prevents missed deadlines and blocked returns.

```mermaid
flowchart TD
    FY["1. Financial Year Status = Open<br/>(Controlled by HOD in Masters)"] --> WIN
    WIN["2. Office Collection Period Open<br/>Start Date <= Today <= End Date & IsOpen = True<br/>(Controlled by Parent Office in Task 4)"] --> STATUS
    STATUS{"3. Form Status"} -->|Draft / Reverted / Partially Reverted| EDIT["Sub-Office Can Edit & Submit"]
    STATUS -->|Pending Review / Accepted / Cancelled| LOCKED["Form Frozen (Read-Only)"]
    EDIT -->|Click 'Comment & submit'| SUB["Status becomes 'Pending Review' (Submitted)<br/>Form freezes & appears in Parent's Approval tab"]
    SUB --> REV{"Parent Reviews in /approval<br/>(Allowed whenever FY is Open)"}
    REV -->|Accept all categories| ACC["Status = Accepted (Frozen)<br/>Figures roll up to parent"]
    REV -->|Revert selected / entire form| REJ["Status = Partially Reverted / Reverted<br/>Form unfreezes; child edits & resubmits (Version +1)"]
    REJ --> WIN
```

### 2.1 The Three Gates Controlling Submission

A sub-office can enter figures, add/remove roads, save drafts, or submit a return on `/submissions` **only if all three gates are open** (evaluated in order of authority):

1. **Gate 1 — Financial Year Status (Portal-Wide):**
   - Set by **TRW Central (HOD)** in **Masters → Financial Year**.
   - Only **one** financial year can be **Open** at a time.
   - If the year is `NotStarted`, `Closed`, or `Published`, **all** entry and submission across the entire portal is locked.
2. **Gate 2 — Office Collection Period (Per-Office Window):**
   - Set per office and financial year by the **parent office** in **Office Management → [Office] → Task 4: Collection periods**.
   - **Automatic Defaults:** When HOD opens a Financial Year, the portal automatically creates a collection period for every active office that does not already have one:
     - **Start Date:** The Financial Year's `WindowStartDate` (typically 1 April), or *today's date* if the year start has already passed.
     - **End Date:** Derived from the office's **Office Level** deadline in *Masters → Office Level* (cascading upward so lower tiers finish before higher tiers):
       - **L6 (Sub Nodal L2):** 31 July
       - **L5 (Sub Nodal L1):** 31 August
       - **L4 (Nodal):** 30 September
       - **L3 (State Nodal):** 31 October
       - **L2 (TRW Division):** 30 November
       - **L1 (TRW Head):** 31 December
   - **Parent Overrides:** A parent office can **Edit** dates, **Close** the period early, or **Reopen** / extend a closed period at any time.
   - Entry is permitted only when `IsOpen == true` and `StartDate <= Today <= EndDate`.
3. **Gate 3 — Return Workflow Status:**
   - **Editable:** `Draft`, `Reverted`, or `Partially reverted`.
   - **Frozen (Read-only):** `Pending review` (`Submitted`), `Accepted`, or `Cancelled`.

### 2.2 How the Approval Window & Review Cycle Work

- **When a Return Enters Approval:** Clicking **Comment & submit** (or **Reply & resubmit**) freezes the sub-office's form, sets its status to **Pending review**, and routes it to the **Approval** (`/approval`) queue of its **immediate parent office**.
- **What Controls the Approval Window:**
  - Reviewing (`Accept selected`, `Revert selected`, `Revert entire form`) requires **only that the Financial Year is `Open`** and the form's status is `Pending review` or `Partially reverted`.
  - **Important:** Even if a child office's own submission collection window (`OfficeCollectionWindow`) has passed or been closed, the parent office **can still review, accept, or revert** returns that were already submitted.
  - However, if a parent **reverts** a return *after* the child office's collection window has closed, the child will see *"Outside the collection period"* or *"The collection period is closed"* on `/submissions`—the parent office must **extend or reopen** the child's collection period in **Office Management → Task 4** so the child can edit and resubmit.
- **Per-Category Partial Review:**
  - Review decisions are recorded **per category** on the current form **Version**.
  - **Accept selected:** Marks ticked categories `Accepted`. Once every category on the return is `Accepted`, the form status automatically flips to `Accepted` and its figures roll up into the parent office's own return/analytics.
  - **Revert selected / Revert entire form:** Marks selected (or all) categories `Reverted`, immediately **unfreezes** the child's form (`Partially reverted` or `Reverted`), and displays the reviewer's comment on the child's form. When the child resubmits, the **Version** increments (`v2`, `v3`, …).
- **Mandatory Comment Rule:** Every **Accept**, **Revert**, **Submit**, and **Resubmit** action requires a written comment. All comments and system events remain permanently visible in the **Discussion & history** timeline.

### 2.3 Form & Financial Year Status Reference

#### Financial Year Statuses
| Status | Meaning | Permitted Actions |
|---|---|---|
| **Not started** | Year created; collection not yet open. | Edit year window dates; open the year. |
| **Open** | Active collection cycle (max 1 open year at a time). | Data entry, submissions, approvals, reminders, office periods. |
| **Closed** | Collection ended; all forms and approvals read-only. | Review readiness, reopen year (with reason), or publish. |
| **Published** | Official statistics frozen; annexures saved permanently. | View/export Annexures and Analytics only. **Irreversible.** |

#### Entry Form Statuses
| Status | Editable by Submitter? | Reviewable by Parent? | Counts in Totals? |
|---|---|---|---|
| **Draft** | Yes (if FY & window open) | No | No |
| **Pending review** (`Submitted`) | No (Frozen) | Yes | No (unless accepted by entire chain up to viewer) |
| **Partially reverted** | Yes (if FY & window open) | Yes (for remaining pending categories) | Only accepted categories (and only if parent also accepted upward) |
| **Reverted** | Yes (if FY & window open) | No (waiting on child to resubmit) | No |
| **Accepted** | No (Frozen) | No | Yes (once every ancestor up to the viewer also accepts) |
| **Cancelled** | No (Hidden from strip) | No | No (used when all categories on an unsubmitted draft with figures are withdrawn) |

### 2.4 Supplementary Returns (Mid-Year Category Assignments)

An office can hold **multiple returns** in the same financial year (`Return 1`, `Return 2`, etc.):
- If a new category is assigned while the office's return is still a **Draft**, the new category is simply added to that existing draft.
- If a new category is assigned **after** the office's earlier return is already frozen (`Pending review` or `Accepted`), the earlier return is **never reopened**. Instead, the portal automatically opens **Return 2** carrying only the newly assigned category.
- Both returns appear in a return-switcher strip at the top of `/submissions` and are submitted and reviewed independently.
- If a supplementary return's category is withdrawn before submission, any empty supplementary draft is automatically removed (or marked `Cancelled` if figures had been entered).

---

## 3. Part 1: Head of Department (HOD / TRW Central) User Guide

### 3.1 Role Scope & Navigation

The **TRW Head of Department** (`TRW Central`, Level 1) sits at the top of the reporting hierarchy.
- **No Submission Tab:** Because there is no office above TRW Central, **Submission** is hidden. TRW Central approves returns from direct sub-offices (e.g., TRW Divisions / L2 offices), manages national masters, monitors progress, analyzes data, and publishes annual statistics.
- **Navigation Tabs:** `Home` · `Category Dashboard` · `Approval` · `Office Management` · `Analytics` · `Masters`

> **Special Central Accounts:**
> - **Reminders:** `TRWHoD@gov.in` and `admin@gov.in` have access to the **Send email reminders** button on Home and Category Dashboard.
> - **Password Reset:** `admin@gov.in` has access to **Reset password** on officer rows and the **All officers** tab in Office Management.

---

### 3.2 Home Dashboard (`/`)

The Home screen gives HOD a real-time national snapshot for the active financial year:

1. **KPI Strip:**
   - **Length captured:** Total accepted road length (km) across all chains accepted up to TRW Central, with **% surfaced**.
   - **Offices reported:** `Approved / Owing` count of subordinate offices accepted up the chain.
   - **Awaiting your decision:** Count of direct sub-office returns currently in `Pending review` / `Partially reverted`.
   - **Overdue / Closing within 30 days:** Highlights offices whose collection period has already closed without acceptance (red) or is closing within 30 days (amber).
2. **What you answer for** *(shown if categories are assigned to TRW Central)*: Displays coverage meters showing how each category/sub-category is delegated across subordinate offices, highlighting any gaps (`Assign an office`).
3. **Collection progress:** Visual progress bar splitting owing offices into *Approved*, *Submitted (in review)*, and *Not yet submitted*.
4. **Organisational hierarchy (HOD Drill-Down):**
   - Lists direct child offices with their **Level badge** (`L2`, etc.), **Form status chip**, **Subtree office count**, **Total / Approved / Pending / km** counters, and a `›` drill button to inspect deeper levels with a clickable breadcrumb trail.
5. **Returns still awaited:**
   - Table of subordinate offices that still owe a return (`Office`, `Officer`, `Status`, `Window closes` with days left/overdue, `km held`).
   - **Send email reminders:** Opens a modal listing pending offices (with status, deadline, and last-reminded timestamp), allowing selection of *All*, *Overdue only*, or specific offices to dispatch reminder emails and record `ReminderSentManual` in the form timeline.
6. **Charts:**
   - **Length by category (km):** Donut chart of accepted lengths.
   - **Length by State and UT (km):** Top 10 States/UTs bar chart (Total vs. Surfaced).

---

### 3.3 Category Dashboard (`/category-dashboard`)

Provides a category-first view of submission progress across the entire country:
- **KPI Strip:** *Categories in scope*, *Approved*, *In review*, *Pending (overdue)*, *Submitted length (km, deduplicated)*.
- **Toolbar Filters:**
  - **Search:** Filter by category name, office name, or officer name.
  - **Status filter:** `All statuses`, `Approved`, `In review`, `Pending`, `Overdue`.
  - **Financial year:** Switch between financial years.
- **Drill-Down:** Click any category → sub-category → office row to inspect exact submission stages (`Approved`, `In review`, `Pending`, `Overdue`), due dates, and deduplicated submitted km. Use the breadcrumb bar to step back up.
- **Send email reminders:** Available directly from the header when a financial year is open.

---

### 3.4 Approval (`/approval`)

Used by HOD to inspect and decide on returns submitted by **direct child offices** (e.g., TRW Divisions).

#### Step 1: Filter & Open a Return
- Filter by **Financial year** and **Status** (`All`, `Pending review`, `Accepted`, `Partially reverted`, `Reverted`).
- The list shows **Office** (and Officer name), **Form `#Id`**, **Submitted date**, **Categories**, **Total km**, and **Status**.
- Click **Review** (on actionable returns) or **View** (on already decided/reverted returns).

#### Step 2: Inspect Figures & Justifications
The review table is read-only and displays:
- **Selection checkbox** (per category, or select-all in header).
- **Category · Road:** Indented sub-categories, `Consolidated` badge, and road count. Underneath each category, individual named road rows and remainder rows are shown with **Source** chips (`Own entry`, `Manual`, `Rolled up`, `Overridden` with original `was X.XX`).
- **State**, **WBM/WMM**, **BT/CC**, **Surfaced**, **Unsurfaced**, **Total**.
- **Shortfall reason:** Displays the explanation provided by the sub-office when `Accepted < Assigned`.
- **Year-on-Year Comparison (when prior closed/published year exists):** Shows the previous year's figures, `▲`/`▼` deltas, and any mandatory **Decrease reason** supplied by the submitter.
- **National Highways note:** If unsplit National Highway lengths are present, a footer note explains why Surfaced + Unsurfaced exclude them.

#### Step 3: Record Decision (Mandatory Comment)
In the **Discussion & history** composer at the bottom:
1. Check/uncheck the categories you want to act on.
2. Enter your **Comment** `*` (mandatory for both acceptance and revert; visible to the submitting office).
3. Click one of:
   - **Accept selected** — accepts checked categories.
   - **Revert selected** — sends back only checked categories for correction and reopens the form.
   - **Revert entire form** — sends back all categories on the current version and reopens the form.
4. Toggle **Comments** / **Everything** in the timeline to inspect past versions, system edits, overrides, and audit logs.

---

### 3.5 Office Management (`/offices` & `/offices/{OfficeId}`)

#### Browsing & Creating Direct Sub-Offices (`/offices`)
- **Sub-tabs:**
  - **Offices:** Lists direct sub-offices (toggle **Show inactive** to view retired offices) with Code, Level, Responsible Organization, State, Officer, Category count, Collection period, and Status.
  - **Officers (`?v=officers`):** Lists all active (or inactive) officers across your entire subordinate hierarchy with search, **Open office**, and **Deactivate** / **Reactivate** actions. (You cannot deactivate your own account or the last active officer of an active office with no replacement—the system enforces office continuity.)
  - **All officers (`?v=all-officers`):** Visible to `admin@gov.in` to search any active officer and issue a **Reset password** email.

- **Creating a Sub-Office (`+ Create sub-office`):**

| Field | Required? | Rules / Notes |
|---|---|---|
| **Office name** | Yes | Max 200 characters (e.g., `Karnataka State Nodal`). |
| **Office code** | No | Max 30 characters; normalized to uppercase; must be unique across the portal if provided. |
| **Level** | Yes | Any level ordinal greater than your own (tiers are skippable). |
| **Responsible Organization** | Conditional | **Mandatory when Level = L3 (State Nodal)**. Options: *Planning Division, MoRTH*, *State PWD*, *State Rural Development Department / Panchayati Raj Department*, *NRIDA (MoRD)*, *Directorate of Works (MoD)*, *Ministry of Ports, Shipping and Waterways*, *Railway Board (Economic Adviser)*, *NMDC Head Office*, *SAIL*, *Directorate General of Border Roads*. |
| **Sub-Organization / Agency** | Conditional | Shown for *Planning Division, MoRTH* (`NHAI`, `NHIDCL`, `Director General of Roads, MoRTH`) and *State PWD* (`State Government PWD`, `State Rural Development/Panchayati Raj Development`, `Directorate of Municipal Administration`, `State Maritime Board`, `State Forest Department`, `Directorate Of Sugarcane`, `Department of Irrigation`, `Energy/Power Department and Companies`). |
| **Address line 1** | Yes | Max 300 characters. |
| **Address line 2** | No | Max 300 characters. |
| **State / UT** | Yes | Seeds the State filter on category assignment. |

#### Managing a Selected Office (`/offices/{OfficeId}`)
Click **Manage** on any sub-office (or drill down via the **Sub-offices** table inside Task 1 to manage deeper offices) and work through the **four tasks**:

- **Task 1 — Office details & Lifecycle:**
  - Edit **Office name**, **Office code**, **Responsible Organization / Sub-Organization** (L3), **Address line 1/2**, **State / UT** and click **Save details**. (*Level* and *Reporting line* are fixed on creation.)
  - **Sub-offices panel:** Navigate into child offices beneath this office.
  - **Status (Retire / Restore):**
    - **Retire this office:** Allowed only when **no active child offices** report to it and **no open-year work is in flight** in its subtree. Requires a **Reason** `*`. Retiring cancels the office's live category assignments and deactivates/signs out its officers while preserving all historical returns.
    - **Make active again:** Restores a retired office (with checkbox **Also restore its officers**). Previously cancelled category assignments must be reassigned manually in Task 3.

- **Task 2 — Officer:**
  - View existing officers, **Edit** details, or **Reset password** (`admin@gov.in` only).
  - **Create / Edit Officer Fields:**
    - **Full name** `*` (max 200 chars)
    - **User id / email** `*` (max 200 chars; must be valid email format; immutable after creation)
    - **Designation** (max 150 chars)
    - **Phone** (digits, spaces, `+ - ( )`, max 20 chars)
    - **Role** `*` (only roles strictly less senior than your own rank are listed)
    - **Password** `*` (creation only; must meet the 12-character Password Policy)
    - **Officer is active** checkbox (edit mode only)

- **Task 3 — Categories:**
  - Search by name, filter by **State / UT** (pre-selected to the office's State, widenable to *All states*), or **Level**.
  - **`+ New sub-category`:** HOD can create either a top-level category or a child category under any existing category (**Parent category**, **Category name***, **State / UT**).
  - **Selection Rules:**
    - Ticking a parent category automatically includes/locks its descendants so an office never holds both an ancestor and descendant (preventing double counting). Exception: *Service Roads* (`CountsTowardsParent = false`) and fixed form sections (e.g., PWD Roads) expand/co-exist cleanly.
    - **Section Anchor Expansion:** Ticking any row belonging to a multi-row paper sheet (such as *PWD Roads* or *Rural Roads*) automatically grants the full sheet.
    - **Overlap Warnings:** If a sibling office holds an ancestor of a selected category, an amber warning alerts you to confirm responsibility.
    - **Assignment Lock:** If the office's return for the current open year is already frozen (`Submitted` or `Accepted`), category changes are locked until reverted or the next year.

- **Task 4 — Collection periods:**
  - View all periods per financial year (`Open now`, `Opens later`, `Period passed`, `Closed`).
  - **Add a period / Edit period:** Select **Financial year** `*` (pre-fills **Start date** `*` and **End date** `*` from the FY and Office Level defaults), adjust dates if needed, and click **Add period** / **Save period**.
  - Use **Close** or **Reopen** buttons on any row to manually close early or extend an office's submission window.

---

### 3.6 Analytics (`/analytics`)

Provides consolidated, **accepted-only** analysis scoped to TRW Central (every office in the country accepted all the way up):
- **Tabs:** **Overview** (Section 1) + one tab per Level-1 road category (Sections 2–7), each showing its total km.
- **Overview:**
  - KPIs: *Total road network*, *Surfaced* (km & %), *States and UTs reported*, *Offices reported*.
  - Charts: *Share of each category (%)* donut, *Total and surfaced by category (km)*, *State and UT by total road length (km)*, and *Surfaced as a share of total (%)* with the **All India** benchmark line.
- **Section Tabs:**
  - KPIs, **Composition** table (*Sub-category*, *Reported by*, *WBM/WMM*, *BT/CC*, *Surfaced*, *Unsurfaced*, *Total km*, *% share*), and **Open** drill-down into sub-categories, zones, or ports (including **Report zone/port wise** crosstabs).
  - **Reported alongside (Service Roads):** Displayed below the section total under a dividing rule with `% share` blank (`—`), plus a *By State and UT* breakdown—excluded from all section and national totals.
- **Excel Export:**
  - On Overview: **Export (.xlsx)** downloads the complete workbook.
  - On a Section tab: **Export [Section] (.xlsx)** downloads only that section and its crosstabs.
  - Files for non-published years carry `-PROVISIONAL` in the filename and on every sheet.

---

### 3.7 Masters Administration (`/masters`)

Only TRW Central can edit master data. Use the sub-tabs at the top:

#### 1. Financial Year (`?t=fy`)
- **Create / Edit Year:** Click `+ New financial year` or **Edit** (on non-published years) to set **FY code** `*` (e.g., `2027-28`, immutable after creation), **Window start** `*`, and **Window end** `*` (overlapping date windows are blocked).
- **Manage Year (`Manage` link):** Opens four sub-tabs for the selected year:
  - **Details:** Shows the 4-stage lifecycle rail (`Not started → Open → Closed → Published`) and **7 clickable status buckets** (*Active offices*, *Periods set*, *Draft*, *Submitted*, *Reverted*, *Accepted*, *Not started*). Clicking any tile lists the exact offices in that state (with level, Responsible Organization, parent, collection period, and return status).
  - **Annexures:** Displays the **Annexure Register** (`InPortal`: 30 portal-producible annexures out of the 33-entry catalogue in `AnnexureCatalogue`; the 3 Census density tables `2.7.9a–c` require external area/population data and are excluded).
    - Shows a **Provisional** banner until the year is published.
    - Click **Open** on any annexure to inspect its State/UT-wise or category-wise table, or click **Export set (.xlsx)** / **Export set (.pdf)** to download the full set (individual annexures can also be exported as Excel/PDF).
  - **Status (Lifecycle Transitions):**
    - **Open the year:** Available when `NotStarted` and no other year is `Open`. Automatically generates missing default collection periods for all active offices.
    - **Close the year:** Available when `Open`. If any owing offices have not been accepted, you must tick *"I understand these N office(s) will be closed as they stand"* before clicking **Close the year**.
    - **Reopen the year:** Available when `Closed` (and no other year is `Open`). Requires a written **Reason** `*` (logged in audit history).
    - **Publish:** Available only when `Closed`, **all owing offices are `Accepted`**, no producible annexure is blocked, and your role holds `masters.publish`. **Irreversible**—generates and freezes all annexure rows in the database (except multi-year time-series Annexure `2.1.4`, which recomputes dynamically across all frozen years).
  - **Logs:** Chronological audit trail of every status change, actor, detail, and reopen reason.

#### 2. Office Level (`?t=lvl`)
- View the active tier chain (`L1` through `L6+`).
- **Add a tier at the bottom / Edit:**
  - **Level name** `*` (max 150 chars)
  - **Window closes** `*` (Month + Day — applies to every financial year)
  - **Reminder after** `*` (1–365 days)
  - **Effective from** (creation only)
- **End-date:** Allowed only on the bottom-most tier when zero active offices use it.

#### 3. State (`?t=st`)
- Lists the 28 States and 9 Union Territories (in publication order on annexures).
- Search by name/code, filter (`Active only`, `Inactive only`, `All`), **+ New state** / **Edit** (**Name** `*`, **Code** `*` — locked once referenced by offices or categories), or **Deactivate** / **Reactivate** (states are never deleted).

#### 4. Category (`?t=cat`)
- Searchable, collapsible category tree (opens collapsed to top-level nodes).
- **+ New top-level category**, **Add child**, or **Edit**:
  - **Category name** `*` (max 200 chars; unique among siblings for the same State)
  - **Description — optional** (max 300 chars; guidance note displayed beneath the category name on `/submissions`)
  - **State or UT — optional** (*Not state-specific* or specific State/UT)
  - **Counts towards parent** checkbox (child categories only; **untick only for Service Roads** reported *alongside* rather than counted in totals; cannot be changed once a year is published)
  - **Save** or **Save & add another** (keeps parent and State selected for rapid sibling entry).
- **Retire:** Inline confirmation listing the entire subtree to be retired. Blocked if any live office assignment exists under the category or its children (cancel those in *Assignments* first).

#### 5. Assignments (`?t=asg`)
- Lists every live `Office ↔ Category` assignment, its State scope, date assigned, and **Below** count (descendant office assignments).
- **Cancel:** Removes an assignment (cascading to descendant offices in the same subtree) after entering a mandatory **Reason** `*`.

#### 6. Roles (`?t=role`)
- Manage roles (`TRW Head of Department`, `TRW Sub-Division Officer`, `State Nodal Officer`, `Nodal Officer`, `Sub Nodal Officer L1`, `Sub Nodal Officer L2`, `Data Entry User`, or custom roles).
- **+ Create role / Edit:** Set **Name** `*`, **Rank** (1–99; display/appointment seniority), **Role is active**, and tick/untick features across the 8 modules.
  - `Home` and `Category Dashboard` are **Always on**.
  - Ticking any child feature automatically enables its module gate screen; unticking the gate disables the module's other features.
  - You cannot remove `Roles and features` (`masters.roles`) from the last active administrative role.
  - Role edits take effect for affected users within 1 minute. A **History** log records all added/removed features.

---

## 4. Part 2: Sub-Office User Guide (Reviewing & Reporting Offices)

### 4.1 Types of Sub-Offices & Navigation

Sub-offices fall into two operational patterns depending on whether active child offices report to them:

1. **Reviewing / Intermediate Sub-Offices** (e.g., TRW Division, State Nodal, Nodal, Sub Nodal L1):
   - Have sub-offices beneath them.
   - **Do not originate road-length figures of their own**—they manage sub-offices, review/accept/revert child returns, optionally override rolled-up figures, explain shortfalls/decreases, and submit consolidated returns upward to their parent office.
   - **Tabs visible:** `Home` · `Category Dashboard` · `Submission` · `Approval` · `Office Management`
2. **Reporting / Leaf Sub-Offices** (e.g., Sub Nodal L2, or any office with no active sub-offices):
   - Have no sub-offices beneath them; they are the primary source of road-length data.
   - **Tabs visible:** `Home` · `Category Dashboard` · `Submission` (plus `Approval` / `Office Management` if granted to their role and they create sub-offices).
3. **Data Entry Users:**
   - Have `Submission` access to enter figures, list roads, and save drafts, but **cannot submit** the return upward (the **Comment & submit** action is withheld).

> **Note:** `Analytics` and `Masters` are restricted to TRW Central unless explicitly granted by HOD.

---

### 4.2 Home Dashboard (`/`)

#### Urgent Action Banners (Top of Page)
- **Sent back (Red):** Appears when your return was reverted or partially reverted by your parent office. Click **Open my form** to view the reviewer's comments, correct the figures, and resubmit.
- **Ready to submit (Green — Reviewing Offices):** Appears when all sub-offices beneath you have been accepted and your consolidated return is ready to send upward.

#### KPIs & Panels for Reporting (Leaf) Offices
- **KPIs:**
  - *Your form:* Current workflow status (`Draft`, `Pending review`, `Accepted`, `Partially reverted`, `Reverted`).
  - *Length reported:* Total counted km and row count (plus a note if *service roads* were entered alongside, clarifying they are excluded from the total).
  - *Categories:* `Filled / Total` rows with figures entered.
  - *Collection window:* Days left / `Closed` / `Not open` / `Not set`, with date range.
- **What you answer for:** Lists assigned categories with direct **Open my form** links.
- **What you reported:** Summary table (*Road · category*, *State*, *Surfaced*, *Unsurfaced*, *Total*).
- **Charts:** *Length by category (km)* and *Length by State and UT (km)*.

#### KPIs & Panels for Reviewing (Intermediate) Offices
- **KPIs:** *Length captured* (accepted km), *Offices reported*, *Awaiting your decision*, and *Overdue* / *Closing within 30 days*.
- **What you answer for:** Coverage meters showing how each assigned category is delegated across your sub-offices, highlighting any unanswered sub-categories (`Assign an office` link to Office Management).
- **Collection progress** bar & **Returns still awaited** table (listing child offices not yet accepted, their status, window closing date, and km held).
- **Charts:** *Length by category* and *Length by State and UT* (showing figures accepted up to your office).

---

### 4.3 Category Dashboard (`/category-dashboard`)

Scoped to your own office and any offices beneath you:
- Track which categories and sub-offices are **Approved**, **In review**, **Pending**, or **Overdue**.
- Filter by **Search**, **Status**, and **Financial year**, and drill down into sub-categories and subordinate offices.

---

### 4.4 Submission (`/submissions`) — Filing & Consolidating Returns

Select the **Financial year** from the top-right dropdown. If your office has multiple returns for the year (supplementary returns), use the **Returns for FY** strip to switch between them (frozen returns open read-only).

#### Status & Alert Banners
- **Collection period / Form locked:** Shows the active submission dates set by your parent office, or explains why the form is locked (year not open, awaiting review, outside window dates, or window closed).
- **Incomplete (Amber):** One or more delegated categories have fewer accepted sub-offices than assigned; a **Shortfall reason** is required before submitting.
- **Below last year (Red):** One or more categories fell by **0.01 km or more** compared to your office's previous closed/published return; a **Reason for the decrease** is required before submitting.
- **Nobody below holds this (Red — Reviewing Offices):** A category assigned to you has not been delegated to any sub-office. Assign it to a sub-office in Office Management (or request withdrawal from your parent) before submitting.
- **Waiting for the offices below (Amber — Reviewing Offices):** No sub-office has filed anything yet.
- **Sent back (Red):** Displays the exact category-level revert comments from your parent office.

---

#### Capture Form Type A: Surface Breakdown Grid (Standard & Named Sheets)

Used for State Highways, District Roads, Rural Roads (PMGSY, PWD/RWD, Panchayati Raj), Urban Roads, Railway Roads, Ports, and Project Roads. (Named sheets show completion boxes at the top indicating `complete` vs `N rows blank`.)

| Field / Column | Type / Formula | Description & Rules |
|---|---|---|
| **Category · Road** | Text / Hierarchy | Fixed category heading (with Level badge and optional guidance note), plus optional named road rows indented beneath (`└`). |
| **State** | Read-only | Shown when categories or roads carry a State/UT scope. |
| **Source** *(Reviewing offices)* | Status chip | `Own entry`, `Manual`, `Rolled up` (sum of accepted child returns), or `Overridden` (edited by you; shows `was X.XX`). |
| **WBM/WMM** | Number (km, up to 3 decimals, ≥ 0) | Water Bound Macadam / Wet Mix Macadam length. |
| **BT/CC** | Number (km, up to 3 decimals, ≥ 0) | Bituminous / Cement Concrete length. |
| **Surfaced** | Auto-calculated | `WBM/WMM + BT/CC` (never typed). |
| **Unsurfaced** | Number (km, up to 3 decimals, ≥ 0) | Earthen and gravel roads with no bound surface. |
| **Total** | Auto-calculated | `Surfaced + Unsurfaced` (never typed). |
| **Service roads** *(where applicable)* | Modal (`+ Service road data` / `Edit`) | Optional length running *beside* the road. Opens a popup with **WBM/WMM**, **BT/CC**, **Unsurfaced**, auto **Surfaced** & **Total**, **Remove this entry**, **Cancel**, and **Save service roads**. **Excluded from all form, national, and annexure totals; leaving it blank never blocks submission.** |
| **Assigned / Submitted / Accepted** *(Reviewing offices)* | Counters | Shows sub-offices assigned, submitted (not reverted), and accepted, plus submitted km. |
| **Shortfall reason** *(Reviewing offices)* | Text | **Required** before submitting whenever `Accepted < Assigned` on a counting category. |
| **Remove** | Button | Available on manually added named road rows (cannot remove the auto-generated remainder row). |

##### Optional: Listing Individual Roads (Leaf Offices)
1. Under an editable category row, click **`+ List individual roads`** (or `+ Add another road`).
2. In the dialog, enter **Road name or number** `*` (must be unique within that category) and click **Add road**.
3. Enter WBM/WMM, BT/CC, and Unsurfaced figures on each road row. Any unnamed length stays on the *Not itemised* remainder row (or collapses to a nil line if all kilometres are listed).
4. **Consolidated Sub-Categories:** If a category has sub-categories on the same form, the parent becomes a read-only `Consolidated` total. If the parent still holds a previously typed number, a red warning prompts you to clear it to avoid double counting.

---

#### Capture Form Type B: Itemised Sheet (National Highways)

When assigned **National Highways**, a dedicated table appears with one length per highway (no surface split):

| Field / Column | Requirement | Notes |
|---|---|---|
| **Sr.** | Auto | Serial number. |
| **State / UT** | Required (via Add bar) | State or Union Territory the highway runs through. |
| **National Highway No.** | Required (editable text) | Highway identifier (e.g., `NH-16`). |
| **Total length** | Number (km, up to 3 decimals, ≥ 0) | Whole length of the highway in that State. |
| **Service roads** | Modal (if applicable) | Per-highway optional service road entry (surface-split, excluded from totals). |
| **Remove** | Button | Deletes a highway row (before submission). |

- **Adding a Highway:** At the bottom of the sheet, select **State / UT** `*`, enter **Highway no.** `*`, and click **Add highway**.
- **Balance Row:** *Not against a numbered highway* is shown if it holds a value or no highways are listed; once numbered highways are listed and balance is zero, it hides automatically.

---

#### Special Rules for Reviewing Offices on `/submissions`
1. **Inspecting Contributors:** Click `▾ N contributor(s)` under any delegated category to see each child office, the States they reported for, their status (`Not filed`, `Submitted, awaiting your decision`, `Accepted`), and click any child office name to drill into its submitted rows (reverted lines appear struck through and are excluded from totals).
2. **Overriding Rolled-Up Figures:** If you know better than the rolled-up sum accepted from your sub-offices, type the corrected value directly into **WBM/WMM**, **BT/CC**, or **Unsurfaced** on the rolled-up row. The **Source** chip automatically changes to **Overridden** (`was X.XX`), keeping the original rolled-up figure visible and logging the override. (Restoring the exact rolled-up numbers switches the chip back to `Rolled up`.)

#### Year-on-Year Decrease Rule (From 2nd Collected Year Onward)
- If your office has an accepted/closed return from an earlier year, a `prev` row and `delta` row appear under each category (`▲` green for increase, `▼` red for decrease ≥ 0.01 km, `—` within 0.01 km tolerance).
- If any typed measure (**WBM/WMM**, **BT/CC**, **Unsurfaced**, or itemised **Total length**) drops by **0.01 km or more**, a **Reason for the decrease** `*` input appears in red and **must be filled** before submitting (Service Roads are exempt).

#### Saving, Submitting & Concurrency Protection
- **Save draft:** Saves your entered values and reasons to the database.
  - **Concurrency check:** If another user at your office saved or submitted the form while you had it open, the portal blocks overwriting their changes and prompts you to reopen/refresh to see their latest figures first.
- **Submitting Upward:**
  - Scroll to **Discussion & history** at the bottom.
  - Enter a **Comment** `*` (explaining what you entered or what changed after a revert).
  - Click **Comment & submit to [Parent Office]** (or **Reply & resubmit to [Parent Office]**).
  - **Validation checks performed on Submit:**
    1. Financial Year is `Open`, Collection Window is open & within dates, and Form is editable.
    2. Comment is non-empty.
    3. Every counting row (not already answered by named roads or sub-categories) has figures entered (**enter `0` for a genuine zero—blank rows are rejected**; Service Roads may remain blank).
    4. For reviewing offices: every counting category is delegated to at least one sub-office and at least one sub-office has filed.
    5. All required **Shortfall reasons** and **Decrease reasons** are filled.
  - On success, the form status becomes **Pending review** (`Submitted`) and freezes until your parent office acts on it.

---

### 4.5 Approval (`/approval`) — For Reviewing Sub-Offices

If your office has sub-offices reporting to it and your role includes Approval permissions:
1. Open **Approval** (`/approval`) and filter by **Financial year** and **Status**.
2. Click **Review** on any `Pending review` or `Partially reverted` return from your direct sub-offices.
3. Inspect the read-only road figures, shortfall reasons, and year-on-year explanations.
4. Select categories via checkboxes, enter a mandatory **Comment** `*`, and click **Accept selected**, **Revert selected**, or **Revert entire form**.
5. Once all categories from your sub-offices are accepted, return to **Submission** (`/submissions`) to verify the rolled-up totals and submit your office's return upward to your own parent office.

---

### 4.6 Office Management (`/offices`) — For Reviewing Sub-Offices

Reviewing sub-offices with `Offices` permissions can build and manage their own subordinate branch (`/offices` and `/offices/{OfficeId}`):
- **Create Sub-Offices:** Only at levels strictly below your own (`Level > your Level`). Note: **L3** sub-offices require **Responsible Organization** (and optional **Sub-Organization / Agency**).
- **Task 1 — Office Details & Retire/Restore:** Update name, code, address, State, or retire/restore child offices (when no active sub-offices or in-flight returns exist beneath them).
- **Task 2 — Officers:** Create/edit officers for subordinate offices, assigning only roles with **Rank strictly greater (less senior)** than your own role.
- **Task 3 — Categories:**
  - You can **only assign categories that your own office holds** (or create new child sub-categories *beneath* a category your office holds—only TRW Central can create top-level categories).
  - Never assign both a category and its ancestor to the same office (auto-locked in the UI).
- **Task 4 — Collection Periods:** Set, edit, close, or reopen collection period **Start date** and **End date** for your sub-offices. (If you revert a child's return after their window closed, reopen/extend their period here so they can resubmit.)

---

## 5. Appendix: Field Reference & Common Troubleshooting

### Quick Field Summary by Module
| Module | Mandatory Fields (`*`) | Optional / Auto-Calculated Fields |
|---|---|---|
| **Login** | `User id` (email), `Password`, `Email verification code` (when MFA active) | `Resend code` (60s cooldown) |
| **Change Password** | `Current password`, `New password`, `Confirm new password` | — |
| **Submission (Surface Split)** | `WBM/WMM`, `BT/CC`, `Unsurfaced` (enter `0` if none), `Shortfall reason` (if `Accepted < Assigned`), `Decrease reason` (if drop ≥ 0.01 km), `Comment` (on submit) | `Road name or number` (via `+ List individual roads`), `Service road data` (`WBM/WMM`, `BT/CC`, `Unsurfaced`) |
| **Submission (National Highways)** | `State / UT`, `Highway no.`, `Total length`, `Decrease reason` (if drop ≥ 0.01 km), `Comment` (on submit) | `Service road data` (per highway) |
| **Approval** | At least 1 category checkbox (for selected actions), `Comment` | Filter by `Financial year`, `Status` |
| **Create / Edit Sub-Office** | `Office name`, `Level`, `Responsible Organization` (for L3), `Address line 1`, `State / UT` | `Office code` (unique, max 30), `Sub-Organization / Agency` (L3), `Address line 2` |
| **Create / Edit Officer** | `Full name`, `User id / email` (on create), `Role`, `Password` (on create) | `Designation`, `Phone`, `Officer is active` (on edit) |
| **Collection Period** | `Financial year`, `Start date`, `End date` (`End >= Start`) | `Close` / `Reopen` status |
| **Masters — Financial Year** | `FY code` (on create), `Window start`, `Window end`; `Reason` (on Reopen) | Acknowledgement checkbox (closing with unfinished offices) |
| **Masters — Category** | `Category name`, `Parent category` (if not HOD) | `Description`, `State or UT`, `Counts towards parent` (untick only for Service Roads) |

### Common Questions & Troubleshooting
- **"Why don't I see the Submission tab?"**
  - Either you are signed in at **TRW Central** (top of the chain; HOD does not file returns), or your role does not have the `Open my office's return` (`submission.view`) feature.
- **"Why is my Entry Form locked / read-only?"**
  - Check the banner at the top of `/submissions`: (1) the Financial Year may not be `Open`, (2) your office's Collection Period may not be set, may be closed, or today's date is outside `StartDate..EndDate` (ask your parent office to extend it in Task 4), or (3) the form is already `Pending review` or `Accepted`.
- **"What is the difference between blank (`—`) and `0.00`?"**
  - `0.00` means *reported zero* and is valid on a counting row; blank means *not reported* and blocks submission on counting rows (except Service Roads, which may remain blank).
- **"Why can't I type figures into a category row on my office's return?"**
  - Three common reasons: (1) Your office has sub-offices and **nobody below holds that category** (`No sub-office holds this` — delegate it in Office Management first), (2) the category is `Consolidated` from sub-categories or named roads listed beneath it, or (3) the row is a fixed grouping subtotal (e.g., *District Roads* summing *Major* and *Other District Roads*).
- **"Why did a second return (`Return 2`) appear?"**
  - A new category was assigned to your office after `Return 1` was already frozen (`Pending review` or `Accepted`). Fill and submit `Return 2` for the newly assigned category without altering `Return 1`.
- **"Why can't I assign categories to a sub-office in Task 3?"**
  - The sub-office already has a frozen return (`Submitted` or `Accepted`) in the open financial year (`Assignment locked`). Categories can be changed only if the return is reverted or in the next financial year.
- **"Why did Save Draft say 'Somebody else saved this form while you had it open'?"**
  - Optimistic concurrency (`RowVersion`) detected a concurrent save or submit. Click to reopen/reload the form, review the updated figures, and re-enter your changes.
