# sphinx-pss

Sphinx autodoc support for Accellera PSS (Portable Test and Stimulus Standard)
source.

`sphinx-pss` documents PSS the way `sphinx.ext.autodoc` documents Python:
declarations and doc comments are read directly from PSS source through
[`pssparser`](https://github.com/psstools/pssparser), and rendered through a
custom `pss` Sphinx domain.

It reads the whole model, so it can show more than declarations:

- an action's activity, as a [diagram](usage/activities.md);
- the steps of a device-programming sequence, as a numbered
  [table or flowchart](usage/steps.md);
- a type with everything its `extend` statements add, from any file;
- a warning when a comment names a field, flow object or resource that the code
  no longer declares.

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

Early development: options and output may still change between releases. See the
[changelog](https://github.com/psstools/sphinx-pss/blob/main/CHANGELOG.md).
