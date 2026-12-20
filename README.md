# Human Friendly

An agent skill for writing and editing prose that people can follow.

Human Friendly helps an agent make explanations clearer while preserving your
meaning, useful detail, and voice. You can use it for documentation, instructions,
emails, or other prose. It supports both new drafts and selective reviews of
existing writing.

A review does not have to produce a rewrite. If a passage already works for its
readers, the skill encourages the agent to leave it alone.

## An example

Before:

> Participants are requested to provide notification of their availability by
> Friday so that seating arrangements can be finalized.

After:

> Please let us know by Friday whether you can attend so we can plan the seating.

The request, deadline, and reason stay the same. The reader can see what to do
without having to translate formal wording into an action.

## Install the skill

You can use your agent's skill installer or copy the `human-friendly` directory
into one of its supported skill locations. Keep `SKILL.md`, `references/`, and
`LICENSE` together. The installation location depends on your agent and whether
you want the skill available in one project or across your projects.

The skill contains Markdown instructions and examples. It has no scripts or
package dependencies to install.

## Use the skill

Once installed, you can ask your agent to use Human Friendly for a particular
file or passage:

```text
Use the human-friendly skill to review README.md. Make changes only where they improve clarity, and preserve my meaning and voice.
```

For a new document, you can describe the audience and purpose:

```text
Use the human-friendly skill to write a setup guide for developers trying this application for the first time. Explain what they need before they start and what each step does.
```

You can also specify a narrower scope, such as reviewing one section, explaining
a difficult term, or checking whether a sequence of instructions is easy to follow.
Your preferred tone and terminology remain part of the request.

## How it works

The skill asks the agent to consider what the reader knows and what they need to
understand or do next. It focuses on:

- Introducing unfamiliar concepts before relying on them.
- Connecting ideas and making vague references concrete.
- Explaining actions, choices, and requirements in plain language.
- Preserving technical accuracy, meaningful qualifications, and the author's voice.
- Choosing paragraphs, lists, or tables according to what helps the reader.

These are editorial considerations, not a fixed document template. Technical
terms can stay when they are useful. Repetition can stay when it helps a section
make sense on its own. Humor and personality can stay too.

The [skill instructions](SKILL.md) describe the approach. The
[editorial examples](references/examples.md) show when a change may help and when
leaving a sentence alone is the better choice.

## License

Human Friendly is available under the [MIT License](LICENSE).
