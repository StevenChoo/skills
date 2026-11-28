---
name: deno-project-scripts
description: >-
  Write, convert or review project helper scripts (build, deploy, release, database reset, local setup) as single-file Deno TypeScript scripts in scripts/,
  with dax for shell commands, instead of bash or Python. Use this skill when the user asks to add a convenience or automation script to a project, to convert
  a bash or Python helper script, or to review a script in scripts/, even if they do not mention Deno or dax. Do not use it for application code that runs on
  Deno.
compatibility: Requires Deno 2 and a POSIX sh for the script header. Tested with Deno 2.9.8, dax 0.50.2 and @std/cli 1.0.32.
---

# Deno + dax project scripts

## 1. Purpose

Write project helper scripts (build, deploy, db reset, release, local setup) as **one TypeScript file per script**, run by **Deno**, with **dax** for shell commands.

Goals:
* Easy to review: plain TypeScript, no shell tricks (except the fixed header in section 5).
* Standalone: only Deno is needed. No `package.json`, no `node_modules`, no Python venv.
* No extra task runner: no `justfile`, no `mise`, no `Makefile`.

If a script is only 1–3 commands with no logic, a short bash script is acceptable. Say so, and ask the user which they want.

## 2. Project layout (mandatory)

```
<project-root>/
├── ...                     (project files)
└── scripts/
    ├── deno.json           (import map + optional tasks)
    ├── deno.lock           (commit this file)
    ├── _lib.ts             (optional shared helpers)
    └── <verb>-<noun>.ts    (one file per script, executable)
```

Rules:
* Put `deno.json` in `scripts/`. **Never** put a `deno.json` in the project root for the scripts. The scripts must not depend on a root config: if a root `deno.json` declares `workspace`, `scripts/` becomes one of its members and shares its settings.
* Name scripts `<verb>-<noun>.ts`: `deploy-service.ts`, `reset-db.ts`, `build-image.ts`.
* Make each script executable: `chmod +x scripts/<name>.ts`. Commit the executable bit (`git update-index --chmod=+x`).
* The folder listing is the command menu. Do not add `tasks` unless the user asks for task dependencies.

### Verified behaviour (do not change this design without new evidence)
* `deno run` starts config discovery in the **folder of the script**, not the cwd. Source: `denoland/deno` `cli/args/flags.rs` → `config_path_args()` and `test_config_path_args()`; used in `cli/factory.rs` (`ConfigDiscoveryOption::Discover`). Checked at commit `d196f63` (Deno 2.9.8, 2026-11-28).
* So `./scripts/x.ts` run from the project root finds `scripts/deno.json`.
* `deno task` runs from the folder of the config file and discovers config from the cwd. From the root, it needs `deno task -c scripts/deno.json <task>`.
* Tested with Deno 2.9.8: a script started from the project root and from an unrelated folder both resolve the imports in `scripts/deno.json`. `deno task <task>` from the root fails with `couldn't find deno.json`. With `-c scripts/deno.json`, the task runs in `scripts/`.

## 3. `scripts/deno.json`

```json
{
  "imports": {
    "@david/dax": "jsr:@david/dax@<exact-version>",
    "@std/cli": "jsr:@std/cli@<exact-version>"
  }
}
```

* Pin **exact** versions. Before you write a version, look up the latest one on jsr.io (`https://jsr.io/@david/dax`, `https://jsr.io/@std/cli`). Do not guess a version.
* Put versions only in `deno.json`. Scripts import bare names (`@david/dax`).
* Commit `deno.lock`.

## 4. Reference structure

This is a reference for the **structure** of a script, not a template to copy. The steps in `main()` differ per project. Write them from what the user asks. Do not add build, deploy or infra steps that the user did not ask for.

Most scripts take CLI arguments, so the reference shows the standard way to parse and validate them.

The comments in `main()` and the commented-out lines exist only to show patterns. Remove them in a real script (see "Layout and comments").

```ts
#!/bin/sh
// 2>/dev/null; command -v deno >/dev/null 2>&1 || { echo "Error: Deno is required. Install: https://docs.deno.com/runtime/getting_started/installation/" >&2; exit 127; }
// 2>/dev/null; exec deno run --allow-run --allow-read --allow-env "$0" "$@"
/**
 * <One line: what this script does.>
 *
 * Usage:   ./scripts/<name>.ts <target> [--dry-run] [--yes]
 * Example: ./scripts/<name>.ts <example-target> --dry-run
 */
import $ from "@david/dax";
import { parseArgs } from "@std/cli/parse-args";

const ROOT = $.path(import.meta.dirname!).parent()!;

const USAGE = "Usage: ./scripts/<name>.ts <target> [--dry-run] [--yes]";

const args = parseArgs(Deno.args, {
  boolean: ["dry-run", "yes", "help"],
  string: [],               // named options with a value, e.g. "region"
  alias: { h: "help", y: "yes" },
  unknown: (arg) => {
    if (arg.startsWith("-")) {
      $.logError(`Unknown option: ${arg}`);
      console.log(USAGE);
      Deno.exit(1);
    }
    return true;            // keep positional arguments
  },
});

if (args.help) {
  console.log(USAGE);
  Deno.exit(0);
}

if (args._.length !== 1) {
  $.logError("Give exactly one <target>.");
  console.log(USAGE);
  Deno.exit(1);
}

const target = String(args._[0]);
const dryRun = args["dry-run"];

// Optional: restrict to known values.
// const TARGETS = ["a", "b"];
// if (!TARGETS.includes(target)) { ...; Deno.exit(1); }

await main();

async function main() {
  $.logStep(`Running for ${target}${dryRun ? " (dry run)" : ""}`);

  // Project-specific steps go here. Patterns:
  //   run a command:      await $`<command> ${target}`.cwd(ROOT);
  //   capture output:     const out = await $`<command>`.cwd(ROOT).text();
  //   parse JSON output:  const data = await $`<command> --json`.cwd(ROOT).json();
  //   allow a failure:    const r = await $`<command>`.noThrow(); if (r.code !== 0) { ... }
  //   confirm first:      if (!args.yes && !(await $.confirm("Continue?"))) Deno.exit(1);
}
```

## 5. Polyglot header (mandatory)

Every script starts with the same 3-line header. Do not use `#!/usr/bin/env -S deno run`.

```ts
#!/bin/sh
// 2>/dev/null; command -v deno >/dev/null 2>&1 || { echo "Error: Deno is required. Install: https://docs.deno.com/runtime/getting_started/installation/" >&2; exit 127; }
// 2>/dev/null; exec deno run <permission-flags> "$0" "$@"
```

Why: without Deno, a plain `env` shebang gives `/usr/bin/env: 'deno': No such file or directory`. That message is not clear. The header gives `Error: Deno is required. Install: …` and exit code 127.

How it works:
* **In `sh`:** `//` is read as a command. It fails, and `2>/dev/null` hides that error. After the `;`, the real command runs. Line 2 stops with the message if Deno is missing. Line 3 replaces the shell with Deno (`exec`), so `sh` never reads the TypeScript.
* **In Deno:** the `#!` line is a hashbang and is skipped. The two `//` lines are normal comments.

Rules:
* Copy the header exactly. Change only `<permission-flags>`. All scripts in a project use the same header text.
* Put the permission flags only in the `exec` line (see "Permissions").
* Keep `"$0" "$@"` with the quotes. They pass the script path and all arguments unchanged.
* Put the doc comment directly below the header.
* Do not add other shell code to the header.

Limits:
* Unix only (`sh`). On Windows, run `deno run <permission-flags> scripts/<name>.ts`.
* The header works only when the file is started directly (`./scripts/<name>.ts`). With `deno run scripts/<name>.ts`, Deno ignores the header, so give the permissions on the command line.
* Config discovery is unchanged: `exec deno run "$0"` passes the script path, so Deno still finds `scripts/deno.json`.

Tested with Deno 2.9.8, dax 0.50.2 and `@std/cli` 1.0.32:
* Missing Deno, started directly or with `dash`: the message and exit code 127.
* Deno present: Deno skips the hashbang, reads the `//` lines as comments and runs the script with all arguments. An argument such as `'a b;rm x'` arrives as one value.
* `deno fmt` does not change the header. `deno fmt --check`, `deno lint` and `deno check` report no problems.

## 6. Coding rules

### Paths
* Make every path relative to `ROOT` (from `import.meta.dirname`), never to the cwd.
* Use `.cwd(ROOT)` on commands that must run in the project root.

### Commands
* Use dax template literals: `` await $`cmd ${value}` ``. dax escapes interpolated values. Never build a command string by hand.
* Never use `$.raw` or `$.rawArg` with user input.
* A non-zero exit code throws. This is the wanted default. Use `.noThrow()` only when a failure is expected, and handle the result explicitly.
* Capture output with `.text()` or `.json()`. `.text()` removes only the final newline. Other whitespace stays, so call `.trim()` when it matters. Do not parse with `grep`/`sed`/`awk` inside the shell string. Parse in TypeScript.
* Keep one command per `$` call. Put logic (loops, conditions) in TypeScript, not inside the shell string.

### Structure
* Order: polyglot header → doc comment with usage → imports → constants → argument parsing and validation → `main()` → step functions.
* Validate all arguments before the first command with side effects.
* Ask `$.confirm(...)` before destructive or prod actions. Add a `--yes` flag for CI, and check it before you call `$.confirm`: without a terminal, `$.confirm` throws `Cannot prompt when not a tty`.
* Prefer a `--dry-run` flag for scripts that change remote state.
* Use `$.logStep`, `$.logWarn`, `$.logError` for output. One step message per stage.
* If 2 or more scripts share code, move it to `scripts/_lib.ts`. Do not copy code between scripts.
* Keep each script under ~150 lines. If it grows, split it or move helpers to `_lib.ts`.

### Clean code
Follow clean code principles. The script must be readable without explanation.

* **Name functions by what they do.** Use a verb and a noun: `buildImage()`, `waitForHealthCheck()`, `readCurrentVersion()`. Do not use vague names such as `run()`, `doStuff()`, `helper()`, `process()`.
* **Put re-used steps in a function.** If the same step occurs 2 or more times, move it into one function with a meaningful name. Do not copy code.
* **Keep `main()` short.** It must read as a list of steps: one call per step, with the details in named functions.
* **One function = one task.** If you need "and" to describe a function, split it.
* **Use meaningful names for variables and constants too.** Write `imageTag`, not `t` or `tmp`.
* **A function that needs a comment is often not clear enough.** First try a better name, smaller functions or clearer variables. Add a comment only if the reason ("why") is still not clear from the code.

Example of a readable `main()`:

```ts
async function main() {
  const version = await readCurrentVersion();

  await buildImage(version);
  await pushImage(version);

  await waitForHealthCheck(target);
}
```

### Layout and comments
* **Group related lines with an empty line.** Each group is one step or one idea.
* **In a longer script with several groups of steps, a one-line comment above a group is allowed.** Use it to name the group, for example `// Prepare the database`. Do not explain what each line does.
* **Do not overuse comments.** Do not comment code that is clear by itself. Do not leave commented-out code.
* **Comments explain "why", not "what".** For example: `// The API needs a few seconds after deploy before it accepts requests.`
* The doc comment at the top of the file (purpose, usage, example) is required. It does not count as overuse.

### Permissions
* Put permission flags in the `exec` line of the header.
* Do not use `--allow-all` (`-A`) in committed scripts.
* Start with `--allow-run --allow-read --allow-env`. Add `--allow-write` or `--allow-net` only when the script needs it. dax needs both of the other two flags:
  * dax reads the environment for every command it runs, also for built-ins such as `echo`. Without `--allow-env`, the first command fails.
  * dax looks up external commands on `PATH`. Without `--allow-read`, that lookup fails.
* If possible, limit the list to the commands the script runs: `--allow-run=git,docker`. Commands found on `PATH` work in a list.
* Do not put a relative path such as `./gradlew` in the list. Deno resolves it against the cwd of the caller, not the script. It works from the project root and fails from every other folder. For a project-relative executable, use plain `--allow-run` and say why in the doc comment (not in the header).
* When Deno reports a missing permission, add that exact flag. Do not switch to `-A`.

### Secrets
* Never hardcode credentials. Read them from env vars or from the secret store the project already uses.
* Do not print secret values. Use `.quiet()` on commands that echo secrets.

## 7. Converting a bash script

1. **Read** the full bash script. List each action and each implicit behaviour (`set -e`, traps, env vars, `cd`).
2. **Map** each action to one `$` call or to TypeScript logic.
3. **Replace** `cd` with `.cwd(...)`, `$(...)` with `.text()`, `jq` with `.json()`, and `if [ ... ]` with TypeScript conditions.
4. **Keep** the same arguments and exit codes, so callers (CI, docs) still work.
5. **List** the behaviour changes for the user, if there are any.
6. **Delete** the old `.sh` file only if the user agrees.

## 8. CI (GitLab)

If the project has `.gitlab-ci.yml`, suggest one lint job for the scripts:

```yaml
scripts-check:
  image: denoland/deno:<pinned-version>
  rules:
    - changes: [scripts/**/*]
  script:
    - cd scripts
    - deno fmt --check
    - deno lint
    - deno check *.ts
```

Look up the current `denoland/deno` image tag before you write it. Do not guess.

## 9. Review checklist

Use this list when you write or review a script. Report each failed item.

- [ ] File is in `scripts/`, named `<verb>-<noun>.ts`, executable.
- [ ] The polyglot header is present and exact. The `exec` line has explicit permissions, no `-A`.
- [ ] Doc comment has a one-line purpose, usage and an example.
- [ ] Imports use bare names. Versions are pinned only in `scripts/deno.json`.
- [ ] All paths are relative to `ROOT`.
- [ ] Arguments are validated before the first side effect. `--help` works.
- [ ] No hand-built command strings. No `$.raw` with input.
- [ ] Logic is in TypeScript, not in shell strings.
- [ ] `main()` reads as a short list of steps.
- [ ] Re-used steps are in functions with meaningful verb-noun names. No copied code.
- [ ] Each function does one task.
- [ ] Related lines are grouped with empty lines.
- [ ] Comments are few. They name groups of steps or explain "why". No comments for clear code, no commented-out code.
- [ ] Destructive or prod actions ask for confirmation (with `--yes` for CI).
- [ ] No secrets in code or output.
- [ ] `deno fmt --check`, `deno lint` and `deno check` pass.

## 10. Out of scope

* Do not add `just`, `mise`, `make`, `package.json` or `node_modules`.
* Do not use Bun or Node APIs. Use Deno APIs and dax only.
* If the user needs a binary with no Deno on the target machine, suggest `deno compile` with the same permission flags as the `exec` line. Flags must be set at compile time: a binary compiled without them fails on the first command.
