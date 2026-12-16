# Changelog

## 3.5.1 (2026-12-16)

- \* A text field whose label doesn't look like a name is no longer joined into `ec_name`. With the Name field in First/Last format, a field such as Roof Type was added to the name ("Jane Doe Shingle"). Name-like labels (Name, First, Last, Homeowner, Applicant, Contact Person) still count as the name. Email, phone and zip are still found by value first, and fields with no label behave exactly as before.
- `wpforms-gtm-container.json` updated to 3.5.1.

## 3.5.0 (2026-12-12)

Goes straight from 3.3.0 to 3.5.0: the v3.4.0 privacy and data-minimisation update plus form abandonment. Every change is config-controlled: `payload: 'full'` + `failedPayload: 'full'` + `piiMode: 'plain'` + `trackAbandon: false` reproduce the v3.3.0 payload apart from the fixes marked *.

Privacy and data minimisation (v3.4.0 items):

- `event` is the first key in every push.
- `piiMode`: `'plain'` (default, v3.3.0 behaviour), `'hashed'` (email and phone only as SHA-256) or `'none'` (no contact data). `'hashed'` forces `hashPii` on.
- `hashWaitMs` (default 300): in hashed mode, wait briefly for the SHA-256 so an instant submit still gets its hash.
- `rawFields` accepts an array of field labels as an allowlist. In hashed/none mode without an allowlist, `ec_raw_fields` keeps only select, radio and checkbox values.
- `formNameField` (default `'form_name'`): a WPForms Hidden field (CSS class `form_name`, or its input name such as `'wpforms[fields][5]'`) pushed as `form_name` and never classified as contact data.
- `failedPayload: 'minimal'` (default): `wpforms_form_failed` carries no contact data, hashes or raw fields; it keeps `ec_failed_fields` (names only) and `ec_failed_field_count`.
- `payload: 'lean'` (default): no `ec_attribution` object, `ec_first_landing`, `ec_first_referrer`, `ec_first_ts`, `ec_time_to_submit_ms` or `form_url`; `ec_tracker_version` and `ec_dedupe_basis` only with `debug: true`; blank keys removed. `'full'` restores the v3.3.0 key set.
- Stale-key reset: keys from an earlier push that the next push does not set are cleared first, so one form's data never leaks into another event.
- In hashed/none mode the thank-you recall copy holds no plain contact data and lives in sessionStorage only (localStorage copy removed).
- Heartbeat adds `ec_pii_mode` and `ec_abandon`; `status().config` lists the new keys.
- \* `api_key`, `secret`, access/auth token, CSRF and nonce fields are always stripped. v3.3.0 could push an `api_key` field's value as `ec_name` on a form with no name field.
- \* With PII consent denied, the name and address keys are stripped too (v3.3.0 stripped only name, email and phone).

Form abandonment:

- New event `wpforms_form_abandon`: a started form left unsubmitted (`pagehide`, tab hidden, SPA route change). Carries the stage (`before_submit` / `after_error`), the label of the last field, fields completed and total, time on form and, for forms with page breaks, `ec_form_step`. Never carries what was typed.
- `trackAbandon` (default `true`) and `abandonOnHidden` (default `true`).
- A success after a tab-switch abandon carries `ec_resumed: true`.
- A non-AJAX postback page that reloads with WPForms errors counts as a started form (`after_error`).

Fixes found in the Step 0 audit (WPForms Lite 2.0.5.3):

- \* K1: a success never borrows another form's stored data. If a form's own fields are empty at success, only that form's stored record is used; otherwise the push carries the form's own ID, index and position. A postback confirmation page (`#wpforms-confirmation-N`) only recalls the form it confirms, and a thank-you page only recalls a form that was actually submitted (v3.3.0 also fired for a form that was only typed into).
- \* K2: lean mode always drops `form_url`.
- K3 (form reset before the success signal) does not apply: WPForms triggers `wpformsAjaxSubmitSuccess` before it replaces the form or redirects, never resets the form, and unchecked radios and checkboxes were already ignored.

## 3.3.0 (2026-10-28)

First public standalone WPForms release, cut from the universal tracker v3.3.0. The shared core and the WPForms handler match the universal build.

- `wpforms_form_success` and `wpforms_form_failed` events, plus `ec_form_interaction` and `ec_tracker_initialized`
- `ec_event_id` and `ec_detection_method` on every event
- Consent gate (Consent Mode v2, OneTrust, Cookiebot, `EC_FORM_CONSENT_CHECK`) with queue and replay
- PII redaction, optional SHA-256 hashing, always-redacted sensitive field names
- 5-minute dedupe ledger
- First and last touch attribution with click IDs
- E.164 phone normalization with `defaultCountryCode` and `countryCodeField`
- `strictSuccess` option, failure diagnostics, SPA route handling
- GTM paste-ready file with production defaults (`debug: false`, `rawFields: false`) and a raw `.js` whose defaults never override a site's own config
