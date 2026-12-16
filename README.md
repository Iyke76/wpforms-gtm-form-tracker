# WPForms GTM Form Tracker

Confirmation-based form tracking for WPForms in Google Tag Manager.

This standalone tracker pushes dataLayer events when WPForms submissions actually succeed or fail. It is built for GTM, GA4, server-side GTM, Meta CAPI and Google Enhanced Conversions workflows where button-click tracking is too noisy.

Docs and payload examples: **[iyrexmedia.com/gtm-form-listeners](https://iyrexmedia.com/gtm-form-listeners/)**

## Why this exists

WPForms submits by AJAX on some forms and by full page reload on others, and many sites redirect to a thank-you page. Click triggers count validation errors, and thank-you triggers count refreshes. This listener handles all three WPForms outcomes and keys fields by their visible labels instead of `wpforms[fields][n]`.

## Files

| File | Use case |
| --- | --- |
| `wpforms-form-tracker.gtm.html` | GTM Custom HTML paste-ready version. Includes the `<script>` wrapper and a production config block at the top. |
| `wpforms-form-tracker.js` | Raw JavaScript for self-hosting. Its config block only applies when `window.EC_FORM_CONFIG` is not already set. Do not wrap it in another `<script>` tag when loading by URL. |
| `wpforms-gtm-container.json` | Importable GTM container: the listener, GA4 `generate_lead` / `form_failed` / `form_abandon` tags, a Google Ads conversion with Enhanced Conversions, triggers and variables in one folder. Placeholder IDs; import with **Merge**. |

## Events

```text
wpforms_form_success
wpforms_form_failed
wpforms_form_abandon
ec_form_interaction
ec_tracker_initialized
```

### Success event

`wpforms_form_success` fires on the first of these:

- jQuery `wpformsAjaxSubmitSuccess` (AJAX forms)
- `.wpforms-confirmation-container` rendering
- A non-AJAX postback confirmation page, matched to data stored at submit
- Form removed or page unload after submit (inferred, disable with `strictSuccess: true`)

### Failure event

`wpforms_form_failed` fires on `wpformsAjaxSubmitFailed` or when WPForms renders `label.wpforms-error`, `.wpforms-error-container` or `.wpforms-has-error` after the visitor has interacted with the form.

By default (`failedPayload: 'minimal'`) a failed event carries no contact data, hashes or raw field values. It keeps the form metadata, `ec_detection_method`, `ec_failed_fields` (field names only, never values) and `ec_failed_field_count`. Set `failedPayload: 'full'` for the v3.3.0 behaviour.

### Abandon event

`wpforms_form_abandon` fires when a visitor starts a form and leaves without submitting. See [Form abandonment](#form-abandonment).

### Diagnostic events

`ec_form_interaction` fires once per form after the first real input. It carries metadata only, no PII.

`ec_tracker_initialized` fires once per page load so you can confirm the script loaded before a test submission.

## Payload example

Default (`payload: 'lean'`, `piiMode: 'plain'`):

```js
{
  event: "wpforms_form_success",
  ec_name: "Jane Doe",
  ec_first_name: "Jane",
  ec_last_name: "Doe",
  ec_email: "jane@example.com",
  ec_phone: "+15551234567",
  form_name: "quote_request",
  form_cta: "Submit",
  form_platform: "wpforms",
  form_position: "top",
  form_index: 1,
  form_id: "12",
  ec_event_id: "uuid-v4",
  ec_detection_method: "confirmation_event",
  ec_submit_attempt: 1,
  ec_time_to_submit_s: 42,
  ec_fast_submit: false,
  ec_first_source: "google",
  ec_last_source: "google",
  ec_click_id: "Cj0K...",
  ec_click_id_type: "gclid"
}
```

- `event` is always the first key.
- Lean mode drops the `ec_attribution` object, `ec_first_landing`, `ec_first_referrer`, `ec_first_ts`, `ec_time_to_submit_ms` and `form_url` (GA4 already has `page_location`), plus any blank key. `ec_tracker_version` and `ec_dedupe_basis` are only sent with `debug: true`.
- `payload: 'full'` restores the v3.3.0 key set.
- `form_name` comes from a Hidden field (see Platform notes). Use it in triggers so they keep working when a form is rebuilt with a new ID.
- With `rawFields: true`, `ec_raw_fields` is added with every captured field and its `_bucket` classification. `rawFields` also accepts an allowlist of field labels, e.g. `rawFields: ['Service', 'Location']`.
- With `hashPii: true`, `ec_email_sha256` and `ec_phone_sha256` are added.
- Before each push, keys from an earlier push that the new event does not set are cleared, so one form's data never leaks into the next event in GTM's data model.

When PII consent is denied, contact keys, hashes and raw fields are removed and `ec_pii_redacted: true` is added.

## Privacy modes

| `piiMode` | Payload | Browser storage (thank-you recall) |
| --- | --- | --- |
| `'plain'` (default) | Normalised contact keys (`ec_email`, `ec_phone`, name, address) | localStorage and sessionStorage, as in v3.3.0 |
| `'hashed'` | No plain contact keys. Email and phone only as `ec_email_sha256` / `ec_phone_sha256` | sessionStorage only: no plain contact data, choice fields, allowlisted fields and the hashes |
| `'none'` | No contact keys and no hashes | sessionStorage only, no contact data |

In `'hashed'` mode the listener waits up to `hashWaitMs` (default 300 ms) for the hash before it pushes, so an instant submit still gets its hash. In `'hashed'` and `'none'` mode without an allowlist, `ec_raw_fields` keeps only select, radio and checkbox values.

Recommended for most sites:

```js
piiMode: 'hashed', payload: 'lean', failedPayload: 'minimal', rawFields: false
```

Need the v3.3.0 payload exactly? Use `payload: 'full'`, `failedPayload: 'full'`, `piiMode: 'plain'` and `trackAbandon: false`. Only the safety fixes marked * in the changelog stay.

## Form abandonment

`wpforms_form_abandon` tells you who started a form and left without submitting, which field they stopped on, how far they got and how long they spent. **It never sends what was typed**: no field values, contact keys, hashes or raw fields, in any privacy mode.

- **Started** means the first `input` or `change` that leaves a field with a value (autofill counts). Focus alone does not count. Hidden fields, the honeypot, HTML fields, redacted fields and the `form_name` field are not counted.
- **Exit signals**: `pagehide`, the tab going hidden (`abandonOnHidden`, catches mobile closes), and SPA route changes. The first one wins, and a form fires at most one abandon per page load.
- **Never fires** after a success, while a submit is still waiting for its result (AJAX response or postback), or when analytics consent is denied.
- **Stage**: `before_submit` (never submitted) or `after_error` (submitted, a validation or server error was shown, no success). A postback page that reloads with WPForms errors counts as started and as `after_error`.
- **Page breaks**: forms with Page Break fields report `ec_form_step`, the page the visitor left on.
- **Coming back**: if the abandon fired because the tab went hidden and the visitor comes back and submits, the success carries `ec_resumed: true`.

```js
{
  event: "wpforms_form_abandon",
  form_id: "12",
  form_name: "quote_request",
  form_platform: "wpforms",
  form_position: "top",
  form_index: 1,
  ec_detection_method: "pagehide",   // pagehide | visibility_hidden | spa_route
  ec_abandon_stage: "before_submit", // before_submit | after_error
  ec_abandon_field: "Phone",         // label of the last field the visitor was in
  ec_fields_completed: 2,
  ec_fields_total: 5,
  ec_form_step: 1,                   // forms with page breaks only
  ec_time_on_form_s: 47,
  ec_event_id: "uuid-v4"
}
```

`ec_abandon_field` uses the same label key as the other payloads (`(redacted)` for a redacted field name). Turn the event off with `trackAbandon: false`. Don't send abandons to Google Ads or Meta as conversions.

## Quick start in GTM

1. Open Google Tag Manager and create a **Custom HTML** tag.
2. Paste the full contents of `wpforms-form-tracker.gtm.html`.
3. Trigger it on **All Pages (Page View)**, or **Consent Initialization** if your consent setup needs the tracker early.
4. Create a **Custom Event** trigger with regex `^wpforms_form_(success|failed)$`, or event name `wpforms_form_success` for leads only. Give `wpforms_form_abandon` its own trigger and GA4 `form_abandon` tag.
5. Create Data Layer Variables for the keys you need (`form_id`, `form_name`, `ec_detection_method`, `ec_event_id`, `ec_email`, `ec_phone`, ...). Or import `wpforms-gtm-container.json` (all tags, triggers and variables in one folder) via Admin, Import Container, Merge.
6. Attach your GA4, Google Ads, Meta or server-side GTM tags to the trigger.
7. Preview, submit a real test form, confirm one `wpforms_form_success`, then publish.

Retire any old click or thank-you trigger for the same form, otherwise each lead is counted twice.

## Platform notes

- Field keys come from the visible `.wpforms-field-label` text (plus sub-labels such as First and Last), not `wpforms[fields][1]`.
- The honeypot (`.wpforms-field-hp`, `wpforms[hp]`) and HTML fields are excluded.
- `form_name`: add a **Hidden** field with the CSS class `form_name` (Advanced tab) and a value such as `quote_request`, or set `formNameField` to the field's input name, e.g. `'wpforms[fields][5]'`. Its value is pushed as `form_name` and never treated as contact data.
- Abandonment: fields are on the page (no iframe), so field-level progress works. AJAX and non-AJAX forms are both covered; on a non-AJAX form the page unload right after submit is treated as a pending submit, not an abandon.
- Storage is namespaced (`ec_wpforms_form_data`), so it can run next to other standalones, but not next to the universal tracker.

## Configuration

Edit the config block at the top of the GTM file, or define `window.EC_FORM_CONFIG` before the raw `.js` loads.

| Option | Default | What it does |
| --- | --- | --- |
| `debug` | `false` | `[EC]` console logs. Testing only |
| `piiMode` | `'plain'` | `'plain'`, `'hashed'` (email and phone only as SHA-256) or `'none'` (no contact data). See Privacy modes |
| `hashPii` | `false` | Add SHA-256 hashes of email and phone (HTTPS only). Forced on by `piiMode: 'hashed'` |
| `hashWaitMs` | `300` | In hashed mode, how long to wait for the hash before pushing |
| `rawFields` | `false` | Include `ec_raw_fields`, or pass an array of field labels as an allowlist. Keep it out of GA4 |
| `payload` | `'lean'` | `'lean'` sends only keys with a use; `'full'` = v3.3.0 key set |
| `failedPayload` | `'minimal'` | `'minimal'` = no contact data on failed events; `'full'` = v3.3.0 behaviour |
| `formNameField` | `'form_name'` | Hidden field (CSS class or input name) whose value is pushed as `form_name` |
| `trackAbandon` | `true` | Push `wpforms_form_abandon` when a started form is left unsubmitted |
| `abandonOnHidden` | `true` | Also treat the tab going hidden as an exit. `false` = only `pagehide` and SPA route changes |
| `dedupe` | `true` | Suppress a repeat success for the same form and person within 5 minutes |
| `strictSuccess` | `false` | Drop inferred successes (`pagehide`, `form_removed`) |
| `defaultCountryCode` | `"1"` | Phone fallback when the form has no country field |
| `countryCodeField` | `""` | Exact field name holding an ISO2 or dial code |
| `redactFields` | `[]` | Extra field names (strings or RegExps) to strip |
| `extraThankYouPatterns` | `[]` | Extra thank-you URL substrings |
| `queueOnDenied` | `true` | Queue events while consent is denied and replay them on grant |
| `submitWindowMs` | `15000` | How long after submit a success signal is accepted |
| `ttlMs` | `600000` | Freshness window for thank-you recall |

Password, card, SSN, IBAN and similar field names are always redacted, and so are API key, secret, access or auth token, CSRF and nonce fields.

Reproduce the v3.3.0 payload: `payload: 'full'`, `failedPayload: 'full'`, `piiMode: 'plain'`, `trackAbandon: false`.

## Consent

Auto-detected: Google Consent Mode v2, OneTrust, Cookiebot.

For anything else, define this before the tracker loads:

```html
<script>
window.EC_FORM_CONSENT_CHECK = function () {
  return { analytics: true, pii: false };
};
</script>
```

| Consent state | Behavior |
| --- | --- |
| `analytics: false` | Nothing fires and nothing is stored. Events queue and replay on grant |
| `pii: false` | Events fire without contact keys, hashes or raw fields, and with `ec_pii_redacted: true` |

If no CMP or override is found, the tracker assumes full consent. Match that to your own legal requirements.

## PII warning

`ec_name`, `ec_email`, `ec_phone`, the address keys and `ec_raw_fields` are for Enhanced Conversions, Meta CAPI and first-party CRM workflows. **Do not send them to GA4.** GA4's terms prohibit PII in event parameters. Send `form_id`, `form_name` and `ec_detection_method` to GA4 instead. If you don't need plain contact data in the browser at all, use `piiMode: 'hashed'` (Enhanced Conversions and Meta accept the hashes) or `piiMode: 'none'`.

## GA4 reporting

- Success: send `form_id`, `form_name` and `ec_detection_method`. Don't send `form_url` (GA4 has `page_location`) or `form_platform` (always `wpforms` here).
- Failed: `failure_reason` = `ec_detection_method`, `failed_fields` = `ec_failed_fields` joined with commas (Custom JavaScript variable), `failed_field_count` = `ec_failed_field_count`. Register `failure_reason` and `failed_fields` as event-scoped custom dimensions and **`failed_field_count` as a custom metric** (unit Standard).
- Abandon: a GA4 event tag `form_abandon` with `form_id`, `form_name`, `abandon_stage`, `abandon_field`, `abandon_trigger` (from `ec_detection_method`), `form_step`, `fields_completed`, `fields_total` and `time_on_form` (from `ec_time_on_form_s`). Register the first four text parameters as custom dimensions and `fields_completed`, `fields_total` and `time_on_form` as custom metrics (unit Standard; `time_on_form` can use Seconds).
- Funnel: `ec_form_interaction` (form start) to `form_abandon` / `form_submit`, broken down by `abandon_field` and `abandon_stage`. Filter out `abandon_trigger = visibility_hidden` when you compare with later successes.
- Step-by-step setup: [GA4 custom dimensions how-to](https://iyrexmedia.com/gravity-forms-gtm-tracking/#ga4-dimensions).

## Detection methods

Every success and failure event includes `ec_detection_method`.

Success:

```text
confirmation_event
confirmation_class
stored_recall
form_removed
pagehide
```

Failure:

```text
error_class
```

Abandon:

```text
pagehide
visibility_hidden
spa_route
```

## Debugging

```js
window._ecFormTrackers.wpforms.status()
```

Returns version, consent state, forms attached, the last event, the active config and per-form abandon state.

## Known limitations

- Contact fields: a text field whose label doesn't look like a name (Roof Type, Project Location) is kept out of `ec_name`. A text field with no label is still treated as part of the name, so give every field a label.
- Without jQuery, AJAX success relies on the confirmation container render.
- Cross-domain redirects cannot use same-domain recall.
- Inferred successes (`form_removed`, `pagehide`) are on by default. Set `strictSuccess: true` to drop them.
- Bot submissions that pass the platform's own validation still count as success. Use `ec_fast_submit` to filter.
- Phone normalization is best-effort.
- `ec_failed_fields` uses input names (`wpforms[fields][4]`), while the other payloads use field labels.

## Version

Current version: `3.5.1`. See `CHANGELOG.md`.

## License

MIT. See `LICENSE`.

## Author

Iyke Abel  
LinkedIn: https://www.linkedin.com/in/iykeabel/  
Email: abeliyke05@gmail.com
