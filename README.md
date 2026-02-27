# email-automation-dashboard-demo# Email Automation Dashboard – Demo

This repository documents and demonstrates the email automation dashboard I built during my fintech internship at SDC.

The original system is a full front-end + PHP backend that:
- Loads recipients from different data sources (webinar users, investment users, payments).
- Lets the team filter users by group, price range, or product.
- Sends bulk emails via Brevo with media (image/video) and tracking.
- Supports saved templates, manual uploads, and rich UI for selecting recipients.

## Features

- **Recipient Management**
  - Load users from multiple tables (webinar registrations, investment users, payment records).
  - De‑duplicate emails and show unique recipients only.
  - Search by name/email, select all / unselect, and show counts for “shown” vs “selected”.

- **Smart Segmentation**
  - Send to:
    - All users
    - Webinar users
    - Investment users
    - Payment users
    - Users by **price range** (e.g. RM100–300, RM500–2000)
    - Users by **product** (specific item they purchased)

- **Email Templates & Content**
  - Saved templates for:
    - SDC Webinar – Reminder
    - SDC Webinar – Starting Now
    - Welcome to Six Digit Club
  - Custom subject & message with `{name}` placeholder.
  - Optional button (text + HTTPS link) inserted into the email.
  - Optional media (image/video) uploaded and inserted into the body.

- **File Uploads**
  - Upload CSV/TXT files containing email addresses and names.
  - Import them as “Manual / Upload” recipients stored in session.

- **Bulk Sending via Brevo**
  - Uses Brevo SMTP API with sender name/email from config.
  - Sends HTML emails with:
    - Dynamic name
    - Optional image or video link
    - Optional call‑to‑action button
  - Tracks how many emails were sent vs failed and the last error.

- **UI/UX**
  - Modern dashboard layout (left: configuration & composer, right: recipients).
  - Live status bar for success/error messages.
  - Responsive design for desktop and smaller screens.

## Tech Stack

- PHP (email_auto.php controller)
- MySQL (recipients & Payment table)
- Brevo SMTP API
- HTML, CSS, JavaScript (jQuery)
- Font Awesome icons
- Figma (for UI/UX design)
- Git/GitHub

## Notes

- This repository is a **demo / case study** of the email automation system.
- API keys, database credentials, and internal production details are **not included** for confidentiality.
- In production, the code connects to the live Payment and user tables and is hosted behind authentication.
