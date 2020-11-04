# Storage

## Atomicity

In MediaWiki, it goes without saying that document changes are atomic – pages in their entirety and all corresponding attributes are written at once as part of a strong transaction.  In the proof-of-concept, an alternative document structure is explored, one where the vertices of a document model are themselves first class objects in what is potentially a connected graph (a vertex could be connected to those belonging to entirely different documents).  However, in the proof-of-concept, the collection of nodes that make up a document graph are _not_ committed atomically.  This creates any number of scenarios, both transient and non-transient, where results can be incorrect (a graph representing a view of the content that never existed, in any version).

<!--

[[images/storage0.png]]

[[images/storage1.png]]

[[images/storage2.png]]

[[images/storage3.png]]

[[images/storage4.png]]

-->