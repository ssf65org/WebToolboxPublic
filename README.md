# WebToolboxPublic

Public information and the [privacy policy](PRIVACY.md) for WebToolbox and its
Chrome extension. This repository does not contain private deployment settings
or vault data.

## Chrome extension

WebToolbox is a companion to your own WebToolbox server. Open it on a website to
find matching Login records, preview a record, click **Fill** for supported
username/password/current one-time-code fields, or explicitly copy a field.
After a supported login submission, Login capture can offer **New item** or
**Update existing**. Saving or updating always requires your confirmation.

### Release status

Version **0.5.0** is packaged as a release candidate; Store upload, review and
publication are pending. It extends supported Login workflows to dynamic SPA
forms, permitted same-origin and cross-origin iframes, and open/closed website
Shadow DOM. Version 0.4.0 remains the published Store release until the owner
completes this update.

Version **0.4.0** is published in the Chrome Web Store, as reported by the owner
on December 13, 2026. It adds inline
Login suggestions with local username filtering, explicit Save new Login review
(including an optional empty password), saved website icons on compatible servers,
and form-based native submit capture independent of button-label language. The
owner confirmed capture on Coursera, nv.ua and another website with Russian
login-button text. On December 15, 2026, the owner confirmed the genuine Store-installed version,
all retained settings and working inline suggestions, Fill and capture, closing
the 0.4.0 release follow-up. The previous release history is retained below.

Version **0.3.6** is published in the Chrome Web Store, as confirmed by the operator
on October 16, 2026. It includes local diagnostic logs, capture field/decision
reports and JSON downloads, plus capture responsiveness and login-form fixes.
For two-step sign-in, it can
capture a visible read-only username beside the current password when no eligible
editable username is selected. Fill still skips read-only inputs. It also allows
password-only creation with an empty username on an updated server, or an explicit
password-only update that preserves the saved username. Two-step read-only
username capture/review was operator-confirmed before publication. It retains
template participation, global Login capture, unchanged-credential suppression
and confirmed Save/Update. On October 21, 2026, the operator confirmed the genuine
Store-installed 0.3.6 update, expected version/identity, retained server/capture
settings, capture/preview/Fill and diagnostic Download, plus publication of the
README/privacy updates prepared for this release. The 0.3.6 release follow-up is
closed on that operator-confirmed basis.

The existing unlisted item is
[WebToolbox in the Chrome Web Store](https://chromewebstore.google.com/detail/webtoolbox/fadbcipjnkmpjpakgfglcljakmmjohka).
Anyone with an unlisted link can install it; unlisted is not private distribution.

### Features

Added in the 0.5.0 candidate:

- Rediscover supported forms when a single-page website mounts, replaces or
  changes its login area. Route changes dismiss old suggestions and require a
  fresh interaction.
- Use suggestions, Fill, inspection and capture/review inside permitted HTTP(S)
  iframes. Matching uses the embedded site's origin; both that site and the
  containing page need existing website access. The toolbar can follow one
  unambiguous focused frame.
- Use supported native inputs inside open, closed and nested website Shadow DOM.
  Host/slot visibility and exclusion markers remain effective; separate form-less
  root areas are not combined into one Login.
- Review a completed embedded capture using its original source URL even if the
  frame disappears, while its containing document remains unchanged. Final Save
  or Update stays explicit.

Added in 0.4.0:

- On supported top-level login fields, choose an inline suggestion to fill fresh
  values. Typing filters usernames locally; passwords and OTPs are not displayed
  in the dropdown and filtering does not send keystrokes to the server.
- If no Login matches, click **Save new Login** to review the form, then separately
  confirm **Save**. This works with automatic capture off and can save an empty
  password at your choice.
- Compatible servers supply saved website icons; unavailable images use a local
  fallback. On explicit Login create/update, the server may fetch a public HTTPS
  icon and store it in the encrypted record. Browsing does not contact an icon
  service through the extension.
- **Show inline Login suggestions** and **Enable Login capture** are independent
  Settings controls, both on by default and subject to Chrome website access.
  Either enabled feature can request optional website grants when settings save.
- Form-associated native login submits can qualify in any button language after
  supported field and trusted-gesture checks. Custom non-submit and form-less
  controls retain existing recognition hints. The 0.5.0 candidate adds the
  dynamic SPA, iframe and Shadow DOM support described above.

- Match every URL field in eligible records. Each URL supports **Only match exact
  host**; otherwise base-domain/subdomain matching respects scheme, effective port
  and public-suffix boundaries.
- Enable any user-owned template for Login search on a supporting v3 server.
  Map required username/password fields and an optional TOTP field. Multiple
  enabled templates and the system Login share one matching list.
- Preview supported fields with masked passwords and an independent eye toggle.
  Clicking a field, or Enter/Space while focused, explicitly copies its value.
- Display generated one-time codes with a countdown and focused preview refresh.
  OTP setup secrets are not sent to the extension.
- Click **Fill** beside the record name. Fill never submits a website or runs
  automatically on page load. For a separate OTP page, open the extension there
  and click Fill again. Success and routine missing-value/timing outcomes are
  silent; unsupported detected field lengths and other actionable failures show
  red errors. Supported exclusions, including `data-wtb-ignore`, are respected.
- Enable global Login capture in Settings (on by default, with Chrome website
  access). Supported deliberate submissions are compared with your server before
  a badge appears. An exact saved username/password pair creates no offer.
  Automatic comparison sends a fresh nonce-bound password digest, not the raw
  password. A digest is still sensitive and requires HTTPS protection.
- Review the first captured item in the list. Its name comes from the source page
  title; its original URL excludes query/fragment tokens. Supported same-site
  redirects retain that source and the existing deadline.
- Choose **New item**, a template and an editable name, then **Save**. Or choose
  **Update existing**, explicitly select an item by name/username, then **Update**.
  Only this confirmation sends the captured raw credentials. Updates preserve
  unrelated fields, URLs, OTP settings and files. Capture never collects OTP codes.
- Use Back to return without saving, or X to discard. Interrupted write responses
  can be checked using **Check saved Login**, without another write.
- Open **Settings → Show log** for timestamped request statuses/durations and
  capture/Fill/Save decisions. Expand field reports to see which input positions
  were selected and why. The log records bounded metadata, without field values,
  website addresses or page-provided identifiers. **Download** saves a fresh JSON
  snapshot with all field reports, timestamps, timezone and extension/Chrome
  versions; nothing is uploaded automatically.

The 0.5.0 candidate supports eligible native inputs in ordinary documents,
dynamic forms, permitted HTTP(S) frames and open/closed website roots. Split OTP
boxes, custom controls without supported native inputs, opaque or inherited
non-HTTP(S) frames, signup/password-change/recovery flows and automatic website
submission remain outside the contract. Capture detects a submission, not proof
that sign-in succeeded. Review before saving.

### Requirements and setup

1. Install the available Store version using the link above. An unpacked candidate
   is supplied separately; this documentation repository is not an extension ZIP.
2. Open **Settings**, enter your server's origin, such as
   `https://vault.example.com`, and choose the global capture preference.
3. Click **Save and allow access** and approve Chrome's requested server/website
   access. Capture requests supported HTTPS websites and loopback development
   pages. Reopen the popup if the permission prompt closes it.
4. Sign in to your WebToolbox server and complete MFA in the same Chrome profile.
   Remember-me alone is insufficient. Browser integration must be enabled by the
   server administrator. No extension pairing or separate unlock is required.
5. Open the extension on a matching website for preview/copy/Fill. For capture,
   submit a supported form yourself, then open a captured offer if one appears.

A trusted HTTPS server is required; HTTP is restricted to explicit loopback
addresses for development. Use synthetic data on development fixtures. The
current website shown above matches is distinct from your configured server.
No hosted vault service or WebToolbox account is provided by the extension.

Protocol v3 is required for owned-template participation, capture and Save/Update.
An older server retains supported v2 Fill/v1 preview/copy for the built-in Login;
the extension never retries a write through an older protocol. Use the server
build implementing ADR-025-03; server and extension version numbers are separate.
Manage active server sessions through **Profile → Sessions**.

### Capture and cleanup settings

In extension Settings, uncheck **Enable Login capture** and save to stop observers
everywhere and discard pending captures. Inline suggestions have their own
**Show inline Login suggestions** switch; turning capture off does not turn them
off or prevent user-invoked Save new Login review. Existing Chrome website grants remain
approved; manage them separately in Chrome's extension site-access controls.
The configured server is excluded from observation. Incognito is not supported.

In WebToolbox **Config → Advanced → Browser extension**, supporting servers offer:

- **Clear preview on focus loss:** off by default. Closing the popup always clears
  its selected preview. Pending operations can still cancel when focus is lost.
- **Preview inactivity timeout:** 60 seconds by default, configurable from 1 to
  3600. Explicit successful data requests restart it; focus changes and automatic
  OTP refresh do not.
- **Captured Login lifetime:** 120 seconds by default, configurable from 1 to
  3600. It is an absolute deadline; review, reopening and redirects never extend
  it. Changes apply to new submissions, preserving existing deadlines.

### Privacy and support

Only non-secret settings are saved locally. Selected previews live in popup
memory. Pending captured usernames/passwords use trusted memory-only extension
session storage until expiry/discard/cleanup, never local or sync storage.
Local diagnostic metadata uses the same trusted session-storage mechanism with
separate limits: 30 minutes, 256 KiB of serialized JSON or 2,000 entries, whichever
is reached first. Clear log removes it without changing settings or captures.
Extension reload/update/disable and Chrome restart clear session storage.
Downloaded logs remain on disk until you remove them.
Confirmed credentials go only to your selected server. No advertising, telemetry,
remote executable code or browsing-history recording service is included.
Read the [privacy policy](PRIVACY.md) for capture, comparison, recovery, permissions
and diagnostic/download retention details.

Copied values use the system clipboard and can remain available to other apps or
clipboard-history tools. The extension does not read or automatically clear it.
Uninstalling the client does not delete server records/history/backups.

Use [GitHub Issues](https://github.com/ssf65org/WebToolboxPublic/issues) for
non-sensitive support. Contact your server operator about accounts, vault data
and logs. Do not post credentials, OTP setup secrets/codes, cookies, recovery
codes, private addresses, exports or unredacted screenshots/logs. For sensitive
security reports, request a private contact route before sharing details.
