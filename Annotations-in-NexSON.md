The primary NexSON documentation is at [http://opentree.wikispaces.com/NexSON](http://opentree.wikispaces.com/NexSON). The [Annotations thread](https://groups.google.com/forum/?fromgroups&hl=en#!topic/opentreeoflife-software/2M-ooDmu-Jw) on the opentreeoflife-software@googlegroups.com is the source of much of the content discussed here. In response to [a query by JAR to the nexml-discuss list](http://sourceforge.net/mailarchive/message.php?msg_id=31344501), Hilmar Lapp pointed us to [some phenoscape files](https://raw.github.com/phenoscape/phenoscape-data/master/Curation%20Files/completed-phenex-files/Baldwin_Johnson_1996.xml) that show examples of embedding other schemas of XML inside. 
So it seems that we can be relatively unconstrained with what we put inside a `meta` tag.

This page is a short-term scratchpad/sandbox for fleshing out the details of how annotations that are added to NexSON files during a process of commenting or validation should be structured.

### General context

Git users or tools that interact with git, may want to add information to a NexSON file for an input study. Presumably the [curator app](http://dev.opentreeoflife.org/curator) (see the "curator" subdir of [the opentree repo](https://github.com/OpenTreeOfLife/opentree) ) will try to render a subset of this information to curators. Specifically the annotations could be warnings, error messages, and queries to the curators. 

Some annotations could also be "extra" contributions to the study data, that need not be shown to curators. These could still be useful for users of the git repo of the studies (currently this is [the treenexus repo](https://github.com/OpenTreeOfLife/treenexus), but that name will probably change soon).

### Proposed syntax

#### Proposal 1: put an ot:annotation object in the top-level `meta` element.

NeXML (and therefore NexSON) allow for `meta` tags to be placed at the top level (using IDs to refer to specific parts of the file) or inside other elements.
Currently, the OTOL study API (see the [Design page](https://github.com/OpenTreeOfLife/api.opentreeoflife.org/blob/master/DESIGN.md)) deals with GET and POST of the entire NexSON blob.
However, we have some big studies, so we'll have to switch pretty quickly to loading part of the study info and then fetching more info as needed.

If we put warnings/queries/errors in the `meta` that is inside the top-level `nexml` object, then the curator application could grab the annotations, and quickly ascertain which parts of the study have problems. 
This will require that app to hold onto tree, node, edge and otu IDs until it has the data to instantiate objects of those types. But that does not seem too onerous.

#### Proposal 2: syntax of the contents of an ot:annotation `meta` object

| Syntax | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| @property | "ot:annotation" | |
| $ | string | human-readable name of the type of annotation (e.g. "NexSON validation" or "treemachine import check") |
| @xsi:type | "nex:ResourceMeta" | |
| author | object | Description of the person or tool that created the annotation see below |
| dateCreated | String in [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) | date that the annotation was created |
| dateModified | String in [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) | (optional) date that the annotation was last modified |

#### Proposal 3: syntax of the contents of an author object

| Syntax | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| name | string | Name of software that produced the annotation |
| url | string | URL of service or page that describes the tool |
| version | string | version number string of the authoring tool |


