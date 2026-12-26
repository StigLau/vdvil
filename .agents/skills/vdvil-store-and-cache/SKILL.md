---
name: vdvil-store-and-cache
description: Store.get() singleton cache lifecycle, SimpleCacheImpl downloads, recursive MD5 verification/retry loop, FileRepresentation.NULL crash traps, and BackStage.cache() part-type filtering.
tags: [cache, store, md5, simple-cache, filerepresentation, backstage]
status: production-ready
---

# vdvil Store & Cache

## When to Use
- Modifying `Store`, `SimpleCacheImpl`, `CacheMetadataStorageAndLookup`, `FileRepresentation`, or `BackStage.cache()`.
- Debugging checksum mismatch loops, `FileNotFoundException: No more download retries left`, or `RuntimeException` from `FileRepresentation.NULL`.
- Adding a new `MultimediaPart` type that must be cached before rendering.

## Core Rules / Invariants
- **`Store.get()` is a lazy process-wide singleton:**
  - Located at `simple-cache/src/main/java/no/lau/vdvil/cache/Store.java`.
  - First call creates `new Store()` with a `CacheMetadataStorageAndLookup` and registers `new SimpleCacheImpl()` as the default transport (`HTTP`, `HTTPS`, `FILE`).
- **Recursive MD5 verification & re-download loop:**
  - `Store.cache(FileRepresentation)` checks local storage; if a file exists and `md5CheckSum()` is non-null, it computes `MD5.md5Hex(...)`.
  - On mismatch, it clears `mutable.localStorage = null` and calls `downloadFile(mutable)`.
  - `downloadFile(...)` decrements `downloadAttempts`, downloads via the first `VdvilCache` transport, and recursively calls `cache(mutable)` again.
  - When `downloadAttemptsLeft() <= 0`, it throws `FileNotFoundException("No more download retries left for " + remoteAddress)`.
- **URL-based cache keys:** `Store.createKey(String, String)` parses the string into a `URL` and delegates to `CacheMetadataStorageAndLookup.putRemoteURL(url, checksum)`.

## Common Pitfalls
- **`FileRepresentation.NULL` crashes on `remoteAddress()`:** `FileRepresentation.NULL.remoteAddress()` executes `new URL("NULL")`, which throws `MalformedURLException` wrapped in an uninformative `RuntimeException()`. Only pass `FileRepresentation.NULL` to `Store.cache(...)` (which short-circuits on reference equality `== FileRepresentation.NULL`), never to code calling `remoteAddress()`.
- **`Store.createKey(String, String)` swallows malformed URLs:** on `MalformedURLException` it logs `ERROR` and returns `FileRepresentation.NULL`, delaying failure until a downstream consumer dereferences the returned representation.
- **`BackStage.cache(Composition)` hardcodes two types:**
  - It only caches `part instanceof AudioDescription` and `part instanceof ImageDescription`.
  - Any other `MultimediaPart` (including `LyricDescription`) is **silently skipped** without logging or error. Update `BackStage.cache()` when adding a new cacheable `MultimediaPart`.
- **Shared singleton state across tests:** because `Store.get()` holds a single static instance with `CacheMetadataStorageAndLookup` and `transports`, tests share cached metadata, registered transports, and decremented retry counters within the same JVM.

## Quick Verification
```bash
# Run offline cache unit tests (StoreTest is @Tag("IntegrationTest"))
mvn -pl simple-cache -am test -Dtest=SimpleCacheTest

# Check BackStage.cache() handled types
grep -n 'instanceof' binding-layer/src/main/java/no/lau/vdvil/playback/BackStage.java
```
