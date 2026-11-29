# Release log

Newest first. Each entry says what changed for someone using GitCoach, and
why.

## 2026-11-29: private repository, usable from a phone

Your data now lives in a private copy of this repository, as plain Markdown.
This replaces the cloud drive approach published earlier the same day.

### Changed

- **One route: a private copy on GitHub.** Create it from the template, connect
  your agent once in a browser, say "set up". Three steps, no git commands.
- **Works from the Claude phone app.** Reading, saving and syncing were
  tested from an iPhone through the app's Code tab.
- **"set up" checks that the repository is private** before it writes
  anything personal, and refuses on a public repository or fork.
- **New "Saving" rules.** After every update the coach commits and pushes
  directly to the main branch, so the next session on any device starts from
  current data. In testing, a cloud session left its work on a side branch
  until it was told to push to main; the instructions now say so firmly.
- **The two repositories are explained.** The README has a new section,
  "Your copy and this repository": what lives where, what to change where,
  how to get a newer version, and why `CLAUDE.md` and `.gitignore` are never
  replaced. The coach follows matching rules in `AGENTS.md` and no longer
  edits the coach files inside a private copy.
- **Improvements can flow back.** The coach can draft a suggestion in general
  terms and hand you a link that opens a pre-filled "Coach suggestion" issue
  on the public repository. You read it and submit it yourself; nothing
  personal is sent, and nothing is sent without you.
- **The coach checks for a newer version** during an update and offers to
  bring in the latest files. It never refreshes without asking.
- **Getting-started slides** at the top of the README's quick start.
- **"set up" builds your profile from your history.** The coach reads the
  last 12 months from your training platform and drafts weekly volume, the
  shape of your week, easy pace and heart rate, highest heart rate and
  races. You correct the draft, and it then asks only about what the data
  cannot show. A dry run on a fresh copy against a real year of training
  shaped the wording: heart rate comes from ten recent ordinary sessions,
  because activity lists do not carry it, and unclear races are listed for
  you to confirm instead of guessed. Expect the reading to take several
  minutes.
- **The reasoning is written down.** `knowledge/project-design-decisions.md`
  records what was tried, kept and dropped on the way to this design:
  storage options, connectors, set up from history, other assistants, and
  what is still untested.
- **The coach reviews its own decisions.** Every two weeks it compares each
  decision in the log with what followed, gives a verdict, changes the plan
  where the evidence says so, and promotes a pattern to the profile only
  after seeing it twice. The log template has a review format.
- **Numbers are calculated, not estimated.** Where the agent can run code,
  totals, paces and trends are computed from the stored sessions.
- **"set up" also clears the invented examples** from the copied log and
  plan, not only from the profile.
- **A second opinion from another assistant.** Because everything is stored
  as Markdown, a second assistant can read your private copy and review the
  plan and log without its own connection to your training platform. The
  README explains how to keep it read-only, and the coach has a "Reading
  only" mode.
- **Troubleshooting notes** in the README, from problems met while testing:
  a new repository that does not appear in the Claude app, a missing cloud
  environment, a refused training connector, and work left on a side branch.
- **Minimum requirements are stated** in the README: a GitHub account, a
  Strava subscription if the coach should read from Strava, and an agent
  that can work on a repository.

### Removed

- **The cloud drive approach** (whole folder in OneDrive, iCloud Drive,
  Dropbox or Google Drive) and the "A folder in a cloud drive" rules.

### Why the cloud drive approach was withdrawn

It worked on computers but not from a phone, and phone access matters. What
we found when testing connectors from Claude:

- OneDrive (Microsoft 365 connector): read only.
- Google Drive connector: creates files but cannot change the content of an
  existing one, so a log cannot be updated in place.
- Dropbox connector: no edit tool in its published tool list; not tested.
- Google Docs connector: edits in place and worked from an iPhone, but the
  data is then Google Docs, not Markdown, and only agents with such a
  connector can use it.

A private repository keeps the data as plain Markdown, gives full history,
and can be used by any agent that can work on a repository.

### If you used the cloud drive version

Create a private copy as the README describes, put your `athlete/` folder
into it, and remove `athlete/` from that copy's `.gitignore`.

## 2026-11-29: simpler setup, cloud drive for private data (withdrawn)

Withdrawn the same day; see the entry above. Kept for the record.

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
