# Diagrams are dropped by builders that pre-process doctrees (e.g. Confluence)

> **Status (2026-10-19): fixed, not yet released.** The fix below is
> implemented in `autodoc/diagrams.py`, with tests in
> `tests/autodoc/test_diagrams.py`, a note in `docs/usage/diagrams.md`,
> and an entry in `CHANGELOG.md` under *Unreleased*.

**sphinx-pss:** `psstools/sphinx-pss` @ `0d22c54` (`autodoc/diagrams.py` is
unchanged at `14a5143`)
**Seen with:** sphinxcontrib-confluencebuilder 3.2.0, Sphinx 9.1, `pss_diagrams = "graphviz"`

## Observed

With `-b confluence`, every sphinx-pss diagram is missing from the output:
`pss:steps` flowcharts (`:format: both` / `diagram`) and the activity
diagrams. The build warns once per diagram:

```text
WARNING: unknown node graphviz: lab1/model [confluence]
```

and the page's storage XHTML has no image for the diagram. A plain
`.. graphviz::` directive on the same site publishes correctly, as a
`graphviz-<hash>.svg` attachment.

`-b singleconfluence` is **not** affected. It already publishes the diagrams.

## Why

`autodoc/diagrams.py` deliberately defers drawing. A directive leaves a
`pss_diagram` placeholder, and `resolve_diagrams` (connected to
`doctree-resolved`) replaces it with a `sphinx.ext.graphviz.graphviz` node
once every object's page is known, so the diagram's links can be resolved.

confluencebuilder does not render `graphviz` nodes in its translator.
Instead, `ConfluenceBuilder.prepare_writing` replaces `env.get_doctree` with a
caching wrapper, loads each document's pickled (read-phase) doctree through
it, and runs `doctree_transmute()` on it. That renders every `graphviz` node
with `render_dot` and swaps in an `image` node. At that point the doctree
still holds `pss_diagram`, so nothing is converted. In the write phase,
`get_and_resolve_doctree` gets the same cached doctree back, `doctree-resolved`
fires, and sphinx-pss inserts a raw `graphviz` node. The translator has no
visitor for it (`unknown_visit`), so it is dropped.

`singleconfluence` assembles and transmutes its single doctree after
resolution, so the late `graphviz` node is converted there.

The same problem affects any builder or extension that walks the pickled
doctrees before `doctree-resolved`.

## Reproduce

Any test root with a diagram, e.g. `tests/roots/test-steps-flowchart`.
Rendering needs no Confluence server or credentials:

```console
$ pip install sphinxcontrib-confluencebuilder
$ cp -r tests/roots/test-steps-flowchart /tmp/src
$ cat >> /tmp/src/conf.py <<'EOF'
extensions.append("sphinxcontrib.confluencebuilder")
confluence_adv_restricted = ["ext-sphinxcontrib.mermaid"]
EOF
$ SPHINX_PSS_FIXTURES=$PWD/tests/fixtures/pss sphinx-build -b confluence /tmp/src /tmp/out
WARNING: unknown node graphviz: index [confluence]
WARNING: unknown node graphviz: index [confluence]
WARNING: unknown node graphviz: index [confluence]
build succeeded, 3 warnings.
$ grep -l 'graphviz-' /tmp/out/*.conf
$
```

(`confluence_adv_restricted` is needed only when `sphinxcontrib-mermaid` is
*installed* but not in `extensions`. confluencebuilder then imports it and
reads `mermaid_output_format`, and the build stops with
`AttributeError: No such config value: 'mermaid_output_format'`.)

Expected: no `unknown node graphviz` warning, and `index.conf` contains
`<ri:attachment ri:filename="graphviz-….svg"/>` for each diagram.

## Proposed fix

### Rejected: draw at `doctree-read` only for non-HTML builders

The first proposal drew the diagram at read time when
`app.builder.format != "html"` and kept the late swap for HTML. That makes
the pickled doctree depend on which builder read it, and a doctree cache
shared between builders breaks it. Sharing the cache is the **default**
setup: `sphinx-build -M` (the generated `Makefile` / `make.bat`) puts every
builder's doctrees in `_build/doctrees`. Tested with `-M` on
`test-steps-flowchart`:

| Order | Result |
|---|---|
| `make confluence`, then `make html` | HTML isn't re-read (`0 changed`), so it uses the pickled, already-drawn diagrams. The linked flowchart is published **without its links**. |
| `make html`, then `make confluence` | Confluence isn't re-read, so the pickle still holds `pss_diagram`. **The original bug comes back** (3 × `unknown node graphviz`, no attachments). |

### Fix: put the back-end node in the doctree at read time for every builder, and add links late

Links are only ever added for HTML: `resolve_diagrams` passes an empty URL
map when `app.builder.format != "html"`. So the unlinked drawing is correct
for every other builder, and HTML only needs to rewrite the node's code.

1. `diagram_node(graph, backend, alt, docname, *, classes)` builds the
   back-end node directly: a `graphviz` node with `code = to_dot(graph)`
   and `options = {"docname": docname}` (`render_dot` needs it), or a
   `mermaid` node with `code = to_mermaid(graph)`. It keeps the graph on the
   node as `node["pss_graph"]`, along with `alt` and `classes`.
   `steps.py` and `activity.py` pass `env.docname`. `diagram_nodes(doctree)`
   finds them.
2. `resolve_diagrams` (still on `doctree-resolved`) returns at once unless
   `app.builder.format == "html"`. For HTML, it finds each node that has
   `pss_graph`, works out the URLs, and regenerates `node["code"]` with
   `to_dot` / `to_mermaid`.
3. The `pss_diagram` node class goes away.
4. Add `"env_version"` to the extension metadata returned by
   `sphinx_pss.setup()` (none is set today), so environments pickled with
   `pss_diagram` nodes are re-read.

The pickled doctree is now the same whatever builder read it, so the order
of builds and sharing the cache don't matter. A prototype of this, built
with `-M` in both orders above, gave no warnings and 3 attachments for
Confluence, and HTML SVGs with the same links as a clean HTML build.

## Tests

- **Existing tests:** `_flowcharts` and the activity-diagram helper in
  `tests/test_docs_build.py` (lines 220, 338) and
  `tests/autodoc/test_diagrams.py` / `test_activity_diagram.py` look for
  `pss_diagram` in the pickled doctree. They need to look for nodes with
  `pss_graph` instead. With the prototype, the only failures were the 6
  tests that use these helpers. The other 718 tests passed.
- **Read-phase node:** build a diagram root with a non-HTML builder
  (`text` or `dummy` is enough), and assert that `app.env.get_doctree(docname)`
  contains `sphinx.ext.graphviz.graphviz` nodes that carry `pss_graph`.
- **HTML links:** the existing HTML diagram tests, which check that the
  rendered SVG still has its `href`s.
- **Shared cache:** build HTML and then a non-HTML builder against one
  `doctreedir`, and then the other way round. Assert that HTML keeps its
  `href`s, and that the non-HTML pickle holds `graphviz` nodes.
- **Confluence (optional):**
  `pytest.importorskip("sphinxcontrib.confluencebuilder")`, then
  `-b confluence`. Set `confluence_adv_restricted` as in the reproduction.
  Assert no `unknown node graphviz` warning, and a `graphviz-*.svg`
  attachment reference in the output.
- **`pss_diagrams = "mermaid"`:** the read-time node is a `mermaid` node.
  confluencebuilder does **not** restrict mermaid itself. Unless the project
  lists `ext-sphinxcontrib.mermaid` in `confluence_adv_restricted`, it
  renders mermaid nodes to images with `render_mm`, which needs `mmdc`. So,
  with the restriction set, check the node type and that the build
  succeeds. Rendering through `mmdc` needs a separate test that is skipped
  when `mmdc` is missing.

## Workaround until released

In the consuming project's `conf.py`, after sphinx-pss's handler:

```python
def _confluence_render_late_graphviz(app, doctree, docname):
    if app.builder.name != "confluence":
        return
    from sphinxcontrib.confluencebuilder.transmute import replace_graphviz_nodes
    replace_graphviz_nodes(app.builder, doctree)

def setup(app):
    app.connect("doctree-resolved", _confluence_render_late_graphviz, priority=900)
```

Verified with confluencebuilder 3.2.0: no warnings, and all 3 diagrams are
published as attachments. It works because the confluencebuilder translator
also handles image nodes that appear during the write. It acts at write
time, so a shared doctree cache doesn't affect it. Including
`singleconfluence` in the check is harmless, but it isn't needed.
pss-labs-op-model uses this workaround in `docs/conf.py`.
