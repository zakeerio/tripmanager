<div align="center">

<h1>CCT Activity Manager</h1>

<p><strong>Activity scheduling, crew rota, certification records, document library and volunteer-hours reporting for Chesterfield Canal Trust.</strong></p>

<p>
  <a href="https://laravel.com"><img src="https://img.shields.io/badge/Laravel-8.x-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 8"></a>
  <a href="https://www.php.net"><img src="https://img.shields.io/badge/PHP-7.3%2B%20%7C%208.x-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP"></a>
  <a href="https://www.mysql.com"><img src="https://img.shields.io/badge/MySQL-8.x-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"></a>
  <a href="https://getbootstrap.com"><img src="https://img.shields.io/badge/Bootstrap-4.6-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap"></a>
  <img src="https://img.shields.io/badge/status-active-brightgreen?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/project-internal-blue?style=flat-square" alt="Internal project">
</p>

<p>
  <a href="#feature-highlights">Features</a> ·
  <a href="#installation">Quick start</a> ·
  <a href="#route-reference">Routes</a> ·
  <a href="#maintainer">Maintainer</a>
</p>

</div>

---

## Project at a glance

| | |
| --- | --- |
| **Purpose** | Plan boat activities, build the volunteer rota, track certifications and report hours |
| **Built for** | Chesterfield Canal Trust (CCT) |
| **Application** | CCT Activity Manager |
| **Stack** | Laravel 8 · PHP 8 · MySQL · Blade · Bootstrap 4 · jQuery |
| **Roles** | `admin` · `developer` · `crewmember` |
| **Core workflows** | Schedule activities · confirm crew · manage profiles · publish documents · analyse hours |
| **Maintainer** | [Zahid Ali Keerio](https://github.com/zakeerio) |
| **More projects** | [github.com/zakeerio/zakeerio](https://github.com/zakeerio/zakeerio/) |

CCT Activity Manager is a Laravel web application that replaces the manual spreadsheet/rota process used to plan boat activities, allocate volunteers, track certifications and report hours. Administrators and developers manage the operation, while crew members get a focused self-service dashboard where they can see their upcoming activities, confirm availability and keep their profile up to date.

---

<details>
<summary><strong>Table of contents</strong></summary>

- [Project at a glance](#project-at-a-glance)
- [Overview](#overview)
- [Feature highlights](#feature-highlights)
- [Roles and access](#roles-and-access)
- [Feature details](#feature-details)
  - [Authentication and session handling](#authentication-and-session-handling)
  - [Dashboard](#dashboard)
  - [Activities (trips)](#activities-trips)
  - [Crew assignment and availability](#crew-assignment-and-availability)
  - [My Activities](#my-activities)
  - [Crew member management](#crew-member-management)
  - [My Account](#my-account)
  - [Activity items](#activity-items)
  - [Activity types](#activity-types)
  - [Document library](#document-library)
  - [Analytics and hours reporting](#analytics-and-hours-reporting)
  - [Roles and permissions](#roles-and-permissions)
  - [Automation and email](#automation-and-email)
  - [User interface](#user-interface)
  - [API](#api)
- [Tech stack](#tech-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Database notes](#database-notes)
- [Creating the first administrator](#creating-the-first-administrator)
- [Running the application](#running-the-application)
- [Scheduled tasks](#scheduled-tasks)
- [Route reference](#route-reference)
- [Database schema](#database-schema)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Maintainer](#maintainer)
- [Credits](#credits)

</details>

---

## Overview

The application is built around **activities** (internally called *trips*), **crew members** and **activity items**:

- An **activity item** is the type of boat/activity being run (for example a trip boat or a work party). It carries a capacity, a minimum crew count, a colour and a picture.
- An **activity** is a scheduled occurrence with a date, time, duration, destination, crew requirement, notes, cost/balance and passenger count.
- A **crew member** is a volunteer with a profile, certifications, a boat preference and a login. Crew are linked to activities through the `tripcrews` table with three states: **available**, **confirmed** or **unavailable**, plus optional **crew lead** and **skipper** flags.
- A **document library** stores trust documents grouped by category.
- **Analytics** aggregates activity hours per crew member, per month and per year.

---

## Feature highlights

| Area | What it does |
| --- | --- |
| Authentication | Username-based login, password reset scaffolding, login history, session-based role and profile |
| Role-aware UI | Separate menus and permissions for `admin`, `developer` and `crewmember` |
| Dashboard | Monthly activity count, hours logged this month / this year / all time, upcoming activities |
| Activities | Create, edit, view, delete, archive, filter and show/hide completed activities |
| Crew rota | Drag-and-drop confirmed / available / unavailable lists, automatic crew lead, capacity guard |
| Self-service | Crew members can mark themselves available or unavailable and edit their own profile |
| Crew records | Full volunteer profiles with certifications, expiry dates, membership number, photo and login |
| Activity catalogue | Manage activity items (capacity, colour, image) and activity types |
| Documents | Categorised multi-file uploads, downloads and deletes |
| Reporting | Monthly hours per crew member by year, filterable by role and name |
| Automation | Past activities archived automatically; confirmation email command scaffolded |
| Security | Hashed passwords, CSRF protection, Sanctum API token support, Spatie permission tables |

---

## Roles and access

The application uses three role names. The role is stored in `users.role_id`, mirrored into the session at login, and checked by the controllers and Blade sidebars.

| Capability | Admin | Developer | Crew member |
| --- | :---: | :---: | :---: |
| Dashboard | ✅ | ✅ | ✅ |
| View all activities | ✅ | ✅ | ✅ |
| Create / edit / delete activities | ✅ | ✅ | — |
| Confirm and assign crew | ✅ | ✅ | — |
| Mark own availability | ✅ | ✅ | ✅ |
| My Activities | ✅ | ✅ | ✅ |
| Manage crew members | ✅ | ✅ | — |
| Edit own account | ✅ | ✅ | ✅ |
| Manage activity items | ✅ | ✅ | — |
| Manage activity types | ✅ | ✅ | — |
| View / download documents | ✅ | ✅ | ✅ |
| Manage documents and categories | ✅ | ✅ | — |
| Analytics | ✅ | ✅ | — |
| Roles and permissions | ✅ | ✅ | — |

> The primary authorisation mechanism in this project is the session role name (`Session::get('role')`) combined with controller `Access()` guards. Spatie's `laravel-permission` tables are also installed and available for finer-grained permissions.

---

## Feature details

### Authentication and session handling

- Login uses **username + password** instead of email (the `username()` method is overridden in `LoginController`).
- Laravel UI auth routes are registered with `Auth::routes()`, providing login, logout, registration and password-reset scaffolding.
- The normal onboarding path is admin-created crew accounts; the registration controller is scaffolding and should be reviewed before being exposed publicly.
- Every successful login writes a row to `login_history`.
- The session stores `user_id`, `initials`, `name`, `role` and `profile`, which the header and sidebar use.
- A welcome message is shown for each role: Admin Dashboard, Crew Member Dashboard or Developer Dashboard.
- A legacy password-migration helper (`updateuseroldpasswordtonew()`) runs from the dashboard to migrate old passwords to Laravel hashes.
- Passwords are stored with `Hash::make()`; crew records also keep a legacy `pswd` column for compatibility.

### Dashboard

Available to all authenticated users at `/` and `/dashboard`.

- **Activities this month** — count of the current user's confirmed activities in the current month.
- **Hours logged this month** — sum of durations for the user's confirmed, archived activities.
- **Hours logged this year** — year-to-date total.
- **Hours logged altogether** — all-time total.
- **Upcoming activities** — the user's confirmed activities with a departure date on or after today, paginated 50 per page.
- Flash messages are displayed as SweetAlert toasts.
- The header shows the logged-in user's photo, name and role.

### Activities (trips)

Managed by `ActivityController` and the `trips` table.

- Create, edit, view and delete activities.
- Fields:
  - Activity item / boat name
  - Departure date and time
  - Duration (decimal hours such as `2.5`, or `HH:MM`; decimal input is converted to a time value)
  - Brief description / destination
  - Number of crew needed
  - Notes for crew
  - Trip cost (£), balance due (£) and passenger count
  - Archived flag and notice flag
- Activity number is the database ID.
- **Status** is derived in the UI:
  - **Completed** — activity is archived
  - **Activity Ready** — enough crew are confirmed
  - **Crew Needed** — more confirmed crew are required
- **Show/hide completed** toggle for admins and developers.
- **Filter by activity item** using a dropdown of activity names.
- Validation covers required fields, a positive crew count and a valid duration format.
- Deleting an activity cascades to its `tripcrews` rows through the foreign key.
- Archived activities are read-only for scheduling fields; financial and note fields can still be updated.
- The create form enforces the selected activity item's capacity when entering the number of crew needed.

### Crew assignment and availability

The create/edit activity screen provides three connected drag-and-drop lists powered by jQuery UI Sortable:

1. **Confirmed Crew** — crew who have been confirmed for the activity.
2. **Available Crew** — crew who have volunteered but are not yet confirmed.
3. **Unavailable Crew** — everyone else.

Behaviour:

- Moving a person between lists changes the hidden field submitted with the form (`confirmed[]`, `available[]`, `unavailable[]`).
- The number of confirmed crew is limited by the **crew needed** value and by the activity item's capacity.
- The **first confirmed crew member automatically becomes the crew lead** and is written to the `crewlead` flag.
- The `isskipper` flag is used to distinguish crew in the unavailable/skipper list.
- Crew members can toggle **“I'm available” / “I'm not available”** from the activity view or the action menu. The toggle creates a `tripcrews` row if one does not exist.
- `Tripcrew` exposes the flags `available`, `confirmed`, `isskipper`, `crewlead` and a free-text `notes` field.

### My Activities

Available at `/my-activities` for every role.

- Lists the activities where the current crew member is **confirmed** (`tripcrews.confirmed = 'Y'`), joined to `trips`.
- Ordered by departure date.
- **Show completed / Hide completed** toggle.
- Paginated 50 per page.
- Admins and developers also see a **Create Activity** shortcut.

### Crew member management

Available to admins and developers at `/crew-members`.

- Paginated crew list ordered by initials.
- **Search by name** and **filter by role**.
- Create a crew member with:
  - Full name, email, primary and secondary phone numbers
  - Activity/boat preference
  - Crew initials / crew code
  - Username
  - Account role
  - CCT membership number
  - Password and confirmation
  - Profile photo
  - Certifications: **First Aid** (with expiry date), **CBA**, **RYA**, **IWA**
  - Flags: **keyholder**, **skipper**, **opt-in**
- Creates both a `users` login record and a linked `crews` profile (`crews.user_id`).
- AJAX uniqueness checks for crew code, email and username while typing.
- Profile images are uploaded to `public/assets/profile-images`; replacing a photo deletes the previous file.
- Edit a crew member's personal details, role and password.
- Delete a crew member record (the linked user record is retained).
- Crew members themselves cannot access this section; the controller redirects them to the dashboard.

### My Account

Available to every role at `/my-account`.

- View and update name, email, primary/secondary phone, activity preference, membership number and certifications.
- Upload or replace a profile photo (the old photo is removed).
- Change the password by supplying the current password; the new password must match its confirmation.
- Updating the profile refreshes the `name` and `profile` values in the session.
- Crew members have some fields presented read-only where appropriate.

### Activity items

Available to admins and developers at `/activity-items`.

- Create, edit and delete activity items.
- Fields:
  - Activity name
  - Activity type
  - Activity capacity
  - Minimum crew
  - RGB colour (used for the coloured image border in listings)
  - Activity picture (uploaded to `public/assets/activity-images`)
- Activity items are used by:
  - The activity create/edit dropdowns
  - The capacity check for crew needed
  - Crew “activity preference” fields
  - The coloured image and status display in activity tables
- Deleting an activity item removes the catalogue entry; existing activities retain the stored name.

### Activity types

Available to admins and developers at `/activity-types`.

- Create, edit and delete activity type names.
- Activity types are referenced by activity items.
- Deletion includes a guard that checks whether any activity item still references the type. The current check compares the type ID with the `activitytype` value stored on activity items (which is the type **name**), so verify this guard if you depend on it.

### Document library

Available at `/documents`.

- Documents are grouped into categories (`document_categories`) with files in `documents`.
- Crew members can browse and download documents.
- Admins and developers can:
  - Create, edit and delete categories
  - Upload **multiple files** to a category
  - Download files
  - Delete individual files (removes both the database row and the physical file)
- A category that still contains files cannot be deleted.
- Allowed upload extensions: `pdf`, `xls`, `txt`, `docx`, `jpg`, `jpeg`, `png` (including uppercase variants).
- Files are stored in `public/assets/documents` with a unique prefix and spaces replaced by underscores.
- If a file is missing on disk, the download action reports an error instead of failing silently.

### Analytics and hours reporting

Available to admins and developers at `/analytics`.

- Shows a **Crew Member Analysis** table of hours per month for a selected year.
- Year dropdown is built from the distinct departure years in `trips`.
- Filter by **role** (Admin / Crewmember / Developer) and **search by name**.
- Hours are aggregated from each crew member's `tripcrews` rows whose trip departure date falls in the selected year. (The dashboard totals, by contrast, use archived activities with confirmed crew.)
- Duration values are parsed from `HH:MM` into decimal hours and aggregated per month.
- Monthly totals are produced for January through December.
- Pagination is not used; the report is rendered as a single table.

### Roles and permissions

- `spatie/laravel-permission` is installed and its tables are migrated (`roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions`).
- The `User` model uses the `HasRoles` trait.
- The **Roles & Permissions** page (`/permissions`) allows an administrator to create a role by name through the `/add-role` endpoint.
- Role names are also used directly by the session-based authorisation checks described above.

### Automation and email

Two Artisan commands are registered in `app/Console/Kernel.php`:

| Command | Schedule | Purpose |
| --- | --- | --- |
| `update:archivetrips` | Every three hours | Marks activities whose departure date is before today as archived (`archived = 'Y'`) |
| `auto:confirmationmail` | Every minute | Sends the activity confirmation email |

- `App\Mail\ConfirmationMail` builds an email with the subject `CCT Activity Confirmation - {id} - {date} at {time}`.
- The email template (`resources/views/emails/confirmtionmail.blade.php`) documents the intended content: activity details, crew information, activity lead, confirmed crew and notes for crew.
- **Note:** `auto:confirmationmail` is currently a development placeholder that sends to a hard-coded test address. Replace the recipient logic with the confirmed crew query before enabling it in production.
- The public route `/optimize-clear` runs `php artisan optimize:clear` and returns “All cache cleared”.

### User interface

- Blade templates with separate layouts for the application and the login screen.
- Responsive sidebar and header with profile photo, name and role.
- Role-aware navigation: crew members see a reduced menu.
- Bootstrap 4.6.2, jQuery, DataTables 1.12.1, jQuery UI Sortable, SweetAlert and SweetAlert2 loaded from CDNs.
- Custom styling in `public/assets/css/style.css` and `public/assets/css/responsive.css`.
- Flash messages are delivered as toast notifications.
- Tables are paginated at 50 records per page and enhanced with DataTables where appropriate.
- Branding and footer identify **CCT Activity Manager**, maintained by **Voteq**.

### API

- Laravel Sanctum is installed and configured.
- `GET /api/user` is protected by `auth:sanctum` and returns the authenticated user.
- CORS support is provided by `fruitcake/laravel-cors`.
- The web application itself is session-based; the API surface is intentionally small.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Laravel 8.75 |
| Language | PHP `^7.3` or `^8.0` |
| Authentication | Laravel UI 3.4, Laravel Sanctum 2.15 |
| Authorisation | Spatie Laravel Permission 5.5 + session role checks |
| Database | MySQL / MariaDB (default), Eloquent ORM, query builder |
| Views | Blade |
| Front end | Bootstrap 4.6.2, jQuery, DataTables, jQuery UI Sortable, SweetAlert2 |
| Asset tooling | Laravel Mix 6 / npm (optional — the UI also uses CDN and pre-built assets) |
| Testing | PHPUnit 9.5 |
| Mail | Laravel Mail with Blade email templates |

---

## Requirements

- PHP **7.3+** (PHP 8.0/8.1 recommended for Laravel 8)
- Composer 2
- MySQL 5.7+ or MariaDB 10.3+
- Node.js 14+ and npm (only needed if you want to rebuild assets)
- Apache/Nginx with URL rewriting, or PHP's built-in server
- Write access to `storage/`, `bootstrap/cache/` and the `public/assets/` upload folders

Required PHP extensions: `openssl`, `pdo`, `mbstring`, `tokenizer`, `xml`, `ctype`, `json`, `bcmath`, `fileinfo`.

---

## Installation

### Quick start

```bash
composer install
cp .env.example .env
php artisan key:generate
# configure the database in .env
php artisan migrate
php artisan serve
```

> The migration set is based on an existing database; review [Database notes](#database-notes) before running it on a fresh schema.

### Full setup

```bash
# 1. Get the code
git clone <repository-url> tripmanager
cd tripmanager

# 2. Install PHP dependencies
composer install

# 3. Create the environment file
cp .env.example .env        # macOS / Linux
copy .env.example .env      # Windows

# 4. Generate the application key
php artisan key:generate

# 5. Configure the database and mail settings in .env (see below)

# 6. Run the migrations
php artisan migrate

# 7. Optional: rebuild front-end assets
npm install
npm run dev
```

Create the upload directories if they are not present:

```bash
mkdir -p public/assets/profile-images
mkdir -p public/assets/activity-images
mkdir -p public/assets/documents
```

> **Important:** the repository contains the migrations of an existing production database. A completely fresh `php artisan migrate` may fail because of the legacy schema history. See [Database notes](#database-notes) before running migrations on an empty database.

---

## Configuration

Example `.env` values:

```dotenv
APP_NAME="CCT Activity Manager"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://tripmanager.test

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=tripmanager
DB_USERNAME=root
DB_PASSWORD=

SESSION_DRIVER=file
CACHE_DRIVER=file
QUEUE_CONNECTION=sync

MAIL_MAILER=smtp
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS="activities@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

For production:

```dotenv
APP_ENV=production
APP_DEBUG=false
```

---

## Database notes

The migration files document the evolution of an existing database rather than a clean greenfield schema. Before running `php artisan migrate` on an empty database, review the following:

1. **`users` is created before `roles`.** `2014_10_12_000000_create_users_table.php` declares a foreign key to `roles`, but `roles` is only created later (`2022_09_02_113226_create_roles_table.php`). Either move the roles migration earlier or add the foreign key in a later migration.
2. **Duplicate `roles` table.** The legacy `create_roles_table` migration creates `roles` with a `role_name` column, while Spatie's `create_permission_tables` migration also creates `roles` with `name` and `guard_name`. The application code reads `roles.name`, so keep the Spatie-compatible table and remove or skip the legacy migration when bootstrapping fresh.
3. **Missing `tripcrews.crewlead` column.** The controllers and views read and write a `crewlead` flag, but the original `tripcrews` migration does not define it. On an existing database this column was added manually. For a fresh schema add it with:

   ```sql
   ALTER TABLE tripcrews ADD COLUMN crewlead CHAR(1) NULL AFTER isskipper;
   ```

4. **Every login needs a linked crew profile.** `LoginController` reads `crews.initials` and `crews.profile` for the authenticated user. Create a `crews` row for every `users` row, otherwise login will fail.
5. **Legacy `admins` and `developers` tables** exist as migrations but are not used by the current single `users` table authentication flow.
6. **Seeder files are placeholders.** `DatabaseSeeder`, `RoleSeeder` and `PermissionSeeder` are empty; roles and the first administrator must be created manually (see below).

If you have a database dump from the live system, importing it is the recommended way to start.

---

## Creating the first administrator

After the schema and the `roles` table exist, run `php artisan tinker` and create the roles, user and crew profile:

```php
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;

// 1. Create the three role names used by the application
$adminRole = DB::table('roles')->insertGetId([
    'name' => 'admin', 'guard_name' => 'web',
    'created_at' => now(), 'updated_at' => now(),
]);

$crewRole = DB::table('roles')->insertGetId([
    'name' => 'crewmember', 'guard_name' => 'web',
    'created_at' => now(), 'updated_at' => now(),
]);

$devRole = DB::table('roles')->insertGetId([
    'name' => 'developer', 'guard_name' => 'web',
    'created_at' => now(), 'updated_at' => now(),
]);

// 2. Create the login record
$userId = DB::table('users')->insertGetId([
    'name' => 'Admin User',
    'username' => 'admin',
    'email' => 'admin@example.com',
    'password' => Hash::make('ChangeMe123!'),
    'role_id' => $adminRole,
    'created_at' => now(), 'updated_at' => now(),
]);

// 3. Create the linked crew profile (required for login)
DB::table('crews')->insert([
    'initials' => 'ADM',
    'fullname' => 'Admin User',
    'emailaddress' => 'admin@example.com',
    'username' => 'admin',
    'user_id' => $userId,
    'suspended' => 0,
    'created_at' => now(), 'updated_at' => now(),
]);
```

Log in at `/login` with `admin` / `ChangeMe123!` and change the password from **My Account**.

---

## Running the application

### Local development

```bash
php artisan serve
```

Then open `http://127.0.0.1:8000`.

With Laragon, point a virtual host at the project's `public` directory (for example `http://tripmanager.test`).

### Production

- Point the web server document root at `public/`.
- Set `APP_ENV=production` and `APP_DEBUG=false`.
- Run `php artisan config:cache`, `php artisan route:cache` and `php artisan view:cache`.
- Ensure `storage/` and `bootstrap/cache/` are writable by the web server.
- Ensure `public/assets/profile-images`, `public/assets/activity-images` and `public/assets/documents` are writable.

---

## Scheduled tasks

The scheduler is required for automatic archiving and confirmation emails.

### Linux / macOS cron

```cron
* * * * * cd /path/to/tripmanager && php artisan schedule:run >> /dev/null 2>&1
```

### Windows Task Scheduler

Create a task that runs every minute:

```bat
php C:\path\to\tripmanager\artisan schedule:run
```

### Manual execution

```bash
php artisan update:archivetrips
php artisan auto:confirmationmail
```

> Review and update `AutoConfirmationMail` before enabling the every-minute schedule in production.

---

## Route reference

### Public

| Method | URI | Purpose |
| --- | --- | --- |
| GET | `/optimize-clear` | Clear Laravel caches |
| GET/POST | `/login`, `/logout`, `/register`, `/password/*` | Laravel UI authentication routes |

### Authenticated

| Method | URI | Controller / action | Purpose |
| --- | --- | --- | --- |
| GET | `/`, `/dashboard` | `ActivityController@dashboard` | Dashboard |
| GET | `/roles` | `ActivityController@rolespermissions` | Legacy roles debug view |
| GET | `/all-activities` | `ActivityController@index` | Activity list |
| GET | `/my-activities` | `ActivityController@myactivities` | Current user's confirmed activities |
| GET | `/all-activities-create` | Closure | Create activity form |
| POST | `/all-activites-add` | `ActivityController@add` | Store activity |
| GET | `/all-activities-edit/{id}/{status}` | `ActivityController@edit` | Edit activity form |
| ANY | `/all-activities-view/{id}/{status}` | `ActivityController@view` | View activity |
| ANY | `/all-activites-update` | `ActivityController@update` | Update activity |
| ANY | `/all-activites-delete/{id}` | `ActivityController@delete` | Delete activity |
| ANY | `/all-activities-available-unavailable/{id}` | `ActivityController@available_unavailable` | Toggle own availability |
| ANY | `/analytics` | `ActivityController@analytics_view` | Hours report |
| GET | `/contact` | Closure | Contact page |
| GET | `/crew-members` | `CrewController@index` | Crew list |
| GET | `/crew-members-create` | Closure | Create crew form |
| POST | `/crew-member-save` | `CrewController@save_crew` | Store crew member |
| GET | `/crew-members-edit/{id}` | `CrewController@edit` | Edit crew form |
| ANY | `/update-crew-account` | `CrewController@update_crew` | Update crew member |
| ANY | `/delete-crew/{id}` | `CrewController@delete_crew` | Delete crew member |
| GET | `/my-account` | `CrewController@myaccount` | Own account page |
| POST | `/update-my-account` | `CrewController@update_my_account` | Update own account |
| GET | `/settings` | Closure | Settings placeholder (view not included) |
| ANY | `/permissions` | `RoleController@view_roles` | Roles & permissions page |
| ANY | `/add-role` | `RoleController@add_role` | Create role (JSON) |
| ANY | `/activity-items` | `ActivityItemController@index` | Activity item list |
| ANY | `/activity-items-create` | `ActivityItemController@create` | Create activity item form |
| ANY | `/item-activity-add` | `ActivityItemController@store` | Store activity item |
| ANY | `/activity-items-edit/{id}` | `ActivityItemController@edit` | Edit activity item |
| ANY | `/item-activity-update` | `ActivityItemController@update` | Update activity item |
| ANY | `/activity-items-delete/{id}` | `ActivityItemController@destroy` | Delete activity item |
| ANY | `/activity-types` | `ActivityTypeController@index` | Activity type list |
| ANY | `/activity-type-add` | `ActivityTypeController@store` | Store activity type |
| ANY | `/activity-type-edit/{id}` | `ActivityTypeController@edit` | Edit activity type |
| ANY | `/activity-type-update` | `ActivityTypeController@update` | Update activity type |
| ANY | `/activity-type-delete/{id}` | `ActivityTypeController@destroy` | Delete activity type |
| ANY | `/create-document-category` | `DocumentCategoryController@index` | Category management page |
| ANY | `/create-document-add` | `DocumentCategoryController@store` | Store category |
| ANY | `/create-document-edit/{id}` | `DocumentCategoryController@edit` | Edit category |
| ANY | `/create-document-update` | `DocumentCategoryController@update` | Update category |
| ANY | `/document-category-delete/{id}` | `DocumentCategoryController@destroy` | Delete category |
| GET | `/documents` | `DocumentsController@index` | Document library |
| ANY | `/documents-save/{id}` | `DocumentsController@store` | Upload files to a category |
| ANY | `/documents-download/{name}` | `DocumentsController@download` | Download a file |
| ANY | `/documents-delete/{id}` | `DocumentsController@destroy` | Delete a file |
| ANY | `/validate-crewcode` | `ActivityController@validate_crewcode` | AJAX crew-code uniqueness |
| ANY | `/validate-email` | `ActivityController@validate_email` | AJAX email uniqueness |
| ANY | `/validate-username` | `ActivityController@validate_username` | AJAX username uniqueness |

### API

| Method | URI | Middleware | Purpose |
| --- | --- | --- | --- |
| GET | `/api/user` | `auth:sanctum` | Return the authenticated user |

---

## Database schema

| Table | Key columns | Notes |
| --- | --- | --- |
| `users` | `name`, `username`, `email`, `password`, `role_id`, `old_password` | Login accounts; `role_id` references `roles` |
| `roles` | `name`, `guard_name` | Spatie-compatible role table used by the app |
| `permissions` | `name`, `guard_name` | Spatie permissions |
| `model_has_roles` | `role_id`, `model_type`, `model_id` | Spatie pivot |
| `model_has_permissions` | `permission_id`, `model_type`, `model_id` | Spatie pivot |
| `role_has_permissions` | `permission_id`, `role_id` | Spatie pivot |
| `crews` | `initials`, `fullname`, `emailaddress`, `mobile`, `secondarynumber`, `boatpreference`, `memnumber`, `firstaid`, `faexpire`, `rya`, `cba`, `iwa`, `keyholder`, `skipper`, `optin`, `suspended`, `profile`, `user_id` | Volunteer profiles linked to users |
| `trips` | `departuredate`, `departuretime`, `duration`, `boatname`, `destination`, `crewnotes`, `crewneeded`, `cost`, `balance`, `passengers`, `archived`, `sent_notice` | Activities |
| `tripcrews` | `tripnumber`, `crewcode`, `available`, `confirmed`, `isskipper`, `crewlead`, `notes` | Crew assignment per activity |
| `activity_items` | `activityname`, `activitytype`, `activitycapacity`, `minimumcrew`, `rgbcolor`, `activitypicture` | Activity catalogue |
| `activity_types` | `type_name` | Activity categories |
| `document_categories` | `name`, `image` | Document folders |
| `documents` | `category_id`, `file_name` | Uploaded files |
| `login_history` | `user_id`, timestamps | Login audit trail |
| `password_resets`, `personal_access_tokens`, `failed_jobs` | Laravel defaults | Framework support tables |

---

## Project structure

```text
app/
├── Console/
│   ├── Commands/
│   │   ├── ArchiveTrips.php           # update:archivetrips
│   │   └── AutoConfirmationMail.php   # auto:confirmationmail
│   └── Kernel.php                     # Scheduler definitions
├── Exceptions/
├── helpers/
│   └── helpers.php                    # Legacy password migration helper
├── Http/
│   ├── Controllers/
│   │   ├── ActivityController.php
│   │   ├── ActivityItemController.php
│   │   ├── ActivityTypeController.php
│   │   ├── CrewController.php
│   │   ├── DocumentCategoryController.php
│   │   ├── DocumentsController.php
│   │   ├── RoleController.php
│   │   └── Auth/                      # Login, register, password reset
│   └── Middleware/
├── Mail/
│   └── ConfirmationMail.php
├── Models/
│   ├── User.php, Crew.php, Role.php
│   ├── Trip.php, Tripcrew.php
│   ├── ActivityItem.php, ActivityType.php
│   └── DocumentCategory.php, Documents.php
└── Providers/

database/
├── factories/
├── migrations/
└── seeders/                           # Placeholder seeders

public/
└── assets/
    ├── css/                           # Custom theme and responsive styles
    ├── js/                            # Custom scripts, jQuery, DataTables
    ├── images/                        # Logos, icons and placeholders
    ├── profile-images/                # Uploaded crew photos
    ├── activity-images/               # Uploaded activity pictures
    └── documents/                     # Uploaded documents

resources/views/
├── layouts/                           # default, app, applogin
├── includes/                          # head, header, sidebar, footer
├── pages/                             # Application screens
├── auth/                              # Login and password screens
└── emails/                            # Confirmation email template

routes/
├── web.php                            # Application routes
├── api.php                            # Sanctum route
└── console.php
```

---

## Testing

The repository includes Laravel's example test suite. Run it with:

```bash
php artisan test
# or
vendor/bin/phpunit
```

The tests do not yet cover the application features; they are a starting point for adding feature tests around activities, crew assignment and document uploads.

---

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| `SQLSTATE[HY000]: General error: 1005 ... foreign key constraint fails` during migrate | `users` references `roles` before it exists. Reorder the migrations or import an existing dump. |
| `Table 'roles' already exists` | Legacy `create_roles_table` conflicts with Spatie's migration. Keep one `roles` table. |
| `Unknown column 'crewlead'` | Add the missing `tripcrews.crewlead` column (see [Database notes](#database-notes)). |
| Login fails with “No User Found” | Check the username/password and make sure the user has a `role_id` and a linked `crews` row. |
| 419 Page Expired | Session/CSRF issue — check `SESSION_DRIVER`, `APP_KEY` and cookie settings. |
| Uploaded images or documents return 404 | Verify the `public/assets/...` directories exist, are writable, and contain the uploaded files. |
| Scheduler does nothing | Confirm the cron/Task Scheduler entry is running `php artisan schedule:run` every minute. |
| Email command sends to the wrong address | `AutoConfirmationMail` currently uses a hard-coded test recipient; update it before production use. |
| Assets missing after deploy | Run `php artisan optimize:clear` or visit `/optimize-clear`, and check file permissions. |

---

## Maintainer

<div align="center">

<img src="https://avatars.githubusercontent.com/u/6605533?v=4" width="120" alt="Zahid Ali Keerio" />

<h3>Zahid Ali Keerio</h3>

<p><strong>Senior Laravel Developer · Senior PHP Backend Engineer · SaaS &amp; eCommerce Developer</strong></p>

<p>Senior PHP / Laravel developer with 10+ years of experience building scalable SaaS platforms, REST APIs, backend systems and eCommerce integrations.</p>

<p>📍 Islamabad, Pakistan · 🌍 Available for remote &amp; international opportunities</p>

<p>
  <a href="https://github.com/zakeerio"><img src="https://img.shields.io/badge/GitHub-zakeerio-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/zakeerio/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://devnuro.pixeltechnosol.com/"><img src="https://img.shields.io/badge/Portfolio-DevNuro-00B8D9?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://pixeltechnosol.com/"><img src="https://img.shields.io/badge/Agency-Pixel%20TechnoSol-2563EB?style=flat-square&logo=googlechrome&logoColor=white" alt="Pixel TechnoSol"></a>
  <a href="https://twitter.com/zakeerio"><img src="https://img.shields.io/badge/X-@zakeerio-000000?style=flat-square&logo=x&logoColor=white" alt="X"></a>
</p>

<p><strong>Full profile, experience and more projects:</strong><br>
<a href="https://github.com/zakeerio/zakeerio/">github.com/zakeerio/zakeerio</a></p>

</div>

---

## Credits

- Built for **Chesterfield Canal Trust (CCT)**.
- Application branding: **CCT Activity Manager**, maintained by **Voteq**.
- Project maintainer and README author: **[Zahid Ali Keerio](https://github.com/zakeerio)** — see the [Maintainer](#maintainer) section.
- Framework: [Laravel](https://laravel.com).
- Packages: [Laravel UI](https://github.com/laravel/ui), [Laravel Sanctum](https://laravel.com/docs/sanctum), [Spatie Laravel Permission](https://spatie.be/docs/laravel-permission).
- Front-end: [Bootstrap](https://getbootstrap.com), [jQuery](https://jquery.com), [DataTables](https://datatables.net), [SweetAlert2](https://sweetalert2.github.io).

For access, deployment or data questions, contact the Chesterfield Canal Trust activity team or the project maintainer.
