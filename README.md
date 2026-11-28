# skills

My personal agent skills. They are not tied to one AI agent: use them with any agent that supports the [Agent Skills](https://agentskills.io) format.

Each skill is a folder with at least a `SKILL.md` file. A skill can also contain other files, such as scripts, references or templates.

## Skills

| Skill | Use it to |
|---|---|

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
