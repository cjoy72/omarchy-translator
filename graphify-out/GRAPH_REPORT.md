# Graph Report - omarchy-translator  (2026-12-19)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 55 nodes · 67 edges · 11 communities (3 shown, 8 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 21,683 input · 157 output

## Graph Freshness
- Built from commit: `d017cfd5`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Plugin Manifest
- Translator Model Helpers
- Bar Widget Metadata
- DeepL and Lingva Engines
- CLI Entry Point
- Selection Capture Script
- LibreTranslate Engine
- Google Translate Engine
- MyMemory Engine

## God Nodes (most connected - your core abstractions)
1. `main()` - 9 edges
2. `barWidget` - 6 edges
3. `translate_mymemory()` - 4 edges
4. `translate_deepl()` - 4 edges
5. `translate_lingva()` - 4 edges
6. `translate_libretranslate()` - 4 edges
7. `translate_google()` - 4 edges
8. `entryPoints` - 3 edges
9. `langByCode()` - 2 edges
10. `langDisplay()` - 2 edges

## Surprising Connections (you probably didn't know these)
- `main()` --calls--> `translate_mymemory()`  [EXTRACTED]
  scripts/translate.py → scripts/translate.py  _Bridges community 10 → community 6_
- `translate_mymemory()` --calls--> `json`  [EXTRACTED]
  scripts/translate.py →   _Bridges community 10 → community 4_
- `main()` --calls--> `translate_deepl()`  [EXTRACTED]
  scripts/translate.py → scripts/translate.py  _Bridges community 4 → community 6_
- `main()` --calls--> `translate_google()`  [EXTRACTED]
  scripts/translate.py → scripts/translate.py  _Bridges community 6 → community 9_
- `main()` --calls--> `translate_libretranslate()`  [EXTRACTED]
  scripts/translate.py → scripts/translate.py  _Bridges community 6 → community 8_

## Import Cycles
- None detected.

## Communities (11 total, 8 thin omitted)

### Community 0 - "Plugin Manifest"
Cohesion: 0.17
Nodes (11): author, description, entryPoints, barWidget, panel, id, keepLoaded, kinds (+3 more)

### Community 1 - "Translator Model Helpers"
Cohesion: 0.25
Nodes (3): langByCode(), langDisplay(), shelfAnchor()

### Community 3 - "Bar Widget Metadata"
Cohesion: 0.33
Nodes (6): barWidget, allowMultiple, category, defaultSection, description, displayName

## Knowledge Gaps
- **8 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `barWidget` connect `Bar Widget Metadata` to `Plugin Manifest`?**
  _High betweenness centrality (0.049) - this node is a cross-community bridge._
- **Why does `main()` connect `CLI Entry Point` to `DeepL and Lingva Engines`, `Translation Script Core`, `LibreTranslate Engine`, `Google Translate Engine`, `MyMemory Engine`?**
  _High betweenness centrality (0.031) - this node is a cross-community bridge._