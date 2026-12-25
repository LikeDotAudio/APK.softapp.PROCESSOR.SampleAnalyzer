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
| `<file>.PEAK` | `analyzer-peak`, schema version 1.1.0, `schema/peak.schema.json` (`src/Core/schema.rs:25-33`) |
| `sample_cloud_data.PEAK` | Combined records (`--out` default) |
| `sample_cloud_manifest.json` | Slim rebuildable cache |

`validate()` returns every violation as `<json pointer>: <problem>` (`src/Core/schema.rs:37`).
Sidecars are reused when `analyzer_version` (a hash of the code, `build.rs`) and the file match.

## Upload
Upload runs only with `--db-url`; only http(s) (`src/Encoders/db.rs:38`); batches of 250 (line 28);
`APK_SCAN_UPLOAD_TOKEN` sent as `X-Upload-Token`, never logged (lines 138-164); `?columns` asks the columns (line 62).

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
