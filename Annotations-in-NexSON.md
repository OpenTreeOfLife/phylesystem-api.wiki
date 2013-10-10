The primary NexSON documentation is at [http://opentree.wikispaces.com/NexSON](http://opentree.wikispaces.com/NexSON). The [Annotations thread](https://groups.google.com/forum/?fromgroups&hl=en#!topic/opentreeoflife-software/2M-ooDmu-Jw) on the opentreeoflife-software@googlegroups.com is the source of much of the content discussed here.

This page is a short-term scratchpad/sandbox for fleshing out the details of how annotations that are added to NexSON files during a process of commenting or validation should be structured.

## General context

Git users or tools that interact with git, may want to add information to a NexSON file for an input study. Presumably the [curator app](http://dev.opentreeoflife.org/curator) (see the "curator" subdir of [the opentree repo](https://github.com/OpenTreeOfLife/opentree) ) will try to render a subset of this information to curators. Specifically the annotations could be warnings, error messages, and queries to the curators. 

Some annotations could also be "extra" contributions to the study data, that need not be shown to curators. These could still be useful for users of the git repo of the studies (currently this is [the treenexus repo](https://github.com/OpenTreeOfLife/treenexus), but that name will probably change soon).


