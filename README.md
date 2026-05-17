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
- Bulk guest upload with validation and error handling
- Automated PDF invitation and QR code generation
- Email delivery with status tracking and retry logic
- Real-time dashboard and statistics
- Multi-language support (localization)
- Admin panel for site settings, pages, and social icons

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
- **invitations**: Event details, design, status, and logs
- **guests**: Linked to invitations, tracks status, PDF, QR, and email delivery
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
- **Guests Services**: Handles PDF/QR generation, guest upload processing, and email dispatching
- **Unified Service Layer**: All business logic is encapsulated in service classes for maintainability and testability

---

## Background Jobs & Commands

- **Jobs**: `SendGuestInvitationEmailJob` – Handles queued email delivery and status updates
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
