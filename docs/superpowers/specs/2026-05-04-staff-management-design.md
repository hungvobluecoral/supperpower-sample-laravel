# Staff Management Design

## Overview

This document defines the first version of Staff Management for the POS system. The feature allows admins to create, edit, delete, enable, and disable staff accounts. Staff accounts support two roles: `admin` and `cashier`.

The selected direction is to keep authentication in `users` and introduce a separate `staff` domain model linked one-to-one with each user account. This keeps auth concerns isolated while giving the POS room to grow its employee domain without overloading the base user table.

## Goals

- Admins can create, edit, and delete staff accounts.
- Each staff member has a role: `admin` or `cashier`.
- Each staff member has an email and phone number.
- Accounts can be enabled or disabled.
- Only admins can access Staff Management.

## Confirmed Scope

- Server-rendered Laravel Blade implementation.
- Hard delete when removing a staff member.
- Admin enters the initial password when creating a new staff account.
- `admin` can manage staff; `cashier` cannot access Staff Management.
- Email is required and unique.
- Phone is required and not unique.
- A logged-in admin cannot disable or delete their own account.

## Out of Scope

- SPA or API-first delivery.
- Password reset flows beyond admin-driven password changes.
- Rich HR metadata such as address, avatar, or shift assignments.
- Audit logs and staff restore flows.

## Architecture

### Domain split

Use two tables and two linked models:

- `users`: authentication identity and credentials
- `staff`: employee-facing business profile

Relationship:

- `staff.user_id` is a unique foreign key to `users.id`
- One `user` has one `staff`
- One `staff` belongs to one `user`

### Data ownership

`users` owns:

- `email`
- `password`
- framework auth fields such as `remember_token`

`staff` owns:

- `name`
- `phone`
- `role`
- `is_enabled`

This keeps login-specific concerns in `users` while business-specific employee data lives in `staff`.

## Data Model

### users

Existing table remains the source of truth for login credentials.

### staff

Recommended columns:

- `id`
- `user_id` (unique, foreign key to `users.id`, cascade on delete)
- `name`
- `phone`
- `role` (`admin` or `cashier`)
- `is_enabled` (boolean, default `true`)
- `created_at`
- `updated_at`

## Core Flows

### Create staff

1. Admin opens the create form.
2. Admin enters name, email, phone, role, password, password confirmation, and initial account status.
3. System validates the request.
4. System creates `users` and `staff` inside one database transaction.
5. System redirects back to the list with a success message.

### Update staff

1. Admin opens the edit form.
2. Admin updates profile fields and optionally changes the password.
3. System validates the request.
4. System updates `users` and `staff` inside one database transaction.
5. System redirects back with a success message.

### Delete staff

1. Admin confirms delete.
2. System rejects the action if the target is the currently authenticated admin.
3. System deletes both `staff` and `users` inside one database transaction.
4. Deletion is permanent.

### Enable or disable account

1. Admin toggles the account status from the list or edit screen.
2. System rejects the action if the target is the currently authenticated admin.
3. System updates `staff.is_enabled`.
4. Disabled staff must not be allowed to use protected parts of the POS.

## Access Control

- Only `admin` can access Staff Management routes.
- `cashier` receives a forbidden response or equivalent protected redirect when attempting to access the module directly.
- UI must also hide management actions from unauthorized users, but authorization must be enforced server-side.

## Screen Design

### Staff list

Columns:

- Name
- Email
- Phone
- Role
- Status
- Actions

Actions:

- Edit
- Delete
- Enable/Disable toggle

Behavior:

- Do not render self-delete or self-disable actions for the authenticated admin.

### Create staff form

Fields:

- Name
- Email
- Phone
- Role
- Password
- Password confirmation
- Enabled status

### Edit staff form

Fields:

- Name
- Email
- Phone
- Role
- Password (optional for reset/change)
- Password confirmation
- Enabled status

Behavior:

- Leaving password blank keeps the current password.

## Validation Rules

- `name`: required
- `email`: required, valid format, unique in `users.email`
- `phone`: required
- `role`: required, must be `admin` or `cashier`
- `password` on create: required and confirmed
- `password` on update: nullable and confirmed
- `is_enabled`: required boolean

## Business Rules

- A logged-in admin cannot delete their own account.
- A logged-in admin cannot disable their own account.
- Recommended safeguard: do not allow the last remaining admin to be downgraded to `cashier`.

The last-admin safeguard should be enforced in backend logic, not only in the UI.

## Error Handling

- Creation, update, and deletion run inside database transactions.
- Validation failures return field-level errors.
- Unauthorized access returns the framework-standard forbidden response.
- Missing staff records return not found.
- Business rule violations such as self-disable or self-delete return clear user-facing errors.

## Testing Strategy

### Feature tests

- Admin can access the staff list, create page, and edit page.
- Cashier cannot access Staff Management routes.
- Admin can create a staff member and both `users` and `staff` records are created.
- Admin can update staff profile data.
- Admin can update account status.
- Admin can permanently delete a staff member and both linked records are removed.
- Logged-in admin cannot delete their own account.
- Logged-in admin cannot disable their own account.

### Rule tests

- Duplicate email is rejected.
- Invalid role is rejected.
- Password is required on create.
- Optional password update leaves the existing password unchanged.
- If implemented, the final remaining admin cannot be downgraded.

## Implementation Notes

- Route the module under an admin-protected group.
- Use dedicated form requests for create and update validation.
- Prefer a focused controller or service/action layer so user/staff synchronization and guard rules are centralized.
- Follow existing Laravel conventions and keep auth logic in `users`, staff profile logic in `staff`.
