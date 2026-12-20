# Editorial examples

These examples show why a change might help a reader. Apply the underlying
judgment to the actual audience and context.

## Explain an option

**Before**

> Choose another with `--home`.

**After**

> You can choose a different instance directory with the `--home` argument.

The revision names what changes and makes clear that the choice is optional.
In a compact command table, "Choose the instance directory" may be sufficient.

## Name what is being kept

**Before**

> Both histories are retained without limit by default.

**After**

> By default, the application keeps all saved graph revisions and execution
> records. You can limit how many it keeps with `max_revisions` and `max_records`.

The revision replaces an ambiguous reference with concrete names. The settings
belong in the sentence only when the surrounding material explains where to use them.

## Translate a mechanism into its effect

**Before**

> The update activates the revision through an atomic pointer switch.

**After**

> The application saves the new revision, then switches the `current` link to it
> in one step. The previous revision stays active until the new one is ready.

The revision explains what happens and why it matters. In a reference for systems
programmers, "atomic pointer switch" may already be the clearest description.

## Separate an action from its timing

**Before**

> Add `--verbose` to see live activity. The terminal prints the records directory
> and final status.

**After**, if this matches the implementation:

> You can add `--verbose` to see activity as it happens. With or without that
> option, the terminal prints the records directory when the run starts and a
> final status when it ends.

The revision answers two likely questions: whether the option is required and
when each output appears. Those facts need to be checked, not inferred from the
original wording.

## Preserve an important distinction

**Before**

> Existing inputs are preserved; subsequent initialization does not replace state.

**After**

> Running `init` again leaves existing input files in place. Editing the starting
> graph does not replace the instance's current saved graph.

The revision distinguishes prepared inputs from the working graph. This wording
is useful only for software that actually behaves that way.

## Make an everyday request direct

**Before**

> Participants are requested to provide notification of their availability by
> Friday so that seating arrangements can be finalized.

**After**

> Please let us know by Friday whether you can attend so we can plan the seating.

The request, deadline, and reason stay intact. The reader can understand the action
without translating abstract nouns into something to do.

## Keep a clear sentence

> If the model asks a question, type your answer and press Enter.

For a terminal interaction, this may already say everything the reader needs.
A selective review can leave it alone. More formal words or a longer explanation
would not automatically improve it.

## Keep the author's voice

> The operator is usually the human running the application.

"Usually" can be an intentional touch of humor or a meaningful qualification.
Do not replace it automatically with a more formal definition. Ask what the word
contributes before removing it.
