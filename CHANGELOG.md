# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.4] - 2602-12-09

### Added

- Aqara Camera Hub G5 Pro (Wi-Fi) added to the compatibility table ([#6](https://github.com/absent42/Aqara-Camera-2-Way-Audio/issues/6)).
- New option **Python interpreter for the 2-way audio bridge** sets the interpreter written into the go2rtc exec source. Use it when go2rtc runs outside the Home Assistant container, for example the go2rtc app. Left empty, Home Assistant's own Python is used as before.

### Fixed

- `bridge.py` now runs under a Python without Home Assistant installed. It no longer loads the integration's `__init__.py`, and `const.py` no longer imports Home Assistant ([#6](https://github.com/absent42/Aqara-Camera-2-Way-Audio/issues/6)).

### Documentation

- Explained that Home Assistant's built-in go2rtc does not load `go2rtc.yaml` and only runs `ffmpeg`, so 2-way audio needs a separately run go2rtc such as the go2rtc app, and how to set that up.
- Documented the `aqara_camera_2_way_audio_<unique_id>_camera_ch<N>` streams created by Home Assistant's go2rtc, which carry video and audio but not the microphone.
- Noted that Home Assistant's Labs two-way audio feature is not supported.

## [v1.0.3] - 2026-11-03

### Fixed

Contribution by [artemdanielov](https://github.com/artemdanielov)

- The bridge now stops cleanly when go2rtc ends a talk session: go2rtc sends SIGTERM instead of killing it outright, so the camera is told to end the voice session, including when the browser disconnects during the startup handshake.
- Bridge shutdown completes within about seven seconds, inside go2rtc's ten-second grace period, so ffmpeg is no longer left running after a forced kill.
- go2rtc config errors are logged with the file path and error detail (OS error or YAML line and column), without exception text or tracebacks that could expose RTSP credentials.

Contribution by [petrouv](https://github.com/petrouv)

- `talk_audio_file` no longer cuts off the end of the audio: the session stays open for half a second after the last frame so the camera can finish playing.

### Changed

- `talk_audio_file` rejects area, floor and label targets rather than playing on every camera.
- When `talk_audio_file` targets several cameras and one cannot be reached, playback continues on the others, and the service call then reports the failure.

Contribution by [artemdanielov](https://github.com/artemdanielov)

- The generated exec source now requests `#backchannel=1#audio=pcma/8000#killsignal=15#killtimeout=10`. Existing streams written by v1.0.2 are upgraded automatically.
- The integration only rewrites or removes go2rtc streams it owns, tracked by a fingerprint saved in the config entry. Streams edited by hand in `go2rtc.yaml`, and streams belonging to other integrations, are left untouched.
- Reloading, changing options, or disabling the integration no longer removes its go2rtc stream. The stream is removed only when the integration entry is deleted, so 2-way audio keeps working through go2rtc while the entry is disabled.

Contribution by [petrouv](https://github.com/petrouv)

- `talk_audio_file` accepts files under `/config/sounds` without adding the folder to `allowlist_external_dirs`.
- `talk_audio_file` called without `entity_id` or `device_id` now plays on all loaded Aqara cameras instead of raising an error.

## [v1.0.2] - 2026-10-13

### Fixed

Contribution by [alikorkmaz](https://github.com/alikorkmaz)

- Two-way talk no longer fails when the camera's reply to a start or heartbeat request arrives split across network reads, or bundled with another reply. Applies to both browser talk and the `talk_audio_file` service.
- A single corrupted or unrecognised control message from the camera no longer ends an active talk session.
- A late heartbeat reply is no longer counted as the answer to the next heartbeat, which could hide a camera that had stopped responding.
- If the camera drops the talk connection while nobody is speaking, the bridge now exits promptly instead of staying alive with a dead session, so the next push-to-talk starts cleanly.
- When the camera refuses a talk session, the integration no longer sends a stop command that could end another caller's session.
- The bridge stops sending audio once the talk session has ended, and releases the camera if the encoder fails to start.
- Audio queued during a pause in speech is no longer sent in a burst when speech resumes, which could garble playback on the camera.
- Fixed duplicate audio frames after the encoder skipped malformed output, microphone audio being dropped on partial writes to ffmpeg, and an error when flushing the encoder on some Python versions.
- Talk sessions now shut down cleanly when the heartbeat is blocked on a stalled connection.

### Changed

- Lower startup latency for browser two-way talk: the bridge reads microphone input in 32 ms chunks instead of 256 ms, and ffmpeg no longer probes the known raw input format.
- Lower CPU use in the encoder while streaming.

## [v1.0.1] - 2026-10-05

### Fixed

- `talk_audio_file` now closes the voice session after the file is sent. Previously the heartbeat kept the session open indefinitely, leaving the camera in talk mode (and blocking browser two-way audio) until the integration was reloaded.

## [1.0.0] - 2026-05-13

Initial release of Aqara Camera 2-way audio integration. Refactored from the earlier G400-doorbell proof of concept.

### Added

- Three camera entities per configured camera, one per RTSP channel (`/ch1`, `/ch2`, `/ch3`), labelled "High quality", "Medium quality", "Low quality".
- Snapshot support via Home Assistant's bundled ffmpeg on all three camera entities.
- Options flow to pick which RTSP channel carries the WebRTC backchannel (default: channel 1).
- `talk_audio_file` service now accepts `entity_id` and `device_id` targets, with multi-camera fan-out and per-camera deduplication.
- Persistent notification when the `go2rtc.yaml` stream config is updated, prompting the user to restart Home Assistant.
- Stream-name collision detection in `go2rtc.yaml`: existing streams owned by another integration or camera are not overwritten.
- Full translation key coverage for the config flow, options flow, camera entity names, and service.
- pytest test suite using `pytest-homeassistant-custom-component`: 60 tests covering protocol code, encoder selection, go2rtc config IO, config and options flows, setup/unload, camera entities, and service targeting.
- Git `pre-push` hook (`.githooks/pre-push`) and GitHub Actions workflow that both run `pytest tests/`.
- HA auto-discovery: the integration appears as a "Discovered" badge in Settings > Devices & Services as soon as an Aqara camera advertises itself via mDNS (`_aqara._tcp.local.` with `cl=aiot` and `md=lumi.camera.*`).
- In-flow LAN scan: the "Add Integration" path runs a 5-second mDNS browse and presents detected cameras as a dropdown. Picking one auto-fills the IP and model; only RTSP credentials are needed.
- Manual IP entry remains as a fallback for cameras on a non-multicast-reachable network segment, or when all discovered cameras are already configured.
- Static model registry (`models.py`) populated from `logs/aqara_device_resources_all_regions.csv` plus `scripts/models_extras.yaml`. Includes G400 (`lumi.camera.agl013`), G100 (`lumi.camera.agl005`), G410 (both `agl006` and `acn017`), G2H, G2H Pro, G3, G4, G5 Pro, and E1.
- `DeviceInfo.model` now displays the friendly product name (e.g. "G400 Video Doorbell") when the camera is identified via discovery. Falls back to `None` for manual entries (no model auto-detected).

### Confirmed compatible

- Aqara G400
- Aqara G410
- Aqara G100
