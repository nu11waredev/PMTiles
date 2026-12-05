# Security review notes

See the [upstream security information](https://github.com/protomaps/PMTiles/security) for protomaps/PMTiles.

- For archive parsing changes, verify that malformed offsets and lengths produce controlled failures before allocating buffers or reading tile data beyond the archive. See the [JavaScript fixture tests](js/test/index.test.ts) and [Python reader](python/pmtiles/pmtiles/reader.py).
- For HTTP fetching changes, verify that unexpected response statuses and sizes are rejected before decoding and that caller-provided credentials remain scoped to the intended archive fetches. Review [FetchSource](js/src/index.ts).
