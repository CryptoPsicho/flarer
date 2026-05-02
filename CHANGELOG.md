# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Public library API: `Flarer` client with builder pattern (`Flarer::builder()`),
  `Account`, `Tool`, `Output`, `JsonOptions`, `ResponseFormat`, `SnapshotOptions`.
- Typed error enum `FlarerError` (via `thiserror`) and crate-wide `Result` alias.
- Configurable base URL (for tests/mocks), output directory, request timeout,
  user agent, and pre-built `reqwest::Client` injection.
- `tracing` instrumentation across all HTTP calls.
- Cargo features: default `cli` enables `clap` + `inquire` + `dotenv` +
  `tracing-subscriber`; library users can opt out with
  `default-features = false`.
- Examples: `markdown`, `screenshot`, `extract_json`.
- Integration tests against a `wiremock` Cloudflare stand-in.

### Changed

- Project restructured into a dual library + binary crate.
- API token now wrapped in `secrecy::SecretString` to avoid accidental
  logging/`Debug` leaks.
- `Tool` enum derives `clap::ValueEnum` and `strum` traits — replaces
  hand-written `variants`/`from_str`/`Display`.
- `ResponseFormat.schema` is now `serde_json::Value` so it round-trips with
  Cloudflare's wire shape (`type`, `properties` map, `required` array).
- Output directory honors `FLARER_OUTPUT_DIR` and defaults to `./outputs`
  (previously hardcoded to an absolute path).
- Snapshot viewport is now configurable via `SnapshotOptions`.

### Fixed

- `interactive_prompt` actually returns a `Config` populated with user choices
  (previously discarded them).
- Step-by-step JSON schema builder no longer pushes each property twice.
- `executable_file_output` no longer reports success when receiving a
  non-binary response.
- `Account::verify` no longer swallows authentication failures.
- HTTP request bodies built with `serde_json::json!` to prevent injection
  from URLs containing quotes.

### Removed

- Hand-rolled `Schema`/`SchemaProperties`/`SubSchemaProperties` types that
  did not match Cloudflare's wire format.
- Hardcoded absolute output path.
- `note.md` (contained credentials — rotate your token if it ever reached a
  remote).

## [0.1.0] - TBD

- Initial public release.
