**For general docs on the Open Tree of Life API probably want https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs instead of this page!**

This is a list of the API calls used internally in opentreeoflife between various components. 

## Domains/endpoints
*Soon* we'll support the following mapping of services to domains:

| Nickname               | Domain                         |
|------------------------|--------------------------------|
| `{API_DOMAIN}`         | http://api.opentreeoflife.org  |
| `{OPENTREE_DOMAIN}`    | http://api.opentreeoflife.org  |
| `{OTI_DOMAIN}`         | http://api.opentreeoflife.org  |
| `{TAXOMACHINE_DOMAIN}` | http://api.opentreeoflife.org |
| `{TREEMACHINE_DOMAIN}` | http://api.opentreeoflife.org |

*Currently* (May 26, 2014) these domains are:

| Nickname               | Domain                         |
|------------------------|--------------------------------|
| `{API_DOMAIN}`         | http://ashby.opentreeoflife.org  |
| `{OPENTREE_DOMAIN}`    | http://dev.opentreeoflife.org  |
| `{OTI_DOMAIN}`         | http://ashby.opentreeoflife.org  |
| `{TAXOMACHINE_DOMAIN}` | http://ot9.opentreeoflife.org |
| `{TREEMACHINE_DOMAIN}` | http://ot9.opentreeoflife.org |

The web-service calls are a bit easier to describe, if we introduce the 
following variables to describe the routing used in these domains:

| Nickname               | Route                                    |
|------------------------|------------------------------------------|
|`{API}`                 | `{API_DOMAIN}/api/v1`                    |
|`{CURATOR}`             | `{OPENTREE_DOMAIN}/curator`              |
|`{OTI}`                 | `{OTI_DOMAIN}/oti/ext/QueryServices/graphdb` |
|`{TAXOMACHINE}`         | `{TAXOMACHINE_DOMAIN}/taxomachine/ext/TNRS/graphdb`  |
|`{TREEMACHINE}`         | `{TREEMACHINE_DOMAIN}/treemachine/ext/GoLS/graphdb`  |

# Public methods

| URL                                     | Verb   | Summary                | Notes |
| ----------------------------------------|--------|------------------------|-------|
| `{API}/study/{STUDYID}`                 | GET    | Get NexSON for `STUDYID` | |
| `{API}/study/{STUDYID}`                 | PUT    | Edit `STUDYID` |  Authentication required. |
| `{API}/study/{STUDYID}`                 | DELETE | Remove `STUDYID` |  Authentication required. |
| `{API}/study`                           | POST   | Create a new study  | Called by `curator`. Authentication required.|
| `{API}/study/{STUDYID}/file`            | POST   | Add a file associated with `STUDYID` |  **Does this work?** |
| `{CURATOR}/default/to_nexson`           | ????   | External format -> NexSON converter | |
| `{CURATOR}/default/merge_otus`          | ????   | Simplifies NexSON by joining OTUs and Trees groups | |
| `{CURATOR}/supporting_files/delete_file/{FILENAME}`  | ????   | Deletes a supporting file. | Authentication ????|
| `{OTI}/findAllStudies`                  | ????   | Returns study IDs for studies matching query | | 
| `{TAXOMACHINE}/getContextsJSON`         | ????   | Returns a list of taxonomic contexts (which can be used in subsequent TNRS calls to match to subset of the entire taxonomy) | |
| `{TAXOMACHINE}/autocompleteBoxQuery`         | ????   | Matches name or partial name to taxa in OTT | |
| `{TREEMACHINE}/getDraftTreeID` | ???? | |
| `{TREEMACHINE}/getDraftTreeForNodeID` | ???? | |
| `{TREEMACHINE}/getDraftTreeForOttolID` | ???? | |
| `{TREEMACHINE}/getNodeIDForottId` | ???? | |
| `{TREEMACHINE}/getSourceTree` | ???? | |
| `{TREEMACHINE}/getSyntheticTree` | ???? | |

# Non-public methods
| URL                               | Verb   | Summary                | Notes |
| ----------------------------------|--------|------------------------|-------|
| `{API}/study/nudgeIndexOnUpdates` | ????   | trigger a call to OTI to index new content | GitHub web-hook.  | 
| `{OTI_DOMAIN}/ext/IndexServices/graphdb/indexNexsons` | ???? | Causes OTI to index the NexSON | |