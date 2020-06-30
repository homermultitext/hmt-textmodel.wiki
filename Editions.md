THe `hmt-textmodel` library generates univocal editions from multivalent XML source.

| Content | Markup | Diplomatic edition | Scribally normalized | Editorially normalized |
| --- | --- | --- | --- | --- |
|  Text added by scribe (with no corresponding deletion) | `add` | *omit* | *include* | *include* |
|  Text deleted by scribe (with no corresponding addition) | `del` | *include* | *omit* | *omit* |
|  Abbreviation in text with expansion supplied by HMT editor | `abbr / expan` | `abbr` | `abbr`  | `expan`|
| Original, erroneous text corrected by scribe | `sic / corr`  | | | |
| Original reading left in text but scribe offers an alternative (regularized) reading
 | `orig / reg`  | | | |

