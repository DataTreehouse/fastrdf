# Reading, writing and named graphs

Contents:

- [Formats](#formats)
- [read and reads](#read-and-reads)
- [write, writes and write_bytes](#write-writes-and-write_bytes)
- [Object storage and URLs](#object-storage-and-urls)
- [Named graphs](#named-graphs)
- [The transient graph](#the-transient-graph)
- [Comparing and canonicalizing graphs](#comparing-and-canonicalizing-graphs)
- [Saving and reloading a model](#saving-and-reloading-a-model)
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
| Turtle | `"turtle"` | `.ttl` | parsed in parallel, written pretty-printed |
| N-Triples | `"ntriples"` | `.nt` | parsed in parallel: the fastest text format |
| N-Quads | `"nquads"` | `.nq` | named graphs |
| TriG | `"trig"` | `.trig` | named graphs |
| RDF/XML | `"rdf/xml"` | `.rdf`, `.xml` | |
| JSON-LD | `"json-ld"` | `.jsonld` | written compacted; named graphs |
| HDT | `"hdt"` | `.hdt` | binary |

Without `format`, the extension decides. `reads` and reading from bytes or file objects need
`format` (HDT bytes are detected). N3 and RDFa are not supported.

## read and reads

```python
m = Model()
m.reads(f"""
@prefix ex: <{EX}> .
ex:alice ex:name "Alice" ; ex:knows ex:bob .
""", format="turtle")
m.write("people.ttl")
m.write("people.nt")

m2 = Model()
m2.read("people.ttl")                                   # format from the extension
m2.read("people.nt", graph="urn:graph:copy")            # into a named graph
m2.read("people.nt", graph="urn:graph:copy", replace_graph=True)   # replace what the graph had

with open("people.nt", "rb") as f:                      # a file object, bytes or bytearray
    m2.read(f, format="ntriples", graph="urn:graph:from_file")
```

Options of `read` and `reads`:

- `graph=` reads into a named graph. For TriG, N-Quads and JSON-LD, the graphs named in the document
  are used when it is not given.
- `replace_graph=True` replaces the triples of the graph.
- `base_iri=` resolves relative IRIs.
- `strict=True` raises on literals that are not valid for their datatype (`"abc"^^xsd:integer`). By
  default such triples are dropped with a warning.
- `checked=False` skips IRI checks, for trusted files.
- `parallel=` controls parallel parsing. Parallel Turtle assumes that all `@prefix` lines come at
  the start of the document: pass `parallel=False` for Turtle that declares prefixes later.
- `known_contexts={url: json_text}` resolves JSON-LD contexts without fetching them.

Reading several files into one model is how graphs are merged: call `m.read` for each.

## write, writes and write_bytes

```python
m.write("out.ttl", prefixes={"ex": EX})     # more prefixes for Turtle output
text = m.writes(format="turtle", prefixes={"ex": EX})
data = m.write_bytes(format="hdt")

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

`read`, `read_template`, `write`, `serialize` and `deserialize` take `https://`, `s3://`, `gs://`,
`az://`, `abfss://` and `file://` URLs. Credentials come from the environment as the cloud SDKs
find them, or from `storage_options=` with the option names of Polars:

```text
m.read("https://example.net/ontology.ttl")
m.read("s3://my-bucket/data/triples.nt")
m.write("gs://my-bucket/out/triples.ttl")
m.read("az://container/data.nt", storage_options={"azure_storage_account_name": "acc", "azure_storage_account_key": "..."})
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
| Write several graphs | `m.write("data.trig")`, `m.write("d.nq", format="nquads", graph=[DEFAULT_GRAPH, "urn:g1"])` (a list needs `format=`) |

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
a.write("canonical.nt", canonical=True)                  # a file that is the same for isomorphic graphs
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

## Saving and reloading a model

Parsing RDF text is the slow way to load the same data again. `serialize` saves the whole model
(all graphs, templates and prefixes) in a Parquet-based format that reloads much faster:

```python
m.serialize("model.fastrdf")
m2 = Model.deserialize("model.fastrdf")
```

Use this for caches between runs, where rdflib code would pickle a graph or parse again. For graphs
larger than memory, `Model(storage="disk", storage_folder="fastrdf_disk")` keeps triples on disk.

## Looking at a model

```python
print(m.size())            # triples in the default graph
print(m.describe())        # graphs, namespaces, classes, predicates with object types
```

`m.describe(sections=["class_predicates", "links", "examples"])` adds which predicates the
instances of each class have, which classes are linked by which predicates, and an example object
per predicate. `m.describe().to_markdown()` gives the report as Markdown. `m.analyze()` gives the
statistics per predicate as a DataFrame.
