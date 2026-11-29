# Why GitCoach works the way it does

A record of the design decisions behind GitCoach: what was tried, what was
kept and what was dropped, with the reason for each. It was written on
29 November 2026, at the end of the working session in which most of these
decisions were made.

Read this when someone asks "why not simply use X?". Much of it depends on
what AI products and training platforms offered on that date. Those change
quickly, so check the current state before repeating a claim, and correct
this file when something no longer holds.

Each finding is marked:

- **Tested**: tried by the maintainer, usually from an iPhone.
- **Documented**: read in the vendor's own documentation.
- **Reported**: from secondary sources; not confirmed.

## What the design is trying to achieve

Four aims, in the order that settled arguments:

1. The athlete can talk to the coach from a phone.
2. The athlete's data is plain Markdown that any agent can read.
3. A new user can get started in a few steps.
4. Nothing personal ever reaches a public place.

Aims 1 and 2 ruled out most of the simpler-looking options below.

## Where the athlete's data lives

The decision: a private copy of the repository on GitHub, made from the
public one with "Use this template", with `athlete/` tracked in it.

| Option | Finding | Why it was not chosen |
| --- | --- | --- |
| Folder on one computer, `athlete/` ignored by git | Tested. The original design. | No phone access, no backup, one machine only. |
| Whole folder in a cloud drive (OneDrive, iCloud, Dropbox, Google Drive) | Tested and published for a few hours, then withdrawn. | Works between computers. The phone app cannot open a synced folder. |
| OneDrive through Claude's Microsoft 365 connector | Documented: search and read only. | The coach could read the log but not add to it. |
| Markdown files through Claude's Google Drive connector | Tested. Creates files; its "update" changes only name, location and lock, never content. Reading returns text with added escape characters. | No in-place edit. A log would have to be rewritten whole, or split into one file per entry. |
| Google Docs through Claude's Google Docs connector | Tested from an iPhone. Appending to a document and replacing one piece of text both worked in place. | The data stops being Markdown, two connectors are needed, and only agents with such a connector can use it. |
| Dropbox connector | Documented tool list has no edit tool. Not tested. | Same weakness as Google Drive, unless creating a file can overwrite. |
| Notion connector | Not tested. It can search, create and update pages. | Pages are not files; unverified from a phone. |
| Private GitHub repository through Claude's Code tab | Tested from an iPhone: read, save and push all worked. | Chosen. |

What the private repository gives that the others do not: real Markdown
files, real edits, full history of every change, and no dependence on one
vendor's connector.

What it costs: a GitHub account, one access grant, and health data stored on
GitHub, private to the account.

## How saving works

- **The coach pushes straight to the main branch.** Tested: a cloud session
  first left its work on its own `claude/...` branch, so the next session
  would not have seen it. Asked to push to main, it did. The instructions now
  say so firmly.
- **Side branches are left behind.** Tested: a session can push its own
  branch as well as main. Documented: a cloud session is not allowed to
  delete branches. The instructions tell the coach to push to main only, and
  to delete merged `claude/...` branches when it runs on a computer. Whether
  the first rule prevents new side branches was not yet tested.
- **Considered, not built:** a small automation in every private copy that
  deletes a session branch once its content is on main, and moves main
  forward if the coach forgot. It would be the first non-Markdown file in the
  project. It is the fallback if side branches keep appearing.

## How the public repository and a private copy relate

- **Files move one way, public to private.** The coach refreshes everything
  in a private copy except `athlete/`, `CLAUDE.md` and `.gitignore`. Those two
  files differ on purpose: the public versions would stop a private copy
  loading and saving the athlete's files.
- **An earlier refresh rule listed the files to copy.** It left out
  `CONTRIBUTING.md`, the licence and the logo, which would have drifted. The
  rule became "everything except three items".
- **The coach does not edit its own instructions in a private copy.** The
  change would be lost at the next refresh. A rule for one athlete goes in
  their profile.
- **Improvements come back as suggestions, never as pushes.** The coach
  drafts the idea in general terms and hands the athlete a link that opens a
  pre-filled issue form. Tested: the link fills in the title and both text
  boxes. The athlete reads it and submits it. Full automation was rejected
  for two reasons: an improvement born from one athlete's situation can
  carry their details, and one athlete's preference is not yet a better rule
  for all.
- **The coach checks for a newer version** during an update and offers a
  refresh. Not yet seen in a real session.

## Set up from training history

The first version of "set up" interviewed the athlete about their training.
It now reads the last 12 months from the training platform, drafts the
profile and asks only about what the data cannot show.

A dry run by an agent with no knowledge of the athlete, on a fresh copy
against a real year of nearly 300 activities, changed the wording:

- **Activity lists carry no heart rate.** Easy heart rate first rested on
  four sessions. The coach now fetches detail for the ten most recent
  ordinary sessions.
- **Races are hard to recognise.** Legs of a multisport event are separate
  activities and often untagged. Legs now count as one race, and unclear
  cases are listed for the athlete to confirm.
- **Vague words were defined:** "middle half", "hard session", "break".
- **Invented examples stayed in the profile.** They are now replaced with
  "not asked yet" as soon as the file is created.
- **It takes time.** The dry run needed 10 to 15 minutes. A later run from a
  phone on a fresh copy saved its draft about 9 minutes after the copy was
  created. The coach warns the athlete before it starts.

Tested from a phone on a fresh copy: the privacy check, file creation,
reading a year of activities, the draft and the save to main. Not yet tested: the
interview that follows the draft.

## Training data sources

- **Strava through its official connector.** Documented by Strava: read
  only, and for Strava subscribers only. It is the default the instructions
  assume.
- **Garmin Connect: tried and dropped.** Garmin offers no official interface
  for personal use. A community connector worked, and returned running
  dynamics, sleep and heart-rate variability that Strava does not show. It
  was dropped the same day: its unofficial login was rate-limited and blocked
  on a home network and only succeeded from a phone hotspot, it needed extra
  software and a pinned library version, and it ran on one computer only.
- **Support for a second platform was added and removed** with it. The
  instructions assume one training platform.
- **Strength and other sessions logged in separate apps** are invisible to
  the coach, which has to ask. Open gap.

## What a user needs, and what it costs

- **A GitHub account.** Free.
- **A Strava subscription,** for the connector. Without it, sessions can be
  pasted in.
- **A paid Claude plan, Pro or higher.** Documented: the Code tab and cloud
  sessions are not on the free plan, and there is no pay-per-use route to
  them. Documented as well: the free plan does include connectors in normal
  chat, and one custom connector.
- **The first connection is made on the web.** Tested: the phone app reported
  no cloud environment until the one-time setup at claude.ai/code had been
  done in a browser.
- **A repository created later has to be added to Claude's access.** Tested:
  a new private copy did not appear in the phone app until it was added
  under the Claude app's repository access on GitHub.

## Other assistants

GitCoach is built on `AGENTS.md` and plain Markdown so that it is not tied to
one product. On the date above, only Claude offered both halves: a way to
read the training data and a way to save from a phone.

| | Claude | ChatGPT | Gemini |
| --- | --- | --- | --- |
| Official Strava connector | Documented, tested | Documented by Strava as not offered | Documented by Strava since October 2026, for personal Google accounts; reported as limited by region |
| Works on a private repository from a phone | Tested | Reported for its coding agent on paid plans; not tested | Reported: its cloud coding agent was being retired |
| Saves straight to the main branch | Tested | Reported to end in a pull request | No route found |
| Reads `AGENTS.md` | Yes | Reported | Reported for the retired agent |

Nothing in the design would have to change to support another assistant
once both halves exist there. It would need a test and a paragraph in the
README.

A second opinion needs neither half. Everything the coach knows is stored
as Markdown in the private copy, so any assistant that can read the
repository can review the plan and the log without a connection to the
training platform. The instructions have a "Reading only" mode for this,
and the README advises keeping one agent that writes. Not yet tested with
another assistant.

## Alternatives considered and not built

- **An iPhone app.** It could read Apple Health, which a watch syncs into,
  and so avoid both the Strava subscription and the Garmin problem. It would
  also mean code, App Store review, paying for the AI model, a Mac to build
  on, and responsibility for other people's health data. It would give up
  "plain Markdown that any agent can use".
- **A hosted GitCoach connector.** A small web service holding each
  athlete's files, with exactly the tools the coach needs, used from normal
  chat. It would remove GitHub from the user's view and would work on Claude's
  free plan. The maintainer would then run a service and hold health data
  for others.

Both were set aside until real users show that the GitHub steps are where
they get stuck. Nobody but the maintainer had completed the setup on the
date above.

## What kind of thing this is

GitCoach is not a program. It is an agent definition: a role, a memory
layout and a set of procedures in plain text, loaded by someone else's
harness (the product that runs the model, its tools and its sandbox).

- That is why it is portable: any harness that reads `AGENTS.md` can run it.
- It is also why every rule is a request and not a guarantee. Tested
  examples: told to save to main, a session still left a side branch; the
  privacy check before writing happens because the model was asked to do it.
- The coach cannot speak first. Only the harness starts a session, so there
  are no check-ins the athlete did not open.
- Each idea set aside above (branch automation, a connector, an app) would
  be a step from text into real machinery. Scenario tests that run on every
  change to the instructions are the most justified first step, because
  they are the only way to know whether the words are obeyed.

## How good the coach is, and what improves it

The maintainer's assessment on the date above, after one day of real use.

- **Strong:** a consistent memory, holding the athlete to their own rules,
  honest reading of data, caution around injury.
- **Unproven:** the coaching itself. One log entry and one decision existed.
  No plan had been built. There was no evidence yet that following the coach
  makes an athlete fitter or keeps them healthy.
- **Weak by construction:** it cannot see the athlete, it knows nothing of
  strength work, sleep or stress unless told, it only reacts, it may be too
  agreeable under pressure (not tested), and it makes arithmetic slips.

What improves it, in rough order of effect:

1. Telling it what it cannot see: strength, sleep, illness, symptom scores.
2. A written method for building a plan, and a real plan file.
3. Checking past decisions against outcomes. Added as "Looking back".
4. Calculating derived numbers with code. Added to "Reading the data".
5. Scenario tests where the right answer is "no".
6. Sources for the knowledge files.
7. A second pair of eyes: another assistant monthly, a human coach or
   physiotherapist now and then.

A more capable model helps mainly with block planning and reviews across
several weeks. It does not help with what the coach was never told.

## How the project describes itself

The README leads with "an AI endurance coach whose memory you own", and
four consequences: the athlete can read and correct what the coach believes,
every decision has a history, there is no lock-in, and any assistant can
check another's work.

A second opinion from another assistant was considered as the headline. It
was made the proof of the ownership message instead: it was untested, it
needs two paid assistants, and a visitor first wants to know whether the
coach is any good. It should be tested before more weight is put on it.

For reaching users, the plan on the date above was: show a real coaching
exchange and a sample athlete at the top of the README, get two or three
people through the setup before promoting it, then tell the maintainer's own
story in communities of AI-agent users and of endurance athletes, and submit
to curated lists of `AGENTS.md` projects.

## Not yet tested

- The whole of "set up" from a phone, including the interview.
- The update check and the coach drafting a suggestion by itself.
- "Bring in the latest GitCoach files" from a phone.
- Whether "push to main only" stops new side branches.
- Any assistant other than Claude, including the second opinion.
- "Looking back" and calculating with code in a real session.
- Whether the coach holds its line when the athlete pushes back.

## Improvements users are likely to want

The maintainer's judgement, not user research:

1. A written weekly plan as a real file, with sessions ticked off on update.
2. Quick logging of strength and other sessions the platform does not hold.
3. A sample athlete, so people can see a filled-in copy before sharing data.
4. Trends as pictures: weekly volume, heart rate at easy pace, an injury
   marker over time.
5. Multi-sport handled as fully as running.
6. Sources for the draft knowledge files.
7. Scenario tests for the coach, run whenever the instructions change.

## Sources

- [Strava: How do I connect Strava to an AI assistant?](https://support.strava.com/en-us/articles/15401531-how-do-i-connect-strava-to-an-ai-assistant)
- [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web.md)
- [Claude Code feature availability](https://code.claude.com/docs/en/feature-availability.md)
- [Claude pricing](https://claude.com/pricing)
- [Claude: use Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)
- [Claude: custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- [Dropbox connector for Claude](https://claude.com/connectors/dropbox)
- [OpenAI: Codex Cloud](https://developers.openai.com/codex/cloud)
- [agents.md](https://agents.md)

The "Reported" entries on ChatGPT and Gemini rest on third-party guides and
news coverage read on the same date. They are the least reliable lines in
this file.
