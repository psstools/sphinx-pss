# Getting started

## Install

```console
$ pip install sphinx-pss
```

You need Python 3.10 or later; Sphinx 8 or later is installed if you don't
have it. The command also installs
[`pssparser`](https://psstools.github.io/pssparser/), which reads the PSS
source. It has prebuilt wheels for Linux (x86-64 and ARM), Windows and macOS on
Apple silicon. On another platform, build `pssparser` first, following its own
README.

To check the install, print the version of the parser it uses:

```console
$ python -c "from sphinx_pss._capability import check_pssparser as c; print(c())"
3.9.0
```

If the installed `pssparser` is too old to read doc comments properly, the
build stops and says so, rather than leaving text out.

Syntax highlighting for `pss` code blocks comes from
[`pygments-pss`](https://psstools.github.io/pygments-pss/), which
installs alongside this package and needs no configuration.

## Minimal `conf.py`

```python
extensions = ["sphinx_pss"]

# Where your PSS sources live. Relative paths resolve against the directory
# containing conf.py.
pss_source_dirs = ["../model"]
```

That is the whole required configuration. Every other value has a working
default; see {doc}`usage/directives` for the full list.

Two notes about how sources are handled:

- **The whole project is parsed once, as one unit**, at the start of the build,
  so an `extend` in one file shows up in the entry of a type from another.
- **The sources must link.** An unknown type, for example, stops the build. If
  your model can't link yet, set `pss_tolerate_link_errors = True`: the build
  then documents declarations and doc comments, without cross references,
  `extend` merging or diagrams, and a warning says so.

## Your first page

Write a doc comment above a declaration:

```pss
package dma_pkg {

    // The DMA controller.
    component Dma {

        // Program a single DMA transfer.
        //
        // Claims a channel for the duration of the transfer and produces a
        // filled buffer for a downstream consumer.
        action Xfer {
            // The filled destination buffer.
            output DmaBuf out_b;

            // Transfer length in bytes.
            rand int len;
        }
    }
}
```

and point a directive at it:

```rst
.. autopssaction:: dma_pkg::Dma::Xfer
   :members:
```

The result is on {doc}`examples/sample` — that page is built by this extension
from a real source file in the repository, so it is also how the project tests
itself.

PSS qualified names use `::` throughout, exactly as in source. A directive
argument, a cross-reference target, and a name in a warning message are all the
same string.

## Referring to things

```rst
The :pss:action:`dma_pkg::Dma::Xfer` action fills a :pss:buffer:`DmaBuf`.
```

A role links to an object that some page documents. A bare name works when only
one documented object has it. Otherwise the build lists the candidates rather
than picking one:

```text
WARNING: ambiguous PSS reference :pss:action:`Shared`;
         qualify it as one of: p::C1::Shared, p::C2::Shared
```

{doc}`usage/directives` lists every role.

## Next

- {doc}`usage/native-style` — the doc-comment convention this project
  recommends, and the PSS-specific field vocabulary. Start here: it is what
  makes the output worth reading.
- {doc}`usage/directives` — every directive, role, and configuration value.
- {doc}`examples/sample` — the whole sample model, rendered.
