<p align="center">
  <img src="assets/logo.svg" alt="GitCoach logo" width="120">
</p>

# GitCoach

GitCoach is a set of plain Markdown files that turn an AI agent into an
endurance coach for one athlete. It is for runners and other endurance
athletes who want an agent to plan training, review sessions and manage load
around injuries with a consistent memory. The coaching instructions and
knowledge are shared and public; everything about you lives in your own
private copy, as plain Markdown that any agent can read.

## How it works

- **Instructions.** [AGENTS.md](AGENTS.md) tells the agent how to coach: what
  to read, how to interpret data, which principles and health guardrails to
  hold. It contains nothing about any particular athlete.
- **Your private copy.** You make a private copy of this repository. Your
  profile, plan and training log are saved in its `athlete/` folder and
  nowhere else.
- **Stored activities.** Each session the coach fetches is saved as a
  Markdown file in `athlete/activities/`, with an index of your history. Your
  data stays readable by any agent, with or without a connector, and nothing
  is fetched twice.
- **Shared knowledge.** [knowledge/](knowledge/README.md) holds coaching
  topics that apply to many athletes, one per file. Most are drafts that
  still need sources.

There is no code and no build step. The agent reads the files, reads your
training data, and saves updates to your plan and log.

## Quick start

Three steps, no git commands. You need a free GitHub account and an AI agent
that can work on a GitHub repository. The steps below use Claude, which also
works from the phone app.

1. **Create your private copy.**
   [Create a copy from this template](https://github.com/chs245/GitCoach/generate)
   (or use the green **Use this template** button on the repository page),
   give it a name and set it to **Private**. Do not fork: a fork of a public
   repository is public.
2. **Connect Claude, once, in a browser.** Open
   [claude.ai/code](https://claude.ai/code) on a computer or in your phone's
   browser. Connect GitHub and allow access to your new repository only.
   Then connect a training data source such as Strava under Connectors, with
   read-only access. This one-time step has to happen on the web before the
   phone app can open your repository.
3. **Say "set up".** In the Claude app on any device, open the Code tab,
   pick your repository and say **set up**. The coach checks that the
   repository is private, creates your athlete files and interviews you to
   fill in your profile.

From then on, open your repository from any device and say **update**. The
coach fetches your new sessions, saves them, compares them with the plan,
asks about what the data cannot show, and saves a log entry and any plan
change.

No training platform connector? Paste or export your session data into the
conversation instead.

### Getting a newer version

Your copy does not follow this repository by itself. Ask the coach to "bring
in the latest GitCoach files": it copies `AGENTS.md`, `templates/` and
`knowledge/` from this public repository and leaves `athlete/` alone.
[CHANGELOG.md](CHANGELOG.md) says what changed.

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
- **Not yet tested by a new user.** Reading, saving and syncing have been
  tested from a phone on an existing copy. The "set up" interview on a fresh
  copy has not.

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
