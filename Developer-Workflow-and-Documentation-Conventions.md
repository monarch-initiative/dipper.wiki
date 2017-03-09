Below is an early proposal for best practices to be applied in documenting and tracking Dipper ingests. It is currently being tested and refined by the Dipper Team, and thus subject to change.

---------------

### I. Overview
Here we describe best practices for how data source ingests or updates are described, tracked, and documented throughout their ingest cycle. We also provide provides templates to support more efficient and consistent implementation of these conventions.   

As detailed below, data source descriptions, ingest status, and ingest-related artifacts will live in one of the following locations:

1. **[Github Ingest Tickets](https://github.com/monarch-initiative/dipper/wiki/Developer-Workflow-and-Documentation-Conventions#iii-template-for-add-source-github-tickets)**: An "_Add-Source_" tagged ticket for describing each initial source ingest, hosting high-level discussion, and linking to key artifacts. If needed a second "_Update Source_" ticket can be used to track subsequent improvements after initial ticket is closed.
2. **[Monarch Ingest Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175)**: A central spreadsheet for tracking source ingest status and priority (currently a Google Spreadsheet).
3. **[Ingest Artifact Folders](https://github.com/monarch-initiative/dipper/tree/master/docs)**: A central location for storing artifacts related to _data exploration_ (e.g. Python notebooks and curated source datasets), _data modeling_ (e.g. cmaps and translation tables), and _data QA_ (currently in /docs directory of Dipper Github repo)
4. **[Ingest and QA Logs](https://drive.google.com/drive/u/0/folders/0ByKzIoedGeqJVHlxY0x5QXRVT0U)**:  A single doc per source for logging more granular developer discussions throughout a source ingest (currently Google docs - but propose to move to a Github ticket) 

--------------------------

### II. Workflow and Documentation Best Practices

**When a brand new source is first identified as target for ingest:**

1. Create an "Add Source" Github ticket using the [template ](https://github.com/monarch-initiative/dipper/issues/422#issuecomment-283827955) in the comment below as a guide (copy markdown version of the text into the new ticket, and populate fields as relevant throughout the ingest cycle).
2. Add the new source to the [Monarch Ingest Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175) worksheet.

**When ingest work begins:**

1. Create a new [Ingest Artifact Folder](https://github.com/monarch-initiative/dipper/tree/master/docs/) for this source in the Dipper Github repo to hold artifacts generated during the ingest (e.g. modeling docs, translation tables, data exploration, QA artifacts). 
2. Create an [Ingest and QA Log](https://drive.google.com/drive/u/0/folders/0ByKzIoedGeqJVHlxY0x5QXRVT0U) for this source in the Monarch Data Google Drive folder. (Can seed each new doc with [this template](https://docs.google.com/document/d/1O38Obc3fz9-jU2yOR1e5wNn1aPvpcHqGXChI6ApbZso/edit)).  _Proposal here to use a separate "[Source] Ingest and QA Log"  Github ticket instead of a google doc for this work._
3. As they are generated, add links to these artifacts in ticket according to the template below. 

**When the initial ingest is complete:**

1. Close the original "Add Source" ingest ticket.
2. In the [Monarch Ingest Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175) worksheet, mark status as 'completed' in the 'Ingest Status' column. Then create an entry for the newly completed source in the [Monarch Sources Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=0) worksheet.
3. If there are unresolved issues or plans for ingesting additional data from the source, create a new ticket entitled "Update Source: X". Reference the closed original ticket, and describe issues and/or future ingest plans.

**If/When follow up work is initiated:**

1. Track progress and scope of this work (e.g. issues being addressed, new data types being targeted) in the "Update Source: X" ticket.
2. Add new row to the [Monarch Ingest Dashboard](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175) worksheet to describe and track progress of this work.
3. When the update is completed, document this in the "Update Source: X" ticket, and mark the entry in the Monarch Ingest Dashboard as completed.

-------------------------------------------

### III. Template for "Add Source" Github Tickets
**Instructions:**  Copy markdown text below and use it to seed all new "Add Source" tickets.  
Fill out **Source Information** section as possible, and check off the **Dipper Modeling and QA Artifacts** from the lists below as they are generated and stored in the locations specified at the end of this comment.


**I. Source Information**

- **Source Name:**
- **Source Data Description:** (Describe type of data source contains, what subset we want to target for ingest, requirements/utility within Monarch, etc)
- **Source Data Location:**
- **Source Documentation:**
- **Source Contact Information:**
- **Other Notes:**

**II. Dipper Modeling Artifacts** The indicated artifacts have been generated during exploration and modeling of data from this source:
- [ ] _Dipper Model Cmap(s)_ 
- [ ] _Dipper-Curated Source Dataset(s)_  
- [ ] _Dipper Python Notebook(s)_ 
- [ ] _Term Translation Table_

**III. Dipper QA Artifacts:** The indicated artifacts were created during quality assurance of the transformed data from this source:
- [ ] _Dipper test.ttl file_   
- [ ] _Dipper QA Log_  
- [ ] _Dipper Python Notebook(s)_  
- [ ] _Unit tests_
- [ ] _Test Queries_  

All **Dipper Ingest and QA Artifacts** indicated above can be found in the github repo [**here**](https://github.com/monarch-initiative/dipper/tree/master/docs),  
with the exception of the **Dipper QA Log** which can be found in the GDrive directory [**here**](https://drive.google.com/drive/u/0/folders/0ByKzIoedGeqJVHlxY0x5QXRVT0U),  
and the **Dipper test.ttl** file which can be found [**here**](http://data.monarchinitiative.org/ttl/).  
You can track prioritization and status of this and other sources on the **Ingest Dashboard** [**here**](https://docs.google.com/spreadsheets/d/1V228YQ2JFJl9Hjwv5UXkyZpLy3JJbGC8Xz_WgqPUeXM/edit#gid=707993175).
