---
ki-id: KI-SPEC-RGV-005
ki-area: RGV
title: Validation command script
ki-theme: foundations
ki-component: repository-governance
ki-priority: low
ki-size: s
ki-assignee: work/ki.guilds
ki-status: triage
ki-blocks: []
ki-blocked-by: []
ki-baseline-ref: null
ki-created-at: 2026-12-04T08:55:00Z
ki-updated-at: 2026-12-04T08:55:00Z
---

# Validation command script

## Goal

Anyone checking a Knowledge Package manifest against the schema runs one pinned command, the same under Bun locally and in CI, instead of a long `bun x ajv-cli` line copied into each place that documents it.

## Context

ki.summit's change Estate stocktake (24), step 2, SPEC-AJV-CMD, handed down to ki.guilds by ki.summit's Regroup for delivery (35), step 2, on 3 December 2026; the step was ready for a run. It asks for "a minimal `package.json` with `ajv-cli` and `ajv-formats` as devDependencies and a `validate` script, and the seven places that document the command (AGENTS.md, `tooling/README.md`, `templates/README.md`, the three template READMEs and the implementer guide) pointed at it, so the check runs under Bun and in CI."

The repository has no `package.json` today. The command is spelled out in its Validation section, `bun x ajv-cli validate --spec=draft2020 -c ajv-formats -s schemas/knowledge-package.schema.json -d <manifest>`, in [AGENTS.md](../../../AGENTS.md), and again in the six other places, whose folder pages have since been renamed from `README.md` to `_index.md`: [`tooling/_index.md`](../../../tooling/_index.md), [`templates/_index.md`](../../../templates/_index.md), the three template pages, [`templates/minimal/_index.md`](../../../templates/minimal/_index.md), [`templates/standard/_index.md`](../../../templates/standard/_index.md) and [`templates/extended/_index.md`](../../../templates/extended/_index.md), and the implementer guide, [Implementing an accepted KIS](../../guides/implementer/implementing-an-accepted-kis.md).

## Boundary

A minimal `package.json`, with `ajv-cli` and `ajv-formats` as pinned devDependencies and a `validate` script, and the seven places pointed at it. It changes no schema, manifest or template content, and it adds no CI workflow beyond what running the script needs.

## Discussion

### Questions

None: the change carried no open question for this step.
