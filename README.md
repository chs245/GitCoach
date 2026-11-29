<p align="center">
  <img src="assets/logo.svg" alt="GitCoach logo" width="120">
</p>

# GitCoach

GitCoach is a set of plain Markdown files that turn any AI agent into an
endurance coach for one athlete. It is for runners and other endurance
athletes who already use an AI agent and want it to plan training, review
sessions and manage load around injuries with a consistent memory. The
coaching instructions and knowledge are shared and public; everything about
you stays private, either on your own machine or in a private repository
that only you can read.

## How it works

- **Instructions.** [AGENTS.md](AGENTS.md) tells the agent how to coach: what
  to read, how to interpret data, which principles and health guardrails to
  hold. It contains nothing about any particular athlete.
- **Private athlete folder.** `athlete/` holds your profile, your current
  plan and your training log. In this public repository it is listed in
  `.gitignore` and is never committed. In a private copy of your own you can
  choose to track it.
- **Stored activities.** Each session the coach fetches is saved as a
  Markdown file in `athlete/activities/`, with an index of your history. Your
  data stays readable by any agent, with or without a connector, and nothing
  is fetched twice.
- **Shared knowledge.** [knowledge/](knowledge/README.md) holds coaching
  topics that apply to many athletes, one per file. Most are drafts that
  still need sources.

There is no code and no build step. The agent reads the files, reads your
training data, and proposes updates to your plan and log.

## Quick start

Pick one of two routes. You can start with the first and move to the second
later.

| | Route A: any device | Route B: one machine |
| --- | --- | --- |
| Where your data lives | A private repository of your own | A folder on your computer |
| Talk to the coach from | Phone, browser or any computer | That computer only |
| Needs | A GitHub account and an agent that can open a repository in the cloud | An agent that can read local files |
| Your health data leaves your machine | Yes, to your private repository | No |

### Route A: any device

No git commands and no computer needed.

1. Create your private copy. On this repository's GitHub page choose
   **Use this template**, then **Create a new repository**, and set it to
   **Private**. Do not fork: a fork of a public repository is public.
2. Give your agent access to that repository. With Claude, open
   [claude.ai/code](https://claude.ai/code), connect GitHub and allow access
   to the new repository only.
3. Connect a training data source to your agent account, with read-only
   access. Strava is the default the instructions assume.
4. Open the repository with your agent and say **set up**. The coach checks
   that the repository is private, asks whether your data may be stored in
   it, creates your athlete files and interviews you to fill in your profile.

From then on, open the same repository from any device and say **update**.

### Route B: one machine

1. Clone the repository, or fork it first if you want to contribute.

   ```
   git clone https://github.com/chs245/GitCoach.git
   ```

2. Connect a training data source to your agent, with read-only access.
3. Open the folder with your agent and say **set up**. The coach creates
   `athlete/` from the templates, keeps it out of git and interviews you to
   fill in your profile.

   Prefer to do it by hand? Copy `templates/profile.md`, `templates/plan.md`
   and `templates/log.md` into a new `athlete/` folder and replace the
   invented examples with your own details.

From then on, open the folder and say **update**.

### What "update" does

The coach fetches your new sessions, saves them to `athlete/activities/`,
compares them with the plan, asks about what the data cannot show, and
proposes a log entry and any plan change. No connector? Paste or export your
session data into the conversation instead.

## Using it with different agents

GitCoach relies on one convention: the agent reads `AGENTS.md` from the
repository root.

- Many agents read `AGENTS.md` automatically. See [agents.md](https://agents.md)
  for the format and the list of tools that support it.
- Claude Code reads `CLAUDE.md`, which here is a single line importing
  `AGENTS.md`. To load your athlete files automatically as well, import them
  too: in `CLAUDE.md` itself in a private copy (the coach does this during
  set up), or in a gitignored `CLAUDE.local.md` on Route B. See the
  [Claude Code memory documentation](https://code.claude.com/docs/en/memory).
- For any other agent, including chat assistants without file access, give
  it `AGENTS.md` and your three athlete files at the start of the
  conversation.

How to connect training data differs per tool and changes often. Follow your
agent's own documentation for connectors.

## Privacy

- Everything personal lives in `athlete/`.
- On Route B it is gitignored, and so is `CLAUDE.local.md`. Neither should
  ever appear in `git status`.
- On Route A it is tracked in your private repository. Your health data then
  sits on your git host, private to your account but no longer only on your
  machine. Keep that repository private, and never push it, or any branch of
  it, to this public repository or to a public fork.
- Nothing in this repository sends your data anywhere. Your agent, however,
  does process whatever it reads: your profile, plan, log and training data
  go to the provider of the AI model you use. Check that provider's privacy
  terms before you add health details.
- Keep personal notes inside `athlete/`. A file saved elsewhere in the
  repository is not protected by `.gitignore`.
- If you fork this repository and push, run `git status` first and confirm
  that nothing under `athlete/` is listed.

## Limits of each route

**Route B, one machine.**

- Your profile, plan, log and stored activities exist only in the folder
  where you created them. A fresh clone, a second computer or a cloud session
  gets the instructions and nothing about you.
- There is no sync and no backup. If the folder is lost, so is your coaching
  history.
- Reaching that machine's session remotely, for example from your phone,
  works without any change, but only while the machine is switched on.

**Route A, any device.**

- Each session works on its own copy. The coach commits and pushes after an
  update and pulls before the next; a session that cannot push to the main
  branch hands you a branch to merge.
- Your private copy does not follow this repository automatically. Ask the
  coach to bring in newer coach files when you want them.

**Both routes.**

- A data connector that runs as a program on one computer, with its saved
  login, works only there. It has to be set up again on every other machine
  and cannot run in a cloud session. Connectors attached to your agent
  account usually follow you. Away from that computer, the coach uses what
  is already stored.

Moving from Route B to Route A later is possible, but it is a manual
conversion of your existing folder and is not yet documented step by step.

## Disclaimer

GitCoach is not medical advice, and an AI agent is not a doctor or
physiotherapist. It cannot examine you and it can be wrong. See a qualified
professional for pain, injury or illness, and stop training and seek medical
help for warning signs such as chest pain, fainting, pain at rest or at
night, or a limp. You train at your own risk.

## Contributing

Contributions are welcome, especially sources for the draft knowledge files.
Read [CONTRIBUTING.md](CONTRIBUTING.md) first. The main rule: no personal or
health data in tracked files, issues or pull requests.

## Licence

[MIT](LICENSE).
