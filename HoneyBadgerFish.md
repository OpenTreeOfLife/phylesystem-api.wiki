HoneyBadgerFish
---------------

As of Jan 31, 2014, the open tree project has decided to move to a specialized form of mapping NeXML to JSON.  This is not implemented yet.

The system is a tweaked version of BadgerFish (see below).
As of Feb 1, 2014, the files in the phylesystem (and therefore the files served by API) are more or less badgerfish JSON.



BadgerFish
----------

BadgerFish is one of several schemes for rendering XML as JSON. Several sites, including a site that appears to be the [original](http://badgerfish.ning.com "wikilink"), and several refinements were consulted in developing the mapping appropriate for NeXML.

Correctness of translation was verified by using a [backtranslator](http://dropbox.ashlock.us/open311/json-xml/ "wikilink") and validating the resulting XML using the validator on the [NeXML home page](http://nexml.org/ "wikilink").

Justification for straying from Badgerfish
------------------------------------------

We were straying from strict badgerfish by not emitting the active XML namespaces in each object, and occasionally omitting the "datatype" for "meta" elements.

Given that roundtripping a file required special tools, we decided to take the leap and clean up several aspects of the BadgerFish mapping to make data access easier on clients and reduce the size of NexSON.

