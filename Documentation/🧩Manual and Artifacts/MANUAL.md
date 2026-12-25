# Sample Analyzer user manual

## Purpose
The analyzer measures sound files and writes a `.PEAK` record for each one. A record holds level, pitch,
spectrum, envelope, class and regions. The Scanalyzer shows these records.

## Before you start
- You need a folder of sound files.
- To use the command line, you need a Rust toolchain.

## Scan a folder from the command line
1. Build the program: `cargo build --release` in `SRC/core`.
2. Run `oa_sample_analyzer <folder>`.
3. Wait for the `done` line.
4. Read the `.PEAK` file beside each sound file.

## Useful options
| Option | Meaning |
|---|---|
| `--out <path>` | Name the combined output file. |
| `--workers <n>` | Set the number of threads (default 30). |
| `--max-len <s>` | Skip the measures for longer files (default 600). |
| `--clusters <n>` | Set the number of clusters (default 8). |
| `--force` | Analyze again even when a record is current. |
| `--stride <n>` | Analyze every nth file. |
| `--no-per-file` | Do not write a record beside each file. |
| `--db-url <url>` | Send the records to an upload address. |

CAUTION: The command writes files into the scanned folder.

## Use the worker
1. Publish a job with `job_id`, `filename` and `content_b64`.
2. Read the answer on the result topic.

## What the data looks like
The first picture is a shortened record from the test data of this repository.

![Contents of a test .PEAK file](../📸Shots/peak-record.png)

The second picture shows the Scanalyzer reading the same kind of record.

![Scanalyzer Examiner](../📸Shots/examiner.png)

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| Exit code 2 and a usage line | No folder was given | Give a folder name. |
| A `skip` line appears | One file failed | Read the line. The scan continues. |
| A `stale` line appears | The analyzer changed | The records are measured again. |
| Result is `preview_only` | The file is longer than the limit | Raise `--max-len`, or use a shorter file. |
| Worker answers busy | Four jobs already wait | Send the job again later. |

## Limits
- The worker takes at most 32 MiB of audio for each job.
- A file longer than 600 seconds gets metadata and a waveform only.
