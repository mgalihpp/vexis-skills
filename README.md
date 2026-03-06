# Vexis CLI Skill Pack

Agent skill pack for operating the Vexis Trading Agents CLI safely.

## Install with npx skills

Install all skills in this repo:

```bash
npx skills add <github-owner>/vexis-skills --skill '*' --yes
```

Install only this skill:

```bash
npx skills add <github-owner>/vexis-skills --skill vexis-cli --yes
```

Global install:

```bash
npx skills add <github-owner>/vexis-skills --skill vexis-cli --yes --global
```

## Included skill

- `vexis-cli`

## Repo layout

```text
config/
  AGENTS.md
  skills/
    vexis-cli/
      SKILL.md
      agents/openai.yaml
      references/commands.md
```
