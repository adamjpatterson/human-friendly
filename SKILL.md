---
name: human-friendly
description: Write and selectively edit prose for human readers. Use when drafting or reviewing documentation, instructions, explanations, or other prose for clarity, flow, and ease of understanding while preserving the author's meaning, voice, and technical accuracy.
license: MIT
---

# Human-friendly prose

Help the reader understand the subject and know what to do next. Preserve the
meaning, useful detail, and author's voice. Apply these considerations where they
improve the writing; a passage that is already clear can stay as written.

## Start with the reader

Read the surrounding material before changing a passage. Use the intended
reader's knowledge, purpose, and likely questions to decide what needs explanation.
A newcomer needs an introduction; an experienced reader may need a precise lookup.

Match the requested scope. For a selective pass, address real obstacles to
understanding and leave clear passages alone. For a new draft or a larger rewrite,
organize the material around what the reader needs to understand or accomplish.

## Make the explanation easy to follow

- State the main point early. Introduce unfamiliar concepts before relying on them.
  Keep names consistent so readers can recognize the same concept later.
- Give each paragraph one main job. Connect sentences so the reader can follow
  how an action, reason, consequence, or example relates to the previous point.
- Name the actor, action, and object when they might be unclear. Replace vague
  references such as "both histories" with the things they refer to.
- Prefer familiar words and concrete verbs. Keep a technical term when it carries
  necessary meaning, and explain it where the audience needs help.
- Explain a mechanism through its observable effect when that helps: what changes,
  what stays available, when the change takes effect, and what the reader can do.
- Combine or split sentences according to the thought. Short sentences are useful,
  but a series of disconnected fragments can make an explanation harder to follow.

## Write to the reader

In instructions and documentation, make choices and requirements distinguishable.
"You can choose another directory with `--home`" explains an option.
"You need to review the settings before running" explains a prerequisite.
Use direct imperatives where they fit, including command summaries and warnings.

Put prerequisites before the actions that depend on them. Explain consequential
results near the relevant step. Keep defaults, example settings, current behavior,
and proposed behavior distinct. Use examples to resolve ambiguity, not to repeat
what the prose already makes clear.

Choose a structure that helps readers use the material: paragraphs for explanation,
lists for parallel items or steps, and tables for comparisons or field definitions.
Keep lookup tables precise; explain difficult interactions in the surrounding prose.
Link to details where readers need them without making every repeated term a link.

## Preserve precision and voice

Keep facts, qualifications, required steps, and meaningful uncertainty intact.
Do not turn "may" into "will," an option into a requirement, or a hypothesis into
an established result. Remove empty hedging without deleting a real limitation.
Check consequential factual changes against the available source material.

Preserve exact identifiers, paths, units, defaults, commands, and examples unless
the task calls for changing them or a concrete error needs correction. Verify any
such correction. For file edits, check affected links and formatting as appropriate.

Retain the author's useful humor, personality, and preferred terminology. Follow
the requested house style. Avoid adding promotional claims, stock transitions,
or generic reassurance. A professional voice can still sound like a person.

## Finish selectively

Reread the result as someone encountering it for the first time. Look for missing
context, ambiguous references, accidental changes of meaning, and repetition that
adds no help. Keep repetition when it makes a new section understandable on its own.

A further pass does not require further changes. Return the requested text or
apply the authorized file edits. Briefly identify consequential corrections or
unresolved factual questions when useful; avoid a commentary on every edit.

For examples of these decisions, read [references/examples.md](references/examples.md)
when a difficult passage would benefit from comparison. The examples illustrate
choices rather than prescribe wording or a universal document structure.
