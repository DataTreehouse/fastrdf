# Building graphs from data

Contents:

- [Choosing a method](#choosing-a-method)
- [Templates in stOTTR](#templates-in-stottr)
- [map](#map)
- [Types: Polars to XSD](#types-polars-to-xsd)
- [Computing IRIs and values in the template](#computing-iris-and-values-in-the-template)
- [map_triples](#map_triples)
- [map_default and generate_template](#map_default-and-generate_template)
- [JSON, XML and generic DataFrames](#json-xml-and-generic-dataframes)
- [CSVW, R2RML and RML](#csvw-r2rml-and-rml)
- [Templates from an ontology](#templates-from-an-ontology)
- [Streaming: inputs larger than memory](#streaming-inputs-larger-than-memory)
- [Preparing DataFrames](#preparing-dataframes)

The examples use:

```python
import polars as pl
from fastrdf import Model

EX = "http://example.net/ns#"
```

## Choosing a method

| Situation | Method |
|---|---|
| A table where each row describes one or more things, and you choose the vocabulary | a template and `m.map` |
| A table of edges, or of one property per row | `m.map_triples` |
| A table to get into RDF quickly, vocabulary does not matter yet | `m.map_default` |
| JSON or XML with nesting | `m.map_json` / `m.map_xml`, then `m.insert` CONSTRUCT queries to reshape |
| An existing CSVW, R2RML or RML mapping, or a SQL database | `m.map_csvw`, `m.map_r2rml`, `m.map_rml` |
| An ontology that says what instances look like | `fastrdf.generate_templates` |

## Templates in stOTTR

A template is `iri [ parameters ] :: { instances } .`. Mapping it with a DataFrame instantiates it
once per row, and each parameter takes the column with the same name.

```python
m = Model()
m.add_template("""
@prefix ex: <http://example.net/ns#> .

ex:Person [
    ottr:IRI ?id,                     # the values must be IRIs
    xsd:string ?name,
    ? xsd:integer ?age,               # optional: null gives no triple
    ottr:IRI ?country = ex:Norway,    # default, used when the value is null
    List<ottr:IRI> ?knows             # from a Polars list column
] :: {
    ottr:Triple(?id, a, ex:Person),
    ottr:Triple(?id, ex:name, ?name),
    ottr:Triple(?id, ex:age, ?age),
    ottr:Triple(?id, ex:livesIn, ?country),
    cross | ottr:Triple(?id, ex:knows, ++?knows)
} .
""")
```

- `ottr:Triple(subject, predicate, object)` is the base template, and `a` is `rdf:type`.
- Parameters are `[?] [!] [type] ?name [= default]`. `?` makes it optional, `!` forbids blank nodes.
- Types: `ottr:IRI`, an XSD datatype (`xsd:string`, `xsd:integer`, `xsd:double`, `xsd:boolean`,
  `xsd:dateTime`, `xsd:date`, ...), `List<type>`, `NEList<type>`. Without a type it follows the data.
- Arguments are variables, IRIs (`<...>` or prefixed), literals (`"text"`, `"text"@en`, `42`, `true`,
  `"1"^^xsd:integer`), blank nodes (`[]` or `_:b`) and lists (`(1, 2)`).
- `cross | instance(... ++?list ...)` makes one instance per list element. With several `++` lists,
  `cross` takes every combination, `zipMin` and `zipMax` pair them element by element.
- An instance can call another template: `ex:Address(?id, ?street, ?city)`. Templates can be defined
  in any order, and `add_template` replaces a template with the same IRI.
- `rdf`, `rdfs`, `xsd`, `owl` and `ottr` are known without `@prefix`, and so are prefixes added with
  `m.add_prefixes`. OTTR's `none` is not supported: leave an optional value null in the data.
- `m.read_template(path)` reads templates from a file or URL. `m.get_templates()` lists them.

## map

`m.map(template, data, graph=None, validate_iris=True, stream=False)`. The template is an IRI
string, a prefixed name, a `Template` object, or a stOTTR document. The data is a Polars
`DataFrame`, a `LazyFrame` (read in one pass, so it need not fit in memory), `SolutionMappings`
from a query, or an iterable of these.

```python
people = pl.DataFrame({
    "id": [EX + "alice", EX + "bob"],
    "name": ["Alice", "Bob"],
    "age": [30, None],                    # Bob gets no ex:age triple
    "country": [None, EX + "Sweden"],     # Alice gets the default, ex:Norway
    "knows": [[EX + "bob"], []],          # an empty list gives no triples
})
m.map("ex:Person", people)
m.map("ex:Person", people.lazy(), graph="urn:graph:people")
```

Errors to expect: a missing column for a required parameter (`Expected column name is missing`),
invalid IRIs in an `ottr:IRI` column (the message lists examples), and a column whose type does not
match the parameter type. Columns that the template does not use are an error too
(`Unexpected columns`): select the columns first.

## Types: Polars to XSD

| Polars | RDF |
|---|---|
| `Utf8` in an `ottr:IRI` parameter | IRI |
| `Utf8` | `xsd:string` |
| `Int64` | `xsd:long`, or `xsd:integer` when the parameter says so |
| `Int32`, `UInt32` | `xsd:int`, `xsd:unsignedInt` |
| `Float64` | `xsd:double` |
| `Boolean` | `xsd:boolean` |
| `Datetime`, `Date` | `xsd:dateTime`, `xsd:date` |
| `Decimal(38, 16)` | `xsd:decimal` (precision 38 and scale 16 are required) |
| `List` | a list, for `++` expansion |

Give the parameter a type whenever the datatype matters downstream, for example `xsd:integer` for
values that SHACL shapes or other tools expect as integers.

## Computing IRIs and values in the template

Arguments can be function calls, written `(function argument ...)`, so IRIs and casts are defined
once in the template and not in every DataFrame. The functions are the SPARQL built-ins, the
operators, XSD casts, and functions defined with `def`:

```python
m = Model()
m.add_template("""
@prefix ex: <http://example.net/ns#> .

def ex:toIRI(xsd:string ?localName) -> ottr:IRI :: (
    IRI (CONCAT "http://example.net/id/" (ENCODE_FOR_URI ?localName))
) .

ex:Planet [ xsd:string ?name, ? xsd:string ?star, xsd:string ?mass, ? xsd:string ?label_no ] :: {
    ottr:Triple((ex:toIRI ?name), rdfs:label, ?name),
    ottr:Triple((ex:toIRI ?name), rdfs:label, (STRLANG ?label_no "no")),
    ottr:Triple((ex:toIRI ?name), ex:orbits, (ex:toIRI ?star)),
    ottr:Triple((ex:toIRI ?name), ex:mass, (xsd:decimal ?mass))
} .
""")
m.map("ex:Planet", pl.DataFrame({
    "name": ["11 Com b"], "star": ["11 Com"], "mass": ["19.4"], "label_no": ["11 Com b"],
}))
```

`STRLANG` is the way to make language-tagged strings from a column. An error in a function gives no
value, as in SPARQL, so the triple is left out.

## map_triples

`m.map_triples(data, predicate=None, graph=None)` adds triples from the columns `subject` and
`object`, with the predicate from a `predicate` column or the `predicate=` argument:

```python
m = Model()
m.map_triples(pl.DataFrame({
    "subject": [EX + "alice", EX + "bob"],
    "object": [EX + "bob", EX + "carol"],
}), predicate=EX + "knows")
m.map_triples(pl.DataFrame({
    "subject": [EX + "alice", EX + "bob"],
    "predicate": [EX + "age", EX + "age"],
    "object": [30, 25],
}))
```

Subjects and predicates are IRIs. A string `object` column holds either only IRIs or only literals:
mixing them raises an error, so split the DataFrame or use a template.

## map_default and generate_template

`m.map_default(df, primary_key_column)` makes a template with the key column as the subject and one
triple per other column, with predicates in `urn:fastrdf_default:`, adds it to the model, maps the
data and returns the template text:

```python
df = pl.DataFrame({"id": [EX + "a", EX + "b"], "weight": [1.5, None], "label": ["A", "B"]})
template = m.map_default(df, "id")
```

`m.generate_template(df, "id")` returns the same template without mapping. Use it as a starting
point: print it, change the predicates to the real vocabulary, and `m.map(edited_template, df)`.

## JSON, XML and generic DataFrames

`map_json`, `map_xml` and `map_df` mirror the structure of the input in the Façade-X vocabulary
(`fx: <http://sparql.xyz/facade-x/ns/>` for structure, `xyz: <http://sparql.xyz/facade-x/data/>` for
keys). Map into the transient graph, then build the real model with CONSTRUCT:

```python
from fastrdf import TRANSIENT_GRAPH

m = Model()
m.map_json('{"name": "Alice", "address": {"city": "Oslo"}, "tags": ["a", "b"]}', graph=TRANSIENT_GRAPH)
m.insert("""
PREFIX xyz: <http://sparql.xyz/facade-x/data/>
PREFIX ex: <http://example.net/ns#>
CONSTRUCT { ?person a ex:Person ; ex:name ?name ; ex:city ?city }
WHERE {
    ?r xyz:name ?name ; xyz:address/xyz:city ?city .
    BIND(IRI(CONCAT("http://example.net/ns#", ENCODE_FOR_URI(?name))) AS ?person)
}""")
```

They take a path, a string, or an iterable of documents (the lines of a JSON Lines file).
`uuid_namespace=` makes the generated node IRIs reproducible. For flat records, reading them with
Polars (`pl.read_ndjson`, `pl.read_csv`) and using a template is simpler and faster.

## CSVW, R2RML and RML

- `m.map_csvw(source, metadata=None, minimal=False)` converts CSV and TSV as W3C CSV on the Web
  specifies, using `<file>-metadata.json` when it is there. It returns the SPARQL Update it ran.
- `m.map_r2rml(mapping, database=..., tables=...)` runs a W3C R2RML mapping. `mapping` is a Turtle
  path or text. `database` is a DuckDB connection or any object whose `query(sql)` returns a Polars
  DataFrame, and `tables` gives DataFrames by `rr:tableName` or by SQL text.
- `m.map_rml(mapping, sources={...})` runs an RML mapping over CSV, JSON (JSONPath) and XML (XPath)
  sources, given by their `rml:source` name as a path or as the document text.

```python
mapping = """
@prefix rr: <http://www.w3.org/ns/r2rml#> .
@prefix ex: <http://example.net/ns#> .
<#Pump> rr:logicalTable [ rr:tableName "pump" ] ;
    rr:subjectMap [ rr:template "http://example.net/pump/{id}" ; rr:class ex:Pump ] ;
    rr:predicateObjectMap [ rr:predicate ex:name ; rr:objectMap [ rr:column "name" ] ] .
"""
m = Model()
m.map_r2rml(mapping, tables={"pump": pl.DataFrame({"id": [1, 2], "name": ["Feed pump", "Booster"]})})
```

When there is no existing mapping, prefer a template: it is shorter and typed.

## Templates from an ontology

`fastrdf.generate_templates(model, prefixes=...)` makes one template per class from
`rdfs:subClassOf`, `rdfs:domain`, `rdfs:range` and OWL restrictions. The subject parameter is `id`,
and the other parameters are optional and named by the prefixed property, such as `ex:flowRate`:

```python
from fastrdf import generate_templates

ontology = Model()
ontology.reads("""
@prefix ex: <http://example.net/ns#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
ex:Pump a owl:Class .
ex:flowRate a owl:DatatypeProperty ; rdfs:domain ex:Pump ; rdfs:range xsd:double .
""", format="turtle")
templates = generate_templates(ontology, prefixes={"ex": EX})

m = Model()
for t in templates.values():
    m.add_template(t)
m.map(EX + "Pump", pl.DataFrame({"id": [EX + "p1"], "ex:flowRate": [12.0]}))
```

## Streaming: inputs larger than memory

A `LazyFrame` or an iterable of DataFrames given to `m.map` is mapped batch by batch into the model.
When the result should go to a file and not into the model, `stream=True` returns a `ModelStream`:
a lazy pipeline that runs per batch in a fresh model when `.collect()` is called.

```python
m = Model()
m.add_prefixes({"ex": EX})
m.add_template("ex:Reading [ ottr:IRI ?sensor, xsd:double ?value ] :: { ottr:Triple(?sensor, ex:value, ?value) } .")
big = pl.DataFrame({"sensor": [f"{EX}s{i}" for i in range(10_000)], "value": [float(i) for i in range(10_000)]})
batches = (big.slice(i, 1_000) for i in range(0, 10_000, 1_000))

(
    m.map("ex:Reading", batches, stream=True)
    .insert("CONSTRUCT { ?s a ex:Sensor } WHERE { ?s ex:value ?v }")
    .write("readings.nt")
    .collect()
)
```

Steps are `.update(...)`, `.insert(...)`, `.infer(...)` and `.write(path, format=...)`
(`"ntriples"`, `"turtle"` or `"nquads"`; since fastrdf 0.35.0 the format can come from a `.nt`,
`.ttl` or `.nq` extension instead). Each step sees only the current batch, so rows that must be
joined have to be in the same batch. `map_triples`, `map_default`, `map_json` and `map_xml` take
`stream=True` too.

## Preparing DataFrames

Do the shaping in Polars before mapping:

```python
raw = pl.DataFrame({"code": ["a 1", "b/2"], "label": ["A", "B"], "parent": ["root", None]})
df = raw.select(
    id=EX + pl.col("code").str.replace_all(r"[^A-Za-z0-9_-]", "_"),   # make a valid IRI
    label=pl.col("label"),
    parent=EX + pl.col("parent"),                                     # null stays null
)
```

- Build IRIs with string concatenation on the whole column. Characters such as spaces, `<`, `>` and
  `"` are not allowed in IRIs: replace them, or build the IRI in the template with `ENCODE_FOR_URI`.
- pandas input: `pl.from_pandas(pdf)`.
- To map query results back in, pass `m.query(q, solution_mappings=True)` straight to `m.map`: the
  types are kept, and no brackets need stripping.
