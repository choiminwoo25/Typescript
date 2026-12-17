# Feature Delivery Cycle

Use this reference after the user asks to select and develop a feature from an existing project's unfinished work.

## 1. Inspect before asking

- Find and read applicable `AGENTS.md` or equivalent project instructions.
- Read the referenced gap report and inspect the source files for likely candidates. Check current implementation and repository state so stale report entries are not presented as facts.
- Identify dependencies, known constraints, and existing work. Do not edit files during discovery.

## 2. Propose a feature

Present a short ranked set of unfinished feature candidates found in the gap report. For each, state the user-facing outcome, evidence from the current code/report, and the main scope or dependency. Recommend one with a concrete reason, then ask the user to select or redirect. Do not begin feature implementation before the user chooses.

If the gap report has no viable unfinished item, explain what the report and code show and ask how the user wants to proceed rather than inventing a feature.

## 3. Clarify requirements

After selection, inspect the selected flow and its connected code. Ask about missing product behavior whose answer could change the implementation, and continue independent read-only investigation while awaiting answers. Ask one focused question at a time where practical. If applicable project instructions require a minimum number of choices, follow them; otherwise prefer an open question and offer a recommendation when useful.

Clarify relevant cases such as success and failure outcomes, access and permissions, empty/loading/error states, persistence, navigation, and non-goals. State sensible implementation defaults as proposals, not as user decisions. Keep asking until a capable implementer can plan the behavior without guessing about material requirements.

## 4. Choose an approach and approve the design

- Invoke `superpowers:brainstorming` before creative product or implementation decisions.
- Once the product behavior is understood, present two or three viable implementation approaches in a separate message. Explain their tradeoffs in terms of the inspected project and recommend one. Ask the user to choose.
- Write the design document in the project's established location (normally `docs/superpowers/specs/YYYY-MM-DD-<feature>-design.md`). Include intent, goals, non-goals, constraints, considered approaches and selection, behavior, and completion criteria.
- Show the completed design and wait for explicit approval before writing an implementation plan or changing feature code. If the scope grows into independent projects, split the work and agree on an order first.

## 5. Plan and get plan approval

- After design approval, invoke `superpowers:writing-plans` as the next workflow skill.
- Save the plan in the project's established location (normally `docs/superpowers/plans/YYYY-MM-DD-<feature>.md`). Name files, interfaces, implementation steps, and verification commands concretely.
- Present the plan and follow `writing-plans`' handoff instructions. Do not implement until the plan has the required user review/approval and an execution method is clear.
- Do not dispatch subagents unless the user or applicable instructions explicitly authorize delegation. Prefer in-session execution otherwise.

## 6. Mark work and implement

When implementation begins, update the selected gap-report entry to the project's in-progress convention. For reports using the user's convention, change the unchecked marker to `[-]` and label it `작업 진행 중`; keep the report's existing formatting and update only the relevant item(s).

Use the implementation workflow selected in the plan. Apply relevant skills such as `superpowers:test-driven-development`, `superpowers:executing-plans`, or `superpowers:subagent-driven-development` when their conditions apply and delegation is authorized. Follow project-specific design, dependency, security, and test requirements. Preserve unrelated user changes.

If requirements change materially during implementation, stop the affected work, explain the impact, and return to the design conversation for approval before proceeding.

## 7. Verify and close the report

- Run the verification specified by the approved plan and any relevant project checks. Use `superpowers:verification-before-completion` before claiming success.
- Fix issues within scope and repeat relevant verification. If something cannot be verified, say exactly what was and was not checked.
- Mark the gap-report item complete only when implementation meets its accepted completion criteria and verification supports that claim. If incomplete or blocked, leave an accurate in-progress status and explain why.
- Review the diff and report for stale claims, unintended scope, leaked secrets, and status accuracy.

## 8. Show the result and close the chat

Give the user a direct way to try the feature: the route or entry point, prerequisites, and a short sequence of actions with expected outcomes. If a running app or UI surface is available and appropriate, open or display the relevant result so the user can try it. Do not imply a live preview exists when it does not.

Finish with a concise report covering what changed, files, verification results, remaining limitations, and how to test the feature. Then rename the current Codex chat to a concise feature-focused title using the available chat-management capability. If renaming is unavailable or fails, say so briefly; do not claim it was renamed.
