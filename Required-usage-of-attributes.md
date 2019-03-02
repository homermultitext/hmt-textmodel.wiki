## 1. Document structure

All attributes identifying parts of the citable structure are *required*.

In *Iliad*:

- `div`: `@n` for book of *Iliad*
- `l`: `@n` for line of *Iliad*

In *scholia*:

- `div`: `@n` for book of *Iliad*, containing
    - `div`: `@type="scholion"`, `@n` for *scholion* ID, containing
        - 3 `div` elements, with `@n="lemma"`, `@n="ref"` and `@n="comment"`

## 2. Content within citable units

Alphabetically listed by element name:

- `foreign`: required `@xml:lang` for name of language
- `persName`: required `@n` for URN of person
- `placeName`:  required `@n` for URN of place
- `num`: required `@value` for numeric value
- `rs`: required `@type` must be one of `waw`, `ethnic`, `astro`.  For `ethnic` and `astro`, must also include required `@n` for URN identifying ethnic group or astronomical body
- `title`:  optional `@n` for URN of work if still extant
