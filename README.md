# skills

My personal agent skills. They are not tied to one AI agent: use them with any agent that supports the [Agent Skills](https://agentskills.io) format.

Each skill is a folder with at least a `SKILL.md` file. A skill can also contain other files, such as scripts, references or templates.

## Skills

| Skill | Use it to |
|---|---|
| [`deno-dax-scripts`](deno-dax-scripts/SKILL.md) | Write, convert or review project helper scripts as single-file Deno + dax TypeScript scripts |
| [`tech-research`](tech-research/SKILL.md) | Research technical questions with web search, verify them against official docs and GitHub source, and answer with sources |

## Naming

A skill name has the form `<group>-<subject>`, for example `kotlin-coroutines`. The group comes first, so the folder listing and the table
above keep related skills together.

* **Group** is the technology the skill is for: a language, runtime, framework or tool (`kotlin`, `deno`, `git`, `docker`). A skill that works with any
  technology takes the activity as its group instead (`research`, `writing`, `review`).
* Use the common short name of the technology, in lowercase and singular: `kotlin`, not `kt` or `kotlin-lang`.
* Reuse a group that already exists before you add a new one. Check the folder names first.
* If a skill involves two technologies, group it by the one it is mainly about. `gradle-kotlin-dsl` is about Gradle builds written in Kotlin, so its group
  is `gradle`.
* **Subject** says what the skill does within the group, in one to three words.
* The name follows the [Agent Skills naming rules](https://agentskills.io/specification#name-field): at most 64 characters, lowercase letters, numbers and
  single hyphens, and the same as the folder name.

## Install

### With the `skills` CLI

```sh
npx skills add stevenchoo/skills
```

The CLI asks which skills and which agents to install for.

### Manually

Clone the repo once. Then link each skill folder into the skills folder of your agent:

```sh
git clone https://github.com/stevenchoo/skills.git ~/src/skills
ln -s ~/src/skills/<skill-name> <agent-skills-folder>/<skill-name>
```

See the docs of your agent for its skills folder. To update, run `git pull` in `~/src/skills`.

## License

[MIT](LICENSE).
