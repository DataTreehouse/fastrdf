# From rdflib to fastrdf

Contents:

- [How to translate](#how-to-translate)
- [Graphs, parsing and serializing](#graphs-parsing-and-serializing)
- [Terms and namespaces](#terms-and-namespaces)
- [Adding and removing triples](#adding-and-removing-triples)
- [Reading triples](#reading-triples)
- [SPARQL](#sparql)
- [Named graphs](#named-graphs)
- [Comparing and canonicalizing graphs](#comparing-and-canonicalizing-graphs)
- [pyshacl, owlrl and SPARQLWrapper](#pyshacl-owlrl-and-sparqlwrapper)
- [A worked translation](#a-worked-translation)
- [What has no counterpart](#what-has-no-counterpart)

## How to translate

Do not translate line by line. rdflib code is usually a loop that adds or reads one triple per
iteration. Find what the loop does as a whole, and write that as one operation:

- a loop that adds triples from rows of data becomes a DataFrame and one `m.map` or `m.map_triples`;
- a loop that reads triples and collects values becomes one `SELECT`;
- nested loops over `g.triples` or `g.objects` become one `SELECT` with a join;
- a loop that reads, computes and adds becomes one `m.insert("CONSTRUCT ...")` or
  `m.update("INSERT ... WHERE ...")`.

The examples use:

```python
import polars as pl
from fastrdf import Model, IRI, Literal, BlankNode, Prefix, xsd, rdf, rdfs, owl, a

EX = "http://example.net/ns#"
m = Model()
m.add_prefixes({"ex": EX})
```

## Graphs, parsing and serializing

| rdflib | fastrdf |
|---|---|
| `g = Graph()` | `m = Model()` |
| `g.parse("data.ttl")` | `m.read("data.ttl")` |
| `g.parse("data.xml", format="xml")` | `m.read("data.xml", format="rdf/xml")` |
| `g.parse(data=text, format="turtle")` | `m.reads(text, format="turtle")` |
| `g.parse("https://example.net/data.ttl")` | `m.read("https://example.net/data.ttl")` |
| `g.parse(file_object, format="nt")` | `m.read(file_object, format="ntriples")` |
| `g.serialize(destination="out.ttl", format="turtle")` | `m.write("out.ttl", format="turtle")` |
| `text = g.serialize(format="turtle")` | `text = m.writes(format="turtle")` |
| `g.serialize(format="nt", encoding="utf-8")` | `m.write_bytes(format="ntriples")` |
| `len(g)` | `m.size()` |
| `g.bind("ex", EX)` | `m.add_prefixes({"ex": EX})` (used in SPARQL, templates and Turtle output) |
| `g += other` or `g1 + g2` | `m.add_graph(other)`, or `m.read` each file into the same model |
| `pickle` or re-parsing for a cache | `m.save("model.fastrdf")`, `m = Model.load("model.fastrdf")` |

Format names:

| rdflib | fastrdf |
|---|---|
| `"turtle"`, `"ttl"` | `"turtle"` |
| `"nt"`, `"ntriples"`, `"nt11"` | `"ntriples"` |
| `"xml"`, `"application/rdf+xml"`, `"pretty-xml"` | `"rdf/xml"` |
| `"json-ld"` | `"json-ld"` |
| `"trig"` | `"trig"` |
| `"nquads"` | `"nquads"` |
| `"hdt"` (plugin) | `"hdt"` |
| `"jelly"` (plugin) | `"jelly"` |
| `"n3"`, `"rdfa"`, `"trix"`, `"longturtle"` | not supported: see [What has no counterpart](#what-has-no-counterpart) |

Without `format`, `read` takes it from the extension: `.ttl`, `.nt`, `.nq`, `.trig`, `.rdf`,
`.xml`, `.jsonld`, `.hdt`, `.jelly`, and so does `write` since fastrdf 0.35.0; another extension
raises. Before 0.35.0, `write` without `format=` gave N-Triples whatever the file was called.

## Terms and namespaces

| rdflib | fastrdf |
|---|---|
| `URIRef("http://example.net/ns#a")` | `IRI("http://example.net/ns#a")` |
| `Literal("Alice")` | `Literal("Alice")` |
| `Literal(30)` | `Literal("30", data_type=xsd.integer)` |
| `Literal("hei", lang="no")` | `Literal("hei", language="no")` |
| `Literal("2024-01-01", datatype=XSD.date)` | `Literal("2024-01-01", data_type=xsd.date)` |
| `lit.toPython()` | `lit.to_native()` |
| `BNode()` | `BlankNode("b1")` (a name is required) |
| `EX = Namespace("http://example.net/ns#")` | `ex = Prefix("http://example.net/ns#")` |
| `EX.alice`, `EX["alice"]` | `ex.suf("alice")` |
| `str(uri)` | `iri.iri` |
| `RDF.type`, `RDFS.label`, `OWL.Class`, `XSD.integer` | `rdf.type` (or `a`), `rdfs.label`, `owl.Class`, `xsd.integer` |

Term objects are needed less often than in rdflib: only for `bindings=`, for templates built in
Python and for indexing options. Data goes in as DataFrame columns and comes out as DataFrame
columns, where an IRI is a string.

## Adding and removing triples

A few fixed triples:

```python
m.update("""
INSERT DATA {
    ex:alice a ex:Person ; ex:name "Alice" ; ex:age 30 ; ex:knows ex:bob .
    ex:bob a ex:Person ; ex:name "Bob" ; ex:age 25 .
}""")
```

Triples made from data: collect the rows first, then add them in one call. A DataFrame with
`subject` and `object` columns, and either a `predicate` column or `predicate=`:

```python
rows = [("alice", "oslo"), ("bob", "bergen")]
df = pl.DataFrame(rows, schema=["person", "city"], orient="row")
m.map_triples(
    df.select(subject=EX + pl.col("person"), object=EX + pl.col("city")),
    predicate=EX + "livesIn",
)
```

A string `object` column is taken as IRIs when its values are IRIs and as string literals otherwise;
numeric, boolean and date columns become typed literals. When one row gives several triples, or the
types must be explicit, use a template ([building-graphs.md](building-graphs.md)).

| rdflib | fastrdf |
|---|---|
| `g.add((s, p, o))` in a loop | one `m.map_triples(df, predicate=...)` or `m.map(template, df)` |
| `g.add((s, p, o))` once | `m.update("INSERT DATA { ... }")` |
| `g.remove((s, p, o))` | `m.update("DELETE DATA { ex:alice ex:age 30 }")` |
| `g.remove((s, p, None))` | `m.update("DELETE WHERE { ex:alice ex:age ?o }")` |
| `g.remove((s, None, None))` | `m.update("DELETE WHERE { ex:alice ?p ?o }")` |
| `g.set((s, p, o))` | `m.update("DELETE { ex:alice ex:age ?old } INSERT { ex:alice ex:age 31 } WHERE { OPTIONAL { ex:alice ex:age ?old } }")` |
| `g.remove((None, None, None))` | `m.truncate_graph()` |

## Reading triples

Every lookup is a `SELECT`. Give constants with `bindings=`, which takes `IRI`, `Literal`, Python
`bool`, `int` and `float`, and strings in N-Triples syntax (`"<http://...>"`):

```python
alice = IRI(EX + "alice")

# g.value(alice, EX.name)
name = m.query("SELECT ?o WHERE { ?s ex:name ?o }", bindings={"s": alice})["o"].item()

# list(g.objects(alice, EX.knows))
friends = m.query("SELECT ?o WHERE { ?s ex:knows ?o }", bindings={"s": alice})["o"].to_list()

# list(g.subjects(RDF.type, EX.Person))
people = m.query("SELECT ?s WHERE { ?s a ex:Person }")["s"].to_list()

# (alice, EX.knows, bob) in g
knows = m.query("ASK { ex:alice ex:knows ex:bob }")

# for s, p, o in g.triples((alice, None, None))
props = m.query("SELECT ?p ?o WHERE { ?s ?p ?o }", bindings={"s": alice})

# for row in results: row.name, row.age
for row in m.query("SELECT ?name ?age WHERE { ?p ex:name ?name ; ex:age ?age }").iter_rows(named=True):
    print(row["name"], row["age"])
```

| rdflib | fastrdf |
|---|---|
| `g.value(s, p)` | `m.query("SELECT ?o WHERE { ?s ex:p ?o }", bindings={"s": s})["o"].item()` (`.item()` needs exactly one row) |
| `g.objects(s, p)` | the same query, `["o"].to_list()` |
| `g.subjects(p, o)` | `SELECT ?s WHERE { ?s ex:p ?o }` with `bindings={"o": o}` |
| `g.predicate_objects(s)` | `SELECT ?p ?o WHERE { ?s ?p ?o }` with `bindings={"s": s}` |
| `g.subject_objects(p)` | `SELECT ?s ?o WHERE { ?s ex:p ?o }` |
| `(s, p, o) in g` | `m.query("ASK { ... }")` |
| `for s, p, o in g:` | `m.query("SELECT ?s ?p ?o WHERE { ?s ?p ?o }")`, then Polars |
| `g.transitive_objects(s, p)` | `SELECT ?o WHERE { ?s ex:p* ?o }` |
| `g.cbd(s)`, all triples about a resource | `m.query("DESCRIBE ex:alice")` |
| `Collection(g, head)` (an `rdf:List`) | `SELECT ?v WHERE { ex:x ex:items/rdf:rest*/rdf:first ?v }` (unordered) |
| `g.namespaces()`, getting to know the data | `print(m.describe())` |

Things to keep in mind:

- IRIs in results have angle brackets (`"<http://example.net/ns#bob>"`). Strip them when the plain
  IRI is needed: `df.with_columns(pl.col("s").str.strip_chars("<>"))`.
- A variable given in `bindings=` must not be in the `SELECT` list: select the other variables.
- A lookup inside a loop is still a loop. Replace `for x in xs: g.value(x, p)` with one query over
  all of `xs` and a join in Polars or in the query.

## SPARQL

| rdflib | fastrdf |
|---|---|
| `g.query(q)` | `m.query(q)` |
| `g.query(q, initBindings={"s": s})` | `m.query(q, bindings={"s": s})` |
| `g.query(q, initNs={"ex": EX})` | `m.add_prefixes({"ex": EX})` once, then `m.query(q)` |
| `prepareQuery(q)` | not needed: pass the string, and turn on `m.set_query_cache(True)` for repeated queries |
| `for row in g.query(q): row.x` | `m.query(q).iter_rows(named=True)`, or better, Polars on the DataFrame |
| `bool(g.query("ASK ..."))`, `.askAnswer` | `m.query("ASK ...")` is the `bool` |
| `g.query("CONSTRUCT ...").graph` | `m.query(q)` (a list of DataFrames), `m.query(q, return_format="turtle")`, or `m.insert(q)` to add the triples |
| `g.update(u)` | `m.update(u)` |
| `results.serialize(format="json")` | `m.query(q, return_format="json")` |
| a result as pandas | `m.query(q).to_pandas()` |

`rdf`, `rdfs`, `xsd` and `owl` are known in queries without a `PREFIX` line.

## Named graphs

One `Model` is a dataset. There is no separate class for it:

| rdflib | fastrdf |
|---|---|
| `ds = Dataset()` or `ConjunctiveGraph()` | `m = Model()` |
| `ds.graph(URIRef("urn:g")).parse("f.ttl")` | `m.read("f.ttl", graph="urn:g")` |
| `ds.get_context(iri)` then query | `m.query(q, graph="urn:g")` or `GRAPH <urn:g> { ... }` in the query |
| `ds.parse("data.trig")` | `m.read("data.trig")` (the graphs named in the file are used) |
| `ds.serialize(format="trig")` | `m.writes(format="trig")` (all graphs) |
| `ds.remove_graph(iri)` | `m.truncate_graph("urn:g")` or `m.update("DROP GRAPH <urn:g>")` |
| `ds.graphs()` | `SELECT DISTINCT ?g WHERE { GRAPH ?g { ?s ?p ?o } }`, or `print(m.describe())` |
| a query over the union of graphs | `m.query(q, include_graphs=["urn:g1", "urn:g2"])` |

## Comparing and canonicalizing graphs

| rdflib | fastrdf |
|---|---|
| `rdflib.compare.isomorphic(g1, g2)`, `g1.isomorphic(g2)` | `m1.isomorphic(m2)` |
| `to_isomorphic(g1) == to_isomorphic(g2)` | `m1.isomorphic(m2)` |
| comparing two `Dataset`s graph by graph | `m1.isomorphic_dataset(m2)` (one renaming of blank nodes for all graphs) |
| two graphs of one dataset | `m.isomorphic(m, graph="urn:g1", other_graph="urn:g2")` |
| `to_canonical_graph(g)` | `c = m.canonicalize()`, then `c.writes()` for the canonical N-Quads |
| `to_isomorphic(g).graph_digest()` | `m.canonical_hash()` (RDFC-1.0, SHA-256, in hex) |
| `g.serialize(format="nt")` sorted, to get a stable file | `m.write("out.nt", format="ntriples", canonical=True)` |
| `graph_diff(g1, g2)` | read both into one model as named graphs and subtract with SPARQL, see below |

`rdflib.compare` uses its own canonical labels, while fastrdf implements the W3C recommendation
RDF Dataset Canonicalization (RDFC-1.0), so digests from the two libraries differ. Compare digests
only when both come from fastrdf, or from another RDFC-1.0 implementation.

`isomorphic` is exact. Graphs with many blank nodes that look alike can take long to compare, so
pass `timeout=` (seconds, raises `QueryTimeoutError`) for graphs that come from elsewhere.

The triples that one graph has and another lacks, for triples without blank nodes:

```python
d = Model()
d.reads(f"<{EX}a> <{EX}p> 1 , 2 .", format="turtle", graph="urn:graph:old")
d.reads(f"<{EX}a> <{EX}p> 2 , 3 .", format="turtle", graph="urn:graph:new")
added = d.query("""
SELECT ?s ?p ?o WHERE { GRAPH <urn:graph:new> { ?s ?p ?o } MINUS { GRAPH <urn:graph:old> { ?s ?p ?o } } }
""")
```

The details are in [reading-writing.md](reading-writing.md#comparing-and-canonicalizing-graphs).

## pyshacl, owlrl and SPARQLWrapper

| Library call | fastrdf |
|---|---|
| `pyshacl.validate(data, shacl_graph=shapes)` | read the shapes into a named graph, then `report = m.validate(shape_graph="urn:shapes")`; `report.conforms`, `report.results()` |
| `pyshacl.validate(..., inference="rdfs")` | `m.infer_rdfs()` before `m.validate(...)` |
| `owlrl.DeductiveClosure(RDFS_Semantics).expand(g)` | `m.infer_rdfs()`, or `m.infer(profile="rdfs")` for the full closure |
| `owlrl.DeductiveClosure(OWLRL_Semantics).expand(g)` | `m.infer(profile="owl-rl")` |
| `SPARQLWrapper(url)`, `setQuery`, `query().convert()` | `m.query_external(q, url)` gives a DataFrame |
| `SPARQLStore`, `SERVICE` in rdflib | `m.set_federation(allowed_endpoints=[url])`, then `SERVICE <url> { ... }` in `m.query` |

Inferred triples go to the transient graph, so they are queried and validated but not written with
the data, where owlrl adds them to the graph itself. Pass `target_graph=fastrdf.DEFAULT_GRAPH` to
`infer(profile=...)` to keep them with the data. See
[reasoning-validation.md](reasoning-validation.md).

## A worked translation

rdflib, one triple at a time:

```text
g = Graph()
EX = Namespace("http://example.net/ns#")
for row in csv.DictReader(open("people.csv")):
    person = EX[row["id"]]
    g.add((person, RDF.type, EX.Person))
    g.add((person, EX.name, Literal(row["name"])))
    if row["age"]:
        g.add((person, EX.age, Literal(int(row["age"]))))
adults = []
for person in g.subjects(RDF.type, EX.Person):
    age = g.value(person, EX.age)
    if age is not None and age.toPython() >= 18:
        adults.append(str(g.value(person, EX.name)))
g.serialize("people.ttl", format="turtle")
```

fastrdf, one operation per step:

```python
with open("people.csv", "w") as f:
    f.write("id,name,age\nalice,Alice,30\nbob,Bob,\ncarol,Carol,12\n")

m = Model()
m.add_prefixes({"ex": EX})
m.add_template("""
ex:Person [ ottr:IRI ?id, xsd:string ?name, ? xsd:integer ?age ] :: {
    ottr:Triple(?id, a, ex:Person),
    ottr:Triple(?id, ex:name, ?name),
    ottr:Triple(?id, ex:age, ?age)
} .
""")
people = pl.read_csv("people.csv").with_columns(id=EX + pl.col("id"))
m.map("ex:Person", people)                     # a null age gives no ex:age triple

adults = m.query("""
SELECT ?name WHERE { ?p a ex:Person ; ex:name ?name ; ex:age ?age FILTER(?age >= 18) }
""")["name"].to_list()
m.write("people.ttl", format="turtle", prefixes={"ex": EX})
```

## What has no counterpart

| rdflib feature | What to do |
|---|---|
| N3, RDFa, TriX, HexTuples parsers | parse with rdflib and pass N-Triples on: `m.reads(g.serialize(format="nt"), format="ntriples")` |
| `Graph` subclasses, plugin stores (SQLAlchemy, Berkeley DB, Oxigraph) | `Model()` in memory, `m.save` to save it and `Model.load` to load it; `Model(storage="disk", storage_folder=...)` for graphs larger than memory |
| A Python object per triple or per resource (`Resource`, `g.resource(...)`) | work on DataFrames from `SELECT`, or `DESCRIBE` for one resource |
| `Graph.namespace_manager`, `g.qname(uri)`, `g.compute_qname` | write a small helper over the prefix dict that was given to `add_prefixes` |

The bridge, for the one step that needs rdflib:

```python
import rdflib

g = rdflib.Graph().parse(data=m.writes(format="ntriples"), format="nt")   # fastrdf to rdflib
m2 = Model()
m2.reads(g.serialize(format="nt"), format="ntriples")                     # rdflib to fastrdf
```
