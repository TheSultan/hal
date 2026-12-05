# Feedback on the Hal design proposal

Reviewed: README.md and docs/design-proposal.md as of 5 December 2026.

## Overall

The proposal is unusually disciplined about separating decided scope from open questions, and it repeatedly draws the line between "local commands" and "cloud questions" correctly, which is the hardest part of this kind of system to get right early. The main gaps are: no executive summary for a reader who won't parse the full document, a latency assumption that needs a benchmark before it's load-bearing, a couple of unclear sentences, and missing "what happens if a phase fails" criteria even though the rest of the document is otherwise careful about stating targets as unproven.

## Assessment against the stated goal

The stated goal is a secure, local-first assistant that answers useful hands-free questions and controls media across vendors, with device control independent of the AI provider. Checked against that goal rather than against document quality:

- **Build-vs-buy isn't argued.** Off-the-shelf ecosystems (Google Assistant, Siri, Alexa) already do cross-vendor media control and cloud Q&A. The reason to hand-build this is the local-first and provider-independence properties, but the proposal never states why those properties are worth the build cost. Without that, the goal justifies a feature list, not a decision to build custom. Worth a line stating what specifically (privacy stance, control preference, a past incident) makes buying insufficient.
- **"Local-first" only describes half the system.** Wake word, transcription and speech output are local; all actual intelligence, the "answers useful questions" half of the goal, is outsourced to a cloud provider. That's local ears with a cloud brain, which is a fine design but a different claim than "local-first assistant." It also cuts against the "secure" half of the goal in a way the proposal doesn't weigh: the 3-provider fallback chain (OpenAI, then Claude, then Gemini) means a transcript can reach three different companies instead of one. Provider independence is being bought with broader data exposure, and that tradeoff deserves a sentence, not just fallback mechanics.
- **Scope exceeds what the stated goal requires at this stage.** The goal is one-room hands-free Q&A plus media control. The design includes four-zone network segmentation, dual-WAN failover handling, an authenticated-approval UI, a custom wake word, and encrypted backup/restore drills. These are correctly pushed to later phases, but they're written into the current design and into the acceptance-criteria table as if measured now, rather than framed as hypotheses to test after the one-room trial earns them.
- **No ranked hypothesis.** The riskiest unknowns are whether cheap local hardware can hit usable ASR latency, whether cross-vendor media control actually beats just using native apps, and whether cloud Q&A with no memory or browsing is useful enough to be worth running at all. Phase 2 (the Mac software trial) cheaply tests exactly these three things, but the document organizes itself by architecture layer rather than naming these as the hypotheses the early phases exist to de-risk. Naming them would make it clear what a "no" answer in phase 2 should trigger.

## Specific issues

**No executive summary.** The document is dense with hedges ("proposed," "not implemented," "needs testing" appear dozens of times). That hedging is appropriate for a draft, but it buries the handful of decisions that are actually fixed (provider order, one room first, Home Assistant as controller). A 4-6 line "decided vs. open" summary at the top would let a reader (or a future you, in three months) know what's locked in without reading the whole thing.

**Local Whisper latency target is unverified and may be optimistic.** The hardware budget targets an N100/N150 mini PC with no GPU, and the acceptance criteria want 95% of local command results within 3 seconds. Elsewhere the proposal is careful to route arbitrary open-ended speech through local Whisper, with Speech-to-Phrase as the "constrained command alternative." If the 3-second target is meant to cover Whisper transcription (not just Speech-to-Phrase), that's a CPU-bound workload that commonly exceeds 3 seconds end-to-end on N100-class hardware once wake detection, routing, and TTS are added. Worth stating explicitly in the doc which recognizer path the 3-second target assumes, and benchmarking actual Whisper latency on the Mac during the software trial (phase 2) before committing to the mini PC spec.

**Two sentences are unclear on a re-read:**
- "Sonos microphone status is not microphone audio." (Sonos/media devices table) — doesn't parse as written. If the intent is "Sonos reports a microphone-capable status, but that doesn't mean a usable audio stream exists," say that.
- The Spotify/Music Assistant sentence ("Home Assistant's Spotify documentation identifies it as a Sonos workaround") is phrased as a citation but reads like paraphrase — worth quoting or linking the specific doc passage since it's a load-bearing claim for choosing Music Assistant as the playback coordinator.

**No failure branch for the phased rollout.** Phase 3 asks for one-room reliability before any expansion, and the acceptance criteria table gives specific pass thresholds, but there's no stated action if a phase misses its threshold (e.g., false-activation rate exceeds one per eight hours, or question-answer usefulness is below 24/30). Given the project's own evidence-discipline standard — define success/failure thresholds *and* the next action for either outcome — it would help to add one line per acceptance row: what changes if it fails (swap recognizer, change hardware, revisit wake word, drop a feature) versus just re-running the test.

**Acceptance thresholds have no stated basis.** Numbers like 95/100, 24/30, "one in eight hours" read as reasonable defaults but aren't tied to anything (user tolerance, comparable product benchmarks, or a pilot). Also worth flagging: sample sizes of 20-30 trials and a single eight-hour window are small enough that a single bad run could flip a pass/fail verdict. Not a blocker for a draft, but worth a footnote that these are placeholder targets to be recalibrated after the first real trial, not derived values.

**Provider order lacks a stated reason, only a stated non-reason.** The doc says Claude's Home Assistant integration doesn't uniquely justify promoting it above OpenAI, which explains why Claude isn't first, but never says why OpenAI is. If the order came from cost, latency, or familiarity, naming it would make the "revisit after comparing on real questions" instruction easier to act on later — right now there's no baseline reasoning to compare the eventual test results against.

**Minor:** the hardware table's "Initial API trial" line ($10-20) and the later "$10 monthly AI budget target" aren't clearly the same thing or sequential — worth a one-word clarification (e.g., "one-time trial" vs. "ongoing monthly").

## What's solid and worth keeping as-is

- The authorization table (allow / confirm / authenticated session / exclude entirely) is the right shape and correctly keeps consequential actions out of voice-only control.
- Treating wake word and speaker ID as non-authentication, and requiring authenticated-device approval with short expiry for consequential actions, is the correct security posture for a shared-room voice device.
- The explicit statement that fallback must not bypass refusals, privacy mode, or spending limits, and must not retry an uncertain action through another provider, closes the obvious failure modes of multi-provider fallback.
- Treating the Mac phase as proof of software feasibility only (not acoustics or always-on availability) correctly scopes what phase 2 can and can't tell you.
