# Character: PROCESSOR.SampleAnalyzer

A careful listener that would rather abstain than guess.

## What it cares about
- **Refusal over fabrication.** A close UCS win falls back to the category MISC.
- **Never drop silently.** The walk counts every skipped extension.
- **Long files matter.** `src/Core/args.rs`: "10 s was a drum-sample-pack default: it silently discarded every SFX, ambience and weather bed". The limit is now 600 s.

## Its voice
Comments are confessions. `NameSorting/ucs.rs` says of its own past: "The previous version of this module hardcoded
`let cat = "MUSICAL"` and could therefore only ever emit one of the 82 categories."

## Odd choices
- The panic hook is silenced so that one bad file prints a `skip` line, not a trace.
- The version of a record is a hash of the code without comments and spaces.

## Scars
A 120 second file once stopped at frame 3000, about 35 s (ROAD-3445, `Spectral/stft.rs:86`).
