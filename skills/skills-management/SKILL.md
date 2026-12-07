---
name: skills-management
description: Use when creating, naming, updating, renaming, validating, publishing, installing, removing, or reviewing Skills; immediately when a user rejects or corrects an agent result or process, including during an ongoing task; or when outcomes, repeated rework, routing failures, or cross-agent differences suggest that Skill behavior should improve. Owns the Skill lifecycle from source changes and regression evidence through authorized release and installation with the skills CLI. Ordinary task preferences given before any agent result are not feedback on Skill behavior.
---

# Skills Management

Manage the complete Skill lifecycle while keeping source, release, and installed state explicit.

## Select the Operation

- Create: confirm the purpose, trigger boundary, and final name before generating files.
- Update: identify the source instruction and the smallest behavior change.
- Rename: move the source directory and update frontmatter, UI metadata, catalogs, routing cases, references, validators, and installation state.
- Evolve from feedback: trigger on the first rejection, correction, preference, or rework request aimed at your behavior or output, including one embedded in an ordinary task instruction. Correct the active task, attribute the failure, and record the evidence before changing durable guidance. A preference stated before any result exists is task guidance until the user ties it to how the agent should work.
- Release or install: complete the source repository's release sequence. Honor explicit review-only, source-only, and preview-only requests.

Do not create a tentative Skill directory while its name is still under discussion. A user-specified final name and scope are direct confirmation for that requested change.

## Work From the Source

- Work in the source repository, never an installed copy or agent link. This Skill collection is maintained at `https://github.com/3AceShowHand/agent-skills` and normally checked out at `~/workspace/agent-skills`.
- Treat this repository as the user's personal repository: commit and push Skill changes directly on `main`, and open a pull request only when the user asks for one.
- Read repository instructions and inspect the branch, remotes, staged changes, unstaged changes, and untracked files before editing.
- Preserve existing work. Limit edits and staging to the requested Skill change, including partial staging when a shared catalog or routing file already contains unrelated modifications.
- Use `skill-creator` for Skill structure and metadata rules. Reuse existing references and tests when they already own the behavior.

## Evaluate Evidence

Rank evidence by reliability:

1. Explicit user rejection, dissatisfaction, correction, or requested improvement.
2. Objective task, test, or production outcome.
3. Repeated rework, routing failure, or cross-agent difference.
4. Agent self-assessment.

Do not evolve a Skill from self-assessment alone. Reduce retained evidence to the smallest reproducible input, output, and correction; exclude secrets, private data, and unrelated conversation.

Read `references/observations.md` when current feedback may resemble a recorded problem. Compare behavior, impact, and likely cause; do not require identical wording, tasks, or identifiers.

## Attribute the Cause

Identify the Skills that governed the criticized result, process, or behavior. Then classify the failure before proposing a change:

- Routing defect: the correct Skill did not trigger, or an unrelated Skill did.
- Skill defect: a missing, ambiguous, incorrect, or conflicting instruction caused the behavior.
- Execution defect: the Skill already contains a clear instruction that the agent ignored.
- Task-specific exception: the feedback depends on one project, user, or temporary constraint.
- Model variance: independent runs disagree without a stable instruction gap.

Advance routing and Skill defects. Before closing a repeated failure as an execution defect, trace how the existing instruction was bypassed, check competing instructions and missing verification, and identify evidence that supports the attribution. Propose a focused correction when this exposes a reusable gap. Do not modify a Skill to encode task-specific exceptions or unexplained model variance.

## Maintain Observations

Use `references/observations.md` for evidence that is not yet sufficient to justify a Skill change. Recording an observation is not a source change: write it as soon as the correction is explicit instead of waiting for separate confirmation.

- Merge similar errors by behavior and likely cause instead of creating one record per phrasing.
- Treat recurrence as stronger evidence, not proof of a Skill defect.
- Reassess attribution whenever an observation is updated.
- Apply the update and clearing rules in the reference on every write.
- Keep observations separate from requirements and regression cases.
- When the client keeps persistent memory across sessions, such as Pi's `memory_lessons`, treat it as the inbox for corrections made outside this repository. Import matching lessons during consolidation, merge them by behavior and cause, and strip project-internal paths, branch names, hostnames, and identifiers before writing to this public repository.

## Generalize the Lesson

Express the candidate principle with:

- the behavior it requires or prohibits;
- the Skills and situations it affects;
- its boundary and likely counterexample;
- the existing instruction it replaces, clarifies, or removes.

Reject principles that merely restate the incident, duplicate model defaults, grant default permissions, bind a reusable Skill to one project, or add process without reducing future errors.

## Stop for Confirmation

Report the observed problem, attribution, generalized principle, affected scope, and one representative counterexample. State the proposed next action.

Stop before editing Skill source files, adding Skill tests, committing, pushing, or installing Skill changes. Continue corrections already authorized for the active task. Resume Skill changes only after the user confirms or corrects the attribution and generalized principle. Treat silence as no confirmation. Return to this checkpoint when later evidence changes the principle or scope materially. It stops source changes only: correcting the active task and recording an observation remain allowed.

This checkpoint applies to inferred improvements from feedback. Proceed when the user directly requests a specific creation, rename, update, removal, release, or installation and its scope is clear.

## Modify the Source

After confirmation:

1. Add or update a regression case that reproduces the required behavior through invariants instead of an exact preferred answer.
2. Make the smallest source change that covers the confirmed scope. Prefer removing or tightening existing text before adding instructions.
3. Update the Skill directory, frontmatter, UI metadata, references, catalogs, routing cases, validators, and cross-Skill references affected by a creation or rename.
4. Remove superseded names, rules, examples, and tests.
5. Keep substantial conditional guidance in routed references and keep the entrypoint concise.

## Select the Improvement

Validate the candidate against:

- repository structure and metadata checks;
- routing positive and negative cases;
- the original failure and adjacent counterexamples;
- fresh Codex, Pi, and Antigravity contexts without leaked expected answers;
- instruction overlap, contradictions, and context growth.

Retain the candidate only when it fixes the observed failure without weakening existing behavior. Return to the confirmation checkpoint when validation requires a different principle or broader scope.

For this Skill repository, run the repository validator after focused structure checks. Use a temporary Python environment when `PyYAML` is unavailable instead of changing the repository or global Python environment:

```bash
uv run --with pyyaml python scripts/validate_skills.py
```

## Release

For updates to `3AceShowHand/agent-skills`, complete this standing delivery sequence unless the user explicitly limits the task:

1. Confirm the changed behavior and run the required repository validation.
2. Review the staged diff and commit only the scoped changes. Use partial staging when a file contains unrelated work.
3. Push `main` for this repository, or the authorized branch elsewhere, and verify that its remote SHA contains the verified commit.
4. Install the changed Skills through the `skills` CLI from that published branch, tag, or revision, to Pi, Codex, and Antigravity.
5. Verify the installed files against the published commit and report the commit, pushed ref, installation source, and target agents.

A failed validation, commit, or push blocks installation. Report the failed step and preserve the work. A local-path installation is a development preview that requires an explicit preview request; it does not complete this repository's delivery sequence.

For an install-only request, use the requested published source without creating unrelated changes. Install and remove Skills only through the `skills` command; do not use installer Python scripts or manually copy files into agent directories.

Select the published ref containing the verified commit, for example:

```bash
skills add https://github.com/3AceShowHand/agent-skills/tree/<published-ref> -g -a codex pi antigravity --skill <skill-name> -y
```

- Treat the successful `skills add` summary and the universal installation path as the installation result. In this environment, `~/.agents/skills/<skill-name>` is available to Codex and Antigravity, and Pi symlinks to it; an `agents` field that lists only Pi does not prove that Codex or Antigravity is missing the Skill.
- Re-read the installed Skill through the next-turn Skill catalog when availability matters. Do not create a second copy under `~/.codex/skills` to compensate for the CLI's agent display.

Report the changed Skills, behavior and validation evidence, commit and remote state, installation command and target, preserved unrelated changes, and remaining uncertainty. Distinguish an explicitly scoped draft or preview from a completed release.
