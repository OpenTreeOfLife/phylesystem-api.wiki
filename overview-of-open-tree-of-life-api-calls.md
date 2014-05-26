# Public methods
| URL                                     | Verb   | Summary                | Notes |
| ----------------------------------------|--------|------------------------|-------|
| `{API}/study/{STUDYID}`                 | GET    | Get NexSON for `STUDYID` | |
| `{API}/study/{STUDYID}`                 | PUT    | Edit `STUDYID` |  Authentication required. |
| `{API}/study/{STUDYID}`                 | DELETE | Remove `STUDYID` |  Authentication required. |
| `{API}/study`                           | POST   | Create a new study  | Called by `curator`. Authentication required.|
| `{API}/study/{STUDYID}/file`            | POST   | Add a file associated with `STUDYID` |  **Does this work?** |
| `{OPENTREE}/curator/default/to_nexson`  | ????   | External format -> NexSON converter | |
| `{OPENTREE}/curator/default/merge_otus` | ????   | Simplifies NexSON by joining OTUs and Trees groups | |
| `{OPENTREE}/curator/supporting_files/delete_file/{FILENAME}`  | ????   | Deletes a supporting file. | Authentication ????|
| `{OTI}/ext/QueryServices/graphdb/findAllStudies` | ???? | Returns study IDs for studies matching query | | 

# Non-public methods
| URL                               | Verb   | Summary                | Notes |
| ----------------------------------|--------|------------------------|-------|
| `{API}/study/nudgeIndexOnUpdates` | ????   | trigger a call to OTI to index new content | GitHub web-hook. **For internal use only** | 
