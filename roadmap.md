# Roadmap

## P0: built, gate pending

Done and tested on Linux:
- The Rust pipeline and the CLI.
- UniFFI Swift bindings with an XCFramework build script.
- PyO3 Python bindings.
- The evaluation harness (`tkh`):
  - leave-one-pair-out S1 gate
  - WORLD synthetic perturbations
  - adversarial search
  - pYIN vs SwiftF0 bakeoff
  - provenance checks

Also done: the XCFramework builds with Xcode 15.4, and all 10 Swift tests pass on the iOS 17
Simulator, including parity with the Linux numbers (the `ios` workflow, run on demand).

Still open:
1. **A clean latency number** from a local Mac run. The CI VM measured a median of 2.1 s for 4.4 s
   of audio, but it's noisy
   ([[checklist](https://github.com/djt358/tonalkit/blob/main/docs/ios-verification.md)](https://github.com/djt358/tonalkit/blob/main/docs/ios-verification.md)).
2. **Record the 128-clip P0 corpus**
   ([[protocol](https://github.com/djt358/tonalkit/blob/main/harness/corpus/PROTOCOL.md)](https://github.com/djt358/tonalkit/blob/main/harness/corpus/PROTOCOL.md)).
3. **Gate run and decision**, per spec §14.
   - **S1 passes** (correct-accept ≥ 0.90, wrong-accept ≤ 0.10): go to P1 with the better f0
     tracker.
   - **S1 fails with both trackers:** the fail path.

## P1: first tasks

1. **Faster pYIN.** The current dense Viterbi is about 4× over the on-device latency budget (p95 ≤ 100 ms for 3 s of audio on an iPhone 12). Fix it with a banded Viterbi and a cached transition matrix (R52).
2. **Calibration fitted on real recordings:**
   - temperature and fusion weights;
   - the insertion and null parameters (R36);
   - cold-register leniency (R56);
   - an audit of the Mandarin pack's seed values (R16, R47).
3. **Pack licence and attribution fields**, before fitted packs ship.
4. **Segmentation edge cases:**
   - a creak gap can split one syllable into two nuclei;
   - octave errors in contiguous speech for registers that span exactly an octave.
5. **SwiftF0 training-data licence check** before its weights ship (R53).

## Later

- More lects as packs. Spec §6.4 sketches Cantonese, Thai and Japanese pitch accent (mora units).
- Accent training against a learner-chosen target, from the learner's own voice only (spec §6.3,
  §11.4).