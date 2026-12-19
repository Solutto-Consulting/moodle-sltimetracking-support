# Solutto Time Tracking for Moodle

Solutto Time Tracking records active learning time in Moodle. Learners can see
their course totals, teachers can unlock activities after a minimum study time,
and authorised staff can export course and site reports.

Choose the tracking engine for your Moodle site on the
[Moodle Marketplace Versions tab](https://marketplace.moodle.com/plugins/local_sltimetracking/versions).

| Moodle series | Stable `local_sltimetracking` release | Engine build |
| --- | --- | --- |
| 4.5.x | `1.2.2+commercial` | `2026120900` |
| 5.3.x | `1.2.3+commercial` | `2026121900` |

[Time Tracking Standard on Moodle Marketplace](https://marketplace.moodle.com/plugins/local_sltimetracking)
costs **USD 99.60** before applicable taxes. One payment covers all four
components, English and Spanish guides, and 365 days of published updates and
support for one production Moodle site. Coverage includes up to four support
enquiries. Defect reports do not count towards that limit.

## Components

| Component | Purpose | Moodle installation directory |
| --- | --- | --- |
| `local_sltimetracking` | Records authorised learning time, recognised balances, session ownership, AFK confirmation, history and privacy | `local/sltimetracking` |
| `block_sltimetracking` | Displays the learner's recognised course balance and tracking state | `blocks/sltimetracking` |
| `report_sltimetracking` | Provides authorised course and site time reports and exports | `report/sltimetracking` |
| `availability_sltimetracking` | Restricts access until recognised time reaches the configured threshold | `availability/condition/sltimetracking` |

The local plugin can run on its own. Both editions use the same optional
block, report and availability plugins at version `1.2.0` (build `2026101700`).
Each requires local build `2026101700` or later.

## Installation and upgrade

Back up the database, Moodle code and `moodledata` together. If you receive a
bundle, extract it first to find the individual plugin ZIPs. Verify the
SHA-256 checksums when supplied.

### New installation

Install the local engine first, then the block, report and availability
condition as needed. Choose one installation method.

- **Moodle interface** — Upload each component ZIP through **Site administration
  → Plugins → Install plugins** and follow the prompts.
- **File system** — Place each extracted `sltimetracking` folder at the path
  shown in the table. Paths are relative to the Moodle root in 4.5 and to
  `public/` in 5.3. For example, check that the 5.3 engine has a file at
  `public/local/sltimetracking/version.php`. Complete installation under
  **Site administration → Notifications**.

No dependency-manager or JavaScript build step is required for installation.
The native Moodle features do not require an external service subscription.

### Upgrading to Moodle 5.3

1. Test the upgrade on a copy of your site. Record course balances, session
   totals, report permissions and access conditions for comparison.
2. Put the site in maintenance mode and take a fresh backup. Keep all installed
   Time Tracking components and their data. Uninstalling a plugin can delete data.
3. Before running the Moodle upgrade, place the `1.2.3+commercial` engine and
   your installed companion plugins in the corresponding Moodle 5.3 `public/`
   directories. If you already run `1.2.1+commercial` on Moodle 5.3, update only
   the engine. Sites staying on Moodle 4.5 should keep `1.2.2+commercial`.
4. Run the upgrade under **Site administration → Notifications**. Compare the
   learner block, reports, permissions and access conditions with your records
   before reopening the site. If you need to roll back, restore the database,
   code and `moodledata` together from the same backup.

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
French (`fr`) translations are supplied separately. Install the selected Moodle
core language pack first.

Merge the supplied `es_local`, `pt_local` or `fr_local` directory into
`moodledata/lang`, preserving existing customizations and filesystem ownership.
For example, French local-plugin strings belong at
`moodledata/lang/fr_local/local_sltimetracking.php`. Purge Moodle caches after
updating language files, then select the language in site or user preferences.

Administrative CLI tools accept `--lang=en`, `--lang=es`, `--lang=pt` or
`--lang=fr` when the corresponding core language pack is installed. JSON/CSV
field names and public API contracts stay unchanged.

## Compatibility and privacy

The commercial editions support Moodle 4.5.x and 5.3.x with MySQL or MariaDB.
We tested a clean install on Moodle 5.3.0, an update from `1.2.1+commercial`
on 5.3.0 and a migration from Moodle 4.5.15 with `1.2.2+commercial` to Moodle
5.3.0 with `1.2.3+commercial`. The migration ran on PHP 8.3.35 and MariaDB
11.4.10 and preserved all 125 test sessions, 88,531 seconds of recognised
time and 24 balances. PostgreSQL and capacity for 100 concurrent users are
outside the tested scope.

The local plugin processes user/course/activity identifiers, tracking sessions,
recognised time, request/ownership controls and historical adjustment evidence.
Its Moodle Privacy API provider supports metadata, export and erasure. The
other components delegate shared tracking-data responsibilities to that provider.
Use Moodle's privacy administration procedures and review configured retention
and access permissions for your site.

## Support and source

For purchase questions, covered support or a missing installer, email
<info@soluttoconsulting.com> privately with the product name and the email
address used for the order. Keep order details out of public issues.

[Open a bug report or feature request](https://github.com/Solutto-Consulting/moodle-sltimetracking-support/issues/new/choose).
Include the component/version, Moodle/PHP/database versions, steps to reproduce,
expected and actual behavior, and sanitized diagnostics. Exclude credentials,
tokens and learner personal data from public reports. For a security
vulnerability, follow the [private reporting instructions](SECURITY.md).

The distribution includes source code under the [GNU GPL v3 or later](LICENSE).
Your GPL rights continue after commercial coverage ends. Preserve the licence
and notices when redistributing or modifying the software.

**Solutto Consulting LLC** and Gilson Rincón <gilson.rincon@soluttoconsulting.com>
develop, document and review this independent product. Moodle is a trademark
of Moodle Pty Ltd.
