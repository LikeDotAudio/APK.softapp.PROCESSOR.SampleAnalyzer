# Contracts: PROCESSOR.SampleAnalyzer

## CLI (`SRC/core`, binary `oa_sample_analyzer`)
`<dir> [--out p] [--workers 30] [--max-len 600] [--clusters 8] [--no-per-file] [--force] [--stride 1] [--db-url u]`
(`src/Core/args.rs`). Exit 2 with a usage line when no directory is given (`src/main.rs:5-10`).

### Standard output, one JSON object per line (`src/Pipeline/run.rs`)
`start` (44), `thread_start` (84), `result`, `skip`, `stale` (145), `clusters` (155), `per_file` (167),
`db_export` (187-198), `manifest` (211), `done` (214).

## File formats
| File | Contract |
|---|---|
| `<stem>.PEAK` beside each audio file (the extension is replaced: `kick.wav` gives `kick.PEAK`, `src/Encoders/sidecar.rs:12`) | `analyzer-peak`, schema version 1.1.0, `schema/peak.schema.json` (`src/Core/schema.rs:24-33`) |
| `sample_cloud_data.PEAK` | Combined records (`--out` default) |
| `sample_cloud_manifest.json` | Slim rebuildable cache |

`validate()` returns every violation as `<json pointer>: <problem>` (`src/Core/schema.rs:37`).
Sidecars are reused when `analyzer_version` (a hash of the code, `build.rs`) and the file match.

## Upload
Upload runs only with `--db-url`; only http(s) (`src/Encoders/db.rs:38`); batches of 250 (line 28);
`APK_SCAN_UPLOAD_TOKEN` sent as `X-Upload-Token`, never logged (lines 138-164); `?columns` asks the columns (lines 122-135).

## Worker bus
| Direction | Topic | Retained |
|---|---|---|
| In | `APK.audio/System/Protocols/sample_analyzer/outgoing/job` | no |
| Out | `…/incoming/result` | no |

Job `{job_id, filename, content_b64, folder?, max_len?}`; answer carries the same `job_id` and the record as
`result`; failures give `ok: false` and `error` (`SRC/src/lib.rs:106-175`). `JOB_QUEUE` is 4 (line 287).

## Config
`SRC/config.ini` `[sample_analyzer]`: `raise`, `enabled`, `max_job_bytes` (33554432), `max_len_s` (600).
`SRC/agent.toml`: telemetry port 8229, `APK_TELEMETRY_PORT`. Container `Worker-SAMPLE_ANALYZER`.

## Build inputs
UCS data: `apk-ucs-bundle` by commit, or `APK_UCS_DIR` (`build.rs:30-43`). Regions: `extractor_engine` by commit
(`core/Cargo.toml`). SDK by tag `sdk-v2.5` (`SRC/Cargo.toml:38-39`).

## External standards
UCS (Universal Category System) classification; decoders `hound` and `symphonia`; loudness `ebur128`.

## Additions: build variables, probe script, example programs

| Contract | Detail | Kept at |
|---|---|---|
| `DEP_EXTRACTOR_ENGINE_SRC_DIR` | build time: cargo sets it from `links = "extractor_engine"` of the dependency; the build stops without it | `SRC/core/build.rs:47-52` |
| `DEP_APK_UCS_DIR` | build time: the same way, from `apk-ucs-bundle`; `APK_UCS_DIR` wins | `SRC/core/build.rs:35-45` |
| `probe_job.sh` | sends one job and reads the answer; reads `MQTT_HOST`, `MQTT_PORT`, `TIMEOUT` (30), `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD`; exit 2 = no answer | `SRC/probe_job.sh:9-39` |
| `ucs_rescore <dir> [--top N] [--csv out.csv] [--fix-folder]` | example program | `SRC/core/examples/ucs_rescore.rs:38-50` |
| `ucs_scorecard <music-dir> <sfx-dir>` | example program | `SRC/core/examples/ucs_scorecard.rs:18`, `:96` |
| `display.json` | softapp declaration: id `SampleAnalyzer_Engine`, `entry` `SRC/core/Cargo.toml`, requires plugin `sample_analyzer` and service `broker` | `display.json` |

## Standard output fields
| `type` | Fields | Kept at (`SRC/core/src/`) |
|---|---|---|
| `start` | `total`, `workers`, `skipped` (extension to count), `analyzer_version` | `Pipeline/run.rs:44-46` |
| `thread_start` | `thread_id`, `file` | `Pipeline/run.rs:83-87` |
| `result` | every record section, plus `done`, `total`, `thread_id` | `Encoders/stream.rs:13-26` |
| `skip` | `done`, `total`, `name`, `thread_id` | `Encoders/stream.rs:29-31` |
| `stale` | `count`, `from` (old versions), `analyzer_version` | `Pipeline/run.rs:145-147` |
| `clusters` | `k`, `counts` | `Pipeline/run.rs:155` |
| `per_file` | `wrote`, `failed` | `Pipeline/run.rs:167-170` |
| `db_export` | `status` (`success` with `count`, `sent`; `failed` with `error`) | `Pipeline/run.rs:187-200` |
| `manifest` | `count`, `path` | `Pipeline/run.rs:211-213` |
| `done` | `count`, `out`; with files also `per_file`, `reused`, `stale`, `analyzer_version` | `Pipeline/run.rs:48,214-217` |

## The record (`schema/peak.schema.json`)
The file is a `record` object (a sidecar) or an array of records (the aggregate file).
Required sections: `metadata`, `classification`, `envelope`, `spectral_features`, `musicality`, `unsupervised`, `ucs`, `regions`.
Optional: `preview`, `bioacoustic_syntax`. The structs are in `SRC/core/src/Core/peak.rs`.

| Contract | Value | Kept at (`SRC/core/`) |
|---|---|---|
| `metadata.analysis_depth` | `full`, or `preview_only` when the file is longer than the cap | `src/Pipeline/analyze.rs:58-59,131,337` |
| `metadata.analyzer_version` | 12 hex digits from a hash of the code and the UCS data | `src/Core/version.rs:15`, `build.rs` |
| `preview` | `preview_version` 1; interleaved signed 8-bit min,max pairs, base64; `channel_mode` `mono_mixdown`; 256 or more samples per bin (power of two), at most 16384 bins | `src/Pipeline/preview.rs:9-58` |
| Audio extensions | `wav`, `wave`, `mp3`, `flac`, `aif`, `aiff`, `aifc`, `ogg`, `oga`, `m4a`, `mp4`, `aac` | `src/Decoders/decode.rs:35-37` |
| `sample_cloud_manifest.json` | `{manifest_version: 1, analyzer_version, root, total_files, generated_unix, categories, records[]}`; a row keeps a fixed field list, 3 UCS alternatives and `regions.count` | `src/Encoders/manifest.rs:24-26,49-147` |
| Upload columns answer | `{sections: {name: {fields: [], lists: {name: {limit, fields}}}}}` | `src/Encoders/db.rs:68-87` |
| Upload answer | `stored` (or `inserted`): the number kept | `src/Encoders/db.rs:182-186` |
| Library API | crate `oa_sample_analyzer`: `analyze::analyze`, `analyze::analyze_buffer`, `schema::{validate, PEAK_SCHEMA, PEAK_FORMAT, PEAK_SCHEMA_VERSION}`, `version::ANALYZER_VERSION`, `args::Config`, `run::run` | `src/lib.rs`, `src/Core/schema.rs` |
| UCS data read at build | `categories/*.json` (`index.json` skipped; `matchable: false` is kept apart; `subcategories[].category_id`, `synonyms`) and `producer_synonyms.json` `{additions: {category_id: [words]}}`; an unknown id stops the build | `build.rs` |

## Worker details
| Contract | Value | Kept at (`SRC/`) |
|---|---|---|
| Answer keys | `job_id`, `tool` (`PROCESSOR.SampleAnalyzer`), `ok`, `result`, `error`, `elapsed_ms` (no `schema` key) | `src/lib.rs:142-149,167-176` |
| `filename` | Reduced to the name; characters other than letters, digits and `._- ` become `_`; empty gives `upload.wav` | `src/lib.rs:71-79` |
| `folder`, `max_len` | `folder` goes to `metadata.folder` and the front of `metadata.path`; `max_len` can only lower `max_len_s` | `src/lib.rs:118-124,162-163` |
| Session | Client id `apk-worker-sample_analyzer-{pid}`, QoS 1, keep-alive 30 s, packet limit `max_job_bytes/3*4 + 65536` | `src/lib.rs:220-225` |
| Busy | `ok: false` answer when 4 jobs wait | `src/lib.rs:267-269,334-342` |
| Self test | The runner answers `outgoing/selftest_run`; runs a real 440 Hz job | `src/self_test.rs` |
| Telemetry | `GET /status`, `GET /telemetry` on `127.0.0.1:8229`; `APK_TELEMETRY_PORT=0` turns it off | `agent.toml:16-21` |
| Container | `worker-sample-analyzer:local`, no port, user 10001, read-only root, `/tmp` 96 MB, health `apk-plugin-health`, networks `workers` and `apk-audio_default` | `Docker/docker-compose.yml`, `Docker/Dockerfile` |
| Compose environment | `APK_WORKER_MQTT_HOST`, `APK_WORKER_MQTT_PORT`, `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD`, `APK_NODE`, `APK_IMAGE_REV`, `APK_POD`; `SCAN_UPLOAD_TOKEN` becomes `APK_SCAN_UPLOAD_TOKEN` (the worker code does not upload) | `Docker/docker-compose.yml` |
| Check | `bash SRC/check.sh [--live]`; `--live` runs `probe_job.sh` | `check.sh` |

## Audit coverage
Read in full: `display.json`, `SRC/config.ini`, `SRC/agent.toml`, `SRC/probe_job.sh`, `SRC/check.sh`, `SRC/Cargo.toml`, `SRC/core/Cargo.toml`, `SRC/src/bin/apk-worker-sample-analyzer.rs`, `SRC/core/src/{lib.rs, main.rs}`, `Core/{args, schema, version}.rs`, `Pipeline/{run, discover}.rs`, `Encoders/manifest.rs`.
Read without comment lines: `Docker/Dockerfile`, `Docker/docker-compose.yml`, `Core/peak.rs`, `Encoders/{db, sidecar, stream, emit}.rs`.
Read in part: `SRC/src/lib.rs` (code to line 420), `SRC/src/self_test.rs` (header and signatures), `SRC/core/build.rs` (lines 25-180), `Pipeline/analyze.rs`, `Pipeline/preview.rs`, `Decoders/{decode, wav}.rs`, `NameSorting/music_names.json` (sample), `schema/peak.schema.json` (keys).
Not read: all of `Scananalyzers/`, `Clustering/`, `Tagging/`, `NameSorting/*.rs` and `testdata/`, `examples/` (argument lines only), `README.md`, the `Cargo.lock` files, `Documentation/` other than this file. A contract kept only in those files can be missing here.

