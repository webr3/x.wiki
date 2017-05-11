N3 Rules can be used to reduce the set of statements in a Graph to the smallest set required to successfully store or transmit information.

## Example

### `G1` data file
```
@prefix : <http://example.org/test#>.
@prefix fam: <http://example.org/fam#>.

:nathan fam:mother :hazel .
:hazel fam:sister :alice .
:hazel fam:brother :bob .
:nathan fam:aunty :alice .
:nathan fam:uncle :bob .
```

### simple family schema

```
@prefix fam: <http://example.org/family#>.
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.

fam:mother rdfs:subPropertyOf fam:parent .
fam:father rdfs:subPropertyOf fam:parent .
fam:sister rdfs:subPropertyOf fam:sibling .
fam:brother rdfs:subPropertyOf fam:sibling .
```

### simple rules
```
@prefix : <http://example.org/test#>.
@prefix fam: <http://example.org/fam#>.
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.

{ ?p1 rdfs:subPropertyOf ?p2 . ?s ?p1 ?o } => { ?s ?p2 ?o } .
{ ?person fam:parent ?parent . ?parent fam:sister ?x } => { ?person fam:aunty ?x } .
{ ?person fam:parent ?parent . ?parent fam:brother ?x } => { ?person fam:uncle ?x } .
```

### `G2` Deduced Statements

By applying the rules to the data `G1` and the schema we can deduce the following statements:

```
:nathan fam:aunty :alice.
:nathan fam:uncle :bob.
:nathan fam:parent :hazel.
:hazel fam:sibling :alice.
:hazel fam:sibling :bob.
```

### Difference

If we do `G3 = diff(G1, G2)`, that is find those statements which are in G1 but not in G2, we produce a graph `G3` which consists of only 3 statements, the minimum required for storage and transmission.

```
:nathan fam:mother :hazel.
:hazel fam:sister :alice.
:hazel fam:brother :bob.
```

Though this is a simple example, it clearly illustrates a ~40% reduction in storage and transfer requirements.

## Conclusion

This briefly outlines a simple approach to data optimization and graph reduction, which can easily be achieved in order to provide real world savings to storage, transfer, data complexity, and maintenance.