<p align="center">
  <img src="assets/logo.svg" alt="GitCoach logo" width="120">
</p>

# GitCoach

GitCoach is a set of plain Markdown files that turn any AI agent into an
endurance coach for one athlete. It is for runners and other endurance
athletes who already use an AI agent and want it to plan training, review
sessions and manage load around injuries with a consistent memory. The
coaching instructions and knowledge are shared and public; everything about
you stays in a private folder on your own machine.

## How it works

- **Instructions.** [AGENTS.md](AGENTS.md) tells the agent how to coach: what
  to read, how to interpret data, which principles and health guardrails to
  hold. It contains nothing about any particular athlete.
- **Private athlete folder.** `athlete/` holds your profile, your current
  plan and your training log. It is listed in `.gitignore` and is never
  committed.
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

1. Clone the repository, or fork it first if you want to contribute.

   ```
   git clone https://github.com/chs245/GitCoach.git
   ```

2. Create your private folder by copying the three templates:

   ```
   mkdir athlete
   cp templates/profile.md templates/plan.md templates/log.md athlete/
   ```

   On Windows PowerShell:

   ```
   mkdir athlete; Copy-Item templates\*.md athlete\
   ```

3. Fill in `athlete/profile.md`. Replace the invented examples with your own
   details. The more specific your rules and injury notes, the better the
   coaching. `plan.md` and `log.md` can stay mostly empty; the coach will
   propose their content.
4. Connect a training data source to your agent, with read-only access.
   Strava is the default the instructions assume; any platform your agent
   can read works. No connector? Paste or export your session data into the
   conversation instead.
5. Open the repository folder with your agent and say **update**. The coach
   fetches your new sessions, saves them to `athlete/activities/`, compares
   them with the plan, asks about what the data cannot show, and proposes a
   log entry and any plan change.

## Using it with different agents

GitCoach relies on one convention: the agent reads `AGENTS.md` from the
repository root.

- Many agents read `AGENTS.md` automatically. See [agents.md](https://agents.md)
  for the format and the list of tools that support it.
- Claude Code reads `CLAUDE.md`, which here is a single line importing
  `AGENTS.md`. To load your private files automatically as well, you can
  create a gitignored `CLAUDE.local.md` that imports them; see the
  [Claude Code memory documentation](https://code.claude.com/docs/en/memory).
- For any other agent, including chat assistants without file access, give
  it `AGENTS.md` and your three athlete files at the start of the
  conversation.

How to connect training data differs per tool and changes often. Follow your
agent's own documentation for connectors.

## Privacy

- Everything personal lives in `athlete/`, which is gitignored. So is
  `CLAUDE.local.md`. Neither should ever appear in `git status`.
- Nothing in this repository sends your data anywhere. Your agent, however,
  does process whatever it reads: your profile, plan, log and training data
  go to the provider of the AI model you use. Check that provider's privacy
  terms before you add health details.
- Keep personal notes inside `athlete/`. A file saved elsewhere in the
  repository is not protected by `.gitignore`.
- If you fork this repository and push, run `git status` first and confirm
  that nothing under `athlete/` is listed.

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
