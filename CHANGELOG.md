# Changelog

All notable changes to this project are documented here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
versioning follows [SemVer](https://semver.org/); before 1.0.0, any
0.y release may break the public API.

## [0.8.0]

### Added

- Live audio and wake detections share one capture timeline, so an
  application reading audio can find where the wake word was said.
  `AudioChunk::position` says where a chunk starts, counted from the
  start of capture, and `WakeDetected` carries `position`, where the
  frame that decided it ends. `SpeechEnded` carries `position` too, where
  its first sample sits, pre-roll included, and `Event::audio_end` says
  where it ends; `duration` leaves the pre-roll out, so it cannot. Python
  has `position_ns` on `AudioChunk`, `WakeDetected` and `SpeechEnded`, and
  `SpeechEnded.end_ns`. C has `edge_ear_event::position_ns` and `end_ns`.

### Changed

- **Breaking:** `edge_ear_read` takes a sixth argument, `position_ns`,
  which receives the chunk's place on the timeline and may be NULL.
  `edge_ear_event` gains `position_ns` at its end, and in Rust
  `AudioChunk::new` takes the position, and `WakeDetected` and
  `SpeechEnded` each have a new field.
- Audio lost before reaching speech detection, or skipped while it was
  off, no longer joins the pre-roll as if it ran on. A hole inside a
  recording is filled with silence, so its audio keeps to the timeline.
- The resampler's leading delay is dropped rather than handed on, so a
  resampled format no longer starts a few milliseconds late.
- The PipeWire backend builds on pipewire-flow-rs 0.3.0, which binds the
  C library 0.13.0; a system install of another version is passed over
  for the vendored sources. A stream is now created paused, and a target,
  role or format given after it connects is refused instead of being
  quietly ignored, which the backend never did.

## [0.7.0]

### Added

- The C library installs with cargo-c. `cargo cinstall -p edge-ear-capi`
  puts `libedge-ear` in place as a shared library with a versioned
  soname (`libedge-ear.so.0.7` on Linux) and as a static one, with the
  header under `edge-ear/` and `edge-ear.pc`, whose private libraries
  carry what the static form needs. A plain `cargo build` still makes
  `libedge_ear_capi`, as before.
- A built-in echo canceller. `set_echo_canceller` chooses one that runs
  inside edge-ear and takes what this handle plays out of the
  microphone before any consumer sees it: `BuiltinCanceller::Webrtc`,
  WebRTC's AEC3 from the new `webrtc-aec` feature in core, capi and py,
  or `Custom` with anything that implements `echo::EchoCanceller`.
  It is `Off` by default, and WebRTC is refused in a build without the
  feature. `echo_canceller()` says which is set. A system canceller,
  such as PipeWire's, is used by opening its devices instead. The C API
  adds `edge_ear_set_echo_canceller` and `edge_ear_get_echo_canceller`
  with `edge_ear_echo_canceller`, and Python `set_echo_canceller` with
  `"off"` or `"webrtc"` and the `echo_canceller` property.
- `OutputStream::tap` copies everything a speaker plays, silence
  included, for the echo canceller. It has a default that declines, so
  a backend written outside this library still builds and leaves its
  echo in. cpal, pipewire-flow and the fake backend all tap.
- `FakeSetup::echo_gain` lets the fake microphone hear the fake speaker
  back, so echo cancellation can be tested without hardware.
- `OutputStream::heard_at` says when a sample handed to a speaker comes
  out of it, and `backend::playout::Playout` keeps that account for a
  device callback. The method has a default, so a backend written
  outside this library still builds; it then behaves as before.

### Changed

- **Breaking:** the PipeWire backend follows its library, renamed from
  tinypipewire to pipewire-flow. The feature is `pipewire-flow-backend`
  in core, capi and py, the backend is
  `backend::pipewire_flow_backend::PipewireFlowBackend`, its handle is
  built with `EdgeEar::with_pipewire_flow()`, and it describes itself as
  `"pipewire-flow"`. It now depends on the public `pipewire-flow-rs`
  instead of the old repository, which can no longer be fetched. A
  target that names no node is reported as no device.
- `SoundFinished` now arrives once the last audible sample of a sound
  has been heard, not when it was handed to the device. The silence
  padded around every sound against clicks is not waited for, so a sound
  played over that silence does not cut one already heard. The device's
  own queue and delay used to put it up to about 190 ms early on a
  48 kHz stereo speaker, and more on a slower one. `is_playing` stays true
  until the same moment, and a recording that waits for the wake alert
  now opens after the alert has actually been heard. cpal and
  pipewire-flow both report how far ahead of the speaker they run; a host
  that cannot say is taken to be one buffer ahead.

### Fixed

- Playing a sound over another starts it at once. Audio already queued
  for the device by the sound it replaced, about 180 ms measured, used
  to play first; now the replaced sound fades out over 15 ms instead. The replaced sound is cut, as by `stop_sound`, so no
  `SoundFinished` follows for it.
- A wake alert replaced by another sound no longer leaves the recording
  behind it unable to end on the quiet. The alert never finished, so
  silence was never counted and the recording ran to its length cap.
- `stop_sound` silences the speaker at once. Audio already queued for
  the device, about 170 ms on a 48 kHz stereo speaker, used to play on
  after it; now the sound fades out over 15 ms so the cut does not
  click. A sound that had been handed over in full but not yet heard
  is cut too, so no `SoundFinished` follows for it.
- Python no longer prints a panic when it exits with a handle still
  open. The handle is destroyed during shutdown, and what the library
  logged then tried to reach an interpreter that was already gone; it
  is now dropped instead.

## [0.6.0]

### Added

- Several wake words can be listened for at once. Each is added under a
  name with `add_wake_model` and removed with `remove_wake_model`. The
  spectrogram and feature models run once per frame for all of them, so
  each extra word costs only its own small model. When two words are
  heard in the same frame, only the one with the higher score is
  reported. Each word can have its own threshold through
  `set_wake_word_threshold`, and `set_wake_threshold` covers the rest.
  C and Python have the same calls, and a new `UnknownWakeWord` error
  (`EDGE_EAR_UNKNOWN_WAKE_WORD` in C) names a word that was never added.
  A name must have something in it and no control characters, since it
  is handed to C as text where one would cut the name short. Without a
  name a word is called after its file, and the space around a name is
  taken off both when it is added and when it is looked up.

### Changed

- The speaker is let go once nothing has played on it for two seconds,
  and taken again for the next sound. It used to be held from the first
  registered sound until the handle was destroyed, writing silence to
  the device the whole time, so the hardware never powered down and the
  sink stayed claimed against other applications. A sound following
  another still finds the device open; after the timeout the next one
  pays about 25 ms to take it again, measured against PipeWire on an
  idle USB sink. Nothing in the API changed, and `play_sound` still
  returns at once, because the device is taken on the player thread.
  A speaker that will not come back, or that comes back at a different
  format from the one its sounds were decoded into, is reported as
  `DeviceError` and the sound is dropped rather than played wrong.
- `load_wake_model(path)` is replaced by `add_wake_model(name, path)`,
  in C as `edge_ear_add_wake_model` (breaking).
- `Event::WakeDetected` carries the `word` that was heard. The C event
  gains a `word` field at its end, and Python's `WakeDetected` gains a
  `word` attribute (breaking).
- `wake_score` takes the name of the word to report on. In C,
  `edge_ear_get_wake_score` takes it too. In Python it is now a method
  instead of a property (breaking).

## [0.5.0]

### Added

- core logs through the `log` crate: devices opening, capture starting
  and stopping, the wake word, recordings ending, and failures in the
  capture, detection and playback threads. Nothing is logged per audio
  block, and a repeating failure is logged once.
- A worker thread that panics now says so, rather than leaving the
  audio to stop with nothing to explain it. A failed start says what
  refused it, on the PipeWire backend as on cpal.
- py: what core logs arrives through Python's `logging`, on loggers
  under `edge_ear`. Levels are remembered so the audio threads stay off
  the interpreter lock; `edge_ear.reset_logging()` drops what was
  remembered when the Python side changes them.
- capi: `edge_ear_set_log_cb` hands what the library logs to the
  application, with the level to stop at. It is not tied to a handle,
  because one log covers the process, and it is called from whichever
  thread logged. A new `EDGE_EAR_LOG_TAKEN` says something else in the
  process already takes those messages.
- core warns when the microphone queue or a detector falls behind and
  loses audio. The first loss is reported at once and later ones are
  totalled, at most one warning every five seconds.

### Fixed

- A failure that repeated raised a device notification for every block
  of audio, filling the event queue and pushing everything else out of
  it. It is now reported once, as the log already was.
- An event handler that panicked unwound out of the dispatcher thread
  and ended it, so every later notification was lost without a trace.
  The panic is caught and logged, and notifications keep arriving.
- py: stopping or closing a handle held the interpreter lock while it
  waited for the threads it was stopping. A notification handler, or
  anything else those threads needed Python for, could not run until
  the wait ended, and the wait ended only once it had.

## [0.4.0]

### Added

- A PipeWire backend, `tinypipewire-backend`, over `tinypipewire-rs`.
  Devices are named and numbered by the PipeWire graph rather than by
  ALSA. Linux only, and off by default.
- `cpal-backend` and `tinypipewire-backend` features on `capi` and
  `py`, so a C or Python build chooses its own device backend. Both
  still default to `cpal-backend`. A crate inheriting `edge-ear-core`
  from the workspace now gets no backend unless it names one, because
  the workspace dependency no longer carries the default.

### Changed

- capi: `edge_ear_on_event` is now `edge_ear_set_event_cb`. It only
  ever held one handler at a time, replacing it on every call, so
  `on_` overstated it: nothing here fans out to multiple listeners
  (breaking).

## [0.3.0]

### Changed

- capi: getters are now named `edge_ear_get_*`. Renamed:
  `edge_ear_last_error`, `edge_ear_wake_score`, `edge_ear_wake_alert`,
  `edge_ear_input_format`, `edge_ear_output_format`,
  `edge_ear_input_device_formats`, `edge_ear_output_device_formats`,
  `edge_ear_input_devices`, `edge_ear_output_devices` (breaking).
  Boolean `is_*` queries are unchanged.

## [0.2.0]

0.1.0 was never tagged, so this entry covers everything built since
the workspace was scaffolded.

### Added

- Live microphone capture and speaker playback, with per-consumer
  audio formats and device enumeration.
- Wake word detection, with a configurable threshold, settle time,
  and an alert sound tied into the recording it opens.
- Speech and silence detection, with pre-roll, a maximum recording
  length, and a no-speech timeout.
- Sound registration and playback from files or raw PCM, including
  looped playback.
- A C API covering the full surface, and a Python binding.
- macOS support, verified end to end including a soak test.

### Changed

- capi: `edge_ear_h` is now a pointer typedef to an opaque
  `edge_ear_handle` struct. Every function takes `edge_ear_h ear`
  instead of `edge_ear_h *ear` (breaking).

## [0.1.0]

Workspace scaffolding: the Cargo workspace, licensing, and the
initial README.
