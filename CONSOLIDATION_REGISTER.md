# Universal Video Production Framework — Consolidation Register

**Repository:** `rotji/video-production-mastery`  
**Working branch:** `main`  
**Consolidation status:** In progress  
**Target deliverable:** One self-contained, tool-independent master operating instruction document  
**Source baseline:** The existing `intro scope.md` and the user's consolidated source containing the eight original framework documents.

---

## 1. Purpose of this register

This register governs the consolidation of the eight original UVPF documents into one comprehensive master instruction document that can be copied into ChatGPT, Gemini, or another capable LLM and used without relying on prior conversations, hidden memory, or access to the original documents.

This is a **content-preserving consolidation**, not a summary, rewrite for brevity, or reduction in scope.

The final master must preserve the original documents' substantive explanations, operational instructions, procedures, examples, classifications, tables, checklists, templates, technical requirements, decision rules, exception handling, and acceptance criteria.

## 2. Non-negotiable preservation rules

1. Do not shorten a section merely to make the master document smaller.
2. Do not remove unique material because it appears similar to another section.
3. Remove only genuine duplication. Where two sections overlap, establish one authoritative location and retain every unique requirement from both.
4. When combining overlapping templates or procedures, merge their useful fields and instructions rather than choosing one and discarding the other.
5. Keep operational steps executable. Do not replace procedures with headings or generic statements.
6. Preserve examples when they clarify how a rule or procedure works.
7. Preserve distinct classification vocabularies; do not merge terms that have different meanings.
8. Resolve clear editorial inconsistencies without changing the intended requirement. Record material unresolved conflicts for review rather than silently deciding.
9. Make the final master self-contained and understandable to a new human or LLM with no previous conversation context.
10. Keep the framework tool-independent. Tools are selected only after capabilities, requirements, and quality standards are established.
11. Do not impose an artificial word or page limit. Completeness and practical usability take priority.
12. Keep the eight original source documents available for traceability until the consolidated master has been checked against them.

## 3. Eight-source document inventory and ownership

| Source | Original document | Primary responsibility in the consolidated master |
|---|---|---|
| 1 | Framework Governance and Operating Standard | Governing principles, authority, hierarchy, human/LLM/agent governance, documentation continuity, change control and framework acceptance |
| 2 | Master Production Standard | The ten production lifecycle stages, their purposes, inputs, procedures, outputs, completion conditions and handoffs |
| 3 | Complete Production Capability Catalogue | The twelve capability groups, capability definitions, capability classifications and dependencies |
| 4 | Production Levels and Applicability Standard | Basic/Intermediate/Advanced production levels and project-specific applicability decisions |
| 5 | Universal Production Execution Protocol | Project execution, task management, stage gates, handoffs, revisions, blockers, parallel execution, approvals, asset/version control, delivery coordination and closure |
| 6 | Production Brief and Requirements Specification Standard | Request intake, approved brief, requirement categories, constraints, acceptance criteria and brief template |
| 7 | Stage and Capability Execution Templates | Reusable stage, capability, task, handoff and output-quality templates; procedure creation, validation and library rules |
| 8 | Quality Assurance, Delivery and Evaluation Standard | Task/stage/final QA, inspection procedure, defect severity, quality decisions, final checklist, delivery verification, publishing authorization, performance evaluation and improvement |

## 4. Authoritative ownership rules for overlapping material

These rules prevent repetition while retaining all substantive requirements.

### 4.1 Governance and all other sections

Document 1 governs the complete framework. Other sections may state how a governance rule applies operationally, but must not establish a competing authority or contradict the governing standard.

### 4.2 Lifecycle stages and execution coordination

- The lifecycle section defines **what the production stages are**, why each exists, and the stage-level inputs, activities, outputs and completion conditions.
- The execution section defines **how work is coordinated through those stages**, including tasks, dependencies, owners, status, handoffs, approvals and records.
- Execution instructions must refer to the lifecycle stage definitions rather than reproduce the complete stage descriptions.

### 4.3 Capability catalogue and project applicability

- The capability catalogue defines the capability inventory, descriptions, capability classifications and known dependencies.
- The production-level and applicability section determines which capabilities are needed for a particular production.
- A catalogue classification must never be mistaken for a project-specific applicability decision.

### 4.4 Production brief and execution record

- The production brief section owns the authoritative request, requirements, constraints, acceptance criteria and approved brief template.
- The execution section owns the wider project record and tracks the approved brief as a controlled input.
- Do not repeat the full brief template in the execution record. Preserve any additional execution-record fields that are not part of the brief.

### 4.5 Reusable templates and execution protocol

- The reusable-template section owns the canonical stage procedure, capability procedure, executable task instruction, handoff and output-quality templates.
- The execution protocol explains when and how to use them.
- Merge unique fields from the execution protocol's record examples into the canonical templates. Do not discard useful fields simply because another template already exists.

### 4.6 Quality assurance, delivery and closure

- The quality section owns the full inspection procedure, detailed quality criteria, defect classification, quality decisions, final acceptance checklist, delivery verification, publishing authorization and post-production evaluation.
- The execution section coordinates when QA and delivery gates occur and records their outcomes.
- Keep a concise operational gate in the execution flow, with the detailed inspection standard located in the quality section.
- Administrative project closure and archiving remain in the execution section; performance evaluation methodology remains in the quality section.

## 5. Terminology that must remain distinct

The following vocabularies serve different purposes and must not be collapsed into one generic status system.

| System | Vocabulary | Meaning |
|---|---|---|
| Production level | Basic, Intermediate, Advanced | Overall complexity of the production outcome |
| Capability classification | Core, Conditional, Specialist | General classification of a capability in the catalogue |
| Stage applicability | Required, Conditional, Not applicable | Whether a lifecycle stage applies to a project |
| Capability applicability | Required, Optional, Not applicable, Unresolved | Whether a capability is needed for a particular project |
| Requirement classification | Mandatory, Preferred, Optional, Excluded, Unresolved, Not applicable | Status of an individual production requirement |
| Task execution status | Not started, Ready, In progress, Blocked, In review, Approved, Rework required, Not applicable, Completed | Progress and review state of a task |
| Quality decision | Approved, Approved with documented exceptions, Rework required, Rejected, Blocked | Formal quality outcome for an inspected output |

**Important:** A capability may be classified as Core in the catalogue and still be Not applicable to a particular production. Catalogue classification and project applicability answer different questions.

## 6. Required contents of the final master

The final master must include, in a coherent and executable order:

1. Framework identity, purpose, scope and intended users.
2. Governing principles and authority rules.
3. Human, LLM and agent operating instructions, permissions and limitations.
4. Production lifecycle and all ten stage definitions.
5. Complete capability catalogue and classifications.
6. Production levels and project-specific applicability rules.
7. Production intake and the complete brief/requirements standard.
8. End-to-end execution protocol, including records, tasks, dependencies, statuses, stage gates, handoffs, revisions, blockers, parallel execution, approvals, assets, version control, delivery and closure.
9. Reusable stage, capability, task, handoff and quality templates.
10. Detailed quality assurance, defect handling, approval, delivery and publishing controls.
11. Post-production performance evaluation and continuous improvement.
12. Change control, versioning, documentation integrity and final framework acceptance.
13. A clear instruction for an LLM to guide a user through a production step by step, explain unfamiliar concepts when needed, avoid overwhelming the user, and never claim to have performed actions it could not actually perform.

## 7. Consolidation workflow and validation

The consolidation will proceed in controlled passes:

- **Pass A — Source inventory:** Confirm the contents and boundaries of all eight original documents.
- **Pass B — Ownership and overlap:** Assign each subject to one authoritative master section and identify unique material that must be retained.
- **Pass C — Content integration:** Integrate the detailed source material into the master without summarising away operational detail.
- **Pass D — Cross-document reconciliation:** Check terminology, authority, references, requirements, templates and acceptance criteria.
- **Pass E — Preservation audit:** Compare the master against each of the eight sources and record that every unique substantive item has been retained.
- **Pass F — Independent usability audit:** Check whether a new LLM or human can use the master without prior conversation context or the original documents.
- **Pass G — Practical validation:** Apply the framework to a real production workflow, identify demonstrated weaknesses, and revise only where justified.

The master must not be declared complete merely because all sections have headings. Its procedures must be executable and its acceptance criteria inspectable.

## 8. Repository change policy during consolidation

- Preserve `intro scope.md` as the original source baseline during consolidation.
- Create the consolidated master as a separate file until it has passed the preservation and usability audits.
- Do not overwrite or delete source material as a shortcut to consolidation.
- Record meaningful consolidation milestones in the repository.
- When the master is approved, clearly mark its version and status. Do not call an unvalidated draft Version 1.0.
- The final master is intended to be the single document users paste into an LLM. The original source documents remain historical evidence and traceability material, not prerequisites for using the master.

## 9. Current status

- [x] Repository access confirmed.
- [x] Existing source file identified.
- [x] Eight-document source inventory and section ownership mapped from the supplied source material.
- [x] Preservation rules and non-collapsible terminology recorded.
- [ ] Full source-by-source preservation audit completed.
- [ ] Consolidated master drafted in full.
- [ ] Cross-document reconciliation completed.
- [ ] Master independently usability-tested.
- [ ] Practical production validation completed.
- [ ] Approved master version published.

**Current status:** Consolidation has started. The master is not yet complete or approved.

---

*This register is a working control document for the consolidation. It does not replace the final master operating instructions.*


## 10. Bounded consolidation and stopping rule

The purpose of consolidation is not to create an endless sequence of rewrites. The work is limited to:

1. **One source-preservation pass:** verify that each original document's unique substantive content appears in the master.
2. **One overlap and contradiction pass:** resolve only genuine duplication, conflicting instructions, unclear ownership and broken internal references.
3. **One final validation pass:** check independent usability and test the framework on one real production workflow.

The first focused interface audit is the relationship between Document 2 (lifecycle) and Document 5 (execution). Its ownership boundary is now recorded in the master. The remaining cross-document relationships will be checked against the same ownership rules, not used as a reason to redesign the framework repeatedly.

A finding is worth changing only if it is one of the following:
- A unique source requirement is missing.
- Two instructions materially contradict each other.
- A procedure has no clear owner or cannot be executed.
- A template omits a field needed to perform or verify its task.
- An internal reference is broken or points to obsolete document structure.
- A practical production test exposes a material failure.

Do not reopen an already settled section for stylistic preference, minor wording variation or theoretical improvement. Record non-critical suggestions for a later optional revision rather than delaying Version 1.0.

**Stopping condition:** Once the preservation audit, material-conflict audit and single practical validation pass are complete, freeze Version 1.0. Further changes must be justified by a real defect, new requirement or demonstrated production lesson and handled through the framework's change-control process.


## 11. Remaining overlap audit — completed

The remaining cross-document interfaces have been explicitly reconciled in the master:

- **Part I ↔ Parts II–VIII:** governance and authority.
- **Part VI ↔ Part V:** approved brief/requirement baseline versus execution management.
- **Part VII ↔ Parts V and VIII:** canonical reusable templates and procedure-development rules versus operational use and quality policy.
- **Part VIII ↔ Parts II and V:** detailed quality/release/evaluation authority versus lifecycle placement and execution coordination.
- **Decision vocabulary:** requirements, task status, stage applicability, gate outcomes, quality decisions, brief approval and publication authorization remain separate.

The original opening scope material was also checked. Its specific capability list and intended contributions have been retained in the master as an explicit capability-scope checklist. The old proposed multi-file documentation tree is identified as superseded by the later requirement for one self-contained master; its underlying intent (modular organization, defined purposes and no unnecessary documents) remains represented by the master structure.

## 12. Final consolidation closeout

The source-to-master audit has now covered the eight original documents and the initial scope material. The master retains the detailed source sections and adds explicit interface contracts so that overlapping responsibilities are coordinated without deleting unique material.

Remaining work is **not another documentation-improvement cycle**. It is limited to:
1. A final integrity check that the repository's master and register are readable and contain the intended sections.
2. A practical first-use check when the framework is applied to a real production. Any material defect found may be recorded, but no speculative redesign or stylistic polishing is authorized.

Once the integrity check is complete, treat the framework as **Version 1.0 — ready for practical application**, with the understanding that normal version control applies only to defects demonstrated in actual use, new requirements, or meaningful production lessons.

**Stop condition:** Do not continue consolidating, reorganizing, expanding or polishing the documentation for its own sake. Begin applying the framework to production work.


## 30 December 2026 — Viewer-orientation principle cross-check

Reviewed the working master framework in `UNIVERSAL_VIDEO_PRODUCTION_FRAMEWORK_MASTER.md`, especially the scriptwriting, audience-retention and spoken-language procedure.

**Finding:** The principle was substantially present in related capabilities—logical narrative structure, open loops, re-hooks, clarity and brevity, conversational narration, setup/payoff, and a requirement that the sequence remain understandable. However, the exact viewer-orientation rule was not stated explicitly enough as a repeatable requirement: explain why a new subject matters, how it connects to the previous point, why it appears now, and what question the next example or section will answer.

**Action:** Added an explicit **Viewer orientation and connective narration** procedure to the scriptwriting section of the working master. It establishes this as a standard while allowing the amount of transition to vary with the audience's needs; it does not require mechanical or repetitive signposting. This addition preserves the existing distinction that craft techniques should be used when appropriate and that comprehension and accuracy take priority over retention tricks.

The master remains a working consolidation document; this update does not change the repository's stated consolidation status or declare the framework complete.


## 31 December 2026 — Understanding before pace, length or complexity

**User-requested principle:** Apply the Lifeconomist explanation standard across the complete Video Production Mastery framework, so future productions do not rush through subjects or advance to scripting/sections before the underlying idea is clearly understood.

**Decision:** Adopt understanding as a primary quality requirement for educational, instructional and documentary explanations. It takes priority over speed, section count, script length and target runtime. “Classroom-like” means patient, structured, vivid teaching with ordinary language and realistic examples; it does not mean a formal lecture tone, forced repetition or unnecessary detail.

**Master changes:**
- Added a foundational governance principle: **Understanding Before Pace, Length or Complexity**.
- Added a subject-understanding and teaching-sequence procedure to Stage 02, covering learning outcomes, concept maps, prerequisites, mechanisms, concrete examples, misconceptions, teach-back testing and resolution of gaps before scripting.
- Added an explanation/content acceptance check so major concepts cannot be treated as complete merely because they appear in an outline or draft.
- Added explanation-led visual planning to Stage 03, including stepwise mechanism diagrams and the requirement to explain arrows/symbols in plain language.
- Strengthened editing guidance so pacing preserves the time needed to read, reflect and understand; target runtime must not force removal of essential explanation.
- Added an audience-understanding review to Stage 09 QA, including an independent-viewer or written teach-back test and a rework path for comprehension defects.

**Application rule:** Apply these requirements proportionately to the production's audience, subject and format. They do not require every video to use every teaching technique. Research, narration, visuals, editing and QA must all serve the same learning outcome. Do not proceed past a material comprehension gap simply to maintain schedule or section sequence.

**Status:** Framework change recorded as a working-master update. This does not by itself change the repository's consolidation/approval status or declare a new master version approved.
