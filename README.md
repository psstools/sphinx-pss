# sphinx-pss

Sphinx support for autodocumenting Accellera PSS (Portable Test and Stimulus
Standard) source.

`sphinx-pss` documents PSS the way `sphinx.ext.autodoc` documents Python:
declarations and doc comments are pulled directly from PSS source via
[`pssparser`](https://github.com/psstools/pssparser), and rendered through a
custom `pss` Sphinx domain.

**Documentation:** <https://psstools.github.io/sphinx-pss/>

This action, with ordinary comments:

```pss
// Consume a buffer produced by a transfer.
//
// The mirror of Xfer: it takes the buffer as an input, which is what
// makes the two actions schedulable as a producer/consumer pair.
action Check {
    // The buffer to verify.
    input DmaBuf in_b;
}
```

becomes this entry, where `DmaBuf` links to its own:

![The generated entry for the action Check: its description, and its input in_b of type DmaBuf](https://raw.githubusercontent.com/PSSTools/sphinx-pss/main/docs/images/entry.png)

Beyond declarations, it draws activity diagrams and programming-step tables,
merges what `extend` statements add into a type's entry, and warns when a
comment names something the code no longer declares.

## Programming steps

A `/// Step: <title>` comment in a function body or `exec` block marks a step
of a device-programming procedure. `pss:steps` renders the steps as a numbered
table, the way a vendor programming guide lists them. Conditions and loops
appear as rows, and a called function's steps nest under the step that calls
it. Numbers are generated, in decimal (1, 1.1) or outline (1, a), i.) style.
`:format: flowchart` draws the same steps as a flowchart, with Graphviz or
Mermaid. For a codebase that already writes `// Step: …`, an opt-in
`pssparser` checker (`SPSS001`) lists the comments to convert.

```rst
.. pss:steps:: eth_pkg::init_eth
   :numbering: outline
   :format: both
```

The table it makes from the
[Ethernet bring-up example](https://psstools.github.io/sphinx-pss/examples/steps.html):

![A numbered table of steps; the steps of called functions are nested under the step that calls them](https://raw.githubusercontent.com/PSSTools/sphinx-pss/main/docs/images/steps.png)

See [programming steps](https://psstools.github.io/sphinx-pss/usage/steps.html) and
[diagrams](https://psstools.github.io/sphinx-pss/usage/diagrams.html).

## Activity diagrams

`pss:activity-diagram` draws an action's activity as a UML activity diagram,
with forks and joins for `parallel`, decisions for `select`, `if` and `match`,
frames for loops, and each traversal linked to the action it runs.
`:activity-diagram:` on `autopssaction` puts it in the action's entry.
Programming steps marked in the activity become labelled regions of it.

```rst
.. pss:activity-diagram:: xfer_pkg::dma_c::xfer
   :depth: 2
```

An action's source, the directive, and the diagram it draws:

![PSS source of the action xfer, and its activity diagram with a fork, a join and a decision](https://raw.githubusercontent.com/PSSTools/sphinx-pss/main/docs/images/activity.png)

See [activity diagrams](https://psstools.github.io/sphinx-pss/usage/activities.html).

## Status

Early development: options and output may still change between releases. See
`CHANGELOG.md`.

## Requirements

- Python 3.10+
- Sphinx 8+
- [`pssparser`](https://psstools.github.io/pssparser/) 3.1.0 or later,
  installed automatically. It has wheels for Linux, Windows and macOS on Apple
  silicon; elsewhere it must be built
- [`pygments-pss`](https://psstools.github.io/pygments-pss/), installed
  automatically — it provides the `pss` Pygments lexer

## Syntax highlighting

PSS code blocks highlight with no configuration: `pygments-pss` registers the
`pss` lexer through a `pygments.lexers` entry point, so Pygments finds it
everywhere it looks. That includes `pygmentize`, MkDocs and plain docutils, not
only Sphinx — a project that wants highlighting and nothing else can depend on
`pygments-pss` alone.

## Quick start

```bash
pip install sphinx-pss
```

```python
# conf.py
extensions = ["sphinx_pss"]

pss_source_dirs = ["../model"]
```

```rst
.. autopsspackage:: dma_pkg
   :members:
```

## License

Apache-2.0. See `LICENSE`.
