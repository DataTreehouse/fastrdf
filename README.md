<!-- This file is generated. Changes made to it are overwritten. -->
<h1 align="center">fastrdf</h1>

<p align="center">
  <strong>Build, query, reason over and validate RDF knowledge graphs at DataFrame speed, from Python.</strong>
</p>

<p align="center">
  <a href="https://pypi.org/project/fastrdf/"><img alt="PyPI" src="https://img.shields.io/pypi/v/fastrdf.svg"></a>
  <a href="https://pypi.org/project/fastrdf/"><img alt="Python versions" src="https://img.shields.io/pypi/pyversions/fastrdf.svg"></a>
  <a href="LICENSE"><img alt="License: BUSL 1.1" src="https://img.shields.io/badge/license-BUSL%201.1-blue.svg"></a>
  <a href="https://datatreehouse.github.io/fastrdf/"><img alt="Documentation" src="https://img.shields.io/badge/docs-website-green.svg"></a>
  <a href="#claude-code-skill"><img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-d97757.svg"></a>
</p>

fastrdf is a knowledge graph engine that runs inside your Python process. It turns DataFrames, CSV, JSON, XML and RDF files into a knowledge graph, which you can query with SPARQL and GeoSPARQL, enrich with Datalog rules and reasoning, validate with SHACL and write out in any standard RDF format. You don't need a server or a database: `pip install fastrdf`, create a `Model`, and query results come back as Polars DataFrames.

fastrdf is written in Rust and stores triples column-wise in [Apache Arrow](https://arrow.apache.org/) via [Polars](https://pola.rs/). Mapping and querying therefore run as vectorised, multi-threaded table operations, not one triple at a time.

## Installation

```shell
pip install fastrdf
```

fastrdf is the continuation of maplib. If you come from maplib, see [Migrating from maplib to fastrdf](https://datatreehouse.github.io/fastrdf/migration.html).

Prebuilt wheels are available for Linux, macOS and Windows (Python 3.12+).

On x86_64 Linux, the `fastrdf` package needs a CPU with AVX2 (Intel since 2013, AMD since 2015). For older CPUs, and virtual machines that do not pass AVX2 on, install `fastrdf-lts` instead: the same fastrdf, imported as `fastrdf`, built for CPUs with SSE4.2. `import fastrdf` says so when it is needed.

```shell
pip install fastrdf-lts
```

Do you write code with Claude Code? Install the [fastrdf skill](#claude-code-skill) too, with two commands, and Claude knows the fastrdf API:

```
/plugin marketplace add DataTreehouse/fastrdf
/plugin install fastrdf@fastrdf
```

## Quickstart

Read a small graph, ask it a question and write it:

```python
from fastrdf import Model

m = Model()

# Read a graph. m.read("plant.ttl") reads a file or a URL instead
m.reads("""
@prefix ex: <http://example.org/> .

ex:pump1  a ex:Pump ;  ex:ratedPower 75 .
ex:pump2  a ex:Pump ;  ex:ratedPower 110 .
ex:valve1 a ex:Valve .
""", format="turtle")

# Ask a question in SPARQL. The answer is a Polars DataFrame
df = m.query("""
PREFIX ex: <http://example.org/>

SELECT ?pump ?power WHERE {
    ?pump a ex:Pump ;
          ex:ratedPower ?power .
}
ORDER BY ?pump
""")
print(df)

# Save the graph
m.write("plant.ttl", format="turtle")
```

```text
shape: (2, 2)
┌────────────────────────────┬───────┐
│ pump                       ┆ power │
│ ---                        ┆ ---   │
│ str                        ┆ i64   │
╞════════════════════════════╪═══════╡
│ <http://example.org/pump1> ┆ 75    │
│ <http://example.org/pump2> ┆ 110   │
└────────────────────────────┴───────┘
```

That is the whole loop: a `Model` holds the graph, `read` and `reads` read RDF into it, `query` answers SPARQL with a DataFrame, and `write` saves it.

From here:

- **Build the graph from your own tables.** Map DataFrames, CSV, JSON or XML to RDF with templates: see [Build the graph](#build-the-graph).
- **Add what follows from the data.** Reasoning and Datalog rules: see [Reason and validate](#reason-and-validate).
- **Check the data.** Validate the graph with SHACL: see [Reason and validate](#reason-and-validate).
- **Keep time series where they are.** Query a database together with the graph, without copying its data in: see [Virtualize time series](#virtualize-time-series).

[API_USAGE.md](https://datatreehouse.github.io/fastrdf/usage.html) has a worked example of every method.

## fastrdf Studio

fastrdf Studio is a workbench in the browser for ontologies, concept and data catalogues, mappings, rules, SPARQL and SHACL validation. It comes with fastrdf, and one command runs it on your own machine:

```shell
python -m fastrdf.studio_app
```

Or with [uv](https://docs.astral.sh/uv/), without installing fastrdf first:

```shell
uvx --from fastrdf python -m fastrdf.studio_app
```

Open `http://127.0.0.1:8000` in a browser. There is no login, and your projects are kept in the folder `fastrdf_studio_data` where you ran the command, so they are there the next time. See [studio](https://datatreehouse.github.io/fastrdf/usage.html#studio) for the options, and [explore](https://datatreehouse.github.io/fastrdf/usage.html#explore) to open Studio on a model you have in Python.

## Core concepts

- **`Model`** is the knowledge graph. It holds the triples (in a default graph and any number of named graphs), the templates and the prefixes, and every operation is a method on it.
- **Templates** are reusable patterns of triples, written in [OTTR](https://ottr.xyz/) (as text, or built in Python with `Template`, `Parameter`, `Triple` and friends). Mapping a template with a DataFrame fills each parameter from the column of the same name, for all rows at once.
- **DataFrames in, DataFrames out.** IRIs appear as `"<...>"` strings and literals as native Polars types.
- **Named graphs** keep data, ontologies, shapes and inferences apart. Triples in the reserved graph `fastrdf.TRANSIENT_GRAPH` take part in queries, reasoning and validation, but are not written out unless you ask for them.

## What you can do

For worked examples of every method, see **[API_USAGE.md](https://datatreehouse.github.io/fastrdf/usage.html)**. Each method's docstring documents its parameters (`help(Model.map)`), and the **[documentation site](https://datatreehouse.github.io/fastrdf/)** has the guides and the [API reference](https://datatreehouse.github.io/fastrdf/api/fastrdf/index.html) together, with search.

### Build the graph

| Method | What it does |
|---|---|
| [`m.map(template, data)`](https://datatreehouse.github.io/fastrdf/usage.html#map) | Instantiates an OTTR template once per row of a DataFrame, LazyFrame or iterable of batches, so data larger than memory can be mapped. With `stream=True` it returns a lazy `ModelStream` instead (see below). |
| [`m.map_triples(data, predicate=None)`](https://datatreehouse.github.io/fastrdf/usage.html#map_triples) | Adds triples straight from a DataFrame with `subject` and `object` columns (and optionally `predicate`). |
| [`m.map_default(data, primary_key_column)`](https://datatreehouse.github.io/fastrdf/usage.html#map_default-and-generate_template) | Generates a default template from the columns, with the key column as the subject of one triple per other column, adds it to the model and maps the data with it. |
| [`m.map_df(df)`](https://datatreehouse.github.io/fastrdf/usage.html#façade-x-map_df-map_json-and-map_xml) / [`m.map_json(...)`](https://datatreehouse.github.io/fastrdf/usage.html#façade-x-map_df-map_json-and-map_xml) / [`m.map_xml(...)`](https://datatreehouse.github.io/fastrdf/usage.html#façade-x-map_df-map_json-and-map_xml) | Maps a DataFrame, JSON or XML document to triples with a generic Façade-X mapping that mirrors its structure. JSON and XML also accept an iterable of documents, such as the lines of a JSON Lines file. |
| [`m.map_csvw(source, metadata=None)`](https://datatreehouse.github.io/fastrdf/usage.html#csv-on-the-web-map_csvw) | Converts CSV and TSV files to RDF as specified by the W3C CSV on the Web recommendations, and returns the generated SPARQL Update so you can adapt it. |
| [`m.map_r2rml(mapping, database=db)`](https://datatreehouse.github.io/fastrdf/usage.html#relational-databases-map_r2rml) | Maps relational data to RDF with a W3C R2RML mapping, given as Turtle or stored in a graph of the model (`mapping_graph`). The tables are queried through a Python database object, a DuckDB connection or given as DataFrames. |
| [`m.map_rml(mapping, sources=...)`](https://datatreehouse.github.io/fastrdf/usage.html#csv-json-and-xml-with-rml-map_rml) | Maps CSV, JSON and XML sources to RDF with an RML mapping. JSONPath and XPath iterators and references are evaluated as SPARQL over a temporary Façade-X graph of the source. |
| [`m.map_opc_ua(folder)`](https://datatreehouse.github.io/fastrdf/usage.html#opc-ua-nodesets) | Maps a folder of OPC UA NodeSet2 XML files to RDF. `m.opcua.add_typing_shapes()` then generates SHACL shapes from their type definitions. |
| [`m.map_xmi(path, namespace)`](https://datatreehouse.github.io/fastrdf/usage.html#uml-models-in-xmi-map_xmi) | Maps a UML model in XMI (e.g. from Enterprise Architect or Eclipse UML2) to an OWL ontology with SKOS code lists. |
| [`m.add_template(t)`](https://datatreehouse.github.io/fastrdf/usage.html#stottr-syntax), [`m.read_template(path)`](https://datatreehouse.github.io/fastrdf/usage.html#stottr-syntax) | Add templates from stOTTR text, a `Template` object or a file. |
| [Function calls in templates](https://datatreehouse.github.io/fastrdf/usage.html#function-calls-in-templates) | Template arguments computed with SPARQL functions, e.g. `ottr:Triple((IRI (CONCAT "http://ex.org/" ?id)), ex:powerW, (* ?kw 1000))`, and functions defined with `def` ([API_USAGE.md](https://datatreehouse.github.io/fastrdf/usage.html#function-calls-in-templates)). |
| [`m.get_templates()`](https://datatreehouse.github.io/fastrdf/usage.html#inspecting-templates), [`m.templates_to_graph(graph)`](https://datatreehouse.github.io/fastrdf/usage.html#inspecting-templates) | List the model's templates, or write them as RDF so you can query their structure with SPARQL. |
| [`fastrdf.generate_templates(m, graph)`](https://datatreehouse.github.io/fastrdf/usage.html#templates-from-an-ontology-generate_templates) | Generates one template per class of an ontology from its `rdfs:subClassOf`, `rdfs:domain` and `rdfs:range`. |
| [`m.add_prefixes({...})`](https://datatreehouse.github.io/fastrdf/usage.html#prefixes) | Registers prefixes for use in SPARQL, Datalog and OTTR. |

**Streaming.** [`m.map(..., stream=True)`](https://datatreehouse.github.io/fastrdf/usage.html#5-streaming-with-modelstream) (also `map_triples`, `map_default`, `map_json` and `map_xml`) returns a `ModelStream`: a lazy pipeline of `.update()`, `.insert()`, `.infer()` and `.write()` steps. `.collect()` then runs the pipeline batch by batch in a fresh model, so arbitrarily large inputs go to file with bounded memory.

### Read and write RDF

| Method | What it does |
|---|---|
| [`m.read(source, format=None, graph=None)`](https://datatreehouse.github.io/fastrdf/usage.html#formats) | Reads Turtle, N-Triples, N-Quads, TriG, RDF/XML, JSON-LD, HDT, Jelly or CIM/XML from a path, an object storage URL, bytes or a file-like object. N-Triples, N-Quads, RDF/XML and CIM/XML are parsed in parallel by default, Turtle with `parallel=True`. |
| [`m.reads(string, format)`](https://datatreehouse.github.io/fastrdf/usage.html#formats) | Reads triples from a string. |
| [`m.write(target, format, graph=None)`](https://datatreehouse.github.io/fastrdf/usage.html#formats) | Writes Turtle (pretty-printed), N-Triples, N-Quads, TriG, RDF/XML, JSON-LD, HDT or Jelly to a path, an object storage URL or a binary file-like object. For dataset formats, `graph` can be a list of graphs. |
| [`m.writes(format)`](https://datatreehouse.github.io/fastrdf/usage.html#bytes-and-file-like-objects), [`m.write_bytes(format)`](https://datatreehouse.github.io/fastrdf/usage.html#bytes-and-file-like-objects) | Write to a string, or to bytes (any format, including HDT). |
| [`m.canonicalize()`](https://datatreehouse.github.io/fastrdf/usage.html#canonical-form-canonicalize) | Canonical N-Quads, blank node labels and hash with RDFC-1.0. |
| [`m.write_cim_xml(path, profile_graph)`](https://datatreehouse.github.io/fastrdf/usage.html#cimxml) | Writes IEC 61970-552 / CGMES-compliant CIM/XML, driven by the profile ontologies. |
| [`m.cim`](https://datatreehouse.github.io/fastrdf/usage.html#cutting-a-part-of-a-cim-grid) | The CIM grid tools bound to the model: cutting out part of a grid (`m.cim.cut_to_graph`), serves relations, and [time series of measurements and meter readings, and events such as earth faults and meter events](https://datatreehouse.github.io/fastrdf/usage.html#cim-time-series-mcim), virtualized from a database. |
| [`m.save(path)`](https://datatreehouse.github.io/fastrdf/usage.html#save-and-load), [`Model.load(path)`](https://datatreehouse.github.io/fastrdf/usage.html#save-and-load) | Save and load a whole model in fastrdf's own Parquet-based format, by default as one `.fastrdf` file, which is much faster to reload than RDF text. A folder (`single_file=False`) is used where it is by `Model.load(path, storage="disk")`, without copying or loading it. |

**[Object storage](https://datatreehouse.github.io/fastrdf/usage.html#object-storage).** `read`, `read_template`, `write`, `write_cim_xml`, `save` and `load` also take `s3://`, `gs://`, `az://`/`abfss://`, `https://` and `file://` URLs, with credentials from the environment or `storage_options`.

### Query and update with SPARQL

| Method | What it does |
|---|---|
| [`m.query(sparql)`](https://datatreehouse.github.io/fastrdf/usage.html#8-querying) | Runs SPARQL 1.1 `SELECT` (returns a DataFrame), `CONSTRUCT` and `DESCRIBE` (a list of DataFrames of triples) or `ASK` (a bool). Options include `bindings=` for parameterised queries, `return_format="json"` or `"turtle"`, `graph=` and `include_graphs=`, and `endpoint=` to send the query to a remote SPARQL endpoint. |
| [`m.insert(construct)`](https://datatreehouse.github.io/fastrdf/usage.html#insert) | Runs a `CONSTRUCT` and adds the resulting triples, returning only the new ones. Use `query` first to inspect the triples, then `insert` the same string to commit them. |
| [`m.update(sparql_update)`](https://datatreehouse.github.io/fastrdf/usage.html#update) | Runs SPARQL 1.1 Update (`INSERT`/`DELETE … WHERE`, `CLEAR`, `DROP`, `LOAD`, …). |
| [`m.query_external(sparql, endpoint)`](https://datatreehouse.github.io/fastrdf/usage.html#other-endpoints-endpoint-and-query_external) | Queries another SPARQL endpoint and returns a DataFrame. |
| [`m.set_federation(allowed_endpoints=[...])`](https://datatreehouse.github.io/fastrdf/usage.html#federation-service-and-load) | Enables SPARQL 1.1 Federated Query (`SERVICE`) and `LOAD` for the listed endpoints, using bind joins so remote endpoints only return matching rows. |
| [`m.add_udf(iri, func, output_type)`](https://datatreehouse.github.io/fastrdf/usage.html#add_udf-and-list_udfs), [`m.list_udfs()`](https://datatreehouse.github.io/fastrdf/usage.html#add_udf-and-list_udfs) | Register a Polars function that SPARQL can call, and list the registered ones. |
| [`m.set_query_cache(...)`](https://datatreehouse.github.io/fastrdf/usage.html#the-query-cache), [`get_query_cache()`](https://datatreehouse.github.io/fastrdf/usage.html#the-query-cache), [`query_cache_stats()`](https://datatreehouse.github.io/fastrdf/usage.html#the-query-cache), [`clear_query_cache()`](https://datatreehouse.github.io/fastrdf/usage.html#the-query-cache) | Cache query results, invalidating each one only when a write touches the graphs and predicates the query reads. |

Beyond standard SPARQL 1.1, fastrdf supports:
- length-constrained paths ([`ex:p{2,4}`](https://datatreehouse.github.io/fastrdf/usage.html#bounded-paths-nm));
- the magic predicates [`fastrdf:path`](https://datatreehouse.github.io/fastrdf/usage.html#fastrdfpath) (hop counts and path enumeration), [`fastrdf:shortestPath`](https://datatreehouse.github.io/fastrdf/usage.html#fastrdfshortestpath) (shortest routes with costs and nodes to avoid), and [`fastrdf:component`, `fastrdf:bridge` and `fastrdf:articulationPoint`](https://datatreehouse.github.io/fastrdf/usage.html#graph-algorithms-fastrdfcomponent-fastrdfbridge-fastrdfarticulationpoint) (islands, single points of failure and what-ifs, over stored or derived edges);
- arithmetic on durations, dates and times;
- full-text search with [`fastrdf:fts`](https://datatreehouse.github.io/fastrdf/usage.html#full-text-search-fastrdffts);
- **[GeoSPARQL](https://datatreehouse.github.io/fastrdf/usage.html#geosparql)**. Enable it with `IndexingOptions(geo=True)`; `m.read(..., format="cim/xml", geo=True)` also turns CIM position points into geometries. WKT, WKB and GeoJSON geometry literals are then indexed spatially, and the GeoSPARQL functions work across coordinate reference systems: simple features, Egenhofer and RCC8 relations, distances and areas with units of measure, and constructions such as buffers and intersections. Spatial filters and spatial joins use the index.

Ctrl-C stops a running query, and syntax errors show the offending source with a hint.

### Reason and validate

| Method | What it does |
|---|---|
| [`m.infer_rdfs()`](https://datatreehouse.github.io/fastrdf/usage.html#infer_rdfs) | Applies RDFS entailment (subclass, subproperty, domain and range) and puts the inferred triples in the transient graph. |
| [`m.infer(rules)`](https://datatreehouse.github.io/fastrdf/usage.html#datalog-infer) | Runs Datalog rules to a fixpoint. |
| [`m.infer(profile=...)`](https://datatreehouse.github.io/fastrdf/usage.html#reasoning-profiles-inferprofile) | Materializes a built-in reasoning profile with the Datalog engine: `"owl-rl"` (OWL 2 RL), `"rdfs-plus"` or `"rdfs"` (all RDFS entailment rules). Puts the inferred triples in the transient graph and returns a `ReasoningResult` with the count and the consistency violations. |
| [`m.infer(shape_graph=...)`](https://datatreehouse.github.io/fastrdf/usage.html#shacl-rules-infershape_graph) | Runs the SHACL rules of a shape graph without validating, and puts the inferred triples in the transient graph or in `target_graph`. |
| [`m.validate(shape_graph=...)`](https://datatreehouse.github.io/fastrdf/usage.html#shacl-validate) | Validates the graph with SHACL Core and SHACL-SPARQL, evaluating shapes in parallel, and runs SHACL rules (`sh:rule`). Returns a `ValidationReport` with `.conforms`, `.results()` and `.details()` as DataFrames, and can also write the report as RDF. |

### Virtualize time series

Leave large time series in the databases that hold them, and query them in SPARQL together with the graph.

| Method | What it does |
|---|---|
| [`m.add_virtualization(db, resources)`](https://datatreehouse.github.io/fastrdf/usage.html#virtualizeddatabase-and-add_virtualization) | Adds a virtualized database, with a template per resource. You can add several databases and query them together. Filters, grouping and ordering are pushed down to the database. |
| [`fastrdf.virtualization.*`](https://datatreehouse.github.io/fastrdf/usage.html#fastrdfvirtualization) | Connectors for DuckDB, Snowflake, BigQuery, Databricks, TimescaleDB, InfluxDB 1.8/2/3, Microsoft Fabric (Lakehouse and Warehouse), Azure Data Explorer / Kusto, plus `fastrdf.opcua.OPCUAHistoryDatabase` for OPC UA Historical Access. |
| [`m.map_cdf(client)`](https://datatreehouse.github.io/fastrdf/usage.html#industrial-sources-map_cdf-map_osipi-map_pi_points-map_insights_hub-and-fastrdfip21) | Maps a Cognite Data Fusion data model to RDF and virtualizes its time series. |
| [`m.map_osipi(url, ...)`](https://datatreehouse.github.io/fastrdf/usage.html#industrial-sources-map_cdf-map_osipi-map_pi_points-map_insights_hub-and-fastrdfip21), [`m.map_pi_points(url, ...)`](https://datatreehouse.github.io/fastrdf/usage.html#industrial-sources-map_cdf-map_osipi-map_pi_points-map_insights_hub-and-fastrdfip21) | Read an OSIsoft/AVEVA PI Asset Framework model or the PI Points of a PI Data Archive, and virtualize their recorded values. |
| [`m.map_insights_hub(host, tenant, ...)`](https://datatreehouse.github.io/fastrdf/usage.html#industrial-sources-map_cdf-map_osipi-map_pi_points-map_insights_hub-and-fastrdfip21) | Reads a Siemens Insights Hub asset model and virtualizes its time series. |
| [`fastrdf.ip21.map_ip21(m, url, data_source)`](https://datatreehouse.github.io/fastrdf/usage.html#industrial-sources-map_cdf-map_osipi-map_pi_points-map_insights_hub-and-fastrdfip21) | Adds the tags of an AspenTech InfoPlus.21 historian and virtualizes their values. |
| [`fastrdf.config`](https://datatreehouse.github.io/fastrdf/usage.html#fastrdfconfig) | Stores a model's virtualizations, indexes, query cache settings and saved questions as triples in its own config graph, and applies them with `apply_config(m)`. Secrets are read from environment variables. |

### Serve and explore

| Method | What it does |
|---|---|
| [`m.serve(port=...)`](https://datatreehouse.github.io/fastrdf/usage.html#serve) | Serves the live model over the SPARQL 1.1 Protocol and Arrow Flight in the background. Includes optional updates, auth, CORS, a query log and static web apps, and returns a `Server`. |
| [`m.explore()`](https://datatreehouse.github.io/fastrdf/usage.html#explore) | Opens fastrdf Studio on the model: its SPARQL library queries the model's data, and what you make there is written to the model. Returns a `StudioServer` with `.url`. |
| [`fastrdf.studio()`](https://datatreehouse.github.io/fastrdf/usage.html#studio) | Opens fastrdf Studio, a workbench in the browser for ontologies, concept and data catalogues, mappings, rules, SPARQL and SHACL validation, and returns a `StudioServer` with `.url`. |

### Manage the model

| Method | What it does |
|---|---|
| [`Model(storage=..., storage_folder=...)`](https://datatreehouse.github.io/fastrdf/usage.html#storage-modes) | Chooses `"memory"` (the default) or, with, `"hybrid"` (dictionaries on disk) or `"disk"` (triple tables on disk as Parquet too) for graphs larger than RAM. |
| [`m.size(graph)`](https://datatreehouse.github.io/fastrdf/usage.html#introspection) | Count the triples of a graph. |
| [`m.add_graph(other, ...)`](https://datatreehouse.github.io/fastrdf/usage.html#copying-detaching-and-emptying-graphs), [`fastrdf.add_triples(...)`](https://datatreehouse.github.io/fastrdf/usage.html#copying-triples-between-models-add_triples) | Copy a graph from another model into this one. |
| [`m.detach_graph(graph)`](https://datatreehouse.github.io/fastrdf/usage.html#copying-detaching-and-emptying-graphs), [`m.truncate_graph(graph)`](https://datatreehouse.github.io/fastrdf/usage.html#copying-detaching-and-emptying-graphs) | Split a named graph off into its own model, or empty it. |
| [`m.isomorphic(other, ...)`](https://datatreehouse.github.io/fastrdf/usage.html#comparing-graphs-isomorphic-and-blank_node_mapping), [`m.blank_node_mapping(other, ...)`](https://datatreehouse.github.io/fastrdf/usage.html#comparing-graphs-isomorphic-and-blank_node_mapping) | Tell whether two graphs or datasets are the same up to blank node labels, and get the renaming of blank nodes that shows it. |
| [`m.create_index(IndexingOptions(...))`](https://datatreehouse.github.io/fastrdf/usage.html#indexes-and-compaction), [`m.compact()`](https://datatreehouse.github.io/fastrdf/usage.html#indexes-and-compaction) | Build object, full-text and geo indexes, and merge stored segments. |
| [`fastrdf.set_memory_limit(...)`](https://datatreehouse.github.io/fastrdf/usage.html#memory-limit), [`memory_usage()`](https://datatreehouse.github.io/fastrdf/usage.html#memory-limit), [`memory_limit()`](https://datatreehouse.github.io/fastrdf/usage.html#memory-limit) | Bound the memory queries may use (80% of system memory by default). Over the limit, joins, sorts and aggregations spill to disk. |

A `Model` can be shared between threads: queries and writes to file run concurrently, while changes take an exclusive lock.

## Claude Code skill

The repository [DataTreehouse/fastrdf](https://github.com/DataTreehouse/fastrdf) is also a Claude Code plugin with one skill, [`using-fastrdf`](https://github.com/DataTreehouse/fastrdf/tree/main/skills/using-fastrdf). With it, Claude uses fastrdf where it would otherwise use rdflib, pyshacl, owlrl or SPARQLWrapper, and knows the fastrdf API: templates and `map` for DataFrames, SPARQL with DataFrame results, reading and writing RDF files, saving and loading a model, reasoning, SHACL validation, and how to translate rdflib code.

Install it in Claude Code:

```
/plugin marketplace add DataTreehouse/fastrdf
/plugin install fastrdf@fastrdf
```

Or copy the folder `skills/using-fastrdf` of that repository to `~/.claude/skills/` (for all your projects) or to `.claude/skills/` in a project.

See [Claude Code skill](https://datatreehouse.github.io/fastrdf/skill.html) for what it covers.

## License

fastrdf is licensed under the Business Source License 1.1 (`BUSL-1.1`); see [LICENSE](LICENSE). It is not open source. `pip install fastrdf` installs the whole library; there is no separate edition.

- Anyone may use fastrdf for free outside production: evaluation, development, testing and research.
- Individuals may also use it for free in production for personal use: for their own, non-commercial purposes, and not on behalf of anyone else.
- Accredited educational institutions may also use it for free in production, for teaching, learning and their own research.
- All other production use, including by companies and government institutions, requires a commercial license from [Data Treehouse AS](https://www.data-treehouse.com/): info@data-treehouse.com.
- Each version becomes available under the Apache License 2.0 four years after it is published.

## Learn more

- [Documentation site](https://datatreehouse.github.io/fastrdf/): the guides and the API reference, searchable
- [API usage guide with examples](https://datatreehouse.github.io/fastrdf/usage.html)
- [Claude Code skill](https://datatreehouse.github.io/fastrdf/skill.html): what the skill covers and how to install it
- [API reference](https://datatreehouse.github.io/fastrdf/api/fastrdf/index.html), generated from the type stubs and docstrings
- [Migrating from maplib to fastrdf](https://datatreehouse.github.io/fastrdf/migration.html)
- [Changelog](https://datatreehouse.github.io/fastrdf/changes.html)
- [GitHub issues](https://github.com/DataTreehouse/fastrdf/issues)

To cite fastrdf: M. Bakken, "maplib: Interactive, Literal RDF Model Mapping for Industry," *IEEE Access*, vol. 11, 2023, doi: [10.1109/ACCESS.2023.3269093](https://ieeexplore.ieee.org/document/10106242).

## Copyright

fastrdf is copyright [Data Treehouse AS](https://www.data-treehouse.com/).
