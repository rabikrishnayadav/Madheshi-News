# MadheshiWordPress

Source code and development documentation for the Madheshi WordPress website.

This repository maintains the WordPress installation, including WordPress core,
installed themes, plugins, custom code, and development documentation.

## Repository Scope

### Tracked by Git

- WordPress core files.
- Installed themes.
- Installed plugins.
- Must-use plugins and custom code.
- WordPress root files.
- Development and deployment documentation.
- Other website code and configuration templates.

### Managed Separately

The following are deliberately excluded from Git:

- `wp-config.php` and environment-specific credentials.
- `.well-known/`.
- Google site verification HTML file.
- WordPress media folders under `wp-content/uploads/` whose names begin with `202`.
- Database backups and database exports.
- Cache, temporary files, and generated backups.

## Local Development

1. Clone this repository.
2. Configure your local PHP and MySQL environment.
3. Copy `wp-config-sample.php` to `wp-config.php`.
4. Configure local database credentials, `utf8mb4` character encoding, and unique authentication salts.
5. Obtain the appropriate database backup from the approved shared location.
6. Import the database into your local MySQL database.
7. Obtain the required media files using the shared links in `docs/MEDIA-CHANGES.md`.
8. Restore media while preserving the WordPress uploads directory structure.
9. Update the local WordPress site URLs.
10. Keep production-only integrations disabled in local development.

Never commit `wp-config.php`, database passwords, authentication salts, or database dumps.

## Database Management

Database backups are maintained separately from this repository.

Developers must document database changes in:

`docs/DATABASE-CHANGES.md`

Do not upload production database dumps to GitHub. Database exports may contain
user information, password hashes, and other sensitive data.

Share database backup or migration references only through approved,
access-controlled storage.

## Media Management

Uploaded media is maintained separately from Git.

Developers must document media changes in:

`docs/MEDIA-CHANGES.md`

Each media entry should include:

- Date of change.
- Contributor.
- Media name and purpose.
- WordPress destination path.
- Shared download link.
- Access permissions and status.

Preserve the existing WordPress media directory structure when transferring files.

## Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code |
| `develop` | Integration and development |
| `feature/*` | New functionality |
| `fix/*` | Bug fixes |
| `hotfix/*` | Urgent production fixes |
| `server-sync/*` | Capturing reviewed changes made directly on the server |

Create feature and fix branches from `develop`.

Use pull requests for reviewing changes before merging into shared branches.

Production deployments must use reviewed and approved code.

## Plugin and Theme Management

Plugin and theme code is maintained in this repository.

Review applicable plugin and theme licenses before committing or redistributing
their source code, including within a private team repository.

Plugin settings, custom snippets, and other settings stored in the WordPress
database are not automatically tracked by Git.

## Contribution Guidelines

1. Pull the latest changes before starting development.
2. Work on a dedicated branch.
3. Do not commit production credentials.
4. Document database changes in `docs/DATABASE-CHANGES.md`.
5. Document media changes in `docs/MEDIA-CHANGES.md`.
6. Include shared file links with appropriate access permissions.
7. Submit a pull request for code review.
8. Do not modify production directly without an approved deployment process.