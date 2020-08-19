## Goal
Explore emerging patterns for building systems that manage and distribute content<sup>[[1]](#ref1)</sup>. 

The jump from wiki software to modern web architecture (a reactive system) is huge and difficult to conceptualize. Experimenting with core patterns enables us to gain insight into the possibilities and potential impossibilities.

## Primary focus
**Canonical data modeling**<sup>[[2]](#ref2)</sup><sup>[[3]](#ref3)</sup> allows content to be understood by people, programs and machines outside the traditional boundaries of MediaWiki. And, as far as possible, allows consumers<sup>[[4]](#ref4)</sup> to request only what they need.

Building this model requires defining boundaries around parts and their interrelationships. For example, a page has parts (sections) and is also part of collections (about the same topic).

- Define a predictable structure<sup>[[5]](#ref5)</sup> using industry-standard formats like schema.org (to support predictability and reusability) 
- Break down prexisting structures (all the content on the Philadephia page) into parts (a section on the History of Philadephia) and establish interrelationships between the parts (to support "only what they need")
- Enhance the structure with contextual information by associating parts with Wikidata (to enable natural collections like US Cities)
- Enable interaction with the structure via API calls. Multiple API calls can be wrapped into a single payload -- or not. 

[Working draft of our CDM](https://docs.google.com/spreadsheets/d/1ZWuczQQ0XpzCYS92PKXpIP3FM4ds0XPQyz7q9xR5GuE)

*Note: Honestly, we don't know if it's humanly possible to "structure" Wikipedia documents. We are identifying the Biggest Challenges so we can raise and resolve them organizationally.*

## Secondary focus

**Loose coupling:** New ways to interact with, enhance or process content (capabilities) operate independently and are built on top of (or adjacent to) the data model.

**Event-based interactions:** activities in the system happen only when they need to happen (asynchronously) with only the information they need to accomplish their aim.

**CQRS**: The current structure inside of MediaWiki is left alone. When changes happen in MW, the new system reacts by getting the necessary information and translating it into the canonical data model.

[Initial Model of how this works](https://app.lucidchart.com/documents/view/f283e649-cdb6-4275-9452-7114571a82e7/Q3nNnx6PpfFM)

## Implementation
We have purposefully defined the implementation toolset for this PoV. We did this so we could focus on the patterns, which present signification challenges, *before deciding which are valuable long term.* By working in AWS, we didn't need to built that toolset.

Our next step is *not* to put this exact toolset into production. Our next step is to collectively design an infrastructure that supports them while also considering the tradeoffs such an infrastructure will require.

## What about editing?
We don't know, yet. We are beginning to model that now.

Note: A reactive system is not designed to replace content management software, with layers of storage, logic and display running on page load. The goal is a loose coupling of asynchronously-choreographed capabilities. Not all system events intertwine. The editing workflow will be in relationship to these patterns, but not necessarily ensconced in them. 

## Definitions and resources
- <a name="ref1">[1]</a>: Content is the free knowledge / information being shared on a wiki page about a subject.[↩](#goal)
- <a name="ref2">[2]</a>: [Enterprise Integration Patterns: CDM](https://www.enterpriseintegrationpatterns.com/patterns/messaging/CanonicalDataModel.html)[↩](#focus)
- <a name="ref3">[3]</a>: [CDM pitfalls and approaches](https://www.innoq.com/en/blog/thoughts-on-a-canonical-data-model/)[↩](#focus)
- <a name="ref4">[4]</a>: Consumers are people, programs (like a front-end application) and machines who are using content outside the context of MediaWiki. MediaWiki could be a consumer.[↩](#focus)
- <a name="ref5">[5]</a>: [Model your Application Domain, not your JSON structures](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.1066.5369&rep=rep1&type=pdf)

