# Directives, roles and configuration

This page lists every directive, role, configuration value and event. Step
tables and activity diagrams have pages of their own:
{doc}`steps` and {doc}`activities`.

## Autodoc directives

Each takes one qualified PSS name and documents it from source.

```rst
.. autopssaction:: dma_pkg::Dma::Xfer
   :members:
```

| Directive | Documents |
|---|---|
| `autopsspackage` | a package |
| `autopsscomponent` | a component |
| `autopssaction` | an action |
| `autopssstruct` | a plain struct |
| `autopssbuffer` | a buffer |
| `autopssstream` | a stream |
| `autopssstate` | a state |
| `autopssresource` | a resource |
| `autopssenum` | an enum |
| `autopssfunction` | a function |
| `autopssobject` | any of the above, and what has no directive of its own, such as a monitor or a single field |

A directive that names an object of the wrong kind reports an error rather than
documenting it, so `autopssbuffer` cannot quietly document an action.

Write the full name. A name whose last part is unique in the model works as
well, such as `Xfer`. When several objects share that last part, the error lists
them:

```text
ERROR: sphinx-pss: no PSS object named 'Shared' of kind action; did you mean p::C1::Shared, p::C2::Shared?
```

### Options

| Option | Effect |
|---|---|
| `:members:` | Document the element's members, and theirs in turn. Members with no documentation are left out |
| `:no-members:` | Turn off a project-wide `members` default for this directive |
| `:undoc-members:` | Include members with no documentation, and warn about flow references and resource claims among them |
| `:exclude-members:` | Comma- or space-separated names to leave out |
| `:member-order:` | `source` (default), `alpha`, or `groups` |
| `:show-extensions:` | Label members that an `extend` in another file adds, with the path and line of the `extend` as the build machine sees them. One in the type's own file isn't labelled |
| `:no-index:` | Do not add an index entry or a cross-reference target |
| `:steps:` | `autopssfunction`, `autopssaction` and `autopsscomponent` only: add the {ref}`step table <showing-steps>` to the entry. Takes the table's own options as well, such as `:numbering:` |
| `:activity-diagram:` | `autopssaction`, `autopsscomponent`, `autopsspackage` and `autopssobject` only: add {doc}`activity diagrams <activities>`. Takes `:activity-format:`, `:activity-depth:`, `:activity-steps:` and `:activity-weights:` |

`:inherited-members:`, `:recursive:` and `:doc-style:` are accepted too, but
aren't implemented. The first two do nothing. Leave `:doc-style:` out: any value
but `native` stops the build. To show what an action inherits, document its base
action; the entry's signature names it.

`:member-order: source` is the default because for PSS the declaration order
carries meaning — an action's flow signature reads in the order it was written.

Directive body content is appended after the generated documentation, which is
how you add commentary that does not belong in the source:

```rst
.. autopssaction:: dma_pkg::Dma::Xfer
   :members:

   .. note::

      Superseded by ``XferV2`` in this integration.
```

## Domain directives

Autodoc emits these, and they are equally available by hand — for documenting a
model whose sources you do not have, or for overriding what autodoc produced.

```rst
.. pss:component:: Dma

   The DMA controller.

   .. pss:action:: Xfer

      Program a single DMA transfer.

      .. pss:flow_ref:: output DmaBuf out_b

         The filled destination buffer.
```

Available: `pss:package`, `pss:component`, `pss:action`, `pss:monitor`,
`pss:struct`, `pss:buffer`, `pss:stream`, `pss:state`, `pss:resource`,
`pss:enum`, `pss:enum_item`, `pss:field`, `pss:flow_ref`,
`pss:resource_claim`, `pss:constraint`, `pss:function`, `pss:pool`.

Nesting a directive inside another qualifies its name automatically, so `Xfer`
above becomes `Dma::Xfer`. The argument is written as it appears in PSS source —
`rand int len`, `output DmaBuf out_b`, `int align_up(int n)` — and is rendered
as such, with type names linked.

Options: `:no-index-entry:`, `:module:` (the enclosing scope), `:qualname:` (the
target name, when it differs from what the signature shows), `:type:`,
`:qualifiers:`, `:extends:`.

### Step tables

`pss:steps` renders the programming steps of a function, or of a type's `exec`
blocks, as a table. It documents no object, so it adds no index entry.

```rst
.. pss:steps:: mac_pkg::mac_c
   :exec: init_down
   :numbering: outline
```

Its options are listed with the table, on the
{ref}`programming steps <showing-steps>` page.

## Roles

| Role | Resolves to |
|---|---|
| `:pss:pkg:` | a package |
| `:pss:comp:` | a component |
| `:pss:action:` | an action |
| `:pss:monitor:` | a monitor |
| `:pss:struct:` `:pss:buffer:` `:pss:stream:` `:pss:state:` `:pss:resource:` | the corresponding type |
| `:pss:enum:` | an enum |
| `:pss:func:` | a function |
| `:pss:field:` | a field, flow reference, resource claim or enum value |
| `:pss:constraint:` | a named constraint |
| `:pss:type:` | any type |
| `:pss:obj:` | anything |

A target may be fully qualified (`dma_pkg::Dma::Xfer`) or bare (`Xfer`) when
unambiguous. Resolution is lexical, so a bare name inside a documented scope
finds that scope's member first. A leading `~` shortens the displayed title to
the last component while keeping the link.

A role links only to what some page documents. A reference to anything else
gives a warning, and so does a bare name that fits several objects; that
warning lists the candidates.

## Configuration

| Value | Default | Meaning |
|---|---|---|
| `pss_source_dirs` | `[]` | Directories searched recursively for `.pss` files. Relative paths resolve against `conf.py`'s directory |
| `pss_source_files` | `[]` | Explicit files, in order. Use when the build unit's order matters |
| `pss_document_stdlib` | `False` | Let the `autopss*` directives document the PSS standard library, for example `addr_reg_pkg` |
| `pss_tolerate_link_errors` | `False` | Continue after a link failure with declarations and doc comments only |
| `pss_diagrams` | `"graphviz"` | What draws diagrams: `graphviz`, `mermaid`, or `off`. See [Diagrams](diagrams.md) |
| `pss_default_options` | `{}` | Options applied to every `autopss*` directive. `steps` isn't allowed: a step table is only shown where a page asks for one |

```python
pss_default_options = {"members": True, "member-order": "source"}
```

Two more values are accepted but have no effect yet: `pss_doc_style`, since
{doc}`native <native-style>` is the only comment style there is, and
`pss_viewcode`, meant for links to the source.

An invalid value fails the build immediately with a message naming what was
accepted, rather than surfacing later as an empty page.

## Events

| Event | Signature | Use |
|---|---|---|
| `pss-autodoc-process-doc` | `(app, kind, qualname, options, doc)` | Rewrite documentation before it renders. Mutate `doc` in place |
| `pss-autodoc-skip-member` | `(app, kind, qualname, skip, options)` | Return `True` to skip a member, `False` to force it in, `None` to leave the decision alone |

```python
def skip_internal(app, kind, qualname, skip, options):
    return True if qualname.rsplit("::", 1)[-1].startswith("_") else None

def setup(app):
    app.connect("pss-autodoc-skip-member", skip_internal)
```

## PSS syntax highlighting

PSS code blocks highlight with no configuration. The lexer lives in
[`pygments-pss`](https://psstools.github.io/pygments-pss/), which this
extension depends on; it registers itself through a `pygments.lexers` entry
point, so Pygments finds it wherever it looks.

That means highlighting does not depend on loading this extension at all —
`pygmentize -l pss`, MkDocs and plain docutils get the same lexer. A project
that only wants highlighting can depend on `pygments-pss` alone.

````markdown
```pss
action Xfer {
    output DmaBuf out_b;
}
```
````
