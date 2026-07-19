# Privacy Policy — Revenue Cloud Navigator

_Last updated: [19-07-2026]_

Revenue Cloud Navigator ("the extension") is a browser tool that helps Salesforce
admins, consultants and developers navigate Revenue Cloud configuration — context
definitions, their mappings, attributes and tags, and decision tables — from a
keyboard-driven command palette.

**The extension does not collect, store, sell, or transmit your data to us or to
any third party.** There is no backend server. Everything happens directly between
your own browser and your own Salesforce org.

## What the extension accesses

- **Your Salesforce session.** When you open the palette on a Salesforce tab, the
  extension reads your existing Salesforce session cookie (`sid`) for the org you
  are logged into. It uses this **only** to authenticate calls to that same org's
  standard REST API, on your behalf, from your browser. The session value is never
  written to disk, logged, or sent anywhere other than your own Salesforce
  instance.
- **Configuration records from your org.** To populate the palette it queries your
  org for context definitions and their versions, context mappings, context nodes,
  attributes and tags, and decision tables (names, IDs, status and refresh dates).
  This data is displayed to you in the palette and is not retained after the tab is
  closed.
- **Actions you explicitly trigger.**
  - Clicking the Active/Inactive control updates the `IsActive` field on that
    context definition version.
  - Clicking Refresh on a decision table triggers Salesforce's standard decision
    table refresh action for that table, and then reads its refresh status.
  These only happen as a direct result of your click.

## What the extension does NOT do

- It does **not** send any data to the developer or to any external server.
- It does **not** use analytics, tracking, advertising, or fingerprinting.
- It does **not** collect personal information, browsing history, or activity on
  non-Salesforce sites.
- It does **not** store your Salesforce credentials or session token.

## Permissions and why they are needed

- **`cookies`** — to read your current Salesforce session cookie so API calls can
  be authenticated against your own org. Used for no other purpose.
- **Host access to `*.lightning.force.com`, `*.my.salesforce.com` and
  `*.my.salesforce-setup.com`** — so the palette can run on Salesforce pages and
  call the Salesforce REST API on your org's domains. No other websites are
  accessed.

## Data storage

The extension keeps no server-side storage of any kind. Any lightweight
preferences are stored locally in your browser and never leave your device.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL and the
"Last updated" date will change.

## Contact

Questions about this policy: **[dk94salesforce@gmail.com]**

---

_Revenue Cloud Navigator is an independent tool and is not affiliated with,
endorsed by, or sponsored by Salesforce, Inc. "Salesforce" and "Revenue Cloud" are
trademarks of Salesforce, Inc._
