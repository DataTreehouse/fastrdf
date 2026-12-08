# Reading, writing and named graphs

Contents:

- [Formats](#formats)
- [read and reads](#read-and-reads)
- [write, writes and write_bytes](#write-writes-and-write_bytes)
- [Object storage and URLs](#object-storage-and-urls)
- [Named graphs](#named-graphs)
- [The transient graph](#the-transient-graph)
- [Comparing and canonicalizing graphs](#comparing-and-canonicalizing-graphs)
- [Saving and loading a model](#saving-and-loading-a-model)
- [Looking at a model](#looking-at-a-model)

The examples use:

```python
import io
from fastrdf import Model, DEFAULT_GRAPH, TRANSIENT_GRAPH

EX = "http://example.net/ns#"
```

## Formats

| Format | `format=` | Extension | Notes |
|---|---|---|---|
| Turtle | `"turtle"` | `.ttl` | written pretty-printed |
| N-Triples | `"ntriples"` | `.nt` | parsed in parallel: the fastest text format |
| N-Quads | `"nquads"` | `.nq` | named graphs |
| TriG | `"trig"` | `.trig` | named graphs |
| RDF/XML | `"rdf/xml"` | `.rdf`, `.xml` | |
| JSON-LD | `"json-ld"` | `.jsonld` | written compacted; named graphs |
| HDT | `"hdt"` | `.hdt` | binary |
| Jelly | `"jelly"` | `.jelly` | binary (Jelly-RDF); named graphs |
| CIM/XML | `"cim/xml"` | | read only: IEC 61970-552 files, `rdf:ID="_<mRID>"` read as `urn:uuid:<mRID>` |

`read` takes the format from the extension when `format` is not given. `reads` and reading from
bytes or file objects need `format` (HDT and Jelly bytes are detected).

`write` takes the format from the extension too, since fastrdf 0.35.0: `m.write("data.ttl")` writes
Turtle, and `.trig` and `.nq` files get all graphs except the transient graph. A path with another
extension or none, including an upper-case one such as `out.TTL`, raises: give `format=` for it. A
file object without `format` is written as N-Triples. Before 0.35.0, `write` without `format` wrote
N-Triples whatever the file was called (a `.trig` file then had the default graph only), so give
`format=` when the code must also run on older versions.

`reads` and `writes` take the text formats only: use `read` and `write_bytes` for HDT and Jelly.
N3 and RDFa are not supported.

These are RDF files. A model saved with `m.save` is not one of them: it is loaded with
`Model.load`, see [Saving and loading a model](#saving-and-loading-a-model).

## read and reads

```python
m = Model()
m.reads(f"""
@prefix ex: <{EX}> .
ex:alice ex:name "Alice" ; ex:knows ex:bob .
""", format="turtle")
m.write("people.ttl", format="turtle")
m.write("people.nt", format="ntriples")

m2 = Model()
m2.read("people.ttl")                                   # format from the extension
m2.read("people.nt", graph="urn:graph:copy")            # into a named graph
m2.read("people.nt", graph="urn:graph:copy", replace_graph=True)   # replace what the graph had

with open("people.nt", "rb") as f:                      # a file object, bytes or bytearray
    m2.read(f, format="ntriples", graph="urn:graph:from_file")

m3 = Model()
m3.read(["people.ttl", "people.nt"])                    # a list of paths
```

Options of `read` and `reads`:

- `graph=` reads into a named graph. For TriG, N-Quads and JSON-LD, the graphs named in the document
  are used when it is not given.
- `replace_graph=True` replaces the triples of the graph.
- `base_iri=` resolves relative IRIs.
- `strict=True` raises on literals that are not valid for their datatype (`"abc"^^xsd:integer`). By
  default such triples are dropped with a warning. `keep_non_native=True` keeps them, with the
  datatype `fastrdf:nonNative-integer` and the like, so that SHACL `sh:datatype` reports them.
- `checked=False` skips IRI checks, for trusted files.
- `parallel=` controls parallel parsing. N-Triples, N-Quads and RDF/XML are parsed in parallel by
  default, Turtle is not: pass `parallel=True` for a large Turtle file whose `@prefix` lines all
  come at the start of the document.
- `known_contexts={url: json_text}` resolves JSON-LD contexts without fetching them.

Reading several files into one model is how graphs are merged: call `m.read` for each, or give
`read` a list of paths.

## write, writes and write_bytes

```python
m.write("out.ttl", format="turtle", prefixes={"ex": EX})     # more prefixes for Turtle output
text = m.writes(format="turtle", prefixes={"ex": EX})
data = m.write_bytes(format="hdt")
m.write("out.jelly", format="jelly")

buffer = io.BytesIO()
m.write(buffer, format="ntriples")          # a binary file object
```

- `graph=` writes a named graph. For N-Quads, TriG and JSON-LD it can be a list, where
  `DEFAULT_GRAPH` names the default graph. Without `graph`, N-Quads and TriG write all graphs
  except the transient graph.
- Turtle output uses the prefixes given in `prefixes=`, those registered with `add_prefixes`, and
  the well-known ones (`rdf`, `rdfs`, `xsd`, `owl`, ...).
- To write the result of a query, use `m.query(construct, return_format="turtle")`, or `insert` it
  into a named graph and write that graph.

## Object storage and URLs

`read`, `read_template`, `write`, `save` and `load` take `https://`, `s3://`, `gs://`,
`az://`, `abfss://` and `file://` URLs. Credentials come from the environment as the cloud SDKs
find them, or from `storage_options=` with the option names of Polars:

```text
m.read("https://example.net/ontology.ttl")
m.read("s3://my-bucket/data/triples.nt")
m.write("gs://my-bucket/out/triples.ttl", format="turtle")
m.read("az://container/data.nt", storage_options={"azure_storage_account_name": "acc", "azure_storage_account_key": "..."})
m.save("gs://my-bucket/models/model.fastrdf")
m = Model.load("gs://my-bucket/models/model.fastrdf")
```

## Named graphs

A `Model` holds a default graph and any number of named graphs. Most methods take `graph=`:

```python
m = Model()
m.add_prefixes({"ex": EX})
m.reads(f"<{EX}a> <{EX}p> <{EX}b> .", format="ntriples")
m.reads(f"<{EX}b> <{EX}p> <{EX}c> .", format="ntriples", graph="urn:g1")

print(m.size(), m.size("urn:g1"))                                         # 1 1
in_g1 = m.query("SELECT * WHERE { ?s ?p ?o }", graph="urn:g1")
same = m.query("SELECT * WHERE { GRAPH <urn:g1> { ?s ?p ?o } }")
both = m.query("SELECT ?s ?o WHERE { ?s ex:p+ ?o }", include_graphs=["urn:g1"])
graphs = m.query("SELECT DISTINCT ?g WHERE { GRAPH ?g { ?s ?p ?o } }")
```

The default graph does not include the named graphs: use `include_graphs=` or `GRAPH`. A common
layout is the data in the default graph, the ontology in one named graph and the SHACL shapes in
another.

| Task | Call |
|---|---|
| Copy a graph from another model | `m.add_graph(other, source_graph=None, target_graph="urn:g2")` |
| Split a graph off as its own model | `part = m.detach_graph("urn:g1")` |
| Empty a graph | `m.truncate_graph("urn:g1")`, `m.truncate_graph()` for the default graph |
| Remove graphs | `m.drop_graphs(["urn:g1"])` |
| Copy or move inside a model | `m.update("COPY <urn:g1> TO <urn:g3>")`, `MOVE`, `ADD` |
| Write several graphs | `m.write("data.trig", format="trig")` (all graphs), `m.write("d.nq", format="nquads", graph=[DEFAULT_GRAPH, "urn:g1"])` |

## The transient graph

`TRANSIENT_GRAPH` is a reserved graph for triples that should be queried, reasoned over and
validated, but not written out: inferred triples, helper triples and raw input that CONSTRUCT
queries reshape.

- `infer_rdfs()` and `infer(profile=...)` write there by default.
- Queries, updates, inserts and inference include it by default. `include_graphs=[]` leaves it out.
- `write` leaves it out unless `graph=TRANSIENT_GRAPH` is given.

```python
m.reads(f"<{EX}a> <{EX}helper> <{EX}x> .", format="ntriples", graph=TRANSIENT_GRAPH)
print(m.query("ASK { ex:a ex:helper ex:x }"))                        # True
print(m.query("ASK { ex:a ex:helper ex:x }", include_graphs=[]))     # False
print("helper" in m.writes(format="ntriples"))                       # False
```

## Comparing and canonicalizing graphs

Two graphs with the same data rarely have the same triples, because blank nodes get new labels
every time a file is read. Do not compare serialized text or sorted lines when the data has blank
nodes: use `isomorphic`, or compare canonical forms.

```python
a, b = Model(), Model()
a.reads(f'_:x <{EX}knows> _:y . _:y <{EX}name> "Bob" .', format="turtle")
b.reads(f'_:n <{EX}name> "Bob" . _:m <{EX}knows> _:n .', format="turtle")

same = a.isomorphic(b)                                   # True
mapping = a.blank_node_mapping(b)                        # DataFrame: blank_node, other_blank_node
same_dataset = a.isomorphic_dataset(b)                   # all graphs of both models

c = a.canonicalize()                                     # RDFC-1.0
text = c.writes()                                        # canonical N-Quads, blank nodes as _:c14n0, ...
labels = c.blank_node_map                                # dict: label in the model -> canonical label
equal = a.canonical_hash() == b.canonical_hash()         # True: the SHA-256 of the canonical N-Quads
a.write("canonical.nt", format="ntriples", canonical=True)                  # a file that is the same for isomorphic graphs
```

`isomorphic(other, graph=None, other_graph=None, timeout=None)`:

- says whether the two graphs hold the same triples once the blank nodes of one are renamed. IRIs
  and literals must be the same. `other` may be the model itself, to compare two of its graphs.
- compares literals as they are stored, so `"01"^^xsd:integer` and `"1"^^xsd:integer` are the same.
- is exact. Most graphs are settled fast, but structures made only of blank nodes that all look
  alike can take very long: pass `timeout=` (seconds) for graphs that are not your own, and catch
  `QueryTimeoutError`.
- `blank_node_mapping(other, ...)` returns the renaming as a DataFrame with the columns
  `blank_node` and `other_blank_node`, written as queries return them, or `None` when the graphs
  are not isomorphic.
- `isomorphic_dataset(other)` and `blank_node_mapping_dataset(other)` compare all graphs with one
  renaming: every named graph must match the graph of the same name.

`canonicalize(graph=None, hash_algorithm=None, max_work=None)`:

- implements W3C RDF Dataset Canonicalization (RDFC-1.0). Without `graph` it canonicalizes the
  whole dataset, with a graph IRI that graph, and with a list of IRIs the dataset of those graphs.
- returns a `Canonicalization` with `writes()` and `write(path)` for the canonical N-Quads,
  `digest()` for their hash in hex, `blank_node_map` (a dict) and `blank_node_frame()` (a
  DataFrame). `len(c)` is the number of quads.
- `hash_algorithm` is `"sha256"` (the default) or `"sha384"`.
- `max_work` bounds the steps spent telling blank nodes apart, and `CanonicalizationLimitError` is
  raised above it. Set it for graphs that are not your own.
- `m.canonical_hash(graph=None, ...)` is the digest directly. Use it for content hashes, cache keys
  and change detection. To test whether two graphs are equal, prefer `isomorphic`.
- `write`, `writes` and `write_bytes` take `canonical=True` for `"ntriples"` and `"nquads"`.

These methods are newer than the rest of this file. When `hasattr(Model, "isomorphic")` or
`hasattr(Model, "canonicalize")` is false, the installed fastrdf does not have them yet: tell the
user to upgrade, and until then compare through rdflib
(`rdflib.compare.isomorphic` on graphs parsed from `m.writes(format="ntriples")`).

## Saving and loading a model

Parsing RDF text is the slow way to get the same data again. `m.save` writes the whole model, with
all its named graphs and the transient graph, in fastrdf's own format, and `Model.load` gives it
back much faster than `read` does:

```python
m.save("model.fastrdf")                    # a single file; any name works, .fastrdf is the convention
m2 = Model.load("model.fastrdf")           # a static method: it returns a new Model
```

Use this for caches between runs, where rdflib code would pickle a graph or parse again.

- `save` and `load` are not `write` and `read`. `Model.load("data.ttl")` raises, and says to read
  the file with `Model().read(...)`. `m.read("model.fastrdf")` does not work either.
- Only triples are saved. Templates and the prefixes of `add_prefixes` are not: add them again
  after `load`.
- `save` overwrites a file that is there. `load` never changes what it loads: save the model again
  to keep changes.
- Blank nodes that are added after `load` are new ones, also when a document that the model
  already has is read again.

`m.serialize` and `Model.deserialize` are the earlier names. They still work, with a
`DeprecationWarning`, and will be removed in fastrdf 0.35.0: write `save` and `load`, and replace
the old names in code you touch (`m.serialize(p)` becomes `m.save(p)`, `Model.deserialize(p)`
becomes `Model.load(p)`). `save` and `load` came with fastrdf 0.33.0. When
`hasattr(Model, "save")` is false, the installed fastrdf is older: tell the user to upgrade, and
use the old names until then.

### Large models: a folder, and disk storage

By default `load` puts the model in memory. For a model that is large compared with the memory of
the machine, save it as a folder and load it with disk storage:

```python
m.save("model_folder", single_file=False)              # a folder of Parquet files and databases
big = Model.load("model_folder", storage="disk")       # uses the folder where it is: nothing is copied
```

- `Model.load(path, storage=...)` takes `"memory"` (the default), `"hybrid"` (strings on disk,
  triples in memory) or `"disk"`, as `Model(storage=...)` does. Hybrid and disk storage need
  `storage_folder=`, a folder for the working files of the model. The one exception is the case
  above, a local folder loaded with `storage="disk"`, which gets a temporary one.
- A folder that is loaded with `storage="disk"` is opened in about the time it takes to read its
  metadata, whatever its size. It must stay where it is while the model is in use.
- Changes to such a model go to its storage folder, not to the folder it was loaded from, and it
  cannot be saved into that folder: save it to another one, or load with `copy=True`.
- `load` warns (a `UserWarning`) when the model is estimated to need more memory than is
  available, and loads it all the same. Take the warning as the sign to use `storage="disk"`.
- Both take object storage URLs. A folder saved to a URL is published as a whole, so readers see
  the previous or the new model, never a mix. With `storage="disk"`, the tables of a folder in
  object storage are downloaded when they are first read, and `cache_size=` (bytes) bounds how
  much of them is kept locally.

To build a large model in the first place, create it with
`Model(storage="disk", storage_folder="fastrdf_disk")` and `read` the files into it.

## Looking at a model

```python
print(m.size())            # triples in the default graph
print(m.describe())        # graphs, namespaces, classes, predicates with object types
```

`m.describe(sections=["class_predicates", "links", "examples"])` adds which predicates the
instances of each class have, which classes are linked by which predicates, and an example object
per predicate. `m.describe().to_markdown()` gives the report as Markdown. `m.analyze()` gives the
statistics per predicate as a DataFrame.
