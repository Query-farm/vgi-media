<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Video, Audio & Container Metadata via ffprobe in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-media/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-media/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-media/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-media?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/media/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-media</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker, written in **Go**, that extracts
**video / audio / container metadata** from media files inside DuckDB/SQL. It
shells out to [`ffprobe`](https://ffmpeg.org/ffprobe.html) (part of **ffmpeg**),
parses its JSON output, and exposes the result as DuckDB scalar and table
functions. Built on the [`vgi-go`](https://github.com/Query-farm/vgi-go) SDK
over stdio. Catalog name: `media`.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/media/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'media' AS media (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-media'
);

-- Summarize a media file in one row: container format, duration in seconds,
-- and elementary-stream count.
SELECT media.main.media_format(
  'https://raw.githubusercontent.com/Query-farm/vgi-media/v0.4.0/test/sql/data/tiny.mp4'
) AS format,
  media.main.duration(
    'https://raw.githubusercontent.com/Query-farm/vgi-media/v0.4.0/test/sql/data/tiny.mp4'
  ) AS seconds,
  media.main.stream_count(
    'https://raw.githubusercontent.com/Query-farm/vgi-media/v0.4.0/test/sql/data/tiny.mp4'
  ) AS streams;

-- Read the first video stream's codec, resolution, and frame rate.
SELECT media.main.video_codec(
  'https://raw.githubusercontent.com/Query-farm/vgi-media/v0.4.0/test/sql/data/tiny.mp4'
) AS codec,
  media.main.resolution(
    'https://raw.githubusercontent.com/Query-farm/vgi-media/v0.4.0/test/sql/data/tiny.mp4'
  ) AS resolution,
  media.main.fps(
    'https://raw.githubusercontent.com/Query-farm/vgi-media/v0.4.0/test/sql/data/tiny.mp4'
  ) AS fps;

-- List every elementary stream in a media file, one row per stream, ordered
-- by stream index.
SELECT idx, type, codec
FROM media.main.media_streams(
  'https://raw.githubusercontent.com/Query-farm/vgi-media/v0.4.0/test/sql/data/tiny.mp4'
)
ORDER BY idx;
```

## Documentation

- **[Orchard: Video, Audio & Container Metadata via ffprobe](https://query.farm/products/orchard/connectors/media/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/media/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make build       # builds ./vgi-media-worker
make test        # unit + SQL tests
make lint        # golangci-lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
