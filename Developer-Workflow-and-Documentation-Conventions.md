Below is an early proposal outlining best practices for how data source ingests or updates are described, tracked, and documented. It is currently being tested and refined by the Dipper Team, and thus subject to change.

-----------------

### I. Overview
As detailed below, data source descriptions, ingest status, and ingest-related artifacts will live in one of the following locations:

1. **[Github Ingest Tickets](https://github.com/monarch-initiative/dipper/wiki/Developer-Workflow-and-Documentation-Conventions#iii-template-for-add-source-github-tickets)**: An "Add Source" ticket tagged with the `ADD-SOURCE` label describes each initial source ingest, hosts high-level discussion, and links to key artifacts (e.g. "[Add Source: CIViC](https://github.com/monarch-initiative/dipper/issues/445)", Template available here). As needed, a separate 'update source' ticket, tagged with an `UPDATE_SOURCE` label, will describe and track subsequent refactoring or extensions after initial ingest ticket is closed.  
2. **[Monarch Ingest Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175)**: A central spreadsheet tracks source ingest status and priority (currently a Google Spreadsheet).
3. **[Ingest Artifact Folders](https://github.com/monarch-initiative/ingest-artifacts/tree/master/sources)**: A single folder for each source to store artifacts related to data exploration, modeling, and QA generated during the ingest process.
4. **[Data QA Logs](https://drive.google.com/drive/u/0/folders/0ByKzIoedGeqJVHlxY0x5QXRVT0U)**:  A single doc per source logs more granular developer discussions and QA notes throughout a source ingest (currently Google docs - but proposal to move to a Github ticket) 

--------------------------

### II. Dipper Ingest Artifacts 
The following types of artifacts can be generated for a given source as it is explored, modeled, transformed, and quality-assured through the Dipper pipeline. These **Ingest Artifacts** will live in source-specific directories in the github repo [**here**](https://github.com/monarch-initiative/dipper/tree/master/docs), with the exception of **Data QA Logs** which currently live [**here**](https://drive.google.com/drive/u/0/folders/0ByKzIoedGeqJVHlxY0x5QXRVT0U), and the **Dipper test.ttl** files which live [**here**](http://data.monarchinitiative.org/ttl/).  

**Source Data Exploration Artifacts**
 - _**Source Data Views:**_  Curated subsets or cleaned versions of source data that facilitate exploration.
 - _**Python Notebooks:**_  Notebook set up for programmatic exploration of source data to be consumed by Dipper

**Data Modeling and Transformation Artifacts**
 -  _**Developer Cmaps:**_   Standardized diagrams that specify a target data model for a particular source, along with informal transform specifications for mapping source data to the target model. e.g. [here](https://github.com/monarch-initiative/ingest-artifacts/blob/master/sources/ClinVar/Initial%20ingest/ClinvarXML_20170207.cmap).
 -  _**Term Translation Tables**_:  Text documents that hold all source-to-target concept and IRI mappings used to convert data for a given source.  e.g. [here](https://github.com/monarch-initiative/dipper/blob/3c903f6a26b6217b28dd65b772f30c3cc69d39e6/translationtable/clinvarxml_alpha.tt)

**Data QA and Testing Artifacts**
 - _**Dipper test.ttl files:**_  A slim version of each transformed data set that holds selected subset of records for QA and testing purposes.
 - _**Data QA Logs:**_   A central doc used to track in-the-weeds developer exchanges about data testing and QA.
 - _**Python Notebooks:**_   Notebooks set up for programmatic exploration and QA of Dipper outputs.
 - _**Unit tests:**_  Automated scripts to test specific aspects of Dipper outputs.
 - _**Test Queries:**_   SPARQL or Cypher query sets used for exploration and QA of Dipper outputs. 

**Documentation Artifacts**
 - _**Public Cmaps:**_  Final versions of data model diagrams scoped for public consumption.
  
--------------------------

### III. Workflow and Documentation Best Practices

**When a new source is identified as an ingest target:**

1. Create an "Add Source" Github ticket and tag with the `ADD_SOURCE` label. This ticket should describe the nature of the source data, the specific subset that will be targeted for ingest, the utility of the data in Monarch, its download/access location, and any available source documentation (e.g. "[Add Source: CIViC](https://github.com/monarch-initiative/dipper/issues/445)").
2. Add the new source to the [Monarch Ingest Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175) worksheet.

**When ingest work begins:**

1. Create a new [Ingest Artifact Folder](https://github.com/monarch-initiative/dipper/tree/master/docs/) for the source in the Dipper Github repo to hold artifacts generated during the ingest (e.g. modeling docs, translation tables, data exploration, QA artifacts). 
2. Create a [Data QA Log](https://drive.google.com/drive/u/0/folders/0ByKzIoedGeqJVHlxY0x5QXRVT0U) for the source in the Monarch Data Google Drive folder. (Can seed each new doc with [this template](https://docs.google.com/document/d/1O38Obc3fz9-jU2yOR1e5wNn1aPvpcHqGXChI6ApbZso/edit)).  _TO DO: Consider option of using a "[Source] QA Log" Github ticket instead of a google doc for this work._
3. As artifacts are generated, check them off the list in the Add Source ticket. 

**When the initial ingest is complete:**

1. Close the original `ADD_SOURCE` ingest ticket.
2. In the [Monarch Ingest Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175) worksheet, mark status as 'completed' in the 'Ingest Status' column. 
3. If there are unresolved issues or plans for ingesting additional data from the source, create a new 'update source' ticket and tag with an `UPDATE-SOURCE `label. This ticket should reference the closed original ticket, and describe issues and/or future ingest plans.

**If/When follow up work is initiated:**

1. Add new row to the [Monarch Ingest Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175) worksheet to describe and track progress of this work.
2. Track progress and scope of this work (e.g. issues being addressed, new data types being targeted) in the 'update source' ticket.
3. When the update is completed, document this in the 'update source' ticket, and mark the entry in the Monarch Ingest Dashboard as completed.


