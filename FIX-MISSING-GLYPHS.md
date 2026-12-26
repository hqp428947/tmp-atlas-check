# Why a translated label shows a square in TextMeshPro

A translator replaces a shop label with 购买. The source font contains both characters. The static font asset was built before 购 appeared in the table. A font-file coverage test alone can miss this difference.

Use [the checker](https://hqp428947.github.io/tmp-atlas-check/) to test this case. The initial sample includes `shop.buy` in `zh-Hans`. Its missing character 购 is U+8D2D. The [source archive](https://github.com/hqp428947/tmp-atlas-check/archive/refs/heads/main.zip) contains the table and three synthetic fixtures.

## Isolate the gap

1. Identify the primary font on the affected label. Check whether it is static. Dynamic assets can add characters while running and need a different test.
2. Select the localization export and the primary static asset. Keep only the languages rendered by this font. A missing entry identifies a gap in that asset.
3. Select the primary and its actual static fallbacks together. A gap that disappears depends on a fallback. A persistent gap needs a source with that character, a rebuilt asset, or a different fallback.
4. In the example, selecting menu.asset and extra.asset together resolves 购 and 勇. 辰 and 光 still need attention. Using fixed.asset resolves all four.

| What you see | Next check |
| --- | --- |
| Source font lacks the character | Choose a suitable licensed font that covers it. |
| Source supports it but the generated asset lacks it | Include the character when rebuilding, then inspect generation warnings and atlas capacity. |
| A selected fallback covers it but the game still shows a box | Confirm the actual fallback configuration, active font variant and runtime asset references. |
| Every code point passes but the label looks wrong | Inspect shaping, combined characters, rich text, texture and layout in the actual build. |

## Rebuild without losing older characters

Add the missing list to the complete existing source list. Include numbers, names, runtime values, strings from code and any content shipped outside the current table. In Font Asset Creator use **Characters from File** with the merged text. Save into a test copy first. Check the new asset, review the changes and test the earlier labels on device as well.

A character list from one translation table cannot describe every string a game may show. The tool checks serialized tables and cannot confirm what the engine displays.

[Unity Discussions on missing CJK characters](https://discussions.unity.com/t/text-component-generates-chinese-text-fine-but-text-mesh-pro-is-only-white-boxes/887210) · [Report an issue with invented text](https://github.com/hqp428947/tmp-atlas-check/issues/new/choose)
