# CampusDesk UI Redesign SRS

Version 1.0 · December 10, 2026

## 1. Goal and scope

Redesign every page of the existing CampusDesk application (formerly CampusCare) to match the approved login mockup, saved as `docs/login-mockup.png`. The look is a navy, academic theme with amber accents.

This is a visual redesign only. The following must not change:

- Java code, database, routes, security rules and seed data.
- Form `action` URLs, input `name` and `id` values, hidden fields and CSRF handling.
- Thymeleaf expressions, role checks (`sec:authorize`), JavaScript behaviour and demo account credentials.

Stack stays Thymeleaf, Bootstrap 5.3.3, Font Awesome, Chart.js and `static/css/app.css`.

If the app is still named CampusCare, change only the visible name to CampusDesk. Do not rename packages, database or login emails as part of this work.

## 2. Design system

Define these once as CSS variables in `app.css`. No page may hard-code its own colours.

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#07132B` | Page background |
| `--surface` | `#0F1F40` | Cards, navbar, tables, modals, dropdowns |
| `--field` | `#0B1935` | Inputs and selects |
| `--border` | `#2C3E66` | Borders and dividers |
| `--text` | `#FFFFFF` | Headings and body |
| `--muted` | `#A9B6D0` | Secondary text and placeholders |
| `--accent` | `#F2AD27` | Primary buttons, links, active menu item |
| `--accent-text` | `#0B1530` | Text on amber |

- **Font:** Inter. Headings 700, body 400, labels 500.
- **Corners:** 14px for cards, 10px for inputs and buttons.
- **Buttons:** primary is solid amber; secondary is a white outline; destructive is red.
- **Focus:** a visible 2px amber outline on every control.
- **Logo:** amber graduation cap, with "Campus" in white and "Desk" in amber.
- **Labels:** sentence case.
- **Dark mode:** set `data-bs-theme="dark"` on every page's `<html>` element, then override Bootstrap variables with the tokens above.
- **Cleanup:** replace `bg-white`, `bg-light`, `text-dark`, `table-light` and inline colours in the templates.

## 3. Shared components

- **Navbar:** navy surface, logo on the left, amber underline on the current page. Keep the role-based menu items, notification badge and profile menu.
- **Footer:** "Track requests • Meet deadlines • Get support". Remove the "Assignment 4 · Product Prototype" badge.
- **Tables:** navy rows, a slightly lighter hover, and horizontal scrolling on small screens.
- **Badges:** status, priority and SLA badges keep distinct colours, as translucent fills with light text. Each keeps its text label.
- **Forms, modals, dropdowns and alerts:** dark styling with readable placeholders, options and close buttons.
- **Timeline and comments:** internal notes stay clearly different from public replies, using an amber left border and tint.
- **Charts:** light axis and legend text, subtle grid lines, and a consistent palette of amber, sky blue, green, violet and red.
- **Empty states:** an icon, a short sentence and the next action where one exists.

## 4. Background image

The file is `src/main/resources/static/images/campus-library-bg.jpg`. Use it only on login, registration and error pages, with `background-size: cover` and a navy overlay of 40 to 70 percent. All other pages use the solid `--bg` colour so tables and charts stay readable. If the image is missing, the page must still look correct on solid navy.

## 5. Page requirements

| Page | Template | Requirements |
| --- | --- | --- |
| Login | `login.html` | Match the mockup: logo top left, centred translucent card, email, password with show/hide button, Sign in, four demo buttons in a 2×2 grid, registration link, footer line. Remove the left feature panel and assignment text. Keep error and logout messages. |
| Registration | `register.html` | Same background and card style as login; two columns on wide screens if the fields need it. |
| Student dashboard | `dashboard/student.html` | Greeting, summary cards, recent requests table, clear New request button. |
| Staff dashboard | `dashboard/staff.html` | Summary cards and assigned tickets, with overdue items easy to spot. |
| Admin dashboard | `dashboard/admin.html` | Metric cards, three charts and staff workload table in a consistent grid. |
| Ticket list | `tickets/list.html` | Filter bar in one card, themed table and pagination. |
| New ticket | `tickets/create.html` | Single centred form card with clear validation messages. |
| Ticket detail | `tickets/view.html` | Wide column for description and comments, narrow column for details, SLA and actions. Theme both dialogs and the history timeline. |
| Staff management | `admin/staff.html` | Staff table, workload indicators and Add staff dialog. |
| Settings | `admin/settings.html` | SLA policies, departments and categories, including all three dialogs. |
| Reports | `reports/index.html` | Filters, two charts, tables and export button. |
| Notifications | `notifications/list.html` | Unread items marked with an amber edge. |
| Profile | `profile/view.html` | Profile summary card and update form. |
| Errors | `error/404.html`, `500.html`, `access-denied.html` | Background image, centred card, button back to the dashboard. |

## 6. Quality requirements

- Works at 360px, 768px and 1440px widths with no sideways scrolling of the page.
- Text contrast is at least 4.5:1.
- Everything is usable by keyboard.
- The password show/hide button has an accessible label and does not submit the form.
- Motion is minimal and respects the reduced-motion setting.

## 7. Order of work

1. Back up the project or commit it to Git.
2. Build the tokens and shared styles, then the navbar and footer.
3. Redesign login and registration, and show them for approval.
4. Redesign the remaining pages.
5. Run the checks below and report the results.

## 8. Acceptance checks

- Every page in section 5 follows the same theme, with no white boxes left over.
- Admin, staff and student logins reach their own dashboards.
- Creating, assigning, commenting on, resolving, closing and reopening a ticket still works.
- Search, filters, notifications, charts, CSV export and settings dialogs still work.
- Any check that was not run is reported as not tested.
