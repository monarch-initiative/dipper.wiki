The system will be written in python to maximize the ability to use APIs and scripts to multiple bioinformatics resources.

At the core of the system will be an abstract class "BaseIngester" (see python ABC module). This may potentially be subclasses for broad different classes (e.g. URLBasedIngester).

Each resource will have its own ingester which will be its own class. E.g. HPODiseasePhenotypeIngester (camelcase or underscores?). Classes can potentially be organized into modules (e.g. all genotype-phenotype in one module) for maintenance purposes.

```
[BaseIngester] --> [RDFGraph]
    ^
    |
[HPODiseasePhenotypeIngester]

```

Each Ingester will have a handle to a RDFGraph object. This will be a wrapper around rdflib. There will be convenience methods like "addTriple(s,p,o)". This should also free the ingestion code from needing to worry about common prefixes, etc. This will also take care of standard design patterns, such as the reified annotation pattern. It will also take care in part of producing the void object (see DDI section).

When the ingester is done, it can call "dump()" in the base class which will write out the ttl

Each module will also contain convenience methods such as "addPhenotypeAssociation" to avoid code duplication.

We probably want to avoid creating an all-encompassing object model, but it may be useful to have a small number of cross-domain data modeling classes, e.g. a class for 'evidence'. If we go too far this route we should examine reusing the same OM in the main server code (which would obviously be hindered by one being python the other js). But this should probably not be necessary. The ingester should be kept as simple as possible. TB Discussed.

## Views

See
 http://www.slideshare.net/andreas_schultz/data-translation-with-sparql-11
for one strategy

The basic idea is to keep the basic translation to ttl v simple, and use the expressive power and declarativity of sparql to make derived graphs (views)

Cypher is also a possibility here