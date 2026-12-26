---
name: vdvil-parser-and-xstream
description: ParseFacade fallback dispatch, parser registration order in VdvilAudioConfig/VdvilWavConfig, Gson-over-XStream policy, XStream allowTypesByWildcard allowlists, and XML OldPart vs JSON dvlref resolution.
tags: [parser, parsefacade, xstream, gson, xml, json, security]
status: production-ready
---

# vdvil Parsers & XStream Security

## When to Use
- Editing `ParseFacade`, `CompositionXMLParser`, `CompositionJsonParser`, `AudioXMLParser`, or `AudioJsonParser`.
- Registering or reordering parsers in `VdvilAudioConfig` or `VdvilWavConfig`.
- Adding a new composition or media format parser.
- Reviewing XStream configuration or XML deserialization security.

## Core Rules / Invariants
- **`ParseFacade` tries parsers sequentially until first success:**
  - Located at `composition-handler/src/main/java/no/lau/vdvil/handler/ParseFacade.java`.
  - Calls `store.cache(dvl.url(), dvl.fileChecksum())` once up front, then loops over `parsers` calling `parser.parse(instruction)`.
  - Every `Exception` thrown by a parser is caught and logged at `DEBUG` (message) / `TRACE` (stack trace); if all fail, it throws `IOException` listing the tried parser class names.
- **Registration order in `binding-layer`:**
  - `VdvilAudioConfig.getParseFacade()` registers:
    1. `CompositionXMLParser`
    2. `CompositionJsonParser`
    3. `AudioXMLParser`
    4. `AudioJsonParser`
    5. `ImageDescriptionXMLParser`
    6. `OnlyTheImageDescriptionParser`
  - `VdvilWavConfig.getParseFacade()` registers only the first 4 (no image parsers).
- **Prefer Gson for all new parsers:** use Gson (`com.google.code.gson:gson` managed in root `pom.xml`), following `CompositionJsonParser` and `AudioJsonParser`. Do not introduce new XStream parsers.
- **Keep XStream allowlists intact:**
  - `CompositionXMLParser` (`composition-handler/src/main/java/no/lau/vdvil/handler/persistence/CompositionXMLParser.java`): `allowTypesByWildcard` restricts deserialization to `CompositionXml`, `OldPart`, and `DvlXML`.
  - `AudioXMLParser` (`deprecated-utils/src/main/java/no/vdvil/renderer/audio/AudioXMLParser.java`): `allowTypesByWildcard` restricts deserialization to `Track`, `MediaFile`, and `Segment`.
  - Never remove `allowTypesByWildcard`, never replace it with permissive wildcards, and never downgrade `xstream`.

## Common Pitfalls
- **XML `OldPart` -> `PartXML` vs JSON `part.dvlref`:**
  - `CompositionXMLParser` aliases `<part>` to package-private `OldPart` (`start`, `end`, `dvl`) and manually converts each into `new PartXML(ol.id, new Interval(ol.start, ol.end - ol.start), ol.dvl)` — XML carries **inline** `DvlXML` objects and `end` timestamps.
  - `CompositionJsonParser` resolves `part.dvlref` by looking it up in `comp.dvls` (a map of name -> `URL`). A missing key is **logged as `ERROR` and leaves `part.dvl` unset** instead of throwing immediately.
- **Silent fallback hides real bugs:** because `ParseFacade` swallows all exceptions per parser, a broken JSON/XML file or malformed XStream allowlist looks like `"No parsers able to parse ..."` unless debug/trace logging is enabled.
- **Shared `ParseFacade` self-reference:** `CompositionXMLParser` and `CompositionJsonParser` receive the `ParseFacade` instance so nested compositions can recurse back through it.

## Quick Verification
```bash
# Re-run parser tests with debug logging to see per-parser failures
mvn -pl composition-handler,audio-renderer,binding-layer -am test \
  -Dtest=CompositionJsonParserTest,JsonParserTest,JsonAudioParsingTest \
  -Dorg.slf4j.simpleLogger.defaultLogLevel=debug

# Verify XStream allowlists are present
grep -rn 'allowTypesByWildcard' composition-handler deprecated-utils
```
