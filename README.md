# Hayyak – Professional Event Invitation Platform

**A modern, scalable Laravel application for managing events, invitations, and guests.**

<p><strong>Project Link:</strong> <a href="https://hayyak.eye-almashaeir.com/" target="_blank" rel="noopener noreferrer">Open Live Project</a></p>

---

## Overview

Hayyak is a robust, production-grade platform designed for organizations to manage event invitations, guest lists, and attendance with automation and security. The architecture is modular, maintainable, and ready for enterprise use.

---

## Key Features

- Multi-role authentication (admin, user, guest)
- Event creation, invitation design, and guest management
- **Arabic map place search (Saudi Arabia) on event creation** — search by location name, select to zoom the map, then click to set the exact pin
- **Optional event PDF attachment** on create/edit — stored with the invitation and sent with every guest invitation email
- Bulk guest upload with validation and error handling
- **Extended guest profile fields (optional): position, organization name, and official letter PDF URL** — the official letter is attached to the invitation email when the PDF can be downloaded from the URL
- Automated PDF invitation and QR code generation
- Email delivery with status tracking and retry logic
- **Follow-up emails after guest response** — thank-you on accept, polite acknowledgment on reject
- **Apology email when a sent guest is deleted** — includes the required deletion reason
- Real-time dashboard and statistics
- Multi-language support (localization)
- Admin panel for site settings, pages, and social icons

---

## Recent Additions

1. **Guest fields (position, organization, official letter)** — Optional per guest. Paste a PDF link for the official letter; it is attached to the invitation email when downloadable. Shown in add/edit forms and report tables; included in bulk upload (`inviteds.xlsx`).
2. **Guest deletion apology email** — When a guest whose invitation was already sent is removed, an apology email is queued with the deletion reason provided by the organizer.
3. **Accept / reject follow-up emails** — After a guest accepts or rejects via the signed invitation link, a one-time follow-up email is sent automatically.
4. **Event map search** — Nominatim-based Arabic search scoped to Saudi Arabia during event creation (step 1).
5. **Event PDF attachment** — Optional PDF on event create/edit (step 3), sent as an additional attachment in guest invitation emails.

---

## Project Structure

- `app/Models/` – Eloquent models for Users, Invitations, Guests, Pages, Settings, Social Icons
- `app/Http/Controllers/` – RESTful controllers for user, admin, and guest operations
- `app/Services/` – Unified service layer for event data, Excel export, guest invitation processing, PDF/QR generation
- `app/Console/Commands/` – Custom Artisan commands for automation
- `app/Jobs/` – Queueable jobs for email delivery
- `app/Mail/` – Mailable classes for notifications and verification
- `app/Helpers/` – Centralized helper functions
- `routes/` – Modular route files for web, admin, and user areas
- `database/migrations/` – Versioned schema for all entities
- `resources/views/` – Blade templates for all UI and emails

---

## Database Design (Summary)

- **users**: Authentication, roles, and OTP verification
- **invitations**: Event details, design, status, logs, and optional `attachment_pdf_path` for a shared event PDF sent with invitation emails
- **guests**: Linked to invitations; tracks status, PDF, QR, email delivery, and optional `position`, `organization_name`, `official_letter_url`
- **pages, setting_sites, social_icons**: CMS and site configuration

All relationships and constraints are enforced at the database and model level.

---

## Routing & Controllers

- Modular route files: `routes/web/global/`, `routes/web/users/`, `routes/web/admin/`
- RESTful endpoints for login, registration, dashboard, event CRUD, guest management, exports, and admin settings
- Middleware for authentication, verification, and admin access

---

## Core Services

- **EventDataService**: Aggregates event/guest stats for dashboards and notifications
- **ExcelExportService**: Exports data to styled Excel files, with auto-cleanup
- **Guests Services**: Handles PDF/QR generation, guest upload processing, email dispatching, official letter PDF fetch (`GuestOfficialLetterFetcher`), deletion apology payloads, and accept/reject follow-up payloads
- **Unified Service Layer**: All business logic is encapsulated in service classes for maintainability and testability

---

## Background Jobs & Commands

- **Jobs**:
    - `SendGuestInvitationEmailJob` – Queued invitation email (guest PDF, optional event PDF, optional official letter PDF)
    - `SendGuestDeletionApologyEmailJob` – Apology email after deleting a guest whose invitation was sent
    - `SendGuestAcceptanceThankYouEmailJob` – Thank-you email after guest accepts
    - `SendGuestRejectionAcknowledgmentEmailJob` – Acknowledgment email after guest rejects
- **Commands**:
    - `guests:dispatch-pending-emails` – Queues pending guest emails
    - `invitations:mark-completed-statuses` – Syncs invitation statuses based on event date and guest responses

---

## Helpers & Utilities

- `app/Helpers/Helpers.php`: Centralized helper functions (e.g., theme CSS variables)
- Custom route macros (e.g., `localizedGet`) for multi-language support

---

## Blade Views Structure (resources/views)

```
resources/views/
    ├── index.blade.php
    ├── auth/
    │     ├── forgot.blade.php
    │     ├── login.blade.php
    │     ├── reset-password.blade.php
    │     ├── signup.blade.php
    │     ├── verify-email.blade.php
    │     └── partials/
    ├── components/
    ├── dashboard/
    │     ├── dashboard/
    │     ├── events/
    │     ├── home/
    │     └── icons/
    ├── emails/
    │     ├── guest-invitation.blade.php
    │     ├── guest-deletion-apology.blade.php
    │     ├── guest-acceptance-thank-you.blade.php
    │     ├── guest-rejection-acknowledgment.blade.php
    │     ├── invitation-review.blade.php
    │     └── verify-email.blade.php
    ├── errors/
    │     ├── 401.blade.php ... 503.blade.php
    │     ├── layout.blade.php
    │     └── minimal.blade.php
    ├── layouts/
    │     ├── app.blade.php
    │     ├── footer.blade.php
    │     ├── loading.blade.php
    │     ├── nav.blade.php
    │     └── other/
    ├── pages/
    │     ├── contact.blade.php
    │     ├── index.blade.php
    │     └── invitations/
    └── vendor/
                ├── mail/
                └── pagination/
```

---

## Screenshots

![Screenshot 1](/screen/1.png)
![Screenshot 2](/screen/2.png)
![Screenshot 3](/screen/3.png)
![Screenshot 4](/screen/4.png)
![Screenshot 5](/screen/5.png)

---

## Configuration & Providers

- services.php: Third-party integrations (Mailgun, SES, Slack, etc.)
- AppServiceProvider.php:
    - Storage symlink automation
    - HTTPS enforcement
    - View composers for global data
    - Route macros for localization
