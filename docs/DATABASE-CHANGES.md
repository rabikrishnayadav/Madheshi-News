# Database Change Register

## Purpose

WordPress database backups and database contents are maintained separately
from Git.

This document records database changes so developers can understand what was
changed, why it was changed, and how the change can be applied or verified.

## Developer Instructions

Every developer must document database changes here.

For every change, provide:

- Date of change.
- Developer name or GitHub username.
- Database change description.
- Affected tables, fields, or WordPress options.
- Migration or SQL file reference, when applicable.
- Backup reference.
- Environments where the change was applied.
- Validation and rollback information.

Never commit production database dumps, credentials, or sensitive user data.

Do not share complete production database exports through unrestricted links.
Use sanitized exports and access-controlled storage where sharing is necessary.

## Database Change History

| Date | Contributor | Change Description | Affected Tables / Options | SQL / Migration Reference | Backup Reference | Applied Environment | Status |
|---|---|---|---|---|---|---|---|
| YYYY-MM-DD | GitHub username | Description | Table / options | Add approved link | Add backup reference | Local / Staging / Production | Pending |

## Database Change Entry Template

Copy this template for each database update:

### [YYYY-MM-DD] - [Database change title]

- **Contributor:**
- **Change type:** Schema / Data / WordPress Option / Other
- **Description:**
- **Affected tables:**
- **Affected fields or options:**
- **Reason for change:**
- **SQL or migration reference:**
- **Backup reference:**
- **Application instructions:**
- **Environments:** Local / Staging / Production
- **Validation performed:**
- **Rollback instructions:**
- **Status:** Pending / Completed
- **Additional notes:**
