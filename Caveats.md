# Caveats

## MediaWiki is canonical

Likely the single most important take-away from looking at a system like this is that _MediaWiki is canonical_. Any
attempt to impose structure or semantics in a downstream system, that do not exist upstream, is problematic. For
example:

### Section naming

The proof-of-concept aims to store a contextual name, or label, as an attribute associated with each document
section. MediaWiki does not model an attribute that is suitable for this; The parser adds unique `id` attributes to
each element (unique to the document), but they are opaque (`mwAA`, `mwAB`, etc), and unstable across document
revisions. There is a _convention_ to include a header at the beginning of each, with text labeling the section, and
this is what the proof-of-concept uses for its `name` attribute. However, since it is only a convention, and since
editors can change headers arbitrarily, we can expect to see sections without labels, duplicate labels, and there can
be no expectation of stability from one revision to the next.

### Possible solutions

Stable and unique contextual section names are something that need to be supported in MediaWiki.

### Document graph storage

In MediaWiki, whole documents are written at once as opaque strings in a [strong database transaction][acid]. The
proof-of-concept however, parses MediaWiki documents into graphs consisting of a `Page` object, and an array of `Node`
objects, each corresponding to a top-level section. `Node`s and `Page`s reference one another using `isPartOf` and
`hasPart` attributes respectively, and `Node.isPartOf` is an array, alluding to the possibility that a `Node` could be
included in an arbitrary number of `Page`s. These `Page` and `Node` objects are then stored individually as
JSON-encoded files, and MediaWiki revisions are elided (each new object overwrites the last). Overwriting parts of the
document in a distributed, asynchronous fashion like this provides no guarantees of document correctness.

### Possible solutions

Secondary systems must match MediaWiki's document-based write model, or race conditions will result in inconsistencies
(both transient and not). For example:

- The _latest-revision-only_ semantics described above would be possible if a) writes are guaranteed to be total
  ordered, and b) output were written to single files
- Another possibility would be to store document parts according to the MediaWiki document revision, sequencing the
  writes so that the root node (`Page`) is written only after the rest have been successfully committed (essentially
  making the entire operation atomic and isolated). This use of revisions is for concurrency control; Exposing the
  revision to clients would not be a requirement

[acid]: https://en.wikipedia.org/wiki/ACID
