# Biometric Puzzle

Randomized challenge-response active liveness detection for the web: a 23-challenge
library spanning facial actions and hand gestures, scored client-side against MediaPipe
landmark geometry and re-verified server-side (trace matching, palm orientation,
finger-extension ratios), so that photographs, replayed videos, and masks fail an
unpredictable live challenge.

## Status

This repository currently contains the design document and the MIT license only.

## Architecture

Scoring is split between the browser and the server:

- **Client-side scorer.** MediaPipe FaceLandmarker and HandLandmarker track facial and
  hand landmarks in the browser, and each randomized challenge is scored against
  landmark geometry.
- **Server-side re-verification.** The server re-scores the submitted challenge trace
  with trace matching, palm orientation, and finger-extension ratio checks, and applies
  confidence and duration floors plus anti-replay checks. The server's re-score is
  authoritative.
- **Challenge library.** 23 challenges spanning facial actions and hand gestures,
  presented in randomized order so that photographs, replayed videos, and masks fail an
  unpredictable live challenge.

## Roadmap

The client scorer and the server verifier are not yet published in this repository.
The standalone library (client scorer + server verifier with thin adapters) and its
evaluation harness are planned.

The production implementation currently ships inside the public FIVUCSAS repositories:

- [`web-app`](https://github.com/Rollingcat-Software/web-app) — client challenge
  library, MediaPipe FaceLandmarker / HandLandmarker scoring, and capture UI under
  `src/features/biometric-puzzles/`.
- [`biometric-processor`](https://github.com/Rollingcat-Software/biometric-processor) —
  authoritative re-scoring (`active_gesture_liveness_manager.py`), confidence and
  duration floors, anti-replay checks.
- [`practice-and-test`](https://github.com/Rollingcat-Software/practice-and-test) —
  archived prototype lineage under `GestureAnalysis/`.

## License

MIT — see [`LICENSE`](LICENSE).
