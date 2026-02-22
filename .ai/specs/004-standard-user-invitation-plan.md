# Standard User Invitation Plan

## Summary

We will extend the existing `invitations` API to support two invitation targets:

- `developer` (team/admin portal invite, existing behavior)
- `user` (standard/end-user invite, new behavior)

This will be done with a **single endpoint family + invitation type flag** (not separate endpoint families).

Developer invites must be explicit. Standard user invites are the default.

## Locked Decisions

1. API shape: single `invitations` endpoint family with `invitation_type`.
2. `invitation_type` defaults to `user`; `developer` must be explicit.
3. Standard user invites are **existing-user flow**:
   - create invite with `user_id`
   - backend derives recipient email from `User.email`
4. Standard users remain **non-authenticated** in this scope (no password/login model for `User`).
5. Standard user acceptance UX: **one-click accept**, no form.
6. Accept UI stays on one route (`/accept-invite`) and branches by token metadata.
7. Add public token preview endpoint for accept page branching.
8. `GET /invitations` supports filtering by type (`invitation_type` query param).
9. If `invitation_type` is omitted on list/create, default is `user`.
10. Add `invitation_type` and `user_id` to invitation read payload.
11. Migration backfill: existing invitation rows become `developer`.

## Notes On Superseded Intermediate Ideas

During planning, alternatives were discussed (create-new-user-on-accept, conflict on existing email, password form for standard users). Final agreed direction is existing-user + one-click + non-auth standard user.

## Backend Plan

### 1) Data model and migration

Update invitation storage to support dual target types:

- Add `invitation_type` enum/string column to `invitation` table.
  - values: `user`, `developer`
  - default: `user`
- Add nullable `user_id` FK to `user.id`.
  - required when `invitation_type=user`
  - null for `developer` invitations
- Backfill existing rows with `invitation_type='developer'`.
- Add index for type-based listing/filtering.

### 2) Schema updates (`backend/app/schemas/invitation.py`)

- Add `InvitationType` enum.
- Update create schema:
  - `invitation_type?: InvitationType` (default `user`)
  - `user_id?: UUID` (required for `user` invites)
  - `email?: EmailStr` (required for `developer` invites)
- Update read schema:
  - include `invitation_type`
  - include `user_id`
- Add token preview response schema (public metadata endpoint).
- Add unified accept response schema envelope:
  - `invitation_type`
  - `status`
  - `developer?: DeveloperRead`
  - `user?: UserRead`

### 3) Model/repository updates

- `backend/app/models/invitation.py`
  - add `invitation_type`
  - add `user_id` + relationship to `User`
- `backend/app/repositories/invitation_repository.py`
  - allow filtering by `invitation_type`
  - add validation helpers for type-specific creation
  - add accept methods for:
    - developer path (existing)
    - user path (mark accepted without creating developer)

### 4) Service updates (`backend/app/services/invitation_service.py`)

- `create_invitation(...)`
  - branch by `invitation_type`
  - `developer`:
    - existing behavior (email-based team invite)
  - `user`:
    - require `user_id`
    - load user with `user_service.get(..., raise_404=True)`
    - require `user.email` exists
    - use `user.email` as recipient
    - generate token + email invite
- `get_active_invitations(...)`
  - support optional type filter
- `accept_invitation(...)`
  - load by token, validate status/expiry
  - branch:
    - `developer`: existing create-developer behavior
    - `user`: mark invitation accepted and return linked user
- add `preview_invitation_by_token(...)` for public metadata lookup.

### 5) Route updates (`backend/app/api/routes/v1/invitations.py`)

- `POST /invitations`
  - accept type-aware create payload
- `GET /invitations`
  - add `invitation_type` query param filter (optional, defaults to `user`)
- `POST /invitations/accept`
  - return unified envelope response
- Add public preview endpoint (example):
  - `GET /invitations/preview?token=...`
  - returns metadata needed for UI branching
- keep revoke/resend routes; they act by invitation id regardless of type.

### 6) Email delivery updates

- keep existing invitation email mechanism, but template/copy should branch by `invitation_type`:
  - developer: “join team”
  - user: “connect your wearable / onboarding”
- keep Celery task idempotency semantics and status transitions.

## Frontend Plan

### 1) API types/services/hooks

- Update invitation types in `frontend/src/lib/api/types.ts`
  - add `invitation_type`
  - add `user_id`
  - add preview response type
  - add unified accept response type
- Update invitations service/hook:
  - create payload supports dual type
  - list supports `invitation_type` filter
  - preview API helper

### 2) Team invite UI (`settings/team-tab.tsx`)

- Always send `invitation_type: 'developer'` explicitly on create.
- List only developer invites (`invitation_type=developer`).
- Existing resend/revoke flows remain.

### 3) User detail “Send Invitation Link” (`users/$userId.tsx`)

- Use invitation create with:
  - `invitation_type: 'user'`
  - `user_id: <current user id>`
- Do not send raw email from client for user invites.

### 4) Accept invite page (`accept-invite.tsx`)

- On load with token:
  - call preview endpoint
  - branch UI by `invitation_type`
- `developer` invite: keep existing form flow.
- `user` invite: show one-click accept flow (no password/name form).
- On success:
  - if developer: current success/redirect behavior
  - if user: success state then navigate to agreed onboarding destination (see Open Item).

## Tests

### Backend

Add/extend tests for:

1. Create developer invite requires explicit `invitation_type='developer'` + email.
2. Create user invite requires `user_id`, loads email from user, errors if user has no email.
3. Default type on create/list is `user`.
4. Listing filter returns only requested type.
5. Accept developer invite still creates `Developer`.
6. Accept user invite does not create `Developer`; marks invitation accepted and returns `User`.
7. Preview endpoint returns type/status/expiry and rejects invalid/expired tokens.
8. Migration backfill sets existing rows to `developer`.

### Frontend

1. Team tab sends/reads developer invites only.
2. User detail sends `user` invite with `user_id`.
3. Accept page renders developer form vs user one-click based on preview.
4. User invite acceptance path does not require password fields.

## Open Item (Not Yet Confirmed)

Post-accept destination for standard-user invites needs final confirmation:

- Recommended: redirect to `/users/{user_id}/pair`
- Alternative: show success-only state without redirect

This is the only pending behavior choice before implementation.
