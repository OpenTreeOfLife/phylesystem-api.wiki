The primary NexSON documentation is at [http://opentree.wikispaces.com/NexSON](http://opentree.wikispaces.com/NexSON). 

This page is a short-term scratchpad/sandbox for fleshing out the details of how annotations that are added to NexSON files during a process of commenting or validation should be structured.

### Background

NexSON is a JSON format derived from NexML using BadgerFish conventions. NexML is intended to be used to encode phylogenetic trees, alignments, and associated information. NexSON implements several of the NexML first-class object types including a top-level study object (the `nexml` object), which may contain a number of other first-class objects of the types: `otus`, `otu`, `trees`, `tree`, `node`, and `edge`. For more information, see the other NexSON pages and the NexML schema.

#### The `meta` element

As a means to store additional metadata, the NexML schema defines a `meta` tag, which may be a child of any first-class NexML object. These `meta` tags may contain arbitrarily complex, discretionary data structures, and are intended to contain metadata annotating the first-class element to which they are attached. In NexSON, sets of `meta` tags are represented as a JSON array, stored under they `meta` key in the first-class object to which the meta tags apply. For example:

```
{  
    "tree": {
        "meta": [
            {
                "@property": "the meta element property type",
                "childElement": { "$": "inner text of this child element" },
                "aDifferentChild": { "$": "foo" }
            },
            {
                "@property": "a different property type",
                "arrayValue": [
                    {"$": "inner text of an 'arrayValue' child of this meta element" },
                    {"$": "another arrayValue" },
                    {"$": "and a final one" }
                ]
            }
        ]
    }
}
```

The content of these meta tags is unconstrained by the NexML schema. For example, phenoscape embeds data structured according to other XML schemas inside meta tags. See some example phenoscape files [here](https://raw.github.com/phenoscape/phenoscape-data/master/Curation%20Files/completed-phenex-files/Baldwin_Johnson_1996.xml).

#### NexSON annotations for the Open Tree of Life Project

This document proposes a standardized model to facilitate efficient and straightforward storage and retrieval of human- and machine-generated annotation metadata regarding a NexSON study and its contained objects. The goals of this proposed model are limited to the scope of the Open Tree of Life project. Thus, no attempt is made to generalize a model suitable for all conceivable annotation purposes under the sun. Rather, the concepts are tailored to suit the activities expected to occur as part of the OToL workflow, including (but not necessarily limited to):

1. Study curation
2. NexSON structural validation
3. Data quality assessment
4. Metadata persistence
5. Cross-purpose communication of OToL tools

Extensions to this model, or other models, may be required for other purposes outside the defined scope.

Much of the content documented here was originally discussed in the [Annotations thread](https://groups.google.com/forum/?fromgroups&hl=en#!topic/opentreeoflife-software/2M-ooDmu-Jw) on the opentreeoflife-software@googlegroups.com. Where appropriate, attempts have been made to incorporate concepts from related projects addressing the formalization of annotation data, including [Open Annotation](http://www.openannotation.org/spec/core/), [Annotation Ontology](https://code.google.com/p/annotation-ontology/wiki/Homepage), and the [W3C PROV Ontology](http://www.w3.org/TR/prov-o/).

[editorial note: stopping here for the moment]

### 1. Proposed syntax

#### 1.1 Primary annotation objects

Three primary annotation object classes are proposed: `annotationEvent`, `agent`, and `message`. This three-part breakdown corresponds to the [PROV data model](http://www.w3.org/TR/2013/REC-prov-o-20130430/#starting-points-figure), with its `Activity`, `Agent`, and `Entity` types corresponding to NexSON `annotationEvent`, `agent`, and `message` objects respectively. The roles of these object types are defined as follows:

An `annotationEvent` is a one-time event, during which an agent generates one or more messages related to a study or element(s) within it. Each `annotationEvent` should generate one or more `message` objects.

An `agent` is a person or program that creates annotations, possibly acting on behalf of another agent.

A `message` is a simple data structure provides information about a particular target object. `message` objects should only be assigned to the following first-class NexSON object types:

##### 1.1A: List of annotatable elements

1. study (the `nexml` element)
3. `tree`
4. `node`
5. `edge`
6. `otu`

#### 1.2 Storage conventions

##### 1.2.1 Containers

Annotation information may conceivably be stored anywhere (e.g. within single-file NexSON documents, or externally accessible via URL). For convenience and simplicity, at this time we propose storing annotations within NexSON documents themselves. Three top-level NexSON `meta` element containers are proposed to store collections of primary annotation objects. These container elements are in fact NexSON `meta` elements, whose `@property` value may be equal to `annotationEvents`, `agents`, or `messages`. Corresponding annotation elements of each respective type should be stored in the appropriate `meta` container.

Exactly one `annotations` and one `agents` container should exist for a given study, as children of the `nexml` object itself. These containers should contain all of the `annotation` and `agent` objects associated with `message` objects applied to elements within the study.

The `message` objects themselves should be stored in `messages` containers that are attached to the least inclusive element to which the information in the `message` applies. Thus, one `messages` container may exist as a child of each annotated object (see 1.1A for a list of annotatable object types) in the study. Where to store the messages may be a rather arbitrary choice in many cases, but placements facilitating ease of interpretation and semantic consistency are encouraged.

Thus, the `messages` element attached to top-level `nexml` element should contain `message` objects that describe information about the study itself, or about one of its associated `annotation` or `agent` objects; `messages` containers attached to a `tree` element should contain `message` objects specific to that tree, but `message` objects specific to a single node within that tree should be stored in a `messages` container attached to the node itself; etc.

-----
 
If we put warnings/queries/errors in the `meta` that is inside the top-level `nexml` object, then the curator application could grab the annotations, and quickly ascertain which parts of the study have problems. 
This will require that app to hold onto tree, node, edge and otu IDs until it has the data to instantiate objects of those types. But that does not seem too onerous.

#### Proposal 1a: syntax of the contents of top-level `meta` objects (ot:annotations, ot:agents, ot:messages)

All Annotations and Agents, and study-level Messages, will be collected in a few top-level `meta` elements. In accordance with Badgerfish conventions (for XML compatibility), each will contain a single property with an array of objects inside.

Annotations collection:

| tag | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| @property | "ot:annotations" | |
| @xsi:type | "nex:ResourceMeta" | |
| annotation | list of `annotation` elements | See details below |

Agents collection:

| tag | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| @property | "ot:agents" | |
| @xsi:type | "nex:ResourceMeta" | |
| agent | list of `agent` elements | See details below |

Messages collection:

| tag | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| @property | "ot:messages" | |
| @xsi:type | "nex:ResourceMeta" | |
| message | list of `message` elements | NOTE that this includes study-level messages only. Others may be located in the `meta` tags of a related object within the study. See details below. |


#### Proposal 1b: syntax of a localized message collection

An annotation `message` closely related to a Nexson element (tree, node, etc) should be stored within that element, in a `meta` element. This should use the same format as defined for the central Messages collection above. Note that many unrelated messages (from different annotations) can be gathered in this `meta` element.


#### Proposal 2: syntax of the contents of an `annotation` object:

| tag | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| id | string | unique among the set of IDs used in this file (not necessarily globally unique) |
| $ | string | human-readable **description** of the type of annotation (e.g. "NexSON validation" or "treemachine import check") |
| author | string | id of the `agent` (person or tool) that created the annotation; see below |
| onBehalfOf | string | **optional** id of a second `agent` (generally human) who is ultimately responsible for this annotation |
| dateCreated | String in [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) | date that the annotation was created |
| **annotatedElementPassesValidation** (was: "isValid") | boolean | default True. False indicates that the author is a validating service (rather than just a commenting tool), and the service views the **nexson element to which this annotation is attached** (was: "study") as invalid in some serious way. The details should be in the messages. |
| invocation | object | object that contains the relevant info need to rerun (see below for description of invocation object) - only applicable to machine-generated annotations |
| preserve | boolean | False by default. True serves as a flag to future invocations of the same tool (software Agent), indicating that the message should be retained. (MTH: I can't remember the use case for this, but it was in my notes, so I included it here) | 
| other | object | object (key to string, number, or boolean) for additional information |

#### Proposal 2a: syntax of an `invocation` object (sub-object of `annotation`)

| tag | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| commandLine | list of strings | (optional) args |
| env | object **(what type of object?)** | relevant key to string value pairs **(I am not sure what this means... Clarification?)** |
| method | string | GET, PUT... for web services |
| params | object **(what type of object?)** | parameters required in for the web-services call |
| checksPerformed | list of strings | list of Message Codes (see below) that the service claims to have checked for | 

#### Proposal 3: syntax of the contents of an `agent` object

An Agent can be a human author or a program. (Is there a standard way of describing a software tool that we should be using here?) Here is the basic info we want:

| tag | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| id | string | unique among the set of IDs used in this file (not necessarily globally unique) |
| name | string | Name of software that produced the annotation, or authorized user (GitHub username or email) |
| url | string | URL of service or page that describes the tool (blank for a human) |
| description | string | human-readable description of the tool, or full name for a human |
| version | string | version number string of the authoring tool (blank for a human) |
| other | object | object (key to string, number, or boolean) for additional information |

#### Proposal 4: syntax of a `message` object

| tag | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| id | string | unique among the set of IDs used in this file (not necessarily globally unique) |
| severity | **string** | one of the defined Severity values (like logger message levels; see below) |
| code | string | one of the Message Codes (see below) |
| **humanReadableMessageType** | **string** | **one of the Message Types (see below). Optional if the Message Code indicates that a front end should be able generate a message from the code (see below).** |
| **humanReadableMessage** (was: name for message type (see next table)) | string | human-interpretable message (ie. no NexSON IDs).  Optional if the Message Code indicates that a front end should be able generate a message from the code (see below). |
| dataAnnotation | string | Optional. More precise message for machine consumption |
| data | string or object **(???)** | fields depend on the Message Code (see below) **HOW?** |
| refersTo | ? | path to the object that the message refers to  (see path syntax below ) |
| other | object | object (key to string, number, or boolean) for additional information |

#### Proposal 4B: Severity levels for Message objects (expanded from previous table)

| tag | explanation |
| --- | ----------- |
| ERROR | an error. generally designates a fail condition |
| WARNING | a warning. designates a condition that is not encouraged but is not generally a fail condition |
| INFO| neither a warning nor an error |

#### Proposal 4B: syntax of a Message object

The following message types (borrowed from the Open Annotation and Annotation Ontology projects)  are used to define different cases for the human-readable message (if there is one):

| tag | explanation |
| --- | ----------- |
| **NONE** (new) | there is no human-readable message |
| **NOTE** (was: note) | a general, human-readable note |
| **COMMENT** (was: comment) | this suggests editorial intent |
| **REPLY** (was: reply) | points to another annotation (Note, Comment, or Reply) | 
| **EXPLANATORY_NOTE** (was: explanatoryNote) | by the curator? |
| **QUESTION** (was: question) | specifically asks for reply or clarification |
| **ERRATUM** (was: erratum) | identifies an error (added by curator to historical stuff? or by a reviewer?) |

#### Proposal 4C: list of Message Codes

This is intended to be an extensible, controlled vocabulary of the
types of messages, warnings,... that we anticipate seeing. 
Preferably, many of the codes along wih the `data` blob in the message will be rich enough to create a meaningful user interface for the 
message (without simply forcing the UI to simply display the `messageForUser` and hope that user will know how to react to the message).

Codes that we should anticipate seeing regularly during curation

| code name | `data` contents | explanation |
| --------- | --------------- | ----------- |
| REFERENCED_ID_NOT_FOUND | {key: string, value: string} | The NexSON attribute with the name key refers to an ID, but the ID is not in the NexSON. We have about 3000 cases of this with @otu in nodes or @source in edge objects not matching. |
| TIP_WITHOUT_OTU | {} | `refersTo` object is a node that is a tip on the tree, but is not mapped to any OTU object. This is an NexSON error, not failure to map to OTT. We have about 3000 cases | 
| UNRECOGNIZED_PROPERTY_VALUE | {key: string, value: string} | the `meta` array associated key value pair in which the key is recognized, but the value is not valid. We have about 51 cases of this in which key is "ot:branchLengthMode" and value is "ot:years" (which is deprecated, I think). | 
| MISSING_OPTIONAL_KEY | string | the attribute is not found. Used to report lack of "ot:dataDeposit", "ot:focalClade", "ot:inGroupClade", "ot:ottolid", and "ot:studyPublication" fields. So we have about 32 thousand of these |
| NO_ROOT_NODE | {} | tree that is `refersTo` has no node flagged as the root. We have 12 cases |
| TIP_WITHOUT_OTT_ID | {} | `refersTo` is a node with and otu, but the otu has no OTT ID. (about 31 thousand cases) |
| MULTIPLE_TIPS_MAPPED_TO_OTT_ID | {nodes:[list of IDs]} | `refersTo` is a tree the nodes listed are tips in the tree that map to the same OTT ID (about 31 thousand nodes) |
| MULTIPLE_TREES | {} | trees element is `refersTo` and it has multiple trees with no indication of which one treemachine should prefer to use |
| UNRECOGIZED_TAG | string | value of an `ot:tag` meta is not understood. This is not unexpected at all (and this sort of message will probably be suppressed), but the validator does emit it currently so we can see what tags are being used. |
| UNVALIDATED_ANNOTATION | {key: string, value: string} | a object in the `meta` list was an unrecognized key. Not surprising (will be suppressed). | 
| CONFLICTING_PROPERTY_VALUES | list of key-value pairs that conflict | Flags with conflicting meanings, for example the "delete me" and the "choose me" tags |
| NO_TREES | {} | file contains no trees that are not flagged for deletion | 
| NON_MONOPHYLETIC_TIPS_MAPPED_TO_OTT_ID | list of lists of IDs. each sublist is a set of nodes that are monophyletic on the tree and for which all the tips have the same OTT ID | This code is more serious than  MULTIPLE_TIPS_MAPPED_TO_OTT_ID because it indicates cases in which different arbitrary prunings could lead to different phylogenetic statements | 


Codes that can be emitted when we support POSTing of NexSON. These 
indicate serious problems with the NexSON (and we can probably be
unfriendly about them in terms of UI, because they'll probably be
encountered by developers):

| code name | `data` contents | explanation |
| --------- | --------------- | ----------- |
| MISSING_MANDATORY_KEY | string - key name | `refersTo` object lacks a mandatory attribute. | 
| UNRECOGNIZED_KEY | string - key name | `refersTo` object has an attribute that is not allowed by the NeXML schema | 
| MISSING_LIST_EXPECTED | ? | element (e.g. edge) that should be a list, was not | 
| DUPLICATING_SINGLETON_KEY | string | the attribute specified was encountered more than one time, though it should have been found only once (e.g. a doi) |
| REPEATED_ID | string | ID found more than once | 
| MULTIPLE_ROOT_NODES | {} | tree has more than one node marked as root |
| MULTIPLE_EDGES_FOR_NODES | {} | node has more than one edge to parent | 
| CYCLE_DETECTED | {node : id string} | tree has a cycle (including the referenced node) |
| DISCONNECTED_GRAPH_DETECTED | {}  | tree is not connected graph |
| INCORRECT_ROOT_NODE_LABEL | {} | the node labelled as the root has a parent |


Codes generated by the opentree web app (curation UI):

| code name | `data` contents | explanation |
| --------- | --------------- | ----------- |
| OTU_MAPPING_HINTS | object | Object describing 'searchContext' (string) and required 'substitutions' (sub-objects) |
| SUPPORTING_FILE_INFO | object | Object describing 'files' (sub-objects) |


#### Proposal 6: syntax for path to object being annotated

Used in the `refersTo` field to indicate the target of the comment. It seems like we can just expand the parts of an absolute path expression (taking advantage of IDs and the fact that NexSONs are not that "deep").
Avoiding strict use of a JSON version ofXPATH will avoid parsing on the string and dealing with funky IDs (which are legal but could make naive parsing hard to implement).

| tag | legal value(s) | explanation |
| ------ | -------------- | ----------- |
| top | "meta" "otus" or "trees" | child of the nexml element |
| otusID | string | only if otus is top |
| otuID | string | only if otus is top. Optional |
| treesID | string | only if trees is top |
| treeID | string | only if trees is top. Optional |
| edgeID | string | only if trees is top and tree ID is specified. Optional |
| nodeID | string | only if trees is top and tree ID is specified. Optional |
| metaID | string | only if meta is top (useful for replies) |
| annotationID | string | only if meta is top |
| messageID | string | only if meta is top; NOTE that message may be "localized" anywhere in the study! |
| property | string | optional. property of the element referenced  by the preceding parts of the path |
| inMeta | bool | The property is in the meta list of the element referenced by the preceding parts of the path |


The pseudocode  for processing on of these paths would be something like this (assuming that [] looks of a property or contained ID in an object):

<pre>
function find_prop_in_meta(meta_list, prop) {
  for (element in meta_list) {
    if (element.property == path.property) {
        return element
    }
  }
  throw InvalidPathException()
}

function resolve(nexml, path) {
  if (path.top == "meta") {
    el = nexml.meta
  } else if (path.top == "otus") {
    otus = nexml.otus[path.otusID];
    if (defined(path.otuID)) {
      el = otus[path.otuID]
    } else {
      el = otus
    }
  } else if (path.top == "trees") {
    trees = nexml.trees[path.treesID]
    if (defined(path.treeID)) {
      tree = trees[path.treeID]
      if (defined(path.nodeID)) {
        el = tree[path.nodeID]
      } else if (defined(path.edgeID)) {
        el = tree[path.edgeID]
      } else {
        el = tree
      }
    } else {
      el = trees;
    }
  } else {
    throw InvalidPathException();
  }
  if (defined(path.inMeta)) {
    return find_prop_in_meta(el.meta, path.property)
  }
  if (defined(path.property)) {
    return el[path.property]
  } else {
    return el
  }
}
</pre>

### Examples

#### Use cases

Presumably the [curator app](http://dev.opentreeoflife.org/curator) (see the "curator" subdir of [the opentree repo](https://github.com/OpenTreeOfLife/opentree) ) will try to render a subset of this information to curators. Specifically the annotations could be warnings, error messages, and queries to the curators. 

Some annotations could also be "extra" contributions to the study data, that need not be shown to curators. These could still be useful for users of the git repo of the studies (currently this is [the treenexus repo](https://github.com/OpenTreeOfLife/treenexus), but that name will probably change soon).

#### An example annotation
Taken from study 1003:
<pre>

{
    "$": "Open Tree NexSON validation", 
    "@property": "ot:annotation", 
    "@xsi:type": "nex:ResourceMeta", 
    "author": {
        "description": "validator of NexSON constraints as well as constraints that would allow a study to be imported into the Open Tree of Life's phylogenetic synthesis tools", 
        "invocation": {
            "checksPerformed": [
                "MISSING_MANDATORY_KEY", 
                "MISSING_OPTIONAL_KEY", 
                "UNRECOGNIZED_KEY", 
                "MISSING_LIST_EXPECTED", 
                "DUPLICATING_SINGLETON_KEY", 
                "REFERENCED_ID_NOT_FOUND", 
                "REPEATED_ID", 
                "MULTIPLE_ROOT_NODES", 
                "NO_ROOT_NODE", 
                "MULTIPLE_EDGES_FOR_NODES", 
                "CYCLE_DETECTED", 
                "DISCONNECTED_GRAPH_DETECTED", 
                "INCORRECT_ROOT_NODE_LABEL", 
                "TIP_WITHOUT_OTU", 
                "TIP_WITHOUT_OTT_ID", 
                "MULTIPLE_TIPS_MAPPED_TO_OTT_ID", 
                "NON_MONOPHYLETIC_TIPS_MAPPED_TO_OTT_ID", 
                "INVALID_PROPERTY_VALUE", 
                "PROPERTY_VALUE_NOT_USEFUL", 
                "UNRECOGNIZED_PROPERTY_VALUE", 
                "MULTIPLE_TREES", 
                "UNRECOGNIZED_TAG", 
                "CONFLICTING_PROPERTY_VALUES", 
                "NO_TREES"
            ], 
            "commandLine": [
                "--validate"
            ]
        }, 
        "name": "normalize_ot_nexson.py", 
        "url": "https://github.com/OpenTreeOfLife/api.opentreeoflife.org", 
        "version": "0.0.1a"
    }, 
    "isValid": false, 
    "messages": [
        {
            "code": "NON_MONOPHYLETIC_TIPS_MAPPED_TO_OTT_ID", 
            "comment": "Multiple nodes that do not form the tips of a clade are mapped to the OTT ID \"210453\". The clades are \"node503822\" +++ \"node503824\" +++ \"node503827\" +++ \"node503832\" in \"tree(id=tree1945)\"\n", 
            "data": {
                "nodes": [
                    [
                        "node503822"
                    ], 
                    [
                        "node503824"
                    ], 
                    [
                        "node503827"
                    ], 
                    [
                        "node503832"
                    ]
                ]
            }, 
            "preserve": false, 
            "refersTo": {
                "inMeta": false, 
                "top": "trees", 
                "treeID": "tree1945", 
                "treesID": "trees1003"
            }, 
            "severity": "WARNING"
        }
    ]
}
</pre>