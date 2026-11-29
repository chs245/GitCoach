# Release log

Newest first. Each entry says what changed for someone using GitCoach, and
why.

## 2026-11-29: simpler setup, cloud drive for private data

The goal of this release is that anyone can start in four steps without git.

### Changed

- **Private data now lives in your cloud drive.** The recommended setup is to
  download GitCoach as a ZIP and keep the whole folder in OneDrive, iCloud
  Drive, Dropbox or Google Drive. `athlete/` syncs with the rest of the
  folder, which gives backup and access from your other computers.
- **One quick start instead of two routes.** No git and no GitHub account are
  needed to use GitCoach. Git is only for contributors.
- **"set up" is simpler.** It protects `athlete/` from git, says whether the
  folder is in a cloud drive, creates the athlete files and interviews you.

### Added

- **Cloud drive rules for the coach.** It stops and asks when it finds sync
  conflict copies, and says so when files look out of date.
- **This release log.**

### Removed

- **Second platform support, built for Garmin Connect.** The "A second
  platform" section of `AGENTS.md` and the templates
  `activity-second-source.md` and `recovery.md` are gone. Garmin offers no
  official interface for personal use. The community connector we tried
  depends on an unofficial login that Garmin rate-limits and blocks, needs
  extra software and a pinned library version, and runs on one computer
  only. That is too fragile to recommend. Existing files of that kind in an
  `athlete/` folder are left alone; the coach no longer creates or updates
  them.
- **The private GitHub repository route.** Keeping `athlete/` in a private
  repository, the "Private copies" rules and the "Use this template" steps
  are gone. The route worked, but it needed a GitHub account, an app
  installation and a cloud environment, and it put health data on a code
  host. A cloud drive does the same job with tools people already use.

### If you used an earlier version

- Private repository: copy your `athlete/` folder into a GitCoach folder in
  your cloud drive, check that it is complete, then delete the private
  repository.
- Garmin connector: remove it from your agent's configuration and delete its
  saved login.

## 2026-11-29: earlier the same day

- Added the "set up" command and, briefly, a private repository route.
- Added optional second platform support and two templates. Removed again in
  the release above.
- Added training philosophy notes to `knowledge/`.
- Added stored activities: each fetched session is saved as Markdown in
  `athlete/activities/` with an index.
- First public version: `AGENTS.md`, templates, knowledge drafts, README.
