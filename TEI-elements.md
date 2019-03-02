All TEI elements allowed in HMT, with a short phrase summarizing usage:


## 1. Document structure

### Citation structure

Within `TEI/text/body` :

- `div` Books of *Iliad*.  In editions of *scholia*, hierarchically nested `div`s further contain individual *scholia* and their parts.
- `l`  Lines (within text of *Iliad*)
- `p` Paragraphs (within text of *scholia*)

### Structure within citable units


- `choice`  Must contain one of the allowed pairs listed below
- `list`, containing `item`s.
- `floatingText` Text within or on a graphic element, outside of the linear reading of *Iliad* or *scholia*

### Metadata ignored in analysis


- `figDesc` Text summary of a (graphic) figure
- `note` TEI element of last resort to record an editorial note.  Should be avoided if possible.  Usage of TEI `note` is an act of desperation.



## 2. Content within citable units


The following elements may appear within citable units of text.  The sections are organized hierarchically:  each section is allowed to contain only elements lower in the hierarchy.  Elements in section **A** may not content any other XML elements;  elements in section **B** may only contain text or elements in **A**;  elements in **C** may contain material from **B** or  **A**;  etc.

### A. Status of HMT editor's reading

May not contain any child XML elements.

- `unclear` Reading unclear
- `gap` Content completely lost
- `sic` Reading legible but unintelligible (with no corresponding correction)

### B. Status of scribe's reading

- `add` Text added by scribe (with no corresponding deletion)
- `del`  Text deleted by scribe (with no corresponding addition)

Paired within TEI `choice`:

- `abbr` / `expan` Abbreviation in text with expansion supplied by HMT editor
- `sic` /  `corr` Original, erroneous text corrected by scribe
- `orig` /  `reg` Original reading left in text but scribe offers an alternative (`reg`ularized) reading


### C. Tokenization by content type


- `foreign` Text (a lexical token) not in Greek
- `num` Number (a numeric token)
- `w` Word (a lexical token; used only if the word is broken up by XML `unclear` or `gap` element.  By default, white space separates lexical tokens)
   


### D. Semantic disambiguation

- `persName` Personal name
- `placeName` Geographic name
- `rs` Other named entity ("`r`eferring `s`tring")
- `title` Reference to named text

### E. Discourse analysis


- `q` Text quoted from another source, when the source is not identified.
- `cite`  A cited quotation, containing a `q` (the cited content) and a `ref` (the cited source)

