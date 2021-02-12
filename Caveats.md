# Caveats

## MediaWiki is canonical

Likely the single most important take-away from looking at a system like this is that _MediaWiki is canonical_. Any
attempt to impose structure in a downstream system, that does not exist in the source document, is problematic. For
example:

### Section naming

The proof-of-concept aims to store a context-dependant name, or label, as an attribute associated with each document
section. MediaWiki does not model an attribute that is suitable for this; The parser adds unique `id` attributes to
each element (unique to the document), but they are opaque (`mwAA`, `mwAB`, etc), and unstable across document
revisions. There is a _convention_ to include a header at the beginning of each, with text labeling the section, and
this is what the proof-of-concept uses for its `name` attribute. However, since it is only a convention, we can
expect to see sections without labels, duplicate labels, and there can be no expectation of stability from one
revision to the next.

### Document graph storage

The proof-of-concept parses HTML documents into graphs consisting of `Page` objects, and an array of `Node` objects
corresponding to top-level sections. `Node`s and `Page`s reference one another using `isPartOf` and `hasPart` attributes
respectively, and `Node.isPartOf` is an array, alluding to the possibility that (in the future) a `Node` could be
included in an arbitrary number of `Page`s. `Page` and `Node` objects are stored individually as JSON-encoded files,
and MediaWiki revisions are elided, each new object overwrites the last.

In MediaWiki, whole documents are persisted as opaque strings as part of a strong database transaction; Changes to a
document in MediaWiki (any change) is [atomic and isolated][acid].

[acid]: https://en.wikipedia.org/wiki/ACID

<!--

# Storage

## Atomicity

In MediaWiki, it goes without saying that document changes are atomic – pages in their entirety and all corresponding attributes are written at once as part of a strong transaction. In the proof-of-concept, an alternative document structure is explored, one where the vertices of a document model are themselves first class objects in what is potentially a connected graph (a vertex could be connected to those belonging to entirely different documents). However, in the proof-of-concept, the collection of nodes that make up a document graph are _not_ committed atomically. This creates any number of scenarios, both transient and non-transient, where results can be incorrect (a graph representing a view of the content that never existed, in any version).

[[images/storage0.png]]

[[images/storage1.png]]

[[images/storage2.png]]

[[images/storage3.png]]

[[images/storage4.png]]

-->
