<p align="center">
  <img src="assets/logo.svg" alt="GitCoach logo" width="120">
</p>

# GitCoach

**An AI endurance coach whose memory you own.** GitCoach turns an AI agent
into a coach that plans your training, reviews your sessions and manages
load around injuries. Everything it knows about you is plain text in your
own private repository, and that changes what you can do with it:

- **You can read and correct what the coach believes about you.** Your
  profile, your rules and your plan are files you can open, not a hidden
  model of you inside an app.
- **Every decision has a history.** You can see when the plan changed and
  why, back to the first day.
- **You are not locked in.** Change assistants next year and your whole
  training history comes with you.
- **Any assistant can check another's work.** Ask a second AI to read the
  same files and tell you where it disagrees with your coach.

It is for runners and other endurance athletes who already use an AI
assistant. The coaching instructions and knowledge are shared and public;
everything about you stays in your private copy.

## How it works

- **Instructions.** [AGENTS.md](AGENTS.md) tells the agent how to coach: what
  to read, how to interpret data, which principles and health guardrails to
  hold. It contains nothing about any particular athlete.
- **Your private copy.** You make a private copy of this repository. Your
  profile, plan and training log are saved in its `athlete/` folder and
  nowhere else. [Your copy and this repository](#your-copy-and-this-repository)
  explains how the two relate.
- **Stored activities.** Each session the coach fetches is saved as a
  Markdown file in `athlete/activities/`, with an index of your history. Your
  data stays readable by any agent, with or without a connector, and nothing
  is fetched twice.
- **Decisions that get checked.** Every two weeks the coach looks back at
  its own decisions in your log, compares each with what happened, and says
  how many worked. A pattern seen twice becomes a line in your profile. That
  is how it gets better at coaching you in particular.
- **Numbers that are calculated.** Weekly totals, paces and trends are
  worked out with code from your stored sessions where the agent can run
  it, and labelled as estimates where it cannot.
- **Shared knowledge.** [knowledge/](knowledge/README.md) holds coaching
  topics that apply to many athletes, one per file. Most are drafts that
  still need sources.

There is no code and no build step. The agent reads the files, reads your
training data, and saves updates to your plan and log.

## Quick start

<p align="center">
  <img src="assets/start-1.svg" width="49%" alt="GitCoach: an AI endurance coach that remembers you. Three steps, no git commands.">
  <img src="assets/start-2.svg" width="49%" alt="Step 1 of 3: create your private copy from the template and set it to Private. Do not fork.">
</p>
<p align="center">
  <img src="assets/start-3.svg" width="49%" alt="Step 2 of 3: connect Claude once in a browser at claude.ai/code, with GitHub and Strava.">
  <img src="assets/start-4.svg" width="49%" alt="Step 3 of 3: in the Claude app, open the Code tab, pick your repository and say set up.">
</p>
<p align="center">
  <img src="assets/start-5.svg" width="49%" alt="Every day: say update. The coach fetches your sessions, compares them with the plan and saves a log entry.">
  <img src="assets/start-6.svg" width="49%" alt="Your data: private, plain Markdown and portable. Nothing flows back to the public project.">
</p>

### What you need

- **A GitHub account.** A free one is enough. It holds your private copy.
- **A Strava subscription**, if you want the coach to read your training
  from Strava. Strava's connector for AI agents only works with an active
  subscription. Without one you can still use GitCoach by pasting or
  exporting your sessions into the conversation, but set up and updates take
  more effort.
- **An AI agent that can work on a GitHub repository.** The steps below use
  Claude and its Code tab, which also works from the phone app. That needs a
  paid Claude plan, Pro or higher; the free plan does not include the Code
  tab. See [Claude's pricing](https://claude.com/pricing) for current plans.

### Three steps, no git commands

1. **Create your private copy.**
   [Create a copy from this template](https://github.com/chs245/GitCoach/generate)
   (or use the green **Use this template** button on the repository page),
   give it a name and set it to **Private**. Do not fork: a fork of a public
   repository is public.
2. **Connect Claude, once, in a browser.** Open
   [claude.ai/code](https://claude.ai/code) on a computer or in your phone's
   browser. Connect GitHub and allow access to your new repository only. If
   GitHub was already connected, add the new repository to Claude's access
   (see [If something does not work](#if-something-does-not-work)).
   Then connect a training data source such as Strava under Connectors, with
   read-only access. This one-time step has to happen on the web before the
   phone app can open your repository.
3. **Say "set up".** In the Claude app on any device, open the Code tab,
   pick your repository and say **set up**. The coach checks that the
   repository is private, reads your last 12 months of training and drafts
   your profile from it: weekly volume, usual week, easy pace and heart
   rate, races. You correct the draft, then it asks only about what the data
   cannot show, such as goals and injuries.

From then on, open your repository from any device and say **update**. The
coach fetches your new sessions, saves them, compares them with the plan,
asks about what the data cannot show, and saves a log entry and any plan
change.

No training platform connector? Paste or export your session data into the
conversation instead.

### If something does not work

- **Your repository does not appear in the Claude app.** Claude only sees
  the repositories you have allowed, and one created later is not added
  automatically. On GitHub, open
  [Settings → Applications](https://github.com/settings/installations), choose
  **Configure** next to Claude, add your repository under "Repository
  access" and press **Save**. Then reopen the repository list in the app.
  This is the usual cause when GitHub was already connected to Claude before
  you created your copy.
- **The app says there is no cloud environment.** Step 2 has not been done
  yet. Open [claude.ai/code](https://claude.ai/code) in a browser once and
  complete the setup there, then return to the app.
- **The coach cannot read your training.** The Strava connector needs an
  active Strava subscription, and it has to be switched on for the session.
  Without it, paste or export your sessions into the conversation.
- **The coach knows nothing about you in a new session.** Check that you
  opened your private copy and not this public repository. If you did, the
  last session may have saved its work on a side branch: ask the coach to
  "push your changes to main".
- **Set up seems stuck.** Reading a year of training takes several minutes.
  The coach says so before it starts.

## Your copy and this repository

After the quick start there are two repositories: this public one, which is
the coach, and your private copy, which is the coach plus you. Files only
ever move one way, from public to private.

| Content | This public repository | Your private copy |
| --- | --- | --- |
| `AGENTS.md`, `templates/`, `knowledge/` | The originals | Copies, refreshed when you ask |
| `README.md`, `CHANGELOG.md`, other documents, logo | The originals | Copies, refreshed when you ask |
| `athlete/`: profile, plan, log, activities | Never | The only place it exists |
| `CLAUDE.md` | One line that loads `AGENTS.md` | The same, plus your athlete files |
| `.gitignore` | Keeps `athlete/` out | Lets `athlete/` in |

### What changes where

- **Your training** is saved in your private copy: log entries, plan changes,
  profile updates and new activities. This is everyday use, and the coach
  does it for you.
- **How the coach behaves for everyone** is changed here, in the public
  repository: a better rule in `AGENTS.md`, a new knowledge file, a clearer
  template. See [Sending an improvement back](#sending-an-improvement-back).
- **How the coach behaves for you alone** belongs in your profile, for
  example under your non-negotiable rules. Do not edit `AGENTS.md`,
  `templates/` or `knowledge/` in your private copy: the next refresh
  replaces them.

### Getting a newer version

The two repositories are not linked, and nothing syncs by itself. When this
repository improves, ask your coach to "bring in the latest GitCoach files".
It replaces the coach files and the documentation in your copy with the
current public versions and saves.
[CHANGELOG.md](CHANGELOG.md) says what changed.

You do not have to remember to check. During an update the coach compares
the release log here with the one in your copy, and offers the refresh when
there is something new. It never refreshes without asking.

Three things are never touched by a refresh:

- `athlete/`, which holds everything about you.
- `CLAUDE.md` and `.gitignore`, which differ between the two repositories on
  purpose. With the public versions, your copy would stop loading your
  athlete files and would stop saving them.

### Sending an improvement back

Your private copy is never pushed to this repository, to a fork of it, or to
any public place. The coach is told to refuse. Ideas travel a different way:

1. Tell your coach "suggest this as an improvement", or accept when it
   offers. It offers when the instructions handled something badly in a way
   that is not about you.
2. The coach drafts the suggestion in general terms, with an invented
   athlete in any example and none of your details, and shows it to you.
3. It gives you a link that opens a
   [coach suggestion](https://github.com/chs245/GitCoach/issues/new?template=coach-suggestion.yml)
   on this repository with the text filled in. You read it once more and
   submit it yourself. This needs a GitHub account, which you already have.

Your tap is the privacy check: nothing reaches this public repository
without you reading it first. A maintainer then reviews the suggestion, and
an accepted change reaches every copy through the next refresh.

To change files yourself, make the change in a separate fork of this
repository that contains none of your data. See [Contributing](#contributing).

## Using it with other agents, or on a computer

Your private copy is an ordinary repository of Markdown files, so it is not
tied to one product.

- Any agent that can work on a GitHub repository can coach from it. Many
  read `AGENTS.md` automatically; see [agents.md](https://agents.md) for the
  format and the tools that support it. Each agent you connect needs its own
  access to your private repository.
- On a computer, clone your private copy and open the folder with an agent
  that reads local files.
- Claude Code reads `CLAUDE.md`, which here is a single line importing
  `AGENTS.md`. During set up the coach adds your athlete files to it.
- For a chat assistant without repository access, give it `AGENTS.md` and
  your three athlete files at the start of the conversation. It can advise,
  but it cannot save.

How to connect training data differs per tool and changes often. Follow your
agent's own documentation for connectors.

### A second opinion from another assistant

Your private copy holds your profile, plan, log and every fetched session as
Markdown. Another assistant does not need a connection to your training
platform to read those, so you can ask a second one for its view even if it
could not run the coach day to day.

- Give it access to your private copy only, and tell it its role in the
  first message, for example: "Read `AGENTS.md` and the files in `athlete/`.
  Do not change any files. Review my last four weeks against the plan and
  tell me where you disagree with the decisions in the log."
- Keep one coach that writes. Let your main coach do "update" and save, and
  use the second one to read. Two assistants editing the same log and plan
  will contradict each other and leave unmerged changes behind.
- Run "update" with your main coach first. The second assistant only sees
  what is already stored.
- A second assistant means a second company processes your health data.
  Check its privacy terms as you did for the first.

This has not been tested with any assistant other than Claude.

## Privacy

- Everything personal lives in `athlete/` in your private copy. Your health
  data is stored on GitHub, private to your account. Keep the repository
  private.
- Never push your copy, or any branch of it, to this public repository or to
  a public fork. The coach is told to refuse.
- Nothing in this repository sends your data anywhere else. Your agent,
  however, does process whatever it reads: your profile, plan, log and
  training data go to the provider of the AI model you use. Check that
  provider's privacy terms before you add health details.
- In this public repository, `athlete/` is listed in `.gitignore`, so a
  contributor's clone cannot commit personal data by accident. Set up removes
  that line only in a private copy.

## Limits

- **The first connection is on the web.** The phone app can open your
  repository only after step 2 has been done once in a browser.
- **Other agents vary.** Reading a repository is widely supported; saving
  changes back needs an agent that can commit and push. Only Claude has been
  tested.
- **One data source.** The instructions assume a single training platform.
- **Set up takes several minutes.** Reading a year of training means a few
  hundred activities. The coach tells you before it starts.
- **Not yet tested by a new user.** Reading, saving and syncing have been
  tested from a phone on an existing copy. Building the profile from history
  has been dry-run on a fresh copy on a computer. The whole of "set up" on a
  fresh copy from a phone, including the interview, has not.

## Disclaimer

GitCoach is not medical advice, and an AI agent is not a doctor or
physiotherapist. It cannot examine you and it can be wrong. See a qualified
professional for pain, injury or illness, and stop training and seek medical
help for warning signs such as chest pain, fainting, pain at rest or at
night, or a limp. You train at your own risk.

## Contributing

Contributions are welcome, especially sources for the draft knowledge files.
To contribute, fork this repository (not your private copy) and read
[CONTRIBUTING.md](CONTRIBUTING.md) first. The main rule: no personal or
health data in tracked files, issues or pull requests.

## Licence

[MIT](LICENSE).
