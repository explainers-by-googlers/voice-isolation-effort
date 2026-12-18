# Explainer for Voice Isolation Effort

This proposal is an early design sketch by the Chrome WebRTC team to describe the problem below and solicit feedback on the proposed solution. It has not been approved to ship in Chrome.

## Proponents

- Chrome WebRTC team

## Authors

- Olga Sharonova (Google)

## Participate

- Specification: [`voiceIsolationEffort` in Media Capture and Streams Extensions](https://w3c.github.io/mediacapture-extensions/#dom-mediastreamtrackaudiostats-voiceisolationeffort)
- Specification issues: https://github.com/w3c/mediacapture-extensions/issues
- Explainer issues: https://github.com/explainers-by-googlers/voice-isolation-effort/issues

## Introduction

With the `voiceIsolation` constraint in [Media Capture and Streams Extensions](https://w3c.github.io/mediacapture-extensions/), a web application can request that the browser remove non-voice components from microphone audio and, where possible, enhance the dominant voice. However, the application has no visibility into how much signal the browser is removing: it cannot show users that background noise is being suppressed, warn them when their environment is too noisy, or account for heavy suppression when transcribing or diagnosing audio.

This proposal adds voice isolation effort statistics to [`MediaStreamTrackAudioStats`](https://w3c.github.io/mediacapture-extensions/#the-mediastreamtrackaudiostats-interface): `voiceIsolationEffort`, a value in `[0.0, 1.0]` representing how much non-voice signal the browser is currently removing, along with its average, minimum, and maximum since the last reset.

## Goals

- Enable real-time visual feedback showing users how much background sound is being suppressed.
- Enable applications to detect sustained or extreme background noise and notify the user or adapt downstream processing.

## Non-goals

- Identifying speakers or classifying the type of sound being removed.
- Scoring output speech quality.
- Exposing raw audio, spectra, or the removed signal.
- Controlling voice isolation (covered by the `voiceIsolation` constraint).
- Standardizing a voice isolation algorithm.

## Use cases

### Visual feedback during calls

A caller in a noisy environment, such as a café or open office, cannot hear their own processed audio and cannot tell whether typing, chatter, or traffic noise is reaching other participants. A live indicator next to the microphone icon reassures the caller that background sounds are being filtered out.

### Prompts in noisy environments

Heavy suppression can degrade speech quality when non-voice components are removed aggressively. When suppression stays high over an extended period, a calling, recording, or dictation app can prompt the user to move to a quieter space.

### Speech recognition and captioning confidence

Audio segments captured under heavy suppression are more prone to transcription errors because aggressive filtering can distort speech. Passing the suppression level alongside audio segments lets live captioning, dictation, and voice-command pipelines weight confidence scores or flag uncertain text.

### Call diagnostics and troubleshooting

When users report poor call audio, aggregate suppression statistics over the call help distinguish an extremely noisy environment from a faulty microphone or network issue, guiding support and automated diagnostics toward the right recommendation.

## Proposed solution

`MediaStreamTrackAudioStats` (exposed as `track.stats` on `getUserMedia()` audio tracks) is extended with four nullable attributes and a reset method:

- `voiceIsolationEffort`: how much non-voice signal is currently being removed, computed over a short window of recent audio (up to about 100 ms) and updated frequently enough to drive real-time UI.
- `averageVoiceIsolationEffort`, `minimumVoiceIsolationEffort`, `maximumVoiceIsolationEffort`: the average, minimum, and maximum non-null `voiceIsolationEffort` values while audio was flowing since the last reset. Short events such as a cough or a dog bark are captured by the maximum.
- `resetVoiceIsolationEffort()`: starts a new interval for the average, minimum, and maximum, beginning at the current value. Like `resetLatency()`, the reset affects all readers of `track.stats` on that track.

All four attributes are `null` when `voiceIsolation` is not `true` on the track or when the browser cannot measure what it removes (for example, when voice isolation runs in the operating system).

When audio is flowing, the browser computes `voiceIsolationEffort` on a decibel scale from `0.0` (no or negligible non-voice signal removed) to `1.0` (extreme, overpowering non-voice sounds), corresponding approximately to these levels:

| Effort | Level | Description |
|---|---|---|
| 0.0 | No suppression | No non-voice signal, or only a negligible amount, is being removed. |
| Above 0.0, up to 0.3 | Light suppression | Suppression of quiet, low-level non-voice sounds. |
| Above 0.3, up to 0.6 | Moderate suppression | Suppression of moderately loud non-voice sounds. |
| Above 0.6, up to 0.9 | Heavy suppression | Suppression of very loud non-voice sounds. |
| Above 0.9, up to 1.0 | Maximum suppression | Suppression of extreme, overpowering non-voice sounds. 1.0 is the top of the scale. |

Like the existing audio statistics, values remain constant within a single JavaScript task.

```js
const stream = await navigator.mediaDevices.getUserMedia({
  audio: {voiceIsolation: true}
});
const [track] = stream.getAudioTracks();
track.stats.voiceIsolationEffort;  // null, or 0.0 (nothing removed) to 1.0
```

The normative definition is in [Media Capture and Streams Extensions](https://w3c.github.io/mediacapture-extensions/#dom-mediastreamtrackaudiostats-voiceisolationeffort).

### How this solution would solve the use cases

#### Visual feedback during calls

```js
const meter = document.querySelector("meter");

function updateMeter() {
  const effort = track.stats.voiceIsolationEffort;
  meter.hidden = effort === null;
  if (effort !== null) {
    meter.value = effort;
  }
  requestAnimationFrame(updateMeter);
}
requestAnimationFrame(updateMeter);
```

#### Prompts in noisy environments

```js
setInterval(() => {
  const average = track.stats.averageVoiceIsolationEffort;
  if (average !== null && average > 0.6) {  // Heavy suppression or above.
    showNoisyEnvironmentPrompt();
  }
  track.stats.resetVoiceIsolationEffort();
}, 60_000);
```

#### Speech recognition and captioning confidence

For each audio segment sent to transcription, the application reads `averageVoiceIsolationEffort` and `maximumVoiceIsolationEffort`, attaches them as metadata for confidence weighting, and calls `resetVoiceIsolationEffort()` for the next segment.

```js
const recorder = new MediaRecorder(stream);
recorder.ondataavailable = ({data}) => {
  const {averageVoiceIsolationEffort, maximumVoiceIsolationEffort} = track.stats;
  track.stats.resetVoiceIsolationEffort();  // The next segment starts now.
  sendForTranscription(data, {  // App-defined.
    averageVoiceIsolationEffort,
    maximumVoiceIsolationEffort,
  });
};
track.stats.resetVoiceIsolationEffort();  // The first segment starts with the recording.
recorder.start(5_000);  // One segment every 5 seconds.
```

#### Call diagnostics and troubleshooting

```js
track.stats.resetVoiceIsolationEffort();  // At call start.

// At call end:
const {averageVoiceIsolationEffort, maximumVoiceIsolationEffort} = track.stats;
logCallTelemetry({averageVoiceIsolationEffort, maximumVoiceIsolationEffort});
```

## Detailed design discussion

### Removed signal level rather than attenuation

`voiceIsolationEffort` reflects the level of the non-voice signal removed by voice isolation, rather than the attenuation ratio. Completely removing a faint fan hum is a large attenuation (and nearly 100% of the noise energy removed) yet only a small removed signal, so it reports light suppression. Partially suppressing a loud dog bark is a modest attenuation ratio yet a large removed signal, so it reports heavy suppression. Measuring the removed signal aligns the metric with the use cases above.

### Calibration and decibel scale

The specification recommends computing `voiceIsolationEffort` from the level of the removed non-voice signal, in decibels above a negligible floor, scaled so that extreme, overpowering sounds reach `1.0`. Because that level depends on microphone sensitivity, input gain, and upstream processing such as automatic gain control, the specification fixes no constants: each implementation calibrates what counts as negligible (`0.0`) and extreme (`1.0`), and the bands in the table above are approximate guidance for applications. A decibel scale makes equal steps correspond to roughly equal changes in perceived loudness.

### `null`, `0.0`, and muted tracks

- **`null` vs. `0.0`:** `null` distinguishes "no measurement available" (because `voiceIsolation` is off or runs in the operating system without readback) from `0.0`, which means voice isolation is active and removing little or no signal. Callers must check `effort !== null` explicitly, since JavaScript coerces `null` to `0` in numeric comparisons and arithmetic.
- **No audio flowing (muted or disabled):** `voiceIsolationEffort` drops to `0.0`, so live indicators show that nothing is being removed. `averageVoiceIsolationEffort`, `minimumVoiceIsolationEffort`, and `maximumVoiceIsolationEffort` are not updated while no audio flows, matching `averageLatency`, `minimumLatency`, and `maximumLatency`. They cover the interval since track creation or the last `resetVoiceIsolationEffort()`. Zeroing or resetting them on mute would make that interval ambiguous, so the application decides if and when to start a new one.

## Considered alternatives

- **Application-side estimation.** A web page only receives the processed audio track. Opening a second, unprocessed track to compare against doubles capture and processing overhead and conflates voice isolation with echo cancellation and gain control.
- **WebRTC `RTCPeerConnection.getStats()` / `RTCAudioSourceStats`.** They exist only for a microphone track attached to an `RTCRtpSender`. The metric is needed for local use of the microphone as well, such as recording or speech recognition.
- **Events instead of polling.** Audio levels change continuously; event dispatch would either flood the main thread or require arbitrary thresholds and throttling. Polling on `track.stats` matches existing `MediaStreamTrackAudioStats` members and works naturally with `requestAnimationFrame` or periodic timers.
- **A boolean "noise detected" flag.** Too coarse for level indicators or confidence weighting, while still requiring cross-browser threshold calibration.

## Security and privacy considerations

Full answers are in [security-privacy-questionnaire.md](security-privacy-questionnaire.md). In summary:

- **Gated on microphone capture.** `MediaStreamTrackAudioStats` is only exposed on `getUserMedia()` audio tracks after microphone permission has been granted, and its values are only updated while the track is live.
- **No new ambient information.** Although `voiceIsolationEffort` reflects ambient non-voice sound levels, an origin with microphone access can already inspect unprocessed audio directly by requesting a track with `voiceIsolation: false`.
- **Minimal fingerprinting surface.** The values can hint at which voice isolation implementation is active: `null` while `voiceIsolation` is `true` points to processing the browser can't measure (for example, in the operating system), and calibration differences may tell implementations apart. Support for `voiceIsolation` itself is already exposed via `getCapabilities()`.

## Stakeholder feedback / opposition

- WebRTC Working Group: presented at the September 2026 interim meeting and at TPAC 2026 ([slides](https://docs.google.com/presentation/d/1soMz14uNwsjKLKkkzPqmYcbiQAqtdTpYvmQ5uCvz0qU/)). Proposed in [w3c/mediacapture-extensions#188](https://github.com/w3c/mediacapture-extensions/issues/188); the specification change ([w3c/mediacapture-extensions#189](https://github.com/w3c/mediacapture-extensions/pull/189)) was merged on 2026-12-03.
- Chromium: Positive; implementation in progress ([ChromeStatus](https://chromestatus.com/feature/5981446469189632)).
- Gecko: Position requested ([mozilla/standards-positions#1499](https://github.com/mozilla/standards-positions/issues/1499)). Mozilla participants in the WebRTC Working Group reviewed and approved the specification change.
- WebKit: Position requested ([WebKit/standards-positions#753](https://github.com/WebKit/standards-positions/issues/753)). An Apple participant in the WebRTC Working Group reviewed and approved the specification change.
- Web developers: No signals yet.

## References and acknowledgements

Many thanks for valuable feedback and advice from:

- Paul Adenot ([@padenot](https://github.com/padenot))
- Jan-Ivar Bruaroey ([@jan-ivar](https://github.com/jan-ivar))
- Youenn Fablet ([@youennf](https://github.com/youennf))
- Guido Urdaneta ([@guidou](https://github.com/guidou))
