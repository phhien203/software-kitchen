# software-kitchen

Agent skills for setting up and running software projects. Works with Claude
Code, Cursor, Codex, and any other agent that supports
[skills.sh](https://skills.sh).

## Install

```sh
# every skill in this repo
npx skills add phhien203/software-kitchen

# one skill
npx skills add phhien203/software-kitchen --skill setup-sandcastle
```

## Skills

| Skill | What it does |
| --- | --- |
| [`setup-sandcastle`](skills/setup-sandcastle/SKILL.md) | Sets up [Sandcastle](https://github.com/mattpocock/sandcastle) agent automation in a repository: installs `@ai-hero/sandcastle` with `noSandbox()`, copies and adapts the upstream `agent-*.yml` GitHub Actions and the scripts they need, and adds a label initializer for the issue labels those workflows use. |

## Layout

```
skills/<name>/SKILL.md   # skill instructions (frontmatter: name, description)
skills/<name>/assets/    # files the skill copies into a target repo
skills/<name>/evals/     # tests and evaluation fixtures for the skill
```

## Development

Run a skill's bundled tests with Node 20 or newer. No dependencies needed:

```sh
node --test skills/setup-sandcastle/evals/init-labels.test.mjs
```

## Credits

`setup-sandcastle` builds on [Sandcastle](https://github.com/mattpocock/sandcastle)
by Matt Pocock. The skill tells the agent to keep upstream's license attribution
for any code it copies into a target repository.
