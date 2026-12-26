# TMP Atlas Check

Find missing characters **in the static TextMeshPro font assets you built**. Drop a localization table and the relevant font assets into a local browser tab. See which key and language need a fix, then export a character list for your next atlas build.

**[Try the sample in your browser](https://hqp428947.github.io/tmp-atlas-check/)** · **[Download the standalone HTML](https://github.com/hqp428947/tmp-atlas-check/releases/latest/download/TMP-Atlas-Check.html)** · [中文说明](README.zh.md) · [Report a problem](https://github.com/hqp428947/tmp-atlas-check/issues/new/choose)

Open the downloaded file in a modern desktop browser. No installation, sign-in or network connection required. The sample starts with four missing characters across Chinese and Japanese strings.

![Sample with missing characters mapped to localization keys](preview.png)

## Try it in one minute

1. Load [dialog.csv](demo/dialog.csv) and [menu.asset](demo/menu.asset) from the downloaded source. Choose **Check coverage**. Expect four gaps — 辰, 勇, 购, 光.
2. Select both menu.asset and extra.asset together. Two gaps remain — 辰 and 光.
3. Select fixed.asset alone. Expect zero gaps. These .asset files are synthetic parser fixtures. Keep them outside Unity.

## Check a project

[Worked example — why a translated label shows a square and how to isolate the gap](FIX-MISSING-GLYPHS.md)

* Export a UTF-8 CSV or TSV with a unique key in the first column. The other columns need unique headers. Deselect IDs, metadata and languages using a different font chain.
* Choose the text-serialized static TMP Font Asset (.asset) and only the fallback assets configured for that UI. The first file listed is treated as primary for fallback counts. The missing set uses the union. Check each chain separately.
* Keep **Skip common tags** on to ignore common rich text tags, simple placeholders such as `{name}` and escaped line breaks. Turn it off for literal strings. Check runtime substitutions separately.
* Export the CSV to triage by key, locale and Unicode code point. Add the missing TXT to your existing character source list. Keep old and runtime characters. Rebuild using **Characters from File** in Font Asset Creator. Recheck and test on device.

## Scope

The tool matches serialized Unicode entries to nonzero glyph indices in the glyph table. Tested with static sample assets from Unity 2022.3.62f2 and 6000.3.17f1. Browser testing used Chromium. Table limit 8 MiB, fonts combined 96 MiB. Large inputs may pause the tab.

No dynamic fonts, automatic fallback resolution, texture inspection, shaping, style transformations, complex markup parsing or in-game layout simulation. Tabs, line breaks, selected zero-width controls and variation selectors are skipped. Normal spaces count. A clean scan cannot guarantee correct rendering. Blank cells are counted separately.

Opening the hosted demo requests the page from GitHub Pages. The checker itself makes no network calls. For confidential work, download and inspect the standalone file first. Reports can contain confidential keys and characters. Keep them private. Use invented strings in public issues.

## Help shape the next release

Do old font gaps prevent you from enforcing a clean build? [Tell us about your CI workflow](https://github.com/hqp428947/tmp-atlas-check/issues/new?template=workflow.md). A separate offline CLI with baseline comparisons and JUnit output is being tested. The working price is US$29 per team, one time. No payment or signup here.

Independent project. No affiliation with Unity. Developed with AI assistance. See [usage terms](LICENSE.txt).
