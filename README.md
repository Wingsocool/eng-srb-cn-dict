[English](./README.md) · [中文](./README.zh-CN.md)

# Rečnik · Serbian Learner’s Dictionary

**Serbian · English · Chinese** | 30,000 entries | MDX 2.0 | [Wingsocool](https://github.com/Wingsocool)

I built this trilingual dictionary for English and Chinese speakers learning Serbian. I started with Serbian–English definitions, then added Simplified Chinese meanings. Each Serbian example comes with both an English and a Chinese translation. You can follow the English alone or compare the two translations to see how a word works in context.

**[Try 100 entries online](https://128116.xyz/eng-srb-cn-dict/)** · Search in Serbian (Latin or Cyrillic), English, or Chinese. The demo interface, grammar labels, and usage notes are currently in Chinese.

## Look up the word as you find it

> **Danas radim od kuće.**  
> I'm working from home today.  
> 我今天在家办公。

Look up `kuće` or `куће` to find **kuća / кућа** (house, home · 房子，家). In this sentence, the preposition `od` takes the genitive, so `kuća` becomes `kuće`. The same spelling can also be a nominative plural. The dictionary shows possible readings so you can choose the one that fits.

No Serbian keyboard? Type `kuce` without the diacritic. In the demo, you can also search for `house` or `房子` to reach the same entry.

## Full edition and licensing

The full edition works offline in readers that support MDX 2.0. To purchase a license, email [contact@128116.xyz](mailto:contact@128116.xyz) with your device and intended use. A personal license covers one person’s non-commercial use. Institutional, multi-user, and commercial use require a separate license.

This repository contains the demo and documentation only. The full database, build scripts, and MDX file are private.

## Full edition at a glance

| Measure | Count |
| --- | ---: |
| Entries | 30,000 |
| Senses | 30,349 |
| Distinct Latin-script word forms | 269,669 |
| Exact lookup keys across both scripts | 539,338 |
| Additional keys for approximate matches | 88,599 |
| Total MDX lookup keys | 627,937 |

Several spellings and inflected forms can lead to the same entry, so the number of lookup keys exceeds the number of entries.

## File verification

A local verifier read all 431 key blocks and 12,168 record blocks in `Serbian.mdx`. It checked key order, block checksums, record offsets, and internal links. The index and the content each contained 627,937 records. The file is 42,082,238 bytes and uses UTF-8 for entry text.

SHA-256 of the verified edition

```text
a6e9dd39e8454e08de397894b089b8c7ae4c324b9fd531c31d437bdd9eb39772
```

These checks verify file integrity. AI assisted with drafting and reviewing the learning materials. Individual entries still await human review.

## Sources and terms of use

- Nikola Ljubešić (2019), [Inflectional lexicon srLex 1.3](https://hdl.handle.net/11356/1233), Jožef Stefan Institute, CLARIN.SI.
- [Universal Dependencies Serbian-SET r2.17](https://github.com/UniversalDependencies/UD_Serbian-SET/tree/r2.17) contributors.

I selected and grouped records for identical forms, compiled usage counts, and indexed the data in both Serbian scripts. The open linguistic data and adaptations subject to ShareAlike remain available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The separately protected teaching materials in the demo are for personal, non-commercial study. Commercial use or redistribution of those materials requires written permission. These restrictions do not limit rights under open licenses or statutory exceptions.
