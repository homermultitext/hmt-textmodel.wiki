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
- `floatingText`



### Metadata ignored in analysis


- `ref` Used in scholia editions to identify passage commented on by scholion
- `figDesc` Text summary of a (graphic) figure
- `note` TEI element of last resort to record an editorial note.  Should be avoided if possible.

## 2. Status of HMT editor's reading

May not contain any child XML elements.

- `unclear` Reading unclear
- `gap` Content completely lost
- `sic` Reading legible but unintelligible (with no corresponding correction)

## 3. Status of scribe's reading

- `add` Text added by scribe (with no corresponding deletion)
- `del`  Text deleted by scribe (with no corresponding addition)

Paired within TEI `choice`:

- `abbr` / `expan` Abbreviation in text with expansion supplied by HMT editor
- `sic` /  `corr` Original, erroneous text corrected by scribe
- `orig` /  `reg` Original reading left in text but scribe offers an alternative (`reg`ularized) reading


## 4. Tokenization by content type


- `foreign` Text not in Greek
- `num` Number
- `w` Word (a lexical token; used only if the word is broken up by XML `unclear` or `gap` element
   


## 5. Disambiguation

- `persName` Personal name
- `placeName` Geographic name
- `rs` Other named entity ("`r`eferring `s`tring")

    "cite","q","ref", "title",
    "persName","placeName",
    "rs"

[info] - should recognize unclear readings
[info] - should flag XML elements inside unclear as an error (pending)
[info] - should recognize TEI num element in tokenization
[info] - should recognize TEI add element in tokenization (pending)
[info] - should recognize TEI add element within choice in tokenization (pending)
[info] - should recognize TEI del element in tokenization (pending)
[info] - should recognize TEI del element within choice in tokenization (pending)
[info] - should recognize TEI sic element in tokenization (pending)
[info] - should recognize TEI w element in tokenization (pending)
[info] - should recognize TEI foreign element in tokenization (pending)
[info] - should recognize TEI persName element (pending)
[info] - should recognize TEI placeName element (pending)
[info] - should recognize TEI rs element (pending)
[info] - should recognize TEI q element (pending)
[info] - should recognize TEI title 