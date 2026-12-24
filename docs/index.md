# sphinx-pss

Sphinx autodoc support for Accellera PSS (Portable Test and Stimulus Standard)
source.

`sphinx-pss` documents PSS the way `sphinx.ext.autodoc` documents Python:
declarations and doc comments are read directly from PSS source through
[`pssparser`](https://github.com/psstools/pssparser), and rendered through a
custom `pss` Sphinx domain.

What sets it apart from a general-purpose documentation tool is that it
understands what PSS *means*. From a project-wide index it can render the
producer/consumer relationships around each flow object, the activity graph of a
compound action, the static component instance tree, and where each member of a
type came from when that type is spread across `extend` sites.

It is for teams that write PSS and want reference documentation that stays in
step with the source. Install it, name it in `conf.py`, and point a directive at
a package:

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

{doc}`getting-started` walks through it, and {doc}`examples/sample` is a page
built this way. This is an activity diagram it draws from PSS source; see
{doc}`usage/activities` for the source:

```{eval-rst}
.. pss:activity-diagram:: xfer_pkg::dma_c::xfer
```

```{toctree}
:maxdepth: 2
:caption: Using sphinx-pss

getting-started
usage/native-style
usage/directives
usage/steps
usage/activities
usage/diagrams
```

```{toctree}
:maxdepth: 2
:caption: Examples

examples/sample
examples/steps
```

## Related tools

- [pygments-pss](https://psstools.github.io/pygments-pss/): the PSS highlighting
  used here, on its own.
- [pssparser](https://psstools.github.io/pssparser/): the parser that reads the
  source.
- [All psstools projects](https://psstools.github.io/)

## Project status

Early development. Design notes and the phased build plan live in `design/` in
the repository — they are working documents rather than documentation, so they
are not published here.
