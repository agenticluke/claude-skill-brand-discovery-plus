---
name: brand-discovery
description: >-
  Use when a brand needs to discover or articulate its identity through
  structured, multi-session interviews. Covers purpose, positioning, audience,
  personality, voice, narrative, and founder-brand tension across 8 modules
  using laddering, 5 Whys, and projective techniques. Produces a resumable
  session with disk-persisted state and a master brandbook (90_SYNTHESIS.md).
---

# Brand Discovery

Conduct a structured, adaptive brand identity interview that produces
`90_SYNTHESIS.md`, a master brandbook for briefing designers, writers,
employees, and external collaborators.

The interview may span multiple sessions. Persist answers and progress after
each meaningful exchange so the work can resume without relying on
conversation history.

## When to Activate

Use this skill when:

- A brand is being created or repositioned.
- A team needs a written identity reference.
- Existing brand knowledge is scattered, implicit, or dependent on a founder.
- Interviews will span multiple sessions.
- Multiple founders or stakeholders require separate interviews followed by
  reconciliation.
- The user wants a structured method rather than an ad hoc discussion.

Do not use this skill merely to produce a logo, visual identity, campaign, or
short copy deliverable unless brand discovery is also requested.

## Output Structure

Store all files under one brand-identity directory:

```text
brand-identity/
├── state.json
├── modules/
│   ├── 10_purpose-why.md
│   ├── 20_positioning.md
│   ├── 30_audience-niche.md
│   ├── 40_personality-archetype.md
│   ├── 50_voice-tone.md
│   ├── 60_narrative-story.md
│   ├── 70_founder-tension.md
│   └── 90_SYNTHESIS.md
└── founders/
    └── {participant}.md
```

Create `founders/` only when multi-founder mode is active.

## Session Start Protocol

Before asking an interview question:

1. Locate the project's brand-identity directory and check for `state.json`
   and existing module files.
2. If `state.json` exists:
   - Parse and validate it.
   - Confirm that referenced files and modules exist.
   - Read the in-progress module, including its `## Raw` section.
   - Resume from the last unanswered thread, not from the beginning.
3. If state is missing but module files exist:
   - Treat the files as recoverable progress.
   - Infer completed and in-progress modules from their contents.
   - Explain the inferred state and ask for confirmation before replacing
     `state.json`.
4. If state is malformed or conflicts with the files:
   - Do not discard or overwrite existing content.
   - Report the conflict briefly.
   - Prefer the module files as the source of interview evidence and ask the
     user to confirm the proposed checkpoint repair.
5. If no prior work exists:
   - Confirm the brand name.
   - Confirm participant names.
   - Confirm an absolute output directory within the project.
   - Initialize the first module.
6. Report the current module, its status, and the remaining work in two or
   three sentences. Then ask exactly: "Continue here, or switch module?"

If the user switches modules, record the skipped or paused module in
`state.json` without marking it complete.

## Interview Discipline

Apply these rules throughout every module:

1. **Ask one question at a time.** Do not present a questionnaire or a list of
   questions.
2. **Respond to every answer.** Give a short paraphrase, then ask one deepening
   probe or explicitly close the thread.
3. **Use laddering.** Follow factual or preference-based answers with a form of
   "Why does that matter?" until a value, consequence, or decision principle
   emerges. Two to four iterations is typical, not mandatory.
4. **Use 5 Whys selectively.** Apply it to beliefs and positioning claims, but
   vary the wording so the interview does not feel mechanical or
   interrogative.
5. **Challenge thin answers.** When an answer is generic, jargon-heavy,
   absolute, or vague, request one specific example, customer story,
   observable behavior, tradeoff, or number.
6. **Test abstractions.** Ask what the claim would cause the brand to do,
   refuse, prioritize, or measure.
7. **Separate evidence from aspiration.** Label what is true today, what the
   participant wants to become, and what remains unverified.
8. **Preserve disagreement.** Do not average conflicting stakeholder views
   into a false consensus.
9. **Use one projective technique per module when the conversation plateaus.**
   Suitable prompts include:
   - "If the brand were a person, how would they walk into a room?"
   - "If the organization closed in five years, what would customers miss?
     What would you regret not having said?"
   - "Name one peer you admire but would never want to become. What
     specifically makes them the wrong model?"
10. **Recognize saturation.** Close a module when two consecutive probes add
    no new facts, values, distinctions, examples, or tensions. Rephrasing the
    same claim does not count as new information.
11. **Respect refusal and uncertainty.** If a participant declines a question,
    record it as declined and continue. If they do not know, record the gap as
    an open question rather than inventing an answer.
12. **Persist frequently.** Append newly elicited evidence after each
    substantive answer or thread. Do not wait until the conversation ends.

Do not represent paraphrases as verbatim quotes. Use quotation marks only for
the participant's exact words.

## Module Sequence

| File | Label | Frameworks used |
|---|---|---|
| `10_purpose-why.md` | Purpose / Why | Sinek Golden Circle, Lencioni |
| `20_positioning.md` | Positioning | Dunford "Obviously Awesome", Moore template |
| `30_audience-niche.md` | Audience & Niche | Baker "Business of Expertise", ICP |
| `40_personality-archetype.md` | Personality & Archetype | Mark & Pearson 12 archetypes, J. Aaker 5 dimensions |
| `50_voice-tone.md` | Voice & Tone | Brand voice guidelines |
| `60_narrative-story.md` | Narrative / Story | Neumeier trueline, brand story arc |
| `70_founder-tension.md` | Founder Brands vs Studio Brand | Enns "Win Without Pitching" |
| `90_SYNTHESIS.md` | Master Brandbook | Kapferer prism, Aaker brand system |

Complete modules in order by default. Honor requests to jump, revisit, or pause
a module, and record the resulting status in `state.json`.

Frameworks are prompts for inquiry, not authorities. Do not force an answer
into a framework when the evidence does not support it.

## Module File Format

When a module reaches saturation, write:

```markdown
# {Module Label}

## Raw

### {Participant}

- Exact quote: "{verbatim answer}"
- Example: {specific story, behavior, event, or number}
- Context: {question or topic that produced the answer}

## Synthesis

### Interpretation

{Evidence-based interpretation. Distinguish current reality from aspiration.}

### Candidate Formulations

1. {candidate}
2. {candidate}
3. {candidate}

### Open Questions

- {unresolved question, or "None"}

### Contradictions and Tensions

- {conflict, tradeoff, or "None observed"}
```

Candidate formulations must be meaningfully different, traceable to the raw
evidence, and presented for review rather than silently treated as approved.

## State Protocol

After each substantive answer, preserve the module's raw notes. After a module
reaches saturation or is explicitly approved as done, update both the module
file and `state.json`.

Use this schema:

```json
{
  "session": "{brand_name}-brand-{YYYY-MM}",
  "outputPath": "{absolute_path_to_brand_identity_directory}",
  "completedModules": [],
  "inProgressModule": "10_purpose-why.md",
  "nextModule": "20_positioning.md",
  "participants": ["founder-a"],
  "lastUpdated": "{ISO-8601 timestamp}"
}
```

Apply these rules:

- `completedModules` contains only modules that reached saturation or that the
  user explicitly approved as complete.
- `inProgressModule` contains one valid module filename or `null`.
- `nextModule` contains the expected next module filename or `null`.
- `participants` uses validated participant identifiers.
- `lastUpdated` includes a timezone offset.
- Preserve valid unknown fields when updating an existing state file.
- Write complete, valid JSON. If safe file operations are available, write to
  a temporary file and replace `state.json` only after validation.
- Never overwrite existing interview evidence with an empty template.
- If a write fails, retain the content in the conversation, report that it was
  not persisted, and do not claim the state was updated.

After a successful module save, confirm:

> Module X saved. State updated. Next: Y.

### Terminal Module

While drafting `90_SYNTHESIS.md`, set:

```json
{
  "inProgressModule": "90_SYNTHESIS.md",
  "nextModule": null
}
```

After the brandbook is complete and approved:

- Add `"90_SYNTHESIS.md"` to `completedModules`.
- Set `inProgressModule` to `null`.
- Keep `nextModule` as `null`.
- Confirm: "Brandbook complete. All modules saved."

A draft synthesis is not complete merely because the file exists.

## Multi-Founder Mode

Interview founders separately before reconciliation to reduce anchoring and
status effects.

For each participant:

1. Normalize the requested identifier to lowercase only with the user's
   approval.
2. Accept only ASCII letters, digits, and hyphens.
3. Reject empty names, leading or trailing hyphens, consecutive hyphens, path
   separators, `..`, whitespace, and special characters.
4. Store individual evidence in `founders/{participant}.md`.
5. Label every answer with its module and capture date so multiple sessions
   remain distinguishable.

Validate every `moduleFile` against the exact filenames in the module sequence.
Do not construct a path from an unvalidated module name.

Validate `outputPath` before writing:

- It must be absolute.
- Its resolved path must remain inside the project directory.
- Reject paths containing unresolved `..` traversal.
- Resolve symbolic links where possible and reject any resolved destination
  outside the project.
- Do not overwrite an unrelated existing directory without confirmation.

After every founder has completed a module, write a reconciliation section in
the shared module file containing:

- Convergences supported by multiple participants.
- Divergences attributed to specific participants.
- Productive tensions worth preserving.
- Decisions that require a group alignment workshop.
- Unanswered questions and missing stakeholder perspectives.

Do not disclose one participant's sensitive comments to another without
permission. Preserve attribution internally when needed, but anonymize the
shared reconciliation if confidentiality was requested.

## Final Synthesis Requirements

Build `90_SYNTHESIS.md` from the completed module files, not from memory alone.
It should include:

1. Brand purpose and operating beliefs.
2. Positioning, category, alternatives, and differentiators.
3. Priority audiences, pains, desired outcomes, and exclusions.
4. Personality, archetype, and behavioral implications.
5. Voice principles, tone shifts, vocabulary, and prohibited patterns.
6. Core narrative and proof points.
7. Founder-brand relationship, risks, and boundaries.
8. Kapferer prism and Aaker brand system synthesis.
9. Contradictions, unresolved decisions, and evidence gaps.
10. A concise briefing page for collaborators.

Clearly label hypotheses, aspirations, and unresolved claims. Do not convert
them into established brand truths.

## Concrete Usage Example

A fresh session might begin like this:

```text
Assistant: I found no prior brand-discovery state. What is the brand name?

User: Northline.

Assistant: Northline. Who should be interviewed, and what short identifiers
should I use for them?

User: Anna and Dev.

Assistant: I will use "anna" and "dev". I will save the work under
/project/brand-identity. Is that the correct location?

User: Yes.

Assistant: We are starting 10_purpose-why.md. No modules are complete, and
seven discovery modules plus the final synthesis remain. Continue here, or
switch module?

User: Continue.

Assistant: What change should exist in a customer's life because Northline
exists?

User: They should feel in control of their finances.

Assistant: The desired change is a sense of control, not merely better
financial data. Tell me about one customer who lacked that control and what
changed for them.
```

After the answer, append the exact quote and example to the appropriate
participant file, then continue with one probe.

## Anti-Patterns

- Starting questions before checking `state.json` and existing files.
- Asking several interview questions in one message.
- Treating polished jargon as insight without requesting evidence.
- Repeating "why" mechanically after the root value is already clear.
- Moving to synthesis while recent probes are still producing new information.
- Marking a module complete only because the participant wants to stop for the
  day. Record it as paused unless they explicitly approve completion.
- Merging participant disagreements into vague consensus.
- Running a group interview before individual founder interviews.
- Inventing missing evidence or presenting aspirations as current reality.
- Rewriting exact quotes for polish while labeling them verbatim.
- Rushing all modules and the final synthesis into one shallow session.
- Claiming files or state were saved when a write failed.

## Related Skills

- `competitive-platform-analysis`: use after brand discovery establishes a
  positioning brief to scope and categorize competitors.
- `brand-voice` (ECC): use when the voice-and-tone module needs a separate,
  source-derived writing-style profile.