# Solutto Time Tracking for Moodle

Public setup information and issue tracking for the four Time Tracking plugins.
Development, documentation and review: **Solutto Consulting LLC**.

Stable version: **1.2.0**, Moodle build **2026101700**.
License: **GNU GPL v3 or later**. See LICENSE. This is an independent Solutto
product; Moodle is a trademark of Moodle Pty Ltd.

## Components

| Component | Purpose | Moodle installation directory |
| --- | --- | --- |
| `local_sltimetracking` | Records authorised learning time, recognised balances, session ownership, AFK confirmation, history and privacy | `local/sltimetracking` |
| `block_sltimetracking` | Displays the learner's recognised course balance and tracking state | `blocks/sltimetracking` |
| `report_sltimetracking` | Provides authorised course and site time reports and exports | `report/sltimetracking` |
| `availability_sltimetracking` | Restricts access until recognised time reaches the configured threshold | `availability/condition/sltimetracking` |

The local plugin supplies the shared services. Install it first; the block,
report and availability plugins require local build 2026101700 or later.
Use all four components from the same stable release.

## Installation and upgrade

Obtain the official 1.2.0 component installers and SHA256SUMS from Solutto.
The product repositories and their GitHub releases retain their existing access
permissions; recipients receive the source code and GPL notices in each ZIP.

Back up the Moodle database, code and moodledata before upgrading. Verify the
asset hashes. If given the suite bundle, extract it first: it contains four
individual installers and optional language packs. Upload each component ZIP
through Site administration > Plugins > Install plugins. Alternatively, extract
its `sltimetracking` directory into the component's directory from the table.
Complete Moodle's administrator upgrade process, with the local plugin first.

No dependency-manager or JavaScript build step is required for installation.
The native Moodle features do not require an external service subscription.
LXP and Attendance Register are optional integrations, independently configured.

## Initial setup

As a site administrator, open the Time Tracking local-plugin settings. Review
the heartbeat interval, AFK threshold, eligible activities, excluded contexts
and the roles/capabilities permitted to access reports. Existing settings are
preserved on upgrade. The generic heartbeat defaults to 30 seconds.

Add the Time Tracking block to the appropriate course pages. The block reads
recognised balances; its polling does not earn time. Grant course-report and
site-report permissions only to the intended staff. Site-report permission is
separate from access to a learner's own history.

In an activity's Restrict access settings, add the Time Tracking availability
condition and set the required recognised-time threshold. The condition opens
when recognised time is greater than or equal to the configured value.

Time is recorded only for authorised, eligible, visible activity. One learner
has one active time producer across courses, tabs and interfaces. A lost
connection earns no catch-up time. AFK confirmation pauses tracking without
logging out, reloading an assessment or discarding answers; resuming is explicit.

Historical imports and adjustments require an explicitly reviewed migration and
reconciliation process. Back up histories and preserve the agreed historical cut.
Do not treat an attendance reading as a second time producer.

## Languages

English is the base language. Spanish (`es`), Portuguese (`pt`, Portugal) and
French (`fr`) translations are supplied separately, with 312 strings per language
across the four components. Install the selected Moodle core language pack first.

Merge the supplied `es_local`, `pt_local` or `fr_local` directory into
`moodledata/lang`, preserving existing customizations and filesystem ownership.
For example, French local-plugin strings belong at
`moodledata/lang/fr_local/local_sltimetracking.php`. Purge Moodle caches after
updating language files, then select the language in site or user preferences.

Administrative CLI tools accept `--lang=en`, `--lang=es`, `--lang=pt` or
`--lang=fr` when the corresponding core language pack is installed. JSON/CSV
field names and public API contracts stay unchanged. AMOS contribution files
are included for later submission; AMOS publication is a separate process.

## Compatibility and privacy

Minimum Moodle version: 4.1. Retained functional evidence covers the recorded
Moodle 4.1/PHP 8.1, 4.5/PHP 8.3 and 5.3/PHP 8.3 profiles. Moodle 5.0–5.2 have
static review only. Database validation covers MySQL/MariaDB; PostgreSQL is
outside the tested support scope and has not been validated for 1.2.0.
Capacity for 100 concurrent users is not certified.

The local plugin processes user/course/activity identifiers, tracking sessions,
recognised time, request/ownership controls and historical adjustment evidence.
Its Moodle Privacy API provider supports metadata, export and erasure. The
other components delegate shared tracking-data responsibilities to that provider.
Use Moodle's privacy administration procedures and review configured retention
and access permissions for your site.

## Support and source

[Open a bug report or feature request](https://github.com/Solutto-Consulting/moodle-sltimetracking-support/issues/new/choose).
Include the component/version, Moodle/PHP/database versions, steps to reproduce,
expected and actual behavior, and sanitized diagnostics. Exclude credentials,
tokens and learner personal data from public reports. For a security
vulnerability, follow SECURITY.md.

The source repositories are available to authorised recipients and reviewers:

- [Local](https://github.com/Solutto-Consulting/moodle-local-sltimetracking)
- [Block](https://github.com/Solutto-Consulting/moodle-block-sltimetracking)
- [Report](https://github.com/Solutto-Consulting/moodle-report-sltimetracking)
- [Availability](https://github.com/Solutto-Consulting/moodle-availability-sltimetracking)

Source distributions include LICENSE, NOTICE, preferred JavaScript sources,
compiled modules and build instructions. Preserve the license and notices when
redistributing or modifying the software. Installation, support and other
services may be offered separately.

The official Solutto GitHub release is separate from Moodle Marketplace
submission and approval. No Marketplace approval or listing is claimed here.
