# Querying and updating with SPARQL

Contents:

- [query: return types and options](#query-return-types-and-options)
- [Reading results](#reading-results)
- [Parameters: bindings, VALUES and PVALUES](#parameters-bindings-values-and-pvalues)
- [insert: adding derived triples](#insert-adding-derived-triples)
- [update: SPARQL Update](#update-sparql-update)
- [Empty results and errors](#empty-results-and-errors)
- [Large results](#large-results)
- [Extensions: paths, shortest paths and graph algorithms](#extensions-paths-shortest-paths-and-graph-algorithms)
- [Python functions in SPARQL](#python-functions-in-sparql)
- [Remote endpoints and federation](#remote-endpoints-and-federation)
- [Performance](#performance)

The examples use:

```python
import polars as pl
from fastrdf import Model, IRI, Literal, xsd

EX = "http://example.net/ns#"
m = Model()
m.add_prefixes({"ex": EX})
m.reads(f"""
@prefix ex: <{EX}> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
ex:alice a ex:Person ; ex:name "Alice" ; ex:age 30 ; ex:knows ex:bob ; rdfs:label "Alice"@en .
ex:bob a ex:Person ; ex:name "Bob" ; ex:age 25 ; ex:knows ex:carol .
ex:carol a ex:Person ; ex:name "Carol" ; ex:age 41 .
""", format="turtle")
```

## query: return types and options

`m.query(sparql, ...)` runs SPARQL 1.1 `SELECT`, `ASK`, `CONSTRUCT` and `DESCRIBE`.

| Query | Returns |
|---|---|
| `SELECT` | a Polars `DataFrame`, one column per variable |
| `ASK` | a `bool` |
| `CONSTRUCT`, `DESCRIBE` | a list of DataFrames with the columns `subject`, `predicate`, `object` (and `graph` for `GRAPH` blocks in the template) |

| Option | Use |
|---|---|
| `bindings={"var": term}` | constants for variables, see below |
| `graph="urn:g"` | query a named graph in place of the default graph |
| `include_graphs=[...]` | merge more graphs in, as `FROM` does. `None` (the default) includes the transient graph, `[]` only the graph itself |
| `return_format=` | `"json"` (SELECT, ASK), `"turtle"` or `"trig"` (CONSTRUCT, DESCRIBE): gives a string |
| `solution_mappings=True` | a `SolutionMappings` with `.mappings` and `.rdf_types`, for round trips |
| `debug=True` | explains an empty result |
| `timeout=seconds`, `max_rows=n`, `max_memory_mb=n` | limits; `QueryTimeoutError` and `QueryMemoryLimitError` are raised |
| `cache=False` | skip the query cache for this query |

`rdf`, `rdfs`, `xsd` and `owl` are known without `PREFIX`. Register other prefixes once with
`m.add_prefixes({...})`.

```python
df = m.query("SELECT ?p ?name ?age WHERE { ?p ex:name ?name ; ex:age ?age } ORDER BY ?age")
is_friend = m.query("ASK { ex:alice ex:knows ex:bob }")                       # True
triples = m.query("CONSTRUCT { ?p a ex:Adult } WHERE { ?p ex:age ?a FILTER(?a >= 18) }")
turtle = m.query("DESCRIBE ex:alice", return_format="turtle")
```

## Reading results

- IRIs are strings with angle brackets, blank nodes are strings such as `_:b0`.
- A column with one literal datatype is a native Polars column: `xsd:string` is `str`, integers are
  `i64`, `xsd:double` is `f64`, `xsd:boolean` is `bool`, `xsd:dateTime` is `datetime`.
- Language-tagged strings are formatted as `"Alice"@en`.
- A column that mixes types holds N-Triples strings (`"\"Alice\""`,
  `"\"30\"^^<http://www.w3.org/2001/XMLSchema#integer>"`, `"<http://...>"`).
- An unbound variable (from `OPTIONAL`) is null.

Shape the output in the query, so the DataFrame needs no parsing:

```python
df = m.query("""
SELECT ?p (STR(?l) AS ?label) (LANG(?l) AS ?lang) (STR(?p) AS ?iri) (STRAFTER(STR(?p), "#") AS ?local)
WHERE { ?p rdfs:label ?l }
""")
# STR(?p) gives the IRI without brackets. For a whole column afterwards:
people = m.query("SELECT ?p WHERE { ?p a ex:Person }").with_columns(pl.col("p").str.strip_chars("<>"))
```

Then continue in Polars (`group_by`, `join`, `filter`). Use `.iter_rows(named=True)` only when
Python objects per row are really needed, `["col"].to_list()` for one column, and `.item()` for a
single value.

## Parameters: bindings, VALUES and PVALUES

One value per variable: `bindings=`. Values are `IRI`, `Literal`, Python `bool`, `int` and `float`,
or strings in N-Triples syntax. The bound variable must not be in the `SELECT` list.

```python
q = "SELECT ?name WHERE { ?p ex:name ?name ; ex:age ?age }"
m.query(q, bindings={"p": IRI(EX + "alice")})
m.query(q, bindings={"p": "<http://example.net/ns#bob>"})
m.query(q, bindings={"age": 25})
m.query("SELECT ?p WHERE { ?p ex:name ?n }", bindings={"n": Literal("Alice")})
```

Many values: do not loop over queries. Keep the set in the graph and join, or pass the result of
one query to the next with `PVALUES`:

```python
older = m.query("SELECT ?p WHERE { ?p ex:age ?a FILTER(?a > 26) }", solution_mappings=True)
names = m.query(
    "SELECT ?p ?name WHERE { ?p ex:name ?name . PVALUES (?p) people }",
    parameters={"people": older},
)
```

`PVALUES` raises (`Expected columns: ... but got`) when the `SolutionMappings` has no rows: check
`older.mappings.height` first and skip the second query when it is 0.

To use a list of values that comes from Python, build the `SolutionMappings` from a DataFrame:

```python
from fastrdf import SolutionMappings, RDFType

wanted = SolutionMappings(pl.DataFrame({"p": [EX + "alice", EX + "carol"]}), {"p": RDFType.IRI})
names = m.query(
    "SELECT ?p ?name WHERE { ?p ex:name ?name . PVALUES (?p) wanted }",
    parameters={"wanted": wanted},
)
```

## insert: adding derived triples

`m.insert(construct, source_graph=None, target_graph=None)` runs a CONSTRUCT and adds the triples.
It returns the triples that were new, as a dict from predicate IRI to DataFrame. Check with
`m.query` first, then commit with `m.insert` and the same string:

```python
adults = "CONSTRUCT { ?p a ex:Adult } WHERE { ?p ex:age ?a FILTER(?a >= 18) }"
preview = m.query(adults)
new = m.insert(adults)
m.insert("CONSTRUCT { ?b ex:knownBy ?a } WHERE { ?a ex:knows ?b }", target_graph="urn:graph:derived")
```

## update: SPARQL Update

`m.update(sparql_update, graph=None, bindings=None)` runs `INSERT DATA`, `DELETE DATA`,
`INSERT`/`DELETE ... WHERE`, `DELETE WHERE`, `CLEAR`, `DROP`, `ADD`, `COPY`, `MOVE` and `LOAD`. It
returns the number of triples inserted and deleted per graph.

```python
m.update('INSERT DATA { ex:dave a ex:Person ; ex:name "Dave" ; ex:age 17 }')
m.update("""
DELETE { ?p ex:age ?a }
INSERT { ?p ex:age ?next }
WHERE  { ?p ex:age ?a BIND(?a + 1 AS ?next) }
""")
m.update("DELETE WHERE { ex:dave ?p ?o }")
m.update("INSERT { GRAPH <urn:graph:names> { ?p ex:name ?n } } WHERE { ?p ex:name ?n }")
```

## Empty results and errors

- An empty result: run the query with `debug=True`. The explanation names the triple pattern that
  matches nothing, with hints (the predicate is not used in the queried graph, the data has
  `"Bob"@en` where the query says `"Bob"`, an integer where the query has a string, subject and
  object in each other's place), the patterns that match apart but not together, and filters that
  are never true.
- `print(m.describe())` shows the predicates and classes that are there, with their object types.
- Typical causes: the data is in a named graph (`graph=` or `GRAPH`), a wrong namespace (`/` or `#`
  at the end), a plain string compared with a language-tagged one, `"5"` compared with `5`.
- `FastrdfException` is raised for syntax and evaluation errors. SPARQL syntax errors show the line
  and column and what was expected.

## Large results

- `LIMIT` in the query while exploring.
- `m.query_pages(select, page_size=10_000)` iterates over the result as DataFrames with keyset
  pagination, so every page costs the same. `m.query_page(q, page_size=..., page_token=...)` gives
  one page and the token of the next.
- Aggregate in SPARQL (`GROUP BY`, `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP_CONCAT`, `SAMPLE`)
  and not in Python after fetching everything.

```python
for page in m.query_pages("SELECT ?p ?name WHERE { ?p ex:name ?name } ORDER BY ?name", page_size=2):
    print(page.height)
```

## Extensions: paths, shortest paths and graph algorithms

Standard property paths work (`ex:knows+`, `ex:knows*`, `^ex:knows`, `ex:a/ex:b`, `ex:a|ex:b`), and
fastrdf adds:

- bounded paths as in Apache Jena: `ex:knows{2}`, `ex:knows{1,3}`, `ex:knows{2,}`, `ex:knows{,3}`;
- arithmetic on dates, times and durations (`?end - ?start` gives an `xsd:dayTimeDuration`);
- the Jena statistical aggregates `agg:stdev`, `agg:variance`, `agg:stdev_pop` and `agg:var_pop`
  (`PREFIX agg: <http://jena.apache.org/ARQ/function/aggregate#>`);
- magic predicates in `PREFIX fastrdf: <https://datatreehouse.github.io/fastrdf/vocab#>`:
  `fastrdf:path` (hop counts and the nodes of each path), `fastrdf:shortestPath` (shortest or
  cheapest routes, k shortest, nodes to avoid), `fastrdf:component` (connected parts),
  `fastrdf:bridge` and `fastrdf:articulationPoint` (single points of failure).

Use these in place of exporting to networkx:

```python
m.add_prefixes({"fastrdf": "https://datatreehouse.github.io/fastrdf/vocab#"})

within_two = m.query("SELECT ?o WHERE { ex:alice ex:knows{1,2} ?o }")

hops = m.query("""
SELECT ?o ?len WHERE {
    ex:alice fastrdf:path [
        fastrdf:predicate ex:knows ;
        fastrdf:maxLength 3 ;
        fastrdf:object ?o ;
        fastrdf:length ?len
    ]
} ORDER BY ?len""")

route = m.query("""
SELECT ?len ?nodes WHERE {
    ex:alice fastrdf:shortestPath ?path .
    ?path fastrdf:predicate ex:knows ;
          fastrdf:object ex:carol ;
          fastrdf:length ?len ;
          fastrdf:pathNodes ?nodes .
}""")
```

`fastrdf:path` options: `fastrdf:predicate` and `fastrdf:inversePredicate` (repeatable),
`fastrdf:minLength`, `fastrdf:maxLength`, `fastrdf:object`, `fastrdf:length`, `fastrdf:pathMode`
(`"walk"`, `"acyclic"`, `"simple"`), `fastrdf:shortest true`, and `fastrdf:pathIndex`,
`fastrdf:nodeIndex`, `fastrdf:pathNode` for one row per node. `fastrdf:shortestPath` also takes
`fastrdf:weight` (a numeric predicate with the cost of entering a node), `fastrdf:cost`,
`fastrdf:maxCost`, `fastrdf:avoid`, `fastrdf:kShortest`, `fastrdf:allShortest` and `fastrdf:limit`.
For the options of `fastrdf:component`, `fastrdf:bridge` and `fastrdf:articulationPoint`, read the
"SPARQL extensions" section of the guide at https://datatreehouse.github.io/fastrdf/.

## Python functions in SPARQL

`m.add_udf(iri, func, output_type, input_types=None)` registers a function that gets a Polars
DataFrame with the arguments as the columns `"0"`, `"1"`, ... and returns a Series, for all rows at
once:

```python
def shout(df: pl.DataFrame) -> pl.Series:
    return df["0"].str.to_uppercase() + "!"

m.add_udf("urn:udf:shout", shout, xsd.string, [xsd.string])
loud = m.query("SELECT ?p ?loud WHERE { ?p ex:name ?n BIND(<urn:udf:shout>(?n) AS ?loud) }")
```

Prefer built-in SPARQL functions when they do the job: they need no Python call.

## Remote endpoints and federation

```python
m.set_federation(allowed_endpoints=["https://query.wikidata.org/sparql"], timeout=60.0)
```

After this, `SERVICE <https://query.wikidata.org/sparql> { ... }` works in `m.query`, joined with
local data by sending the local values along (a bind join). `m.query_external(query, endpoint_url)`
runs a whole query on a remote endpoint and returns a DataFrame, which replaces SPARQLWrapper.
`headers` sets HTTP headers such as `User-Agent`. `LOAD <url>` in `m.update` needs
`m.set_federation(..., allow_load=True)`.

## Performance

- One query with joins beats many small queries. One `map` with all rows beats many small maps.
- Lookups by object value (`?s ex:serialNumber "123"`) are fast for `rdf:type` and `rdfs:label` by
  default. For other predicates, build an object index:
  `m.create_index(IndexingOptions(object_sort_some=[IRI(EX + "serialNumber")]))` with
  `from fastrdf import IndexingOptions`.
- Repeated identical queries: `m.set_query_cache(True)`. Results are dropped when a write touches
  the graphs and predicates the query reads.
- After many small additions, `m.compact()` merges the stored segments.
- `fastrdf.set_memory_limit(max_memory_mb=...)` bounds memory: joins, sorts and aggregations spill
  to disk above it.
- A `Model` can be shared between threads: queries run concurrently, changes take an exclusive lock.
