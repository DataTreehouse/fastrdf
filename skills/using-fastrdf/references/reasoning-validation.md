# Reasoning and validation

Contents:

- [Choosing a reasoner](#choosing-a-reasoner)
- [infer_rdfs](#infer_rdfs)
- [Reasoning profiles: OWL 2 RL, RDFS-Plus, RDFS](#reasoning-profiles-owl-2-rl-rdfs-plus-rdfs)
- [Datalog rules](#datalog-rules)
- [Rules as SPARQL](#rules-as-sparql)
- [SHACL validation](#shacl-validation)
- [Where inferred triples go](#where-inferred-triples-go)

The examples use:

```python
from fastrdf import Model, DEFAULT_GRAPH

EX = "http://example.net/ns#"
```

## Choosing a reasoner

| Need | Call |
|---|---|
| Class and property hierarchies, domain and range | `m.infer_rdfs()` |
| The above plus inverse, symmetric and transitive properties, equivalence, `owl:sameAs` | `m.infer(profile="rdfs-plus")` |
| OWL 2 RL: class expressions, property chains, keys, and consistency checks | `m.infer(profile="owl-rl")` |
| The complete RDFS closure with axiomatic triples | `m.infer(profile="rdfs")` |
| Your own rules, also recursive | `m.infer(rules)` with Datalog |
| A single derivation step | `m.insert("CONSTRUCT ...")` |

Start with the cheapest that covers the ontology. These replace owlrl.

## infer_rdfs

`m.infer_rdfs(graph=None)` applies the RDFS rules for subclasses, subproperties, domain and range,
and returns the number of inferred triples.

```python
m = Model()
m.add_prefixes({"ex": EX})
m.reads(f"""
@prefix ex: <{EX}> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
ex:Dog rdfs:subClassOf ex:Animal .
ex:owns rdfs:range ex:Thing .
ex:rex a ex:Dog .
ex:alice ex:owns ex:rex .
""", format="turtle")
print(m.infer_rdfs())                                                # 2
types = m.query("SELECT ?t WHERE { ex:rex a ?t }")                   # Dog, Animal, Thing
```

The ontology and the data must be in the graph that is reasoned over, or the ontology graph must be
merged in with `include_graphs`. With the ontology in its own graph, read it there and reason over
the data with `m.infer(profile="rdfs", include_graphs=["urn:graph:ontology"])`.

## Reasoning profiles: OWL 2 RL, RDFS-Plus, RDFS

`m.infer(profile=..., graph=None, target_graph=None, include_graphs=None, max_violations=1000)`
compiles the schema into rules and runs them to a fixpoint. It returns a `ReasoningResult` with
`inferred_triples`, `consistent`, `violations` (dicts with `rule`, `message` and `nodes`), `rounds`
and `seconds`.

```python
m = Model()
m.reads("""
@prefix ex: <http://example.net/ns#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
ex:partOf a owl:TransitiveProperty ; owl:inverseOf ex:hasPart .
ex:Breaker owl:disjointWith ex:Transformer .
ex:bay1 ex:partOf ex:substation1 . ex:substation1 ex:partOf ex:region1 .
ex:b1 a ex:Breaker, ex:Transformer .
""", format="turtle")
result = m.infer(profile="owl-rl")
print(result.inferred_triples, result.consistent)        # consistent is False
for v in result.violations:
    print(v["rule"], v["message"])                       # cax-dw: ex:b1 is in two disjoint classes
parts = m.query("SELECT ?x WHERE { <http://example.net/ns#region1> <http://example.net/ns#hasPart> ?x }")
```

- `"owl-rl"` implements the OWL 2 RL/RDF rules. Rules that conclude `false` are reported as
  violations and do not raise.
- `"rdfs-plus"` is much cheaper and checks nothing. Use it when only property characteristics and
  hierarchies matter.
- `owl:sameAs` over large groups of equal resources is costly, because the triples of each member
  are copied to the others.

## Datalog rules

`m.infer(rules)` runs Datalog rules to a fixpoint. A rule is `head :- body .`, with triple patterns
as `[subject, predicate, object]`:

```python
m = Model()
m.add_prefixes({"ex": EX})
m.reads(f"""
@prefix ex: <{EX}> .
ex:a ex:parent ex:b . ex:b ex:parent ex:c .
ex:a ex:age 40 . ex:c ex:age 9 .
""", format="turtle")
m.infer("""
[?a, ex:ancestor, ?b] :- [?a, ex:parent, ?b] .
[?a, ex:ancestor, ?c] :- [?a, ex:parent, ?b], [?b, ex:ancestor, ?c] .
[?p, ex:category, "adult"] :- [?p, ex:age, ?age], FILTER(?age >= 18) .
""")
ancestors = m.query("SELECT ?x WHERE { ex:a ex:ancestor ?x }")       # b and c
```

Bodies can use `FILTER(...)` and `BIND(expr AS ?v)`. Prefixes from `add_prefixes` are known, and
`PREFIX` lines can be written in the ruleset. `debug=True` reports rule bodies that match nothing.

## Rules as SPARQL

A rule that is not recursive is a CONSTRUCT. Put the result in the transient graph when it should
not be written with the data:

```python
from fastrdf import TRANSIENT_GRAPH

m.insert(
    "CONSTRUCT { ?c ex:grandparent ?a } WHERE { ?a ex:parent/ex:parent ?c }",
    target_graph=TRANSIENT_GRAPH,
)
```

Transitive closure does not need rules either: use a property path (`ex:parent+`).

## SHACL validation

Read the shapes into a named graph, and validate the data graph against it. This replaces pyshacl.

```python
m = Model()
m.reads("""
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ex: <http://example.net/ns#> .
ex:PersonShape a sh:NodeShape ; sh:targetClass ex:Person ;
    sh:property [ sh:path ex:name ; sh:minCount 1 ; sh:datatype xsd:string ; sh:message "A person needs a name"@en ] ;
    sh:property [ sh:path ex:age ; sh:datatype xsd:integer ; sh:minInclusive 0 ] .
""", format="turtle", graph="urn:graph:shapes")
m.reads("""
@prefix ex: <http://example.net/ns#> .
ex:alice a ex:Person ; ex:name "Alice" ; ex:age 30 .
ex:bob a ex:Person ; ex:age -1 .
""", format="turtle")

report = m.validate(shape_graph="urn:graph:shapes")
print(report.conforms)                                   # False
results = report.results()                               # a DataFrame, one row per result
print(results.select("focus_node", "source_constraint_component", "message"))
```

- `report.results()` has the columns of a SHACL validation result (`focus_node`, `result_path`,
  `value`, `source_shape`, `source_constraint_component`, `result_severity`, `message` as a list of
  strings). It is `None` when the data conforms, so check `report.conforms` first.
- `data_graph=` validates a named graph. `report_graph="urn:graph:report"` also writes the report
  as RDF into that graph, to query it or write it as Turtle.
- `include_details=True` adds `report.details()`. `only_shapes=[...]` and `deactivate_shapes=[...]`
  select shapes by IRI.
- SHACL Core and SHACL-SPARQL constraints are supported, and `sh:rule` rules run as part of
  validation.
- Validation sees the transient graph, so run `m.infer_rdfs()` or `m.infer(profile=...)` first when
  shapes target superclasses (what pyshacl does with `inference="rdfs"`).
- Group and count violations in Polars:
  `results.group_by("source_shape", "source_constraint_component").len()`.

## Where inferred triples go

`infer_rdfs` and `infer(profile=...)` put inferred triples in the transient graph: later queries and
validation see them, and `m.write` does not write them. To materialise them with the data, pass
`target_graph=DEFAULT_GRAPH` (or the name of the graph) to `infer(profile=...)`. To write only the
inferred triples, `m.write("inferred.ttl", format="turtle", graph=TRANSIENT_GRAPH)`. To query without them, pass
`include_graphs=[]`. When several named graphs are reasoned over separately, give each its own
`target_graph`, since there is one transient graph for the whole model.
