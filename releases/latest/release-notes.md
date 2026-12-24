# Bulk Repository Creator v1.2.4

Release Date: 2026-12-24

## Changes
- Queue auto-cleanup: completed jobs auto-hide from the active Queue after 5 minutes while remaining permanently in History.
- Fixed retryJob() preserving createdBy so retried jobs remain visible to the owning user.
- Removed 17 orphaned/duplicate backend API routes.
- Clean production rebuild with updated Tauri v2 signed Windows installers.