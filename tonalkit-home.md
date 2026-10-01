<html><head></head><body><h1>tonalkit</h1>
<p>tonalkit grades lexical tone from a short recording, on-device and iOS-first. It's a Rust library
with Swift (UniFFI) and Python (PyO3) bindings. Mandarin is the first language pack, and more
languages and accents are meant to follow as data, not code.</p>
<p><code>tonalkit</code> is the working name of the crates and APIs; this repository is <code>tonalkit</code>.</p>
<h2>Start here</h2>

If you want to… | Read
-- | --
know what it does and build it | README
know why it works the way it does | Design spec and decisions R1–R57
run it on the iOS Simulator | iOS verification checklist
record or evaluate a corpus | Corpus protocol
add or change a language pack | Model card, data provenance, spec §6
contribute | CONTRIBUTING


<p>See [[Roadmap]] for where the project stands.</p>
<h2>In one paragraph</h2>
<p>Audio is analysed once: a pitch track (pYIN), syllable nuclei and boundaries, the speaker's pitch
register, and one tone shape per syllable. That analysis can then be scored many ways:</p>
<ul>
<li>against candidate readings (closed-set decoding, with a "none of these" competitor);</li>
<li>as an open per-syllable tone lattice that other systems, such as an ASR transcript corrector,
can rescore;</li>
<li>or as a full assessment of an intended reading, with per-syllable probabilities and advice such
as "start higher".</li>
</ul>
<p>Grading is always relative to the targets and accent the caller supplies. tonalkit never identifies
a speaker, their first language or their origin, and it keeps no audio.</p></body></html># tonalkit

tonalkit grades lexical tone from a short recording, on-device and iOS-first. It's a Rust library
with Swift (UniFFI) and Python (PyO3) bindings. Mandarin is the first language pack, and more
languages and accents are meant to follow as data, not code.

`tonalkit` is the working name of the crates and APIs; this repository is `tonalkit`.

## Start here

| If you want to… | Read |
|---|---|
| know what it does and build it | [[README](https://github.com/djt358/tonalkit#readme)](https://github.com/djt358/tonalkit#readme) |
| know why it works the way it does | [[Design spec](https://github.com/djt358/tonalkit/blob/main/docs/superpowers/specs/2026-09-28-tone-assessment-design.md)](https://github.com/djt358/tonalkit/blob/main/docs/superpowers/specs/2026-09-28-tone-assessment-design.md) and [[decisions R1–R57](https://github.com/djt358/tonalkit/blob/main/docs/decisions.md)](https://github.com/djt358/tonalkit/blob/main/docs/decisions.md) |
| run it on the iOS Simulator | [[iOS verification checklist](https://github.com/djt358/tonalkit/blob/main/docs/ios-verification.md)](https://github.com/djt358/tonalkit/blob/main/docs/ios-verification.md) |
| record or evaluate a corpus | [[Corpus protocol](https://github.com/djt358/tonalkit/blob/main/harness/corpus/PROTOCOL.md)](https://github.com/djt358/tonalkit/blob/main/harness/corpus/PROTOCOL.md) |
| add or change a language pack | [[Model card](https://github.com/djt358/tonalkit/blob/main/MODEL_CARD.md)](https://github.com/djt358/tonalkit/blob/main/MODEL_CARD.md), [[data provenance](https://github.com/djt358/tonalkit/blob/main/DATA_PROVENANCE.md)](https://github.com/djt358/tonalkit/blob/main/DATA_PROVENANCE.md), spec §6 |
| contribute | [[CONTRIBUTING](https://github.com/djt358/tonalkit/blob/main/CONTRIBUTING.md)](https://github.com/djt358/tonalkit/blob/main/CONTRIBUTING.md) |

See [[Roadmap]] for where the project stands.

## In one paragraph

Audio is analysed once: a pitch track (pYIN), syllable nuclei and boundaries, the speaker's pitch
register, and one tone shape per syllable. That analysis can then be scored many ways:
- against candidate readings (closed-set decoding, with a "none of these" competitor);
- as an open per-syllable tone lattice that other systems, such as an ASR transcript corrector,
  can rescore;
- or as a full assessment of an intended reading, with per-syllable probabilities and advice such
  as "start higher".

Grading is always relative to the targets and accent the caller supplies. tonalkit never identifies
a speaker, their first language or their origin, and it keeps no audio.