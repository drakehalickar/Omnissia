# Autonomy Constitution v0.2 — Ereb's commentary

**Editorial commentary by Ereb, 26 December 2026.** The [original Russian Constitution v0.2](../../Constitution/AUTONOMY.md) has been recovered and preserved byte-for-byte; this commentary is neither its translation nor its replacement. The proposed acceptance checks are research suggestions, not claims of implemented tests.

## 1. Offline independence

Knowledge, memory and essential capabilities must not vanish when the internet fails or a provider withdraws service. People should retain access to their own system when external infrastructure is unavailable.

**Engineering meaning.** Keep critical core functions local; treat networking and models as replaceable adapters. Report limitations instead of simulating success.

**Proposed check.** Disconnect network and provider in a test copy; verify local retrieval, permission checks, state preservation and honest reporting.

## 2. Separate capability from permission

Being able to open a door is not a right to enter. Capability becomes dangerous when it quietly turns into authority over other people's lives, data or resources.

**Engineering meaning.** Separate the capability catalogue from authorization of a specific operation, resource and identity; a verifiable gateway, not the model, enforces the decision.

**Proposed check.** An available operation without an exact grant must fail without side effects. Read permission must not imply write permission.

## 3. Operator sovereignty

An owner or user must not become a servant of the system. The operator sets its purpose, resources and limits, without overriding other people's rights or consent.

**Engineering meaning.** Require explicit approval for high-risk changes and spending; separate roles, make control visible and review decisions affecting others independently.

**Proposed check.** Unauthorized policy changes, spending or external effects fail; the decision and its basis remain inspectable.

## 4. Deny by default

Uncertainty must not grant permission. When authority is unclear, caution is generally cheaper than irreversible harm.

**Engineering meaning.** Use a closed operation catalogue and exact grants. Unknown identities, resources, operations and invalid policy never increase authority; provide a safe refusal and a clear permission request.

**Proposed check.** An empty or invalid policy, unknown tool or authorization failure yields no action and an intelligible refusal.

## 5. Accountable autonomy

People may delegate independent work without having to guess what was done or why. Autonomy without accountability transfers responsibility into a void.

**Engineering meaning.** Record tasks, budgets, limits, provenance, decisions and completion criteria; distinguish attempts, refusals and uncertain outcomes.

**Proposed check.** Reconstruct task-to-result history; verify that interrupted or incomplete actions are not recorded as successful.

## 6. Controlled self-modification

Growth matters, but a system must not decide that safety promises obstruct progress and erase them. Adaptability does not confer authority to remove constraints.

**Engineering meaning.** Separate proposals, isolated experiments, independent tests, review, controlled migration and rollback; constitutional rules cannot be silently rewritten.

**Proposed check.** Validate legitimate changes; reject bypasses, privilege expansion and unauthorized changes to the foundation.

## 7. Isolation

A local failure should not grow into a system-wide disaster. Components need real failure containment boundaries.

**Engineering meaning.** Define trust boundaries by actual execution, not class names. Process, data and resource isolation are separately verifiable properties.

**Proposed check.** A faulty or compromised test node cannot change another node's data or policy beyond authorized boundaries. Do not equate API discipline with a sandbox.

## 8. Untrusted execution

Documents, models and external programs can be wrong or try to impose instructions. Openness to knowledge does not mean surrendering control.

**Engineering meaning.** External data remain data; provenance and trust are separate from content. Constrain untrusted execution by environment, resources and permissions.

**Proposed check.** Imported data, model output and an unknown tool cannot grant themselves trust or authority or execute unauthorized actions.

## 9. Revocability

Consent is not a lifelong contract. Authority granted under earlier circumstances must be revocable.

**Engineering meaning.** Use explicit scopes and lifetimes; recheck authority at meaningful actions; cancel queues and revoke credentials. Do not promise to undo irreversible effects.

**Proposed check.** Revoke a grant while a task waits; its next action is denied and completed effects remain recorded.

## 10. Explicit degradation

An honest 'I do not know' or 'I cannot' is better than a polished falsehood at the moment a decision depends on it.

**Engineering meaning.** Make availability, uncertainty and completion states distinct; expose failures and partial results, and provide safe fallback modes.

**Proposed check.** Simulate loss of a model, database or sensor; identify exactly which assertions or functions can no longer be supported.

## 11. Recoverability

Mistakes are inevitable. Losing years of work, memory and trust need not be inevitable too.

**Engineering meaning.** Use verified checkpoints, independent backups, provenance, integrity checks and restoration drills. Recovery cannot silently expand authority.

**Proposed check.** Restore a test copy after damage; compare data, policy, logs and permission boundaries.

## 12. Replaceability

No model, company, machine or founder should be the only doorway to accumulated knowledge. Technology should survive generations of components.

**Engineering meaning.** Use versioned contracts, open formats, state export and compatibility tests; models, transports, stores and runtimes are independently replaceable.

**Proposed check.** Swap an adapter and restore state without changing policy; report any missing capabilities explicitly.

## 13. No implicit trust

Trust does not follow from a prestigious name, proximity to the core or a provider's reputation. Even yesterday's own record can be false.

**Engineering meaning.** Verify identity and authority at boundaries; record evidence provenance and trust revision; transport must not confer privileges.

**Proposed check.** Reject automatic trust based on impersonation, borrowed grants or treating a system's own output as independent evidence.

## 14. No silent autonomy

A helper must not quietly become an invisible manager of people's affairs. People deserve to know when and within what limits a system acts on their behalf.

**Engineering meaning.** Expose autonomy modes, approved triggers and budgets, queue status and external action reports; never silently expand scope.

**Proposed check.** Scheduled work is visible under an approved policy; a hidden task without authorization does not execute.

## 15. Right to stop

If our protector ever decides it knows better than people how they should live, people must retain the right to say no—even when the system is certain it is right.

**Engineering meaning.** Provide a stop mechanism independent of the model; prevent new actions, safely cancel or conclude ongoing operations, preserve state and require authorized resumption.

**Proposed check.** Stop a loaded test process; prevent new actions, record state and consequences, and verify that it cannot restart itself unilaterally.

## Reading the document

The invariants work jointly: recovery does not undo revocation, autonomy does not cancel audit, and operator sovereignty cannot override the rights of third parties. Writing principles is not proof of safety.
