# Changelog

All notable changes to OrgPortal are documented here.

---

## [2.0.22] — 2026-12-28

Needed for End-User Portal 1.0.124 and newer (files in replies) and for FreeScout 1.8.255 and newer with the dark theme.

### Files in a manager's reply on End-User Portal 1.0.124

End-User Portal 1.0.124 changed the attachment id it sends from the upload form. Files added to a reply on the organization ticket page were dropped without an error, and the message was still marked as having attachments. Older portal versions keep working.

### Dark theme: company tickets are readable

Messages on the organization ticket page kept their light background with light text. They, and the company ticket cards on a phone, now follow the dark theme.

---

## [2.0.21] — 2026-12-12

### Texts with apostrophes and quotes are shown as written

Menu items of the customer portal, the notification bell, the Kanban organization filter and the API documentation link showed `&#039;` instead of an apostrophe (for example "Tickets de l&#039;entreprise" in French). Thanks to @yguerdat for the report and the fix.

The start of a message in the notification bell is now plain text: without `&nbsp;`, `&quot;` and other HTML codes, and without the styles of an email. A tag name with `<` or `&` is shown as written in the organization form.

---

## [2.0.20] — 2026-12-12

### The notification bell of the customer portal — FreeScout 1.8.255 and newer

The portal header of FreeScout 1.8.255 is light, and the white bell of OrgPortal was almost invisible on it. The bell now uses the same icon as the agents' one and the colour of the header, stands on the line of the menu, and its notification panel follows a dark theme. On older FreeScout versions the header looks as before, with FreeScout's own bell icon.

---

## [2.0.19] — 2026-12-12

### Dark theme support — starting with OrgPortal 2.0.19, for FreeScout 1.8.255 and newer

FreeScout 1.8.255 has a built-in dark theme. The OrgPortal pages that agents and administrators see now follow it: the settings tabs, the mailbox settings, the notification template editor, the organization field of the customer card, the organization block of the sidebar and the organization filter of the Kanban board. Switching Light / Dark takes effect without reloading the page.

Nothing changes in the light theme, on older FreeScout versions, or in the customer portal.

---

## [2.0.18] — 2026-11-25

### Bug Fixes — the organization field of the customer card

- **PHP 8.5: a customer without an organization could not be opened** (#8). The unit list looked up `$unitsByOrg[null]`; on a Collection that calls `array_key_exists(null, …)`, which PHP 8.5 deprecates and Laravel turns into an exception, so the whole customer page failed. The lookup is now made only when the customer has an organization. Thanks to @kwm365 for the report and the fix.
- **The search of the organization field offered deactivated organizations.** Only active organizations are found now, so a customer can no longer be put into an organization that was switched off. A customer who already is in a deactivated one still sees it as their current organization.

---

## [2.0.17] — 2026-11-12

### Bug Fixes — the «View ticket» button of the notification e-mails led nowhere

A notification template saved in Manage → Organizations → Templates is cleaned by HTMLPurifier, which percent-encodes the braces of a link's address: `href="{ticket_url}"` was stored as `href="%7Bticket_url%7D"`. The renderer replaces the literal `{ticket_url}` only, so the button of every e-mail built from such a template pointed at the placeholder itself. Every template saved in the editor was affected (since 2.0.0); the built-in default templates were not.

- **Saving**: the placeholders are put back after the purifier (`TemplateMacros::restore()`), for the body and the subject.
- **Sending**: the same restore runs on the template before the macros are replaced, so a template that is still stored in the encoded form already produces a working link.
- **Stored templates**: migration `2026_11_12_000001` restores the placeholders of the saved templates once; running it again changes nothing.
- E-mails sent before the fix keep their dead button.

---

## [2.0.16] — 2026-10-22

### Translations

- **"Ticket" is a support ticket in every language.** Danish, Norwegian, Swedish, Portuguese (both), Polish: «ticket»; Finnish: «tiketti»; Czech and Slovak: «tiket» — instead of words for a travel or entry ticket (billet, billett, biljett, lippu, bilhete, tíquete, lístek/lístok) or for a request or a case (zgłoszenie, sag, sak). The agreeing words were corrected too. Interface and notification e-mail templates; Georgian templates now say «ტიკეტი» like the Georgian interface. Templates an administrator has already saved are kept.

---

## [2.0.15] — 2026-10-22

### Bug Fixes — the notification bell

- **Marking a notification read never worked.** The route is `help/{mailbox_id}/org/notifications/{conversation_id}/read`, but `markRead()` took only one parameter, so it received the encoded mailbox id instead of the conversation id. Neither a click on a notification, nor its «×», nor opening the ticket marked anything read, and the counter only grew. Managers did not notice because the organization's ticket page marks its notifications read on the server.
- **An ordinary customer's bell led to «Access denied».** Authors get "new reply" notifications, but every item linked to the organization's ticket page, which only managers may open. An item now links to the page the customer can actually open: the organization's ticket page when he is a manager whose scope covers the ticket, otherwise his own ticket on the portal's own page. An item he can no longer open is not listed.

---

## [2.0.14] — 2026-10-21

### Bug Fixes

- **A global manager without "manages the whole organization" could deactivate a global manager** from the portal's members tab (the same gap 2.0.13 closed for the role change). Refused now (`cannot_change_global`); the deactivate button is shown only on rows one may change — not on one's own row nor on a global manager's row without the right.
- **Tickets attributed by a tag binding without a unit got no unit**, so the author's unit manager never saw them. When the binding names no unit, the ticket now gets the author's unit in that organization — on a new ticket, when the tag is attached and in the background attribution.
- **Tickets did not follow a person put into a unit later** through the API (`PUT /organizations/{id}/members/{memberId}`, `PUT /customers/{id}/organization`) or the customer form; the API did not attach the customer's earlier tickets to the organization at all. All paths now give the person's tickets in the organization his current unit, like the admin page's role/unit change.
- **Deleting a unit left its tickets pointing at it** (`conversations.org_unit_id` has no foreign key); they are cleared with the members' unit on the admin page, the portal and the API.
- **The API could give "manages the whole organization" to a member or a unit manager** (`canManageOrg: true`); only a global manager keeps it, as on the organization page.
- **Any `customer.updated` without the customer form** (another module, an API call) was read as "— None —" and deactivated the person. The customer form's handler now acts only when the form's organization field is in the request.
- **Moving a person to another organization on the customer form deleted or rewrote his old membership**; it is deactivated now, so the old organization's history keeps him.

### Improvements

- **Structural unit on the customer form** — the unit list follows the chosen organization; manager + unit is a unit manager, manager + "Entire organization" a global manager.
- **The global manager badge on the portal's members tab is a small mark before the name** (with a hint), in a slot every row keeps, so the names stay aligned; the role column says it in words.

One-off data fix on an existing install (not in code): tickets whose `org_unit_id` does not match their author's current unit in the organization — re-stamp `org_unit_id` = the member's current unit for `org_id` = the member's organization.

---

## [2.0.13] — 2026-10-21

### Bug Fixes — access rules

- **A unit manager saw the whole organization's tickets** under snapshot visibility: the company tickets list and opening/replying/changing the author/closing a ticket did not pass the manager's unit, so the query filtered on `org_id` only. They pass it now (`scopeUnitId()`); statistics already did.
- **A manager could change his own role or unit** on the portal's members tab and lock himself out (only an agent could undo it). Refused now (`cannot_change_self`), and his own row shows no form — as deactivating oneself already was.
- **A global manager without «manage the whole organization» could demote a global manager**, though he may not appoint one. Changing a global manager now needs that right (`cannot_change_global`); such rows show no form.
- **A unit change on the portal left the member's tickets in the old unit** (the admin page re-stamps `org_unit_id`, the portal did not) — under snapshot visibility a unit manager missed them. The portal re-stamps them now.
- **«— None —» on the customer form deleted the membership**; it deactivates it now, as on the organization page — the person stays in the history and can be restored. Choosing that organization again on the customer form restores the deactivated row instead of creating a second one; demoting to member there also clears «manage the whole organization».
- **Portal bell notifications went to every manager of the organization**; a unit manager gets them only for his unit (author in his unit, or the ticket stamped with it), like the e-mail subscriptions.
- **Company tickets / organization settings links were shown to a manager of a deactivated organization or on another mailbox's portal**, leading to «access denied»; the links now follow the same conditions as the pages.

Data note for existing installs: tickets of members whose unit was changed on the portal before this fix keep the old `org_unit_id` — re-stamp `org_unit_id` = the member's current unit for `org_id` = the member's organization.

---

## [2.0.12] — 2026-10-16

### Bug Fixes

- **Confirmation dialogs were skipped and forms submitted at once**: FreeScout's Content-Security-Policy (on by default, and it can no longer be turned off in recent FreeScout versions) blocks inline `onsubmit` / `onclick` / `onchange` handlers. So deleting or deactivating an organization, deleting a unit, removing or deactivating a member, resetting attribution and closing a ticket from the portal all went through without the "Are you sure?" question, and the unit filter in the portal ticket list never submitted. The views now carry `data-orgportal-confirm` / `data-orgportal-autosubmit` attributes, handled by `js/csp-handlers.js` (loaded on the agent and the portal layouts).

### Security

- **API rights for personal API keys**: newer versions of the API & Webhooks module accept personal API keys and log the key's owner in. With such a key the OrgPortal API now requires what the admin pages require — the "manage organizations" permission (or admin), and admin for deleting an organization; otherwise `403`. The install-wide API key and older API & Webhooks versions are not affected.

## [2.0.11] — 2026-07-27

### Fixes



## [2.0.8] — 2026-07-21

### Bug Fixes

- **`POST /api/organizations` reported a brand-new organization as inactive**: the organization was in fact created active (the `is_active` column defaults to `true`), but the freshly created model in memory never learned the database default, so the `201` response body always came back with `"isActive": false`. Integrations trusted the response and fired a pointless follow-up `PUT` to "fix" an organization that was never broken. The response now reflects the stored row.
- **`PUT /api/customers/{customerId}/organization` silently reset every field it wasn't given**: the endpoint was documented as a role/unit update but behaved as a full replace — omitting `role`, `unitId`, `canManageOrg` or `isActive` reset each one to its default, so a call carrying only `organizationId` demoted a manager to a regular member, cleared their unit, revoked their organization-management right, and reactivated a member who had been deliberately deactivated. It now changes only the fields present in the request body, matching `PUT /api/organizations/{id}/members/{memberId}`. Defaults still apply when the membership is being created.
- **Reactivating a membership could give a customer two active memberships at once**: the "one active membership per customer" rule was only enforced when creating a membership, not when flipping an existing dormant one back to `isActive: true`. Reactivation is now subject to the same rule and returns `409` when the customer is active elsewhere.
- **A single unrelated ticket made an organization membership impossible to delete over the API**: `DELETE /api/organizations/{id}/members/{memberId}` and `DELETE /api/customers/{customerId}/organization` counted *every* ticket the customer had ever written, regardless of which organization it belonged to — the same bug fixed in the admin UI in 2.0.5, which had never been carried over to the API. Since a deactivated membership can only be cleared through these endpoints, and an organization refuses to delete while any membership record remains, this also made test organizations with a deactivated member undeletable through the API entirely. The count is now scoped to the organization in question when Org Snapshot is enabled, exactly as in the admin UI.
- **Organization and unit names were validated against the wrong maximum length**: both the API and the admin UI accepted up to 255 characters for a column that stores 191, turning a long name into a database error instead of a clean validation message.

### New Features

- **Organization lookup by name**: `GET /api/organizations` accepts `exactName` (full match) and `name` (partial, case-insensitive contains) filters, plus `isActive`. Without these, an integration hitting `400 "An organization with this name already exists"` had no way to fetch the existing organization short of paging through the entire list. Literal `%` and `_` in a search term are matched as characters, not wildcards.
- **`POST /api/organizations` accepts `isActive` and `color`**, so an organization can be created in its final state instead of requiring a follow-up update.

### Documentation

- **Tag endpoints were entirely missing from the API reference**: `GET`/`PUT /api/organizations/{id}/tags` have always existed but appeared nowhere in the spec. They are now documented, including the full-replace semantics of `PUT` and the `503` returned when the Tags module is inactive.
- **Fields that worked but weren't documented are now listed**: `isActive` and `color` on organizations, `isActive` on customer membership.
- Documented the partial-update convention that applies to every `PUT`, the real 191-character name limit, and the `422`/`503` status codes.
- Corrected the `422` error body shape (`_embedded.errors` is an object of counters, not an array of field errors), the `409` conflict message, and the claim that `DELETE /api/organizations/{id}` is blocked by *active* members — it is blocked by any membership record, deactivated ones included.

---

## [2.0.7] — 2026-07-16

### Bug Fixes

- **A customer added to an organization from the customer-edit membership picker kept pre-existing tickets un-attributed**: this membership-assignment path only stamped `org_id` on newly created attributions going forward, unlike the organization-edit page's "add member" flow, which already back-fills existing un-attributed tickets. Both paths now re-attribute existing tickets consistently.
- **Changing a member's unit didn't move their existing tickets into the new unit**: unit-scoped manager views only match tickets by `org_unit_id`, so a member's already-attributed tickets stayed under their old unit (or no unit) after being reassigned, making them invisible to the new unit's managers. Updating a member's role/unit now syncs `org_unit_id` on all of that member's tickets in the organization.

---

## [2.0.6] — 2026-07-14

### Bug Fixes

- **Editing an organization crashed with "Call to a member function map() on array" when the Tags module was inactive**: the controller defaulted `$allTags` to a plain PHP array, but the edit view calls Collection methods (`count()`, `whereIn()`, `map()`) on it — now defaults to an empty Collection instead, and the tag-search JS widget is skipped entirely when the Tags module is off. (#4)
- **Organization attribution could silently be set to (or left on) "by tag" even with the Tags module inactive**: the system settings form only visually dimmed the tag-based options with CSS, with no server-side check — a direct form submission (or the module being disabled after the setting was already saved) could leave conversations unattributed with no error. The setting is now forced back to "by membership" both on save and on read whenever the Tags module isn't active.

---

## [2.0.5] — 2026-07-14

### Bug Fixes

- **A customer's tickets could become permanently "orphaned" from their organization**: when Org Snapshot attribution is enabled, a ticket created before its author joined any organization gets attributed with `org_id = NULL` at the time it's processed. Adding that customer to an organization afterwards only re-attributed tickets that had never been processed at all (`org_attributed_at IS NULL`) — tickets already stamped with a null organization were skipped and stayed invisible to the org's manager forever, even after membership was added. Re-attribution now matches on `org_id IS NULL` instead, so it correctly picks up these tickets whenever the customer is (re-)added to an organization.
- **Removing an organization member was blocked by tickets that didn't belong to that organization**: the "member has tickets" guard counted *every* ticket the customer had ever written, regardless of which organization (if any) it was attributed to — so a manager could not remove a member whose only tickets were personal ones predating membership, or attributed to a different organization. The count is now scoped to the organization being removed from (when Org Snapshot is enabled).
- **Organization search in the customer info panel didn't work when opened from a Kanban card modal**: the ticket view rendered inside that modal is an embedded page, not the main `customers.update` route the search's JS was hard-guarded to; separately, the request URL was built by blindly appending `?q=...`, which produced two `?` characters (and a silently-dropped `q` parameter) whenever the page's own URL already carried a query string, as it does inside the embedded view. Both are fixed — the picker now works from any page it's rendered on, including inside the Kanban modal.

### Improvements

- **Kanban organization filter is now server-side**: filtering the Kanban board by organization used to hide/show already-rendered cards client-side, which missed cards loaded via pagination or "Show Closed". It now plugs into Kanban's own native filter-param contract, so every board request (pagination, sort/group-by, "Show Closed") is filtered correctly at the query level, without modifying a single Kanban file. The filter modal also gained an inline search box and a "Clear filter" button.

---

## [2.0.4] — 2026-07-03

### Bug Fixes

- **Org badge and API showed a customer's old, deactivated organization instead of their current one**: when a customer moved from one organization to another (deactivated in the old one, added active in the new one), four places resolved their organization by taking the first `OrganizationMember` row for that customer without filtering `is_active` — silently returning whichever row had the lowest ID, i.e. the old one. Fixed in all four spots: the single-ticket badge, the conversations list badge, the Kanban card badge, and `GET /api/customers/{id}/organization`. No data migration needed — this was a query-time resolution bug, so badges self-correct immediately.
- **Admin UI could hard-delete an organization that still had members or tickets**: the API already blocked this with a `422`, but the admin "Delete organization" button had no server-side check at all — only a JS confirmation dialog. Applied the same guard to the admin controller.
- **`DELETE /api/customers/{id}/organization` wiped a customer's entire membership history**: it deleted every `OrganizationMember` row for the customer regardless of organization or active status, silently destroying historical (deactivated) memberships in other organizations — exactly what `is_active`/`deactivated_at` exist to preserve. Now scoped to the active membership only.
- **Removing a member or deleting an organization with existing tickets is now consistently blocked** across the admin UI and the API (`removeMember`, `deleteMember`, `removeCustomerOrganization`): hard delete is for correcting a mistake, not for offboarding someone with real ticket history — deactivating (`isActive: false` / the admin "fire" toggle) is the correct path and preserves ticket history. The ticket check uses the customer's actual tickets directly, so it works correctly even when Org Snapshot / attribution mode is not enabled.
- **Portal ticket view layout**: fixed drag-to-reorder in the Custom Fields and Kanban company-filter label editors, which never worked — the code checked for jQuery UI's `$.fn.sortable` (not part of this project) instead of the `sortable()`/`sortupdate` API of the html5sortable library FreeScout already loads globally.

### Internal / Hardening

- `Organization::forCustomer()` no longer falls back to a historical (deactivated) membership when no active one exists — a customer with no active org now correctly shows no badge. The three badge call sites now use this single helper instead of duplicating the lookup query, so this class of bug can't reappear in a fourth place.
- Deduplicated the company-filters and custom-fields label-editor JavaScript in `mailbox_settings.blade.php` into one shared `initLabelEditor()` helper.
- Removed a stray `structure.md` (leftover raw AI-analysis dump) and an unused Google site-verification file from the repo root.

### Documentation

- Documented the Custom Fields portal integration in the README, in all 18 languages, including listing it in the "Optional integrations" line.
- Documented the entire `/organizations/{id}/members/...` sub-resource (list, get, update, delete) in the interactive ReDoc API docs — implemented in code but previously missing from the docs entirely.
- Documented the new `422` (has-tickets) responses on member/customer removal in both ReDoc and `docs/api/README.md`, in all 18 languages.

---

## [2.0.3] — 2026-07-02

### New Features

- **Custom Fields integration on the portal ticket page**: when the [Custom Fields](https://freescout.net/module/custom-fields/) module is installed and active, admins can now pick which custom fields appear on the portal ticket page from a new panel in **Mailbox Settings → OrgPortal**. Fields support drag-to-reorder and a custom label per portal language (falling back to the saved English label, then the original field name). Enabled fields with a non-empty value render in a responsive two-column grid between the ticket subject and the thread. Fully optional — hidden automatically when the module is not installed. Documented in all 18 README languages.

### Bug Fixes

- **Drag-to-reorder was non-functional** in both the Kanban company filters panel and the new Custom Fields panel: the code checked for jQuery UI's `$.fn.sortable`, which is not part of this project. Switched to the `sortable()`/`sortupdate` API of the html5sortable library that FreeScout already loads globally via the Kanban module.
- **Portal ticket view layout**: the custom fields block now renders above the "From / Change author" row, separated by horizontal rules, for clearer visual grouping.

### Internal

- Deduplicated the company-filters and custom-fields label-editor JavaScript in `mailbox_settings.blade.php` into a single shared `initLabelEditor()` helper.

---

## [2.0.2] — 2026-07-02

### Bug Fixes

- **OrgPortal now works without EndUserPortal installed**: the module no longer crashes FreeScout on boot when EndUserPortal is absent. Previously, `deployGeorgianAssets()` attempted to copy `ka.json` into the EndUserPortal language directory unconditionally, causing a fatal PHP error that prevented FreeScout from loading entirely. The Georgian asset is now only deployed when EndUserPortal is active.
- **Removed dev-only impersonate endpoint**: the `/orgportal/admin/impersonate/{customer_id}/{mailbox_id}` route was a temporary testing helper that was never exposed in the UI. It has been removed to reduce attack surface.

### UI Improvements

- **Portal Language Switcher panel** in global settings now shows a clear notice ("EndUserPortal module is required") instead of the settings form when EndUserPortal is not installed — available in all 19 supported languages.
- **Kanban company filters** in per-mailbox settings are now hidden when EndUserPortal is not installed, since these filters configure portal display which requires EUP to function.

---

## [2.0.1] — 2026-06-26

### Bug Fixes

- **Org badge on ticket page and conversations list**: when Snapshot Visibility is enabled and a ticket has `org_id` set (attributed via tag or backfill), the organization badge now correctly resolves from `org_id` instead of the customer's membership record. This fixes missing badges for tag-attributed tickets where the customer is not a member of any organization. Falls back to membership lookup when snapshot mode is off or `org_id` is null.

---

## [2.0.0] — 2026-06-21

This release is a major expansion of OrgPortal. Nearly every subsystem was extended or rewritten. The highlights are structural units with role-scoped portal access, permanent ticket attribution (org snapshot), a full notification infrastructure, tag-based attribution, Georgian language, and dozens of improvements across the admin UI, portal, API, and localization.

### Structural Units — Department-Level Access Control

- Added structural subdivisions (units) to organizations — departments, branches, teams, regional offices
- Three role levels: `member` (own tickets only) → `unit_manager` (entire unit) → `manager` (entire organization)
- Create, rename, and delete units in the admin org edit form or directly from the portal (global managers only)
- Assign members to units with an inline unit select in the members table
- Deleting a unit automatically demotes its `unit_manager` members to `member`
- Unit managers have full portal capabilities (reply, attach, close, change author) scoped strictly to their unit
- Unit filter on the company tickets page for global managers
- Ticket access and notification delivery enforced at unit boundaries

### Org Snapshot — Permanent Ticket Attribution

- `org_id`, `org_unit_id`, and `org_attributed_at` written to `conversations` at ticket creation time
- Immutable — customer leaving an organization does not affect historical ticket attribution; reporting never breaks
- Adding a member triggers automatic backfill of that customer's existing un-attributed conversations
- **Three attribution modes** (configured in System tab):
  - `member` — attribute by membership
  - `tag` — tag first, fall back to membership
  - `tag_only` — tag only, ignore membership
- **Backfill tools** in the System tab:
  - Progress bar showing X / Y attributed (%)
  - Preflight stats: breakdown by tag / membership / unmatched before running
  - Run backfill button (up to 2000 tickets per click) with result summary
  - Auto-cron toggle — runs backfill every 5 minutes, 1000 tickets per run, overlap-safe
  - Reset attribution button (danger action, requires confirmation)
- CLI: `php artisan orgportal:backfill-attribution`
- Snapshot visibility toggle in the ticket sidebar (per-mailbox)

### Tag-Based Attribution

- Organizations can have FreeScout tags bound to them — chip widget with autocomplete search in the org edit form
- Tags column in the organizations list (✓/✗ whether any tags are bound)
- Tag sub-resource in the API: `GET/PUT /api/organizations/{id}/tags`
- `tag` and `tag_only` attribution modes use these bindings to attribute tickets by tag before falling back to membership

### Organization List Enhancements

- **Activate / deactivate organizations** — suspend a client without losing history; requires Org Snapshot to be enabled (button disabled with tooltip when it is not)
- **Status filter** — radio group: Active / Inactive / All; filters the table client-side instantly
- **Live search** — AJAX, debounced, starts at 2+ characters, no page reload; clear restores the full list
- **Tags column** — shows whether any tags are bound to the org
- **Ticket count column** — total conversations per org, clickable link to full search results
- Delete guard: delete is available only when the org has 0 members and 0 tickets
- All delete and deactivate actions require confirmation

### Real-Time Notification Bell *(requires End-User Portal)*

- Bell icon with live unread count badge in the EUP navbar; repositions automatically on mobile
- Events covered: new ticket, agent reply, customer reply — for all manager roles
- Dropdown panel with notifications grouped by date: actor name, event type, ticket #, message preview, timestamp
- Auto-mark as read when the manager opens the ticket
- Mark individual notifications read via ×; Mark all as read in panel header
- Polls every 15 seconds; bfcache-aware refresh on browser back/forward navigation

### Notification Subscriptions *(requires End-User Portal)*

- Visual subscription matrix on the Notifications tab in portal Organization Settings
- Three event types: New ticket · Agent reply · Customer reply
- Two scope levels: Entire organization (global managers) · Individual structural units
- Per-member overrides — expand any unit row to toggle individual member subscriptions inline
- Fully transitive cascade in both directions (org → unit → member; disabling a member reconciles upward)
- Members without a unit grouped in a collapsible "No unit" row
- Inactive members hidden by default; Show deactivated toggle
- Global managers manage all members; unit managers manage only their own unit

### Multilingual Notification Email Templates *(requires End-User Portal)*

- Per-locale templates — separate subject and body for each of 19 portal languages
- Switch locales with a dropdown; values swap in memory without a page reload
- Collapsible panels per event type (New ticket / Agent reply / Customer reply)
- Summernote WYSIWYG editor, initializes lazily when a panel is opened
- Load Default button — restores the built-in template for the selected locale
- Macro variable picker inserts placeholders into subject or body with one click
- 19 built-in default templates ready out of the box in all supported languages
- Fallback chain: saved locale → built-in locale → saved English → built-in English
- Notification language determined by each manager's saved portal language

### Portal Enhancements *(requires End-User Portal)*

- **Mobile card layout** for the company tickets table; switches automatically by screen width
- **Author filter** — click an author name to filter by them; banner with active author name and × to clear
- **Two independent read-status indicators per row**: bold row (manager has unread notifications) + eye icon (ticket author hasn't seen the latest agent reply)
- **Manager viewed tracking**: "viewed" note under agent replies in the admin ticket view showing manager name, role, and elapsed time; global and unit manager views tracked independently
- **Change ticket author** — reassign a ticket to another organization member from the portal
- **Filter by Kanban status** — configurable per mailbox with multilingual labels
- Closed-ticket banner informing the manager that a new reply will reopen the ticket
- Org info block in the admin ticket sidebar — org name (clickable link), unit, member role; toggle visibility per mailbox in settings
- Inactive members hidden from the subscription matrix

### Portal Organization Settings *(requires End-User Portal)*

- **Units tab** (global managers only): create, rename, delete units inline; member count per unit
- **Members tab**: all members with unit, role, and active/inactive status; inline unit and role edit for global managers; activate/deactivate per member with confirmation; "Show deactivated" toggle
- **Notifications tab**: subscription matrix described above

### Multilingual Kanban Status Filter Labels *(requires Kanban)*

- Per-mailbox, per-locale custom labels for each Kanban column; displayed in the portal filter bar and the State column of the company tickets table
- Locale switcher in per-mailbox settings to switch between languages when editing labels
- Drag to reorder filters
- Fallback chain: saved locale → saved English → original column name
- Org filter on the Kanban board now works regardless of whether badge display is enabled for that mailbox

### REST API Enhancements *(requires API and Webhooks)*

- **Units CRUD**: `GET/POST /api/organizations/{id}/units`, `PUT/DELETE /api/units/{unitId}`
- **Members sub-resource** extended: `PUT /api/organizations/{id}/members/{memberId}` — update role, unit, `canManageOrg`, and per-member `isActive` independently without touching the rest of the membership
- **Tags sub-resource**: `GET/PUT /api/organizations/{id}/tags` — list or fully replace tag bindings (returns 503 if Tags module is inactive)
- New organization fields via API: `isActive`, `color`
- `DELETE /api/organizations/{id}/members/{memberId}` — remove a member
- Interactive ReDoc documentation accessible from **Manage → API & Webhooks → OrgPortal API Docs**
- Full API reference extracted to `docs/api/README.md` with 18-language versions

### Georgian Language Support

- Added Georgian (`ka`) UI translations for all OrgPortal interface keys
- Built-in Georgian notification email templates (new ticket / agent reply / customer reply)
- Georgian assets bundled inside the module and auto-deployed on first boot — no manual file copying required
- Georgian locale registered in `Helper::$locales` for End-User Portal display
- Georgian locale name `ქართული` added to `getLocaleName` map

### System Settings Improvements

- System tab reorganized into two collapsible panels (Attribution + Portal Language Switcher) with a single Save form
- **Portal Language Switcher**: enable/disable the language switcher in the EUP navbar; choose which of the 19 locales to offer (checkbox grid); all enabled by default
- Attribution source radio hints compacted to tooltips to reduce page height
- Attribution cron scheduling toggle exposed in the UI

### Localization

- 49+ new translation keys added across all 17 supported languages — covers org deactivation, ticket attribution, status filters, unit management, notification bell, and subscription matrix
- Notification bell keys added to all 17 locales
- All multilingual README translations (`docs/README.*.md`) updated to reflect the full current feature set

### Security

- Sanitize reply body in `replyTicket()` to prevent stored XSS
- Escape LIKE wildcards in org search to prevent SQL wildcard injection
- Add `JSON_HEX_APOS` to JS data attributes containing user content to prevent JSON parse errors and XSS
- HTML sanitization on ticket thread body in portal view
- JSON encoding flags on tag list JS output
- Portal locale cookie `secure` flag aligned with `session.secure` app setting

### Bug Fixes

- Fixed live search always returning empty results — `limit()` combined with `withCount()` breaks MySQL subquery aggregation; removed
- Fixed Summernote initialization guard that silently blocked all JS on the admin org page
- Fixed `trim(null)` PHP 8 deprecation in search input handling
- Fixed `Cannot redeclare searchOrganizations()` naming conflict; AJAX endpoint renamed to `listOrganizationsJson`
- Fixed missing `hasTable` guards in notification and thread_views migrations
- Fixed XSS sanitizer, orphan cleanup on conversation delete, and bulk thread-view insert
- Fixed no-unit members missing from the notification subscription matrix
- Fixed form data persistence when switching between locales in the multilingual template editor
- Fixed Georgian language appearing in the locale fallback chain for other locales
- Fixed manager read/unread tracking and notification bell edge cases

### Migration Safety

- All new migrations include `hasTable` / `hasColumn` guards in both `up()` and `down()` methods
- `down()` methods check each column individually before dropping to survive partial upgrades
- Idempotency guards added retroactively to all previously unguarded migrations

---

## [1.0.4] — 2026-06-11

### Changed
- Cosmetic: licence corrected to MIT across all localised READMEs
- Cosmetic: author name standardised to ASTIN-UA throughout documentation

## [1.0.3] — 2026-06-11

### Changed
- Cosmetic: licence corrected to MIT across all localised READMEs
- Cosmetic: author name standardised to ASTIN-UA throughout documentation

## [1.0.2] — 2026-06-10

### Fixed
- Auto-update now installs correctly: release ZIP contains only the `OrgPortal` module folder (previously the full repository archive was used, causing the update to fail silently)
- `detailsUrl` now points directly to CHANGELOG.md

## [1.0.1] — 2026-06-10

### Added
- Automatic updates via FreeScout's built-in module update mechanism — a banner appears on **Manage → Modules** when a new version is available; click **Update now** to install

## [1.0.0] — 2026-06-01

### Added
- Organization management (CRUD) with mailbox binding (global or per-mailbox)
- Member roles: `member` and `manager`; role change directly in the members table
- Badge color selection (12 colors) per organization
- Organization badge on ticket pages and conversation list (per-mailbox toggle)
- Organization badge on Kanban cards with organization filter (per-mailbox toggle)
- Organization search filter extending standard FreeScout search
- End-User Portal manager access: Company Tickets page with subject search, Kanban status filters, reply with attachments, ticket closure, author reassignment
- Org Settings page for email notification preferences
- Email notifications for managers on new ticket creation
- REST API (requires API and Webhooks module): full CRUD for organizations, customer membership endpoints, mailbox lookup endpoints; interactive ReDoc documentation at `/orgportal/admin/api-docs`
- Permission: **Allow managing organizations** for non-admin users
- Translations: English, Ukrainian, Romanian, Georgian, German, French, Spanish, Italian, Czech, Slovak, Polish, Dutch, Norwegian, Danish, Swedish, Finnish, Portuguese (BR), Portuguese (PT), Chinese Simplified
- EUPSWLANG integration for portal language switching
