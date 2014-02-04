On Jan 31, 2014, the open tree project decided to move to a specialized form of mapping NeXML to JSON.  This is not implemented yet.

# Background

The NeXML standard (https://github.com/nexml/nexml/wiki/NeXML-Manual) describes how to express the core data of a phylogenetic study in XML.
The standard also allows arbitrary key-value pairs to be added to any entity through the use of <code>meta</code> child elements.
Each <code>meta</code> can either be of type LiteralMeta or ResourceMeta.

Because Open Tree's study curation app's manipulations are primarily the addition, deletion, and changing of these <code>meta</code> elements, it makes sense for us to make them accessible.
In a naive transformation of NeXML to JSON, finding a <code>meta</code> property requires iterating through every child <code>meta</code> object, checking the "@property" for the desired property name, and then looking for the value in one of few places ("@content" or "$" for LiteralMeta elements, and "@href" or "$" for ResourceMeta).

The <code>ot:*</code> key-value pairs that the Open Tree project is using to add extra info are documented on the [NexSON](./NexSON) page.

# Syntax Mapping
The NexSON files are produced using a syntactic convention based on the BadgerFish convention (see below).


## Rules for translating a NeXML element to NexSON
The XML tree will be mirrored as a tree of JS objects.
The topmost object contains the root of the XML tree.
Each element in the NeXML is processed using the following rules, such that an XML element becomes an JS object inside its parent.

The first 4 rules only deviate slightly from BadgerFish (see Note in rule #3)

1.  The XML element name becomes the name of the property in the parent JS object.

2.  The text value of the XML element is contained in the <code>$</code> property of the object. Whitespace is stripped from the ends. If the text value of an XML element is broken up by intervening child elements, the <code>$</code> of the object is produced by stripping leading and trailing whitespace from each fragment and concatenating fragments.

3.  The child elements in XML maps to an array of objects. If there are 5 child elements of the same XML element name, then the property in JSON will be an array with 5 elements. *Note:* in BadgerFish single elements are mapped to single JS objects. In the NeXML schema, all of the core objects can be repeated. So an array (of any length) is a more natural mapping. Missing elements are omitted (not written as empty arrays).

4.  XML attributes become properties of the object with a name that is a prefix of <code>@</code> before the property name. So:
<code>&lt;alice charlie="david"&gt;bob&lt;/alice&gt;</code>
at the top level would become:
<pre>{"alice": [{
    "$" : "bob", 
    "@charlie" : "david" }]}</pre>

 ***
 Rules 5 and 6 deal with XML namespaces. They mainly differ from BadgerFish in that the namespaces are only added to the root object:

5.  The default namespace becomes the <code>$</code> property of an <code>@xmlns</code> object, and other namespaces become properties of that object.
The names of the properties are the names of XML namespaces without the "xmlns:" qualifier. So
<pre>&lt;alice xmlns="http://some-namespace" xmlns:charlie="http://some-other-namespace"&gt;bob&lt;/alice&gt;</pre>
as a top-level object becomes:
<pre>{"alice": [{
    "$" : "bob", 
    "@xmnls" : {
        "$": "http://some-namespace",
        "charlie": "http://some-other-namespace"}]}</pre>
Unlike BadgerFish, this <code>@xmlns</code> in only added to the root object.

6. prefixes in an element or attribute name is just treated as part of the name (no substitution of the URL or cropping of the element name to exclude the prefix.

 ***
 Rules 7 and 8 are special case handling of meta elements:
 
7. If an element has <code>meta</code> child element with <code>xsi:type="nex:LiteralMeta"</code> then it must have
  *  a <code>property</code> attribute; we will call the value of this attribute *prop-value*;
  *  a <code>datatype</code> specifying which <code>xsd:</code> <a href="http://www.w3.org/TR/xmlschema-2/#built-in-datatypes">datatype</a> the element holds; we will call the value of this attribute *datatype-value*; and
  *  the data in a <code>content</code> attribute OR in the text content of the element; we will call this the *content-value*;
  
 This sort of meta element will appear in the parent object under a name with a <code>^</code> prefix followed by *property-val*. The *content-value* will be coerced to the JavaScript type that corresponds to *datatype-value*.

 If there are no other attributes of the meta element needing to be mapped, then the key-value pair will have a JS primitive type as its value.
 If there are other attributes that need to be written (such as an <code>id</code> attribute), then the value will be a JS object with *content-value* stored in the <code>$</code> field.

7. If an element has <code>meta</code> child element with <code>xsi:type="nex:LiteralMeta"</code> then it must have
  *  a <code>property</code> attribute; we will call the value of this attribute *prop-value*;
  *  a <code>datatype</code> specifying which <code>xsd:</code> <a href="http://www.w3.org/TR/xmlschema-2/#built-in-datatypes">datatype</a> the element holds; we will call the value of this attribute *datatype-value*; and
  *  the data in a <code>content</code> attribute OR in the text content of the element; we will call this the *content-value*;
  
 This sort of meta element will appear in the parent object under a name with a <code>^</code> prefix followed by *property-val*. The *content-value* will be coerced to the JavaScript type that corresponds to *datatype-value*.

 If there are no other attributes of the meta element needing to be mapped, then the key-value pair will have a JS primitive type as its value.
 If there are other attributes that need to be written (such as an <code>id</code> attribute), then the value will be a JS object with *content-value* stored in the <code>$</code> field.
 
  *  Rule 7A: If the property has <code>xsi:type=nex:LiteralMeta</code> and it can only occur 1 time in an element, then the value is the corresponding JS type as the appropriate JS primitive type.

  *  Rule 7B: If the property has <code>xsi:type=nex:LiteralMeta</code> and it can only occur multiple times, then the value will be an array of the appropriate JS primitive types.

  *  Rule 7C: If the property has <code>xsi:type=nex:ResourceMeta</code> and it can only occur 1 time in an element, then the value is a JS object with a <code>rel</code> attribute value as the property name and either a <code>@href</code> (when the value is in the <code>href</code> attribute in XML) or <code>$</code> in the case of nested <code>meta</code> elements. 

  *  Rule 7D:  If the property has <code>xsi:type=nex:ResourceMeta</code> and it can occur multiple times, then the value will be an array of objects like those described in 8C.

  *  Rule 7E: If the <code>meta</code> element has an <code>id</code> attribute, then it cannot be mapped to a primitive type (because that would lose the ID). So the object, is serialized as an element with the primitive value in the <code>$</code> property.

The implication of 7C and 7D is that the "primary" meta is handled differently from nested metas. We currently do not have any nested metas in our corpus, so we haven't thought much about this.

Note that the type hints (<code>datatype</code> and <code>xsi:type</code> attributes) are not present in the JSON.
Reverse translation is possible by relying on:
1.  the presence/absence of the <code>@rel</code> property as an indication of ResourceMeta/LiteralMeta, and
2.  the fact that we think that we go from JS type to a valid <code>datatype</code> attribute in XML. This would break down if it were important to distinguish like things like <code>xsd:float</code> and <code>xsd:double</code>, but we do not believe that there are cases in which this is needed.

*  Rule 8: <code>meta</code> objects for which the <code>property</code> field does not start with "ot:" are elements in a meta object. The property is the key, and the object serialized follow the same rules as in 7B or 7D. The only difference is that are put in the <code>meta</code> object. Note that the converter tool does not know the cardinality of these meta objects, so it defaults to assuming that there can be multiple (it makes the value an array).

*  Rule 9: if there is an <code>about</code> attribute with a value that refers to the same element's <code>id</code>, then a <code>@about</code> is not present in the JSON. In the JSON to NeXML conversion, this redundant information can be added for each of the objects in NeXML that have IDs. 


## Example
The NeXML snippet below was pieced together from multiple files. So it **does not make sense** biologically. It was constructed to be valid NeXML and to show a diversity of the meta cases that introduce complexity:
*  <code>ot:tag</code> and <code>ot:candidateTreeForSynthesis</code> are allowed to occur multiple times
*  there are meta elements (pulled from treebase files) that have <code>id</code> attributes (and skos:closeMatch occurs multiple times)

The version-controlled home for the file is at https://github.com/OpenTreeOfLife/api.opentreeoflife.org/blob/roundtrip2xml/nexson-validator/tests/nexml/otu.xml

<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;nex:nexml
  xmlns:nex="http://www.nexml.org/2009"
  xmlns="http://www.nexml.org/2009"
  version="0.9"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:ot="http://purl.org/opentree/nexson"
  xmlns:xsd="http://www.w3.org/2001/XMLSchema#"
  xmlns:tb="http://purl.org/phylo/treebase/2.0/terms#"
  xmlns:skos="http://www.w3.org/2004/02/skos/core#"&gt;
   &lt;meta property="ot:tag" xsi:type="nex:LiteralMeta" datatype="xsd:string"&gt;cpDNA&lt;/meta&gt;
   &lt;meta property="ot:tag" xsi:type="nex:LiteralMeta" datatype="xsd:string"&gt;ingroup added&lt;/meta&gt;
   &lt;meta property="ot:candidateTreeForSynthesis" xsi:type="nex:LiteralMeta" datatype="xsd:string"&gt;tr1&lt;/meta&gt;
   &lt;otus id="ob1"&gt;
    &lt;otu about="#otu88801" id="otu88801" label="Ancyromonas sigmoides"&gt;
      &lt;meta property="ot:ottId" xsi:type="nex:LiteralMeta" datatype="xsd:integer"&gt;415973&lt;/meta&gt;
      &lt;meta property="ot:originalLabel" xsi:type="nex:LiteralMeta" datatype="xsd:string"&gt;Ancyromonas sigmoides&lt;/meta&gt;
      &lt;meta href="http://dx.doi.org/10.3732/ajb.94.12.2026" rel="ot:studyPublication" xsi:type="nex:ResourceMeta"/&gt;
      &lt;meta content="7002" datatype="xsd:long" id="m0" property="tb:identifier.taxon" xsi:type="nex:LiteralMeta"/&gt;
      &lt;meta href="http://purl.uniprot.org/taxonomy/94215" id="meta4912509" rel="skos:closeMatch" xsi:type="nex:ResourceMeta"/&gt;
      &lt;meta href="http://purl.uniprot.org/taxonomy/102624" id="meta4912517" rel="skos:closeMatch" xsi:type="nex:ResourceMeta"/&gt;
    &lt;/otu&gt;
  &lt;/otus&gt;
  &lt;trees id="tb1" otus="ob1"&gt;
    &lt;tree id="tr1"  xsi:type="nex:FloatTree"&gt;
      &lt;node id="n1" otu="otu88801"/&gt;
      &lt;node id="n0"/&gt;
      &lt;edge id="e0" source="n0" target="n1"/&gt;
    &lt;/tree&gt;
  &lt;/trees&gt;
&lt;/nex:nexml&gt;
</pre>
becomes (there is not much of interest after the <code>otu</code> object):
<pre>
{
  "nex:nexml": {
    "@ot:candidateTreeForSynthesis": [  # Rule 7B
      "tr1"
    ], 
    "@ot:tag": [ # Rule 7B
      "cpDNA", 
      "ingroup added"
    ], 
    "@version": "0.9", 
    "@xmlns": {
      "$": "http://www.nexml.org/2009", 
      "nex": "http://www.nexml.org/2009", 
      "ot": "http://purl.org/opentree/nexson", 
      "skos": "http://www.w3.org/2004/02/skos/core#", 
      "tb": "http://purl.org/phylo/treebase/2.0/terms#", 
      "xsd": "http://www.w3.org/2001/XMLSchema#", 
      "xsi": "http://www.w3.org/2001/XMLSchema-instance"
    }, 
    "otus": [{
        "@id": "ob1", 
        "otu": [{
            "@about": "#otu88801", 
            "@id": "otu88801", 
            "@label": "Ancyromonas sigmoides", 
            "@ot:originalLabel": "Ancyromonas sigmoides", # Rule 7A
            "@ot:ottId": 415973, # Rule 7A
            "@ot:studyPublication": { # Rule 7C
              "@href": "http://dx.doi.org/10.3732/ajb.94.12.2026"
            }, 
            "meta": {  # Rule 8 puts the non-ot: properties here...
              "@skos:closeMatch": [{ # Rule 8 and 7D mean that unknown properties map to arrays 
                  "@href": "http://purl.uniprot.org/taxonomy/94215", 
                  "@id": "meta4912509"
                },{
                  "@href": "http://purl.uniprot.org/taxonomy/102624", 
                  "@id": "meta4912517"
                }
              ], 
              "@tb:identifier.taxon": [{  # Rule 8 and 7D: unknown properties map to arrays.
                  "$": 7002, # Rule 7E: the presence of an id ==> object with "$" 
                  "@id": "m0"
                }
              ]
            }
          }
        ]
      }
    ], 
    "trees": [{
        "@id": "tb1", 
        "@otus": "ob1", 
        "tree": [{
            "@id": "tr1", 
            "@xsi:type": "nex:FloatTree", 
            "edge": [{
                "@id": "e0", 
                "@source": "n0", 
                "@target": "n1"
              }
            ], 
            "node": [{
                "@id": "n1", 
                "@otu": "otu88801"
              },{
                "@id": "n0"
              }
            ]
          }
        ]
      }
    ]
  }
}
</pre>
# Cleanliness vs generality

Rule 7 - 9 are the biggest deviations from BadgerFish.

The scheme sketched out above has some ugliness:
*  "ot:..." properties are handled differently than other meta property types:

  *  The are promoted to the parent object rather than the meta.

  *  If they cannot occur multiple times, the value is an primitive or object (not an array)

* The presence of an <code>id</code> in the meta property changes how the object is serialized (primitive to an object with a <code>$</code> property. We don't expect most <code>ot:*</code> properties to have <code>id</code> attributes, but nothing prevents this from happening.

Correcting these ugly spots suggests several options. Among them are the 3 below.


We could be more general by applying the special handling to more types of <code>meta</code> objects (not those with properties starting with "ot:").
In such cases, we are less sure that there won't be name clashes with subelements, and we don't know the expected number for generic meta properties.

### Alternative 1: Primitive values in a <code>meta</code>

Putting even the "ot:*" properties into a single <code>meta</code> may be a good compromise, because the benefits of putting the key-value pairs in the parent object are pretty slight.
Because all meta properties would be encapsulated inside a meta object, we would not have to worry about name clashes with subelements.

This treats meta properties more uniformly, but hides the distinction based on ot:* properties.
These ot properties are handled slightly differently because we know which ones should be singular (and do not put those in arrays).

A snippet of this transformation would be:
<pre>    "meta": {
      "@ot:candidateTreeForSynthesis": [
        "tr1"
      ], 
      "@ot:tag": [
        "cpDNA", 
        "ingroup added"
      ]
    }, 
    "otus": [{
        "@id": "ob1", 
        "otu": [{
            "@about": "#otu88801", 
            "@id": "otu88801", 
            "@label": "Ancyromonas sigmoides", 
            "meta": {
              "@ot:originalLabel": "Ancyromonas sigmoides", 
              "@ot:ottId": 415973, 
              "@ot:studyPublication": {
                "@href": "http://dx.doi.org/10.3732/ajb.94.12.2026"
              }, 
              "@skos:closeMatch": [{
                  "@href": "http://purl.uniprot.org/taxonomy/94215", 
                  "@id": "meta4912509"
                },{
                  "@href": "http://purl.uniprot.org/taxonomy/102624", 
                  "@id": "meta4912517"
                }
              ], 
              "@tb:identifier.taxon": [{
                  "$": 7002, 
                  "@id": "m0"
                }
              ]
            }
          }
        ]
      }
    ], 
</pre>

### Alternative 2: Object values in <code>meta</code>

The previous schemes suffer from the fact that the value in a key-value pair could be the primitive value, or it could be an object (with the value in "$" or "@href"). From a client's perspective, you may be able to detect whether "href" or "$" will be used to hold the value in the object notation (based on whether or not it is a ResourceMeta or LiteralMeta). 
But the clients cannot predict whether a primitive value will be replaced with a full object (because an <code>id</code> attribute is present, for instance).

So we could make the JSON more predictable by always using the object notation (thus relieving the clients from the responsibility of writing a cascading function to return the value).

<pre>    "meta": {
      "@ot:candidateTreeForSynthesis": [{
          "$": "tr1"
        }
      ], 
      "@ot:tag": [{
          "$": "cpDNA"
        },{
          "$": "ingroup added"
        }
      ]
    }, 
    "otus": [{
        "@id": "ob1", 
        "otu": [{
            "@about": "#otu88801", 
            "@id": "otu88801", 
            "@label": "Ancyromonas sigmoides", 
            "meta": {
              "@ot:originalLabel": {
                "$": "Ancyromonas sigmoides"
              }, 
              "@ot:ottId": {
                "$": 415973
              }, 
              "@ot:studyPublication": {
                "@href": "http://dx.doi.org/10.3732/ajb.94.12.2026"
              }, 
              "@skos:closeMatch": [{
                  "@href": "http://purl.uniprot.org/taxonomy/94215", 
                  "@id": "meta4912509"
                },{
                  "@href": "http://purl.uniprot.org/taxonomy/102624", 
                  "@id": "meta4912517"
                }
              ], 
              "@tb:identifier.taxon": [{
                  "$": 7002, 
                  "@id": "m0"
                }
              ]
            }
          }
        ]
      }
    ],
</pre>

### Alternative 3: primitive values in object; full objects-as-values in meta

Yet another possibility would be to put these meta key-value pairs in the parent object if:

1. They are ResourceMeta types, OR
2. They are LiteralMeta types with no extra attributes that keep them from being serialized as a primitive value.

This is an optimistic serialization strategy: if we are pretty sure that most of the ot: properties won't be given an id, then they will show up at high level as simple key-value pairs.
If the client does not find the property there, then the client is forced to check in multiple places (because the client cannot predict which meta items will have or will lack an ID).



# BadgerFish

BadgerFish is one of several schemes for rendering XML as JSON. Several sites, including a site that appears to be the [original](http://badgerfish.ning.com "wikilink"), and several refinements were consulted in developing the mapping appropriate for NeXML.

Correctness of translation was verified by using a [backtranslator](http://dropbox.ashlock.us/open311/json-xml/ "wikilink") and validating the resulting XML using the validator on the [NeXML home page](http://nexml.org/ "wikilink").

# Justification for straying from BadgerFish

We were straying from strict BadgerFish by not emitting the active XML namespaces in each object, and occasionally omitting the "datatype" for "meta" elements.

Given that roundtripping a file required special tools, we decided to take the leap and clean up several aspects of the BadgerFish mapping to make data access easier on clients and reduce the size of NexSON.

