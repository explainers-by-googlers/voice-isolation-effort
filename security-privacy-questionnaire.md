# Security and privacy questionnaire: voice isolation effort

Answers to the W3C [Self-Review Questionnaire: Security and Privacy](https://www.w3.org/TR/security-privacy-questionnaire/) for `voiceIsolationEffort` ([explainer](README.md), [specification](https://w3c.github.io/mediacapture-extensions/#dom-mediastreamtrackaudiostats-voiceisolationeffort)).

### 2.1. What information does this feature expose, and for what purposes?

For microphone tracks obtained with `getUserMedia()` on which `voiceIsolation` is enabled, the feature exposes `voiceIsolationEffort`: a number in `[0.0, 1.0]` representing how much non-voice signal (such as background noise) the user agent is currently removing, along with its average, minimum, and maximum while audio was flowing since the application last reset them. The attributes are `null` when `voiceIsolation` is not `true` or when the user agent does not measure what it removes.

The purposes are to show users in real time that background noise is being suppressed, prompt users when background noise stays high, weight speech recognition and captioning confidence, and diagnose call audio problems.

The attributes are only exposed on tracks for which the user has granted microphone access.

### 2.2. Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

Yes. The feature exposes one scalar per track, summarizing how much non-voice signal is being removed over a short window (up to about 100 ms), plus its average, minimum, and maximum since the last reset. It does not expose raw audio, spectra, the removed signal, or the type of sound removed. The value is not quantized: its precision reveals nothing beyond the audio itself, which the same microphone permission already gives the page at full resolution (see 2.4). Values remain constant within a JavaScript task.

### 2.3. Do the features in your specification expose personal information, personally-identifiable information (PII), or information derived from either?

No.

### 2.4. How do the features in your specification deal with sensitive information?

`voiceIsolationEffort` is derived from microphone audio, which is sensitive and gated by microphone permission. When `voiceIsolation` is enabled, the application receives processed audio, so the metric indicates roughly how loud the removed non-voice signal is.

A page with the same microphone permission can already obtain unprocessed audio (for example, by requesting a track with `voiceIsolation: false`) and analyze the acoustic environment directly. The feature therefore exposes no new category of sensitive information.

### 2.5. Does data exposed by your specification carry related but distinct information that may not be obvious to users?

It indicates roughly how noisy the user's surroundings are. Users who have granted microphone access already share the sound of their surroundings through the audio track itself.

### 2.6. Do the features in your specification introduce state that persists across browsing sessions?

No. The values belong to the track's `MediaStreamTrackAudioStats` object and are scoped to the lifetime of that track.

### 2.7. Do the features in your specification expose information about the underlying platform to origins?

Whether `voiceIsolationEffort` is `null` or numeric while `voiceIsolation` is `true`, and minor calibration differences across implementations, may indicate which voice isolation implementation is active (for example, browser vs. platform processing). This is a small fingerprinting surface gated behind microphone permission; support for `voiceIsolation` is already exposed via `MediaStreamTrack.getCapabilities()`.

### 2.8. Does this specification allow an origin to send data to the underlying platform?

No.

### 2.9. Do features in this specification enable access to device sensors?

The metric is derived from an existing microphone capture track, which already requires user permission. No new sensor access is enabled.

### 2.10. Do features in this specification enable new script execution/loading mechanisms?

No.

### 2.11. Do features in this specification allow an origin to access other devices?

No.

### 2.12. Do features in this specification allow an origin some measure of control over a user agent's native UI?

No.

### 2.13. What temporary identifiers do the features in this specification create or expose to the web?

None.

### 2.14. How does this specification distinguish between behavior in first-party and third-party contexts?

There is no distinction beyond existing `getUserMedia()` rules, including the `microphone` Permissions Policy requirement for cross-origin iframes.

### 2.15. How do the features in this specification work in the context of a browser's Private Browsing or Incognito mode?

No differently.

### 2.16. Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

[Media Capture and Streams Extensions](https://w3c.github.io/mediacapture-extensions/) has no standalone security and privacy sections; microphone capture is covered by the "Privacy and Security Considerations" section of [Media Capture and Streams](https://w3c.github.io/mediacapture-main/). This questionnaire documents the considerations specific to `voiceIsolationEffort`.

### 2.17. Do features in your specification enable origins to downgrade default security protections?

No.

### 2.18. What happens when a document that uses your feature is kept alive in BFCache (instead of getting destroyed) after navigation, and potentially gets reused on future navigations back to the document?

Nothing specific to this feature. While no audio flows, `voiceIsolationEffort` is `0.0` (when non-null) and the aggregates are not updated; if capture ends on navigation, the track stops updating.

### 2.19. What happens when a document that uses your feature gets disconnected?

The tracks end and the statistics stop updating.

### 2.20. Does your spec define when and how new kinds of errors should be raised?

No.

### 2.21. Does your feature allow sites to learn about the user's use of assistive technology?

No.

### 2.22. What should this questionnaire have asked?

- **Rate limiting:** Like existing `MediaStreamTrackAudioStats` attributes, `voiceIsolationEffort` is not rate-limited beyond per-task snapshot semantics because it requires microphone permission (unlike permissionless audio output metrics).
- **Cross-origin isolation:** Each track has its own `MediaStreamTrackAudioStats` object, so an origin can neither read nor reset another origin's statistics. Origins that capture the same microphone at the same time could compare their values to link a user across sites, but comparing the audio they already receive would reveal far more.
