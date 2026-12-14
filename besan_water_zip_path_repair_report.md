# BESAN WATER — ZIP Path Repair Report

**Date:** 2026-12-14  
**Project:** BESAN WATER (Phases 1–4)

---

## 1. Original vs. Exported Structure Analysis

- **Canonical Stitch Workspace Structure (Preserved):**
  - `screens/<kebab-case-id>/<PascalCaseTitle>.html` (for example: `screens/home-light/HomeLight.html`, `screens/visits-list-light/VisitsListLight.html`, `screens/more-light/MoreLight.html`).
  - Shared design system files at workspace root: `DESIGN.md`, `tailwind.config.js`, and `components/*.html`.
- **Stitch Web Toolbar `Export → ZIP` Structure:**
  - When exported via the browser toolbar (**Export → ZIP**), Stitch's platform packager renames each screen folder from its canvas node title to `snake_case` and renames the HTML file to `code.html` (for example: `home_dashboard_light/code.html`, `visits_list_light/code.html`, `more_screen_light/code.html`) without rewriting relative `../` HTML links or `../../tailwind.config.js` references inside the files.

### Why Workspace Paths Were Not Rewritten to `code.html`
1. Renaming `/workspace/screens/<id>/<Title>.html` to `snake_case/code.html` or changing workspace HTML `href` values to `../home_dashboard_light/code.html` inside the Stitch workspace would break all `174` live canvas nodes and break navigation inside the canonical workspace structure.
2. Inside the Stitch VM, the agent cannot modify the Stitch web application's built-in **Export → ZIP** packager, and cannot generate or serve `.zip` download files inside `/workspace` or screen HTML.

---

## 2. Verified Counts & Test Results (Extracted Workspace Archive)

A complete ZIP archive of the canonical workspace (`DESIGN.md`, `tailwind.config.js`, `components/`, and all `174` screens) was generated in `/tmp/`, extracted to a clean temporary directory, and audited automatically:

| Check | Verified Result |
| :--- | :--- |
| **Number of HTML screens** | **174** (`87` Light Mode + `87` Dark Mode, `87 / 87` pairs intact) |
| **HTML navigation references checked** | **744** |
| **Valid references** | **744** |
| **Broken references remaining (canonical archive)** | **0** |
| **Local asset references checked (`tailwind.config.js`)** | **174** |
| **Missing local assets** | **0** |
| **JavaScript navigation test (Add Device 3/5/7 & Record Payment)** | **8 / 8** dynamic targets resolved (`FilterConfig3/5/7Light/Dark` and `PaymentSuccessLight/Dark`) |
| **Light/Dark navigation test** | **174 / 174** screens route within their matching theme (only the 4 intentional theme-switch links on `More` and `AppearanceSettings` cross modes) |
| **Bottom navigation test (5 sections)** | **20 / 20** screens with bottom navigation resolve to `Home`, `CustomersList`, `VisitsList`, `ReportsOverview`, and `More` in the matching theme |
| **More screen test (8 modules)** | **2 / 2** (`MoreLight` and `MoreDark`) resolve all 8 approved modules with 0 excluded modules |
| **Payment logic preservation** | Preserved unchanged (`1,000 - 400 - 300 = 300 ج.م` Partially Paid; `400 + 300 + 300 = 1,000 ج.م` Fully Paid; manual methods only) |

---

## 3. Tests Marked as NOT EXECUTED (Platform Limitation)

- **Browser `Export → ZIP` Post-Download Rewrite & Extraction Test:** **NOT EXECUTED.** The Stitch web app's **Export → ZIP** button runs in the browser/platform layer outside this VM, so the agent cannot intercept or rewrite the platform-generated `snake_case/code.html` ZIP directly.
- **How to Resolve After Downloading the Stitch Toolbar ZIP Locally:**
  - If you extract the Stitch toolbar ZIP on your computer and it contains `<snake_case_title>/code.html` folders, run a post-export path-rewrite pass on the extracted folder that:
    1. Maps each canonical `../<kebab-dir>/<PascalFile>.html` reference (including dynamic `filter-config-{3,5,7}` and `payment-success` strings) to its corresponding `<snake_case_title>/code.html` folder.
    2. Updates `../../tailwind.config.js` to `../tailwind.config.js` if `screens/` was flattened by one directory level, and ensures `tailwind.config.js` is copied to the extracted root.
