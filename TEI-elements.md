All TEI elements allowed in HMT, with a short phrase summarizing usage:


## Citation structure

Within `TEI/text/body` :

- `div` Books of *Iliad*.  In editions of *scholia*, hierarchically nested `div`s further contain individual *scholia* and their parts.
- `l`  Lines (within text of *Iliad*)
- `p` Paragraphs (within text of *scholia*)

## Structure within citable units


- `choice`  Must contain one of the allowed pairs listed below
- `list`, containing `item`s.
- `floatingText`



## Metadata ignored in analysis


- `ref` Used in scholia editions to identify passage commented on by scholion
- `figDesc` Text summary of a (graphic) figure
- `note` TEI element of last resort to record an editorial note.  Should be avoided if possible.

## Status of HMT editor's reading

May not contain any child XML elements.

- `unclear` Reading unclear
- `gap` Content completely lost
- `sic` Reading legible but unintelligible (with no corresponding correction)

## Scribal and editorial status

- `add` Text added by scribe (with no corresponding deletion)
- `del`  Text deleted by scribe (with no corresponding addition)

`choice` pairs:

- `abbr` / `expan`
- `sic` /  `corr`
- `orig` /  `reg`

    "foreign",
    "num",
    "unclear","add","orig","reg","sic","corr","del",
    "abbr","expan",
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