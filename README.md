# Diátaxis Agent Skill

An [Agent Skill](https://agentskills.io/) that guides AI coding agents to write new documentation and transform existing project documentation using the [Diátaxis](https://diataxis.fr/) framework.

## Install

Install from a GitHub repository with the Skills CLI:

```bash
npx skills add DouglasNeuroinformatics/diataxis-skill
```

Or install from a local clone:

```bash
npx skills add /path/to/diataxis-skill
```

## Capabilities

The `diataxis` skill is model-invoked and uses progressive disclosure so agents load only the guidance needed for the current task:

- **Write or revise single pages:** classifies the reader need with the Diátaxis compass (tutorials, how-to guides, reference, explanation) and verifies technical claims against the codebase.
- **Transform existing documentation:** supports single-page iterative improvements and approval-gated whole-repository migrations without empty four-folder scaffolds.
- **Structure project hubs:** covers `README.md`, section landing pages, standard repository files (`CHANGELOG.md`, `CONTRIBUTING.md`, `ARCHITECTURE.md`, `SECURITY.md`), and multi-audience hierarchies.
- **Plain-English prose:** applies ASD-STE100 Simplified Technical English writing rules (STE-style) calibrated to each documentation mode.

## Repository Layout

| Path | Purpose |
| --- | --- |
| [skills/diataxis/SKILL.md](skills/diataxis/SKILL.md) | Core workflow, compass, branch map, and completion criteria |
| [skills/diataxis/references/tutorial.md](skills/diataxis/references/tutorial.md) | Principles, voice patterns, and checklist for tutorials |
| [skills/diataxis/references/how-to.md](skills/diataxis/references/how-to.md) | Principles, flow rules, tutorial contrast, and checklist for how-to guides |
| [skills/diataxis/references/reference.md](skills/diataxis/references/reference.md) | Principles, structure mirroring, explanation contrast, and checklist for reference docs |
| [skills/diataxis/references/explanation.md](skills/diataxis/references/explanation.md) | Principles, evidence grounding, voice patterns, and checklist for explanation docs |
| [skills/diataxis/references/transform.md](skills/diataxis/references/transform.md) | Environment detection, audit/migration workflow, splitting rules, and boundary cases |
| [skills/diataxis/references/project-hubs.md](skills/diataxis/references/project-hubs.md) | Guidance for `README.md`, landing pages, standard repo files, and complex hierarchies |
| [skills/diataxis/references/ste-prose.md](skills/diataxis/references/ste-prose.md) | Mode-calibrated ASD-STE100 Simplified Technical English prose rules |

## Attribution and License

This skill adapts concepts and structure from the [Diátaxis documentation framework](https://diataxis.fr/) by Daniele Procida ([source repository](https://github.com/evildmp/diataxis-documentation-framework)), licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC-BY-SA 4.0)](LICENSE). It is an independent adaptation for AI agents and is not endorsed by the original author.

Prose rules in `ste-prose.md` summarize public writing principles from [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/) without distributing the official controlled dictionary.
