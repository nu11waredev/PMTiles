# Code review notes

- For format changes, check header fields, tile offsets, and directory encoding against the [v3 specification](spec/v3/spec.md) in each affected reader or writer. See the [JavaScript v3 tests](js/test/v3.test.ts) and [Python reader/writer tests](python/pmtiles/test/test_reader_writer.py).
- For JavaScript fetch or cache changes, verify that requests cannot mix ranges from different archive revisions and that cancellation still reaches an in-flight request. See the [JavaScript reader](js/src/index.ts) and [abort tests](js/test/abort.test.ts).

## Codex review verdict

Leave a written PR review summary for every reviewed head commit, even when
there are no findings. Name the exact head SHA and give one verdict:

- **PASS**: Review completed, with no blocking findings.
- **CHANGES REQUESTED**: Blocking findings remain. Give their severity,
  file and line, and why they block the change.
- **INCOMPLETE**: Review could not finish. Say what prevented it.

Review against the intended behavior and the repository's standards. State
what you verified and any material checks you did not run. A reaction or
silence is not a verdict. Re-review after the head SHA changes.
