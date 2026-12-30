# Changelog

## [Unreleased]

### Added

- Optional negotiated binary PCM and Ogg Opus transcription uploads, with per-model discovery and unchanged standard JSON/Base64 clients. ([#7](https://github.com/kcosr/openai-speech-server/pull/7))
- Configurable pronunciation mappings for speech synthesis, with independent client overrides and offline previews. ([#6](https://github.com/kcosr/openai-speech-server/pull/6))

### Fixed

- Successful speech requests that produce no samples now include the audio content type so clients can recognize empty PCM. ([#8](https://github.com/kcosr/openai-speech-server/pull/8))

## [0.1.2] - 2026-10-14

### Added

- Configurable regex transcription corrections with a shared default, optional client exceptions, and an offline preview command. ([#4](https://github.com/kcosr/openai-speech-server/pull/4))

## [0.1.1] - 2026-10-11

### Added

- Local Realtime transcription with bounded recording sessions. ([#1](https://github.com/kcosr/openai-speech-server/pull/1))
- Per-model Realtime recording limits in capability discovery. ([#2](https://github.com/kcosr/openai-speech-server/pull/2))

### Changed

- Add reviewed source-release preparation and publication commands. ([#3](https://github.com/kcosr/openai-speech-server/pull/3))

### Fixed

- Update dependencies to resolve reported security advisories. ([#3](https://github.com/kcosr/openai-speech-server/pull/3))
- Reject Realtime timeouts above 2,147,483 seconds to prevent immediate session expiry. ([#2](https://github.com/kcosr/openai-speech-server/pull/2))
