The data model for each Dipper source is currently defined and documented in concept maps (cmaps). These cmaps diagrammatically represent the rdf to be generated for one or more exemplar records in the source data. Each of these 'source-specific' target models conforms to a 'global' target model that defines common patterns for structuring data across all Monarch sources.  
* **Section I** of this document describes the process of modeling and transforming source data in the Dipper pipeline is illustrated below.  
* **Section II** describes the various ways cmaps are used in the Dipper workflow.  
* **Section III** provides a brief overview of the graphical notation and syntax used in cmaps to describe rdf data.  
---------------
### I. Semantic Data Modeling and Integration
![](https://github.com/monarch-initiative/ingest-artifacts/blob/master/docs/BioWeave_Sem_Integration_Figure_2016-12-14a.jpg)
**(A)** Community Ontologies are used in **(B)** Global Target Models that cover common ontological types and data patterns. Each ingested dataset conforms to a **(C)** Source-Specific Target Model representing a subset of the global model. **(D)** Source Data and Models inform target models spanning diverse formats and access mechanisms. **(E)** Transform Code specifies and executes data transformations needed to lift selected data from the source model into the target. **(F)** Transformed Data populates the source-specific target model with instance data and gets loaded into the **(G)** Target Data Store with data from other sources, where it is synced through merging of duplicates and linking to related instances in the larger dataset.`

---------

### II. Utility of Concept Maps in the Dipper Pipeline
 
1. **Allow ontologists/data modelers to rapidly prototype and evaluate data models, and share them with dipper developers**  
    * The cmaps use a compact syntax for specifying rdf that makes models easier to visualize and understand.
		
2. **Provide a target data model specification for a given source**
    * The cmaps do this using one or more exemplar records, for which they fully specify the rdf output desired from Dipper (as opposed to defining a formal, computable schema).
    * If there is heterogeneity/irregularity across records from the source (e.g. variability in structure or content), multiple examples are diagrammed to account for the spectrum of variation.
    * The cmap notations also indicate what data should be derived from the ingested source, vs data that should come from existing ontologies/data already in SciGraph (e.g. labels of class iris used to indicate type of instances in the data are shown in cmaps for human readability, but 'commented out' so coders know not to pull class labels from the source).
	
3. **Optionally provide an informal 'transform specification' for a given source**
    * In addition to their informal target model specification function, cmaps can also provide informal transform specifications that describe how to translate source data (jcsv, xml, json, etc) to the desired target rdf model.
    * This is currently captured in structured 'annotations' on each node in the cmap, that provide the following types of information:
         * **Node Type:** The 'meta' type of the node - one of [ named individual | anonymous individual | punned class  ]
         * **IRI Source:**  The location in the source data where the identifier needed to build an IRI is found (e.g. which column, element, attribute, etc).
         * **IRI Structure:**  How to construct an IRI for the entity from a namespace and unique identifier pulled from the data.
        * **IRI Label:** How to construct a label for the entity.
        * **IRI Type:**  The source and rules for determining the rdf:type of the entity represented by the IRI.
        * **Notes:** Additional issues or considerations.
	
4. **Provide a 'gold standard' for unit tests to validate dipper output for a given source (in progress)**
    * We are developing a script to convert the cmap to ttl for the diagrammed exemplar record, using the text-based export format for cmaps. 
    * For example, see the SGD cmap and derived ttl files [here](https://github.com/monarch-initiative/ingest-artifacts/tree/master/sources/SGD). 
    * This ttl can be passed to a sparql query and used as a unit test to QA generated data (i.e. to check if dipper output contains exact triples specified in the cmap diagram)


5. **Provide persistent, granular documentation of the data**
    * Useful for developers and users to understand what we pull from each data source, and how it is structured.
        * e.g. monarch developers writing sparql to index data
        * e.g. external developers users querying via cypher or sparql endpoints, etc
        * e.g. ... 

Note that what cmaps **do not  provide** is a computable schema that can be used to automatically and comprehensively validate Dipper output.  But as noted above, they can provide gold standard ttl for one or more records to support validation using sparql-based unit tests. If the exemplar record(s) for a source cover the full spectrum of variability in the source data, this should in theory provide a pretty good set of unit tests to validate dipper output.

---------------

### III. Concept Map Graphical Notation and Syntax
As noted above, concept map diagrams of exemplar records from data sources fully specify the rdf output desired from the Dipper pipeline. The graphical cmap notation we developed can be viewed as a diagrammatic rdf serialization, as its allows complete representation an rdf data graph. The figure below illustrates the base graphical notation and syntax, and provides an example of how a simple **Dipper cmap graph** (two nodes and an edge) compactly represents an **RDF graph** comprised of seven triples. We use the [cmaptools](https://cmap.ihmc.us/) application to generate concept maps, but other concept mapping or diagramming tools should be able to reproduce the features of the Dipper notation and syntax.
  
  
![](https://github.com/monarch-initiative/ingest-artifacts/blob/master/docs/12-8-17%20Dipper%20cmap%20notation%20figure.jpg)