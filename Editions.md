The `hmt-textmodel` library generates univocal editions from multivalent XML source.

The following table summarizes how HMT XML markup could be used to create five distinct editions:

1. *diplomatic*. A purely diplomatic transcription of what is read on the manuscript page.
2. *scribally normalized*.  An edition including corrections made by the scribe.
3. *scribal multiform*.  An edition including corrections made by the scribe together with suggested multiforms offered by the scribe.
4. *editorially normalized*.  A normalized edition with abbreviations expanded by the modern editors.  
5. *multiform normalized*.  The scribal multiform edition with abbreviations expanded by the modern editors.  


"Decision table" showing what XML content is included in each edition:

| Content | Markup in XML source | Diplomatic edition | Scribally normalized | Scribal multiform | Editorially normalized |  Multiform normalized |
| --- | --- | --- | --- | --- | --- |
|  Text added by scribe (with no corresponding deletion) | `add` |- | `add` | `add` | `add` | `add` |
|  Text deleted by scribe (with no corresponding addition) | `del` |`del` | - |  - | - |  - |
|  Abbreviation in text with expansion supplied by HMT editor | `abbr / expan` | `abbr` | `abbr`  | `abbr` | `expan` | `expan` |
| Original, erroneous text corrected by scribe | `sic / corr`  | `sic` | `corr` | `corr` | `corr` | `corr` |
| Original reading left in text but scribe offers an alternative (regularized) reading | `orig / reg`  | `orig` | `orig` | `corr` | `orig` | `corr` |

