# Flextape Convo

An Agent Skill that keeps development instructions and AI-generated filler out of product interfaces. It guides agents to turn requests into working UI and write copy for the people using it.

## Install

Run this from the project where you want to use the skill. The [Skills CLI](https://github.com/vercel-labs/skills) lets you select the agents to install it for.

```sh
npx skills@latest add aarushbhutra/flextape-convo --skill flextape-convo
```

Use `--all` to target every agent supported by the CLI. For agents with their own project directories, the CLI can skip missing directories. Use `--agent <name>` to target one of those agents explicitly. [CLI options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

```sh
npx skills@latest add aarushbhutra/flextape-convo --all
```

## Vercel Eve

From the Eve project root, install a copy under `agent/skills/flextape-convo/` and check discovery with `eve info`.

```sh
npx skills@latest add aarushbhutra/flextape-convo --skill flextape-convo --agent eve --copy --yes
eve info
```

For a specific subagent or a custom Eve agent directory, place the file under `skills/flextape-convo/` inside that agent directory. For a standard subagent, this is `agent/subagents/<name>/skills/flextape-convo/SKILL.md`. [Eve skill discovery](https://eve.dev/docs/skills)

## Manual install

For any runtime that reads the [Agent Skills format](https://agentskills.io/specification), copy [SKILL.md](SKILL.md) to `flextape-convo/SKILL.md` inside the runtime's configured skills directory. For agents that read the shared project directory, use `.agents/skills/flextape-convo/SKILL.md`.
