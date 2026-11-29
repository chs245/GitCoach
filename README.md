<p align="center">
  <img src="assets/logo.svg" alt="GitCoach logo" width="120">
</p>

# GitCoach

GitCoach is a set of plain Markdown files that turn any AI agent into an
endurance coach for one athlete. It is for runners and other endurance
athletes who already use an AI agent and want it to plan training, review
sessions and manage load around injuries with a consistent memory. The
coaching instructions and knowledge are shared and public; everything about
you stays in one private folder that you keep in your own cloud drive.

## How it works

- **Instructions.** [AGENTS.md](AGENTS.md) tells the agent how to coach: what
  to read, how to interpret data, which principles and health guardrails to
  hold. It contains nothing about any particular athlete.
- **Private athlete folder.** `athlete/` holds your profile, your current
  plan and your training log. It never goes into git or onto GitHub.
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

You need an AI agent that can read and write files in a folder on your
computer. You do not need git or a GitHub account.

1. **Download GitCoach.**
   [Download the ZIP](https://github.com/chs245/GitCoach/archive/refs/heads/main.zip)
   and unpack it.
2. **Put the folder in your cloud drive.** Move the unpacked folder into
   OneDrive, iCloud Drive, Dropbox or Google Drive, and rename it if you
   like. Your private data will live inside this folder, so the drive gives
   you a backup and the same folder on your other computers.
3. **Connect a training data source** to your agent, with read-only access.
   Strava is the default the instructions assume; any platform your agent
   can read works. No connector? You can paste or export session data into
   the conversation instead.
4. **Open the folder with your agent and say "set up".** The coach creates
   your `athlete/` folder and interviews you to fill in your profile.

From then on, open the folder and say **update**. The coach fetches your new
sessions, saves them to `athlete/activities/`, compares them with the plan,
asks about what the data cannot show, and proposes a log entry and any plan
change.

Prefer to do step 4 by hand? Copy `templates/profile.md`, `templates/plan.md`
and `templates/log.md` into a new `athlete/` folder and replace the invented
examples with your own details.

### On another computer

Sign in to the same cloud drive, wait for the folder to sync, and open it
with your agent. Connect the training data source to the agent there too if
it is not tied to your agent account. Use one computer at a time: the drive
syncs files, it does not merge two edits of the same file.

### Getting a newer version

Download the ZIP again and copy everything into your folder except
`athlete/`. Your data is only in `athlete/`, so nothing of yours is
overwritten. [CHANGELOG.md](CHANGELOG.md) says what changed.

## Using it with different agents

GitCoach relies on one convention: the agent reads `AGENTS.md` from the
folder it is opened in.

- Many agents read `AGENTS.md` automatically. See [agents.md](https://agents.md)
  for the format and the list of tools that support it.
- Claude Code reads `CLAUDE.md`, which here is a single line importing
  `AGENTS.md`. To load your athlete files automatically as well, you can
  create a `CLAUDE.local.md` that imports them; see the
  [Claude Code memory documentation](https://code.claude.com/docs/en/memory).
- For any other agent, including chat assistants without file access, give
  it `AGENTS.md` and your three athlete files at the start of the
  conversation.

How to connect training data differs per tool and changes often. Follow your
agent's own documentation for connectors.

## Privacy

- Everything personal lives in `athlete/`. Keep personal notes inside it.
- Your cloud drive holds a copy of that folder. It is as private as your
  drive account: check who the folder is shared with, and do not put it in a
  shared or public folder.
- Nothing in this repository sends your data anywhere. Your agent, however,
  does process whatever it reads: your profile, plan, log and training data
  go to the provider of the AI model you use. Check that provider's privacy
  terms before you add health details.
- `athlete/` and `CLAUDE.local.md` are listed in `.gitignore`. If you use
  git with this folder, neither should ever appear in `git status`.

## Limits

- **Computers, not phones.** The coach runs where an agent can open the
  folder. A phone can reach it only through an agent feature that controls a
  session on your computer, and only while that computer is on.
- **One computer at a time.** Two sessions editing the same files on two
  computers leave conflict copies in the drive. The coach is told to stop and
  ask when it finds them.
- **Local connectors stay local.** A data connector installed as a program
  on one computer has to be set up again on each other computer.
- **One data source.** The instructions assume a single training platform.

## Disclaimer

GitCoach is not medical advice, and an AI agent is not a doctor or
physiotherapist. It cannot examine you and it can be wrong. See a qualified
professional for pain, injury or illness, and stop training and seek medical
help for warning signs such as chest pain, fainting, pain at rest or at
night, or a limp. You train at your own risk.

## Contributing

Contributions are welcome, especially sources for the draft knowledge files.
To contribute, clone or fork the repository with git and read
[CONTRIBUTING.md](CONTRIBUTING.md) first. The main rule: no personal or
health data in tracked files, issues or pull requests.

## Licence

[MIT](LICENSE).
