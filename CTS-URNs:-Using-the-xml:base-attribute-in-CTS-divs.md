**The `@xml:base` attribute provides a base URI reference with which applications can resolve relative URI references into absolute URI references.**

According to [The Canonical Text Services URN specification](http://cite-architecture.github.io/ctsurn_spec/)
> The Canonical Text Services URN (CTS URN) scheme defined here closely follows the syntactic requirements of a URN, but extends its goal to provide a system of persistent, technology-independent identifiers for texts and passages of texts.

One of the advantages of a CTS URN is that it offers a unique persistent identifier enabling precise citations down to the level of letter or characters, if desired. Most commonly, the passage citation is a span of text or a word. 

For example, `urn:cts:greekLit:tlg0016.tlg001.perseus-grc2:2.5.1` identifies book 2, chapter 5, section 1 of the Perseus-published Greek edition of The Histories of Herodotus, as illustrated in the [Scaife Viewer](https://scaife.perseus.org/reader/urn:cts:greekLit:tlg0016.tlg001.perseus-grc2:2.5.1) and via the [CTS Get Passage API](https://scaife-cts.perseus.org/api/cts?request=GetPassage&urn=urn:cts:greekLit:tlg0016.tlg001.perseus-grc2:2.5.1).

To cite the word ναυτίλλονται in this passage, one could construct the URN as: `urn:cts:greekLit:tlg0016.tlg001.perseus-grc2:2.5.1@ναυτίλλονται`

More [examples](http://cite-architecture.github.io/ctsurn_spec/specification.html#examples-with-comments) may be found at the specification linked above.

***

The above passage as represented in EpiDoc and CTS compliant XML is nested, so that the container for the passage is introduced by the `<div>`: `<div type="textpart" subtype="section" n="1">`. The book and chapter for this section 1, are determined by the remaining XML file structure in context. It is section 1, _relative to_ chapter 5, which itself is _relative to_ book 2. 

In other words, there are multiple `<div>`s in this file identical to `<div type="textpart" subtype="section" n="1">` — we only know which "section 1" this is because of its **relative** position in the file markup hierarchy.

However, what if we added a better description to _this_ section 1, so that we would know its position in the markup? What if instead of a **relative reference**, we could construct an **absolute reference** in this particular `<div>`?

In order to provide better machine readable materials, we would ideally provide all of the information necessary to reconstruct the full CTS URN in this division. So: `<div type="textpart" subtype="section" n="1">` might become `<div type="textpart" subtype="section" n="urn:cts:greekLit:tlg0016.tlg001.perseus-grc2:2.5.1">`.

This is not permissible in the XML, however, due to restrictions on the `@n` attribute. So an alternative construction would be to use `@xml:base` and write:
> `<div type="textpart" xml:base="urn:cts:greekLit:tlg0016.tlg001.perseus-grc2:2.5" subtype="section" n="1">`

Here we can computationally reconstruct the full URN: we know that section 1, has the antecedents of containers named "2" and "5" in `urn:cts:greekLit:tlg0016.tlg001.perseus-grc2` (note that the references declaration in the file header will tell you what "2" and "5" represent).
