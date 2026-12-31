# GSHZdev2 · local experiment

The legacy Gshz API still handles the earlier prototype. Draft.Reader and Draft.Writer use a different experimental layout. No compatibility promise. The new codec depends on io.airlift:aircompressor:0.27 (Java, no JNI). Runtime tests use JDK 17. Android and JDK 8 runtime compatibility are unverified.

```java
try (OutputStream out = new FileOutputStream("trial.bin");
     Draft.Writer w = new Draft.Writer(out, true)) {
    w.directory("docs");
    w.file("docs/x", 3, new ByteArrayInputStream(new byte[]{42, 42, 42}));
}
try (Draft.Reader r = new Draft.Reader(new File("trial.bin"))) {
    r.verify();
    r.extract("docs/x", System.out, 1024);
}
```

The caller owns source and destination streams. Discard output on failure. Declare directories first. size(name) returns -1 for directories. extract limits apply per call. Reader needs a seekable file, caches one decoded block and is single-threaded. The writer periodically clears its deduplication cache and uses the Java codec's default compression level. Rust provides parallel compression and full-archive deduplication. Use controlled test data only.
