# Development ideas: PROCESSOR.SampleAnalyzer

Ideas visible in the code; not a plan; work lives in the root `roadmap.htm`.

- **One engine, four consumers.** The command line, the desktop app, the WASM build and the worker use one crate, so their numbers agree.
- **The record is a public format.** A versioned schema lets other tools read `.PEAK` files.
- **Shared cutting code.** Region detection comes from the Extractor engine, so the stored regions match the screen.
- **Abstention as a metric.** The scorecard example counts abstentions apart from errors.
