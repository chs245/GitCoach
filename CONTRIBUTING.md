# Contributing to GitCoach

Contributions are welcome: better instructions, new knowledge topics, clearer
templates, corrections with sources.

The quickest way to contribute is a
[coach suggestion](https://github.com/chs245/GitCoach/issues/new?template=coach-suggestion.yml):
a short issue describing a situation and the change you propose. Your coach
can draft one for you. The rules below apply to suggestions too.

## Rules

1. **No personal or health data.** Not in tracked files, issues, pull
   requests or commit messages. That includes your own data and anyone
   else's: names, places, clinics, clubs, dates of birth, injuries, results.
   Before you open a pull request, run `git status` and check that nothing
   under `athlete/` and no `CLAUDE.local.md` is included. Contribute from a
   fork of the public repository, never from your private copy.
2. **Examples use invented athletes.** Make them obviously fictional and do
   not base them on a real person.
3. **Keep `AGENTS.md` athlete-agnostic.** If an instruction only makes sense
   for one athlete, it belongs in that athlete's private profile.
4. **Markdown only, no build step.** English, metric units in examples.

## If you also use GitCoach yourself

Then you have a private copy with your own data on the same computer as your
fork of this repository. Set things up so that a slip cannot publish it.

- **Two folders.** Keep your fork of this repository and your private copy
  in separate folders. Make changes for everyone in the fork only.
- **No way to push from the private folder to anything public.** A private
  copy made from the template has no link to this repository, which is the
  safe state. If you add this repository as a remote there to fetch updates,
  disable pushing to it:

  ```
  git remote set-url --push public no-pushing-from-the-private-copy
  ```

  where `public` is the name you gave that remote.
- **Copy in one direction.** Bring files from the fork into your private
  copy, never the other way. In particular, never copy `CLAUDE.md`,
  `.gitignore` or anything under `athlete/` into the fork: the first two
  differ on purpose, and the third is your data.
- **Read the diff before every pull request.** Look for names, places,
  results and health notes, including in examples you wrote from memory of
  your own training. An invented athlete should not have your race times.
- **Check your commit email.** If your GitHub account keeps your email
  private, set git to use your GitHub no-reply address in the fork. GitHub
  rejects a push that would publish a private address.

## Knowledge files

Files in `knowledge/` hold coaching knowledge that applies to many athletes.

- One topic per file, with a descriptive lowercase file name.
- Short rules, each with a reason. Prefer a rule an agent can apply over a
  long explanation.
- Add sources where they exist. Link to the original study, guideline or
  position statement, not to a summary of it.
- Never invent a citation. If a file has no sources yet, its first line
  after the title must say "Draft, needs sources".
- Nothing in `knowledge/` may read as a diagnosis or replace a professional
  assessment.
- Add new files to the index in `knowledge/README.md`.

## Pull requests

- Keep each pull request to one topic.
- Say what changed and why in a sentence or two.
- If you change how the coach behaves (`AGENTS.md`), describe a situation
  where the old wording gave a worse result.
