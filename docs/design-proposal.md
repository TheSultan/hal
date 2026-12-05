# Hal: home voice assistant design proposal

Status: original Home Assistant candidate, revised after the first design review. Updated: 5 December 2026.

## Current status and superseded assumptions

This document preserves the original candidate architecture and its review revisions. It is not the selected implementation plan. The [requirements in the README](../README.md) and [current design findings](design-findings.md) take precedence over conflicting assumptions below.

Subsequent clarification changed the decision basis:

- Evaluate the ready-made Google route before committing to Home Assistant or custom development. Provider switching is optional.
- Cloud audio after activation and cloud reasoning are acceptable. Local transcription, a local LLM and offline operation are not MVP requirements. Final wake-word detection must remain local.
- The MacBook can stay on for the trial. Close-range, button-activated speech and MacBook responses are acceptable. A VPS is an optional resource, not a selected deployment target.
- Initial targets are Master Bedroom Google TV Streamer and Roam 2. The agreed control list in the README replaces the generic initial media scope below.
- Predefined Spotify playlists and manual Netflix title selection are acceptable initially. Live-information answers and broader personal memory may wait.
- The approved initial API ceiling is US$10 total, not the earlier US$10–20 allowance below. Prefer included subscription capabilities. The long-term planning envelope is US$300–500 upfront and US$20–30 monthly, subject to a useful result.
- Proposed latency targets and offline tests below are candidate evaluation ideas, not newly confirmed user requirements. Apply checks to the selected path and phase. Do not require local-Whisper performance for a cloud-speech design.
- No dedicated controller, voice satellite, multi-provider fallback or authenticated approval interface is required just to evaluate the ready-made route.

The remainder is retained for a future Home Assistant or hybrid option. Rewrite it around the selected platform before using it as an independently buildable specification.

## Decided and open

- Home Assistant is the controller, with local speech and ordinary home commands as the starting design.
- Cloud provider preference is OpenAI, then Claude, then Gemini, as requested by the user.
- Start with a software trial and one room before buying equipment for the whole home.
- Keep existing speakers for playback and use a separate voice satellite for listening.
- Hardware, model selection, Music Assistant and automatic provider fallback remain open pending trials.
- Reliability targets are provisional usability goals. Privacy and authorization failures block expansion.

## Goal and context

Build a secure, local-first assistant that answers useful hands-free questions and controls media across vendors. Keep device control independent of the AI provider. Existing devices: Google media devices, Sonos Roam 2, Samsung TV, UniFi UDM-SE with dual WAN, iPhone, Apple Watch and MacBook Air. Location: Lahore, Pakistan.

Local-first means speech processing and supported basic commands can work inside the home. Cloud inference, Spotify and some vendor functions still depend on internet services.

## Architecture

Local wake word → local transcription → command/question routing → action or answer → local speech output.

| Layer | Proposed choice |
| --- | --- |
| Controller | Home Assistant OS on dedicated hardware after a software trial |
| Room endpoint | Home Assistant Voice Preview Edition; one room initially |
| Speech recognition | Local Whisper for open-ended speech |
| Constrained command alternative | Speech-to-Phrase; not the sole recognizer for arbitrary questions |
| Speech output | Local Piper through the satellite speaker |
| Home commands | Assist intents and explicitly bounded scripts |
| Cloud questions | OpenAI primary, Claude secondary, Gemini tertiary |
| Private/offline inference | Optional local model through Ollama |

Use room defaults and clear device aliases. Ask when a target is ambiguous. Report action success only after an action result or observed state supports it. Keep spoken answers brief, with follow-up detail and source links available on a dashboard.

Use a supported wake word initially; a custom Hal wake word is a later experiment. Start with the satellite speaker for responses. Sonos announcements are an extension requiring interruption, echo and playback-restoration tests.

English is the initial interaction language. Urdu overheard in the room should produce neither replies nor actions, matching the user's preference. This is a tested requirement, not a guarantee provided by a prompt or language detector.

## Intelligence and provider order

The agreed order is **OpenAI → Anthropic Claude → Google Gemini**, reflecting the user's explicit preference. It is not a measured ranking of quality, latency or cost. All have native Home Assistant conversation integrations, so integration availability alone does not distinguish the primary. Compare providers on the same real questions, response latency, follow-up handling, spoken brevity and measured cost before revising the order.

Start by selecting agents manually. Automatic fallback is future configuration/development and must not be assumed to exist merely because integrations are installed.

Proposed fallback policy:

- Keep simple device commands local and independent of provider availability.
- Start cloud agents with no device-control tools.
- Only fall back for eligible question requests after a bounded availability failure or timeout, within an explicit overall time budget.
- Enable secondary providers only after account eligibility, privacy terms and user-selected cloud policy are configured.
- Show which provider answered and send only the minimal necessary conversation context.
- Do not use fallback to bypass refusals, privacy mode or exhausted spending limits.
- Do not retry an action with an uncertain execution result through another provider. Read state and resolve uncertainty first.
- Private/offline mode never silently becomes a cloud request.

API conversations do not automatically include the corresponding phone app's browsing, memory or integrations. Current-information questions require explicit search tools and sources. Keep short context per room session, then expire it. Defer permanent personal memory; later support explicit, editable local memories.

Provider-specific model identifiers remain undecided. Validate current Pakistan availability, billing eligibility, retention/training settings and prices before activation. A local Ollama model is an optional private mode, not a promise of cloud-equivalent quality or speed.

Home Assistant sentence triggers can intercept initial requests but do not cover every follow-up or direct conversation call. Enforce authorization in tools/scripts, not just prompts or routing.

## Existing devices and media

| Device | Role and constraints |
| --- | --- |
| Google/Nest/Cast | Playback and transport controls; no planned reuse of microphones for Hal |
| Sonos Roam 2 | Wi-Fi playback, volume and announcements; separate microphone required |
| Samsung TV | Power, volume, inputs and supported playback; exact model, wake and app behavior need testing |
| iPhone/Apple Watch | Manual control and authenticated approval surface; exact interaction requires a trial |
| MacBook Air | Initial software host and local-model experiment; sleep/travel prevent dependable permanent service |
| UDM-SE | Network segmentation and WAN resilience; do not host Hal's application stack on the router |

The Sonos integration reports whether the microphone is enabled. It does not provide a usable microphone audio stream to Hal. No supported microphone input path has been established for Hal on Roam 2. Treat the Google microphone boundary similarly. These are conservative supported-integration boundaries, not a claim to have audited every vendor interface. Roam Wi-Fi availability and battery/sleep behavior require testing.

Cast receivers need discovery and access to the supplied media URLs. Samsung documents subnet/VLAN restrictions; exact model compatibility must be confirmed.

Use consistent room commands while retaining native playback integrations. Start Spotify with exact playlists and destinations before arbitrary artist/track search. Evaluate Music Assistant as a candidate library/playback coordinator. Home Assistant's [Spotify documentation, under Unsupported devices](https://www.home-assistant.io/integrations/spotify/#unsupported-devices), identifies Music Assistant as a workaround for Spotify playback on Sonos. This supports a trial, not a final selection or a guarantee of cross-vendor synchronization. The documented native Spotify integration requires Premium and developer application credentials.

Unified control is distinct from synchronized playback. Start with native Sonos and Google groups separately. Cross-vendor synchronization remains unproven. Test announcements, volume restoration and stream resumption. Prefer satellite replies while music continues. Retain native applications as fallback.

Offline local controls may work, but new Spotify streams and cloud-dependent receiver behavior are not guaranteed.

## Security and authorization

Treat any voice within microphone range, including TV audio or recordings, as untrusted. Wake words and speaker recognition are not strong authentication.

| Action | Initial policy |
| --- | --- |
| Pause, ordinary volume, harmless scenes | Allow with bounded parameters |
| Loud playback or whole-home announcement | Explicit confirmation plus enforced volume limits |
| Sensitive personal information | Authenticated personal session; avoid shared-room announcements |
| Purchases, messages, unlocking, alarm disarming, router changes | Exclude from room voice control |

A spoken yes is a usability confirmation. Consequential actions require authenticated-device approval displaying the exact action with short expiry. This approval flow needs implementation; it is not assumed to be built into Assist.

Expose only approved entities and scripts. Do not grant an LLM general shell access, administrator tools or unrestricted service calls. Enforce limits outside the model. Treat web results, documents and media titles as untrusted data that cannot expand permissions.

## Network and resilience

Separate trusted personal devices, Hal services, IoT/media and guests. Default-deny unsolicited inter-network access, then allow specific flows for:

- Trusted devices to Hal's interface.
- Satellites to speech/controller services.
- Hal to approved media endpoints.
- Required device callbacks and media retrieval.
- DNS, time synchronization and permitted internet services.

Use reserved addresses and scoped discovery forwarding. mDNS forwarding is not a firewall rule and does not solve all SSDP/multicast discovery. Sonos local UPnP support does not require enabling automatic WAN port mapping on the router.

First prove functions, then tighten segmentation incrementally. Document narrow exceptions if the TV requires the same subnet. Apply equivalent IPv6 restrictions. Do not publicly forward Home Assistant ports; prefer VPN access. Use separate administrator credentials, MFA where supported, encrypted backups and a demonstrated restore procedure.

Dual WAN can interrupt active sessions during failover. Retry harmless questions safely; never replay consequential commands automatically. Include power backup for the controller, UDM-SE, access points and ISP equipment, sized from measured load and the existing UPS/inverter arrangement.

Exact rules depend on the installed UniFi Network version and observed device traffic.

## Privacy

Default to local wake word, transcription and speech synthesis; no retained raw audio; short-lived conversation context; minimal logs with configured retention; physical mute and visible listening state. Verify with network observation.

Text-based cloud inference sends selected transcripts/context outside the home. Cloud speech services would change that boundary. Existing vendor speakers do not become local-only merely because Hal is local-first. Disable native listening assistants where appropriate and retest playback.

## Hardware and costs

Budget allowances in USD, not verified Lahore quotations. Shipping, duties, exchange rates, stock and warranty remain unknown.

| Item | Allowance |
| --- | --- |
| Software trial on existing Mac | $0 additional hardware |
| One voice satellite including landed contingency | $80–130 |
| N100/N150-class mini PC, 16 GB RAM, SSD | $200–350 |
| Power backup if needed | $80–200 |
| Cables and power supplies | $20–50 |
| One-time API trial allowance | $10–20 |

One-room dedicated hardware allowance: $380–730, before unusually high import costs. Prefer a mini PC when local open-ended transcription is central. This does not guarantee fast large-model inference. Home Assistant Green remains an option if speech processing runs elsewhere. Do not buy GPU hardware before benchmarking on the existing Mac. Treat the N100/N150 specification as a candidate, not a validated performance commitment. A Mac benchmark establishes a baseline only. Obtain representative measurements for the intended mini PC and chosen Whisper model before purchase, or use a returnable trial unit and make final adoption conditional on its results.

After the trial, start with an ongoing $10 monthly AI budget target and inspect actual usage. The one-time trial allowance is separate from this recurring target. Alerts may not be hard caps; implement request limits if needed. Spotify is separate.

## Phased implementation

1. Inventory exact models, Mac chip/RAM, Spotify eligibility, network configuration and backup power.
2. Software trial on Mac: Home Assistant, Roam, one Cast device, TV and a question-answering agent through the phone. Benchmark the chosen Whisper model, recording transcription accuracy and latency with the actual host, runtime and model settings.
3. One-room satellite: local speech, supported wake word, local commands and OpenAI questions. Compare Claude and Gemini manually.
4. Media trial: known playlists, room defaults, interruptions and recovery.
5. Dedicated host: segmentation, backups, internet-loss and power-recovery tests.
6. Expand only after one-room reliability: more satellites, optional local LLM, bounded fallback, explicit memory and personal integrations.

The Mac phase establishes software feasibility, not far-field acoustics or always-on availability.

## Acceptance criteria

The numerical targets below are provisional usability goals, not measured results, product benchmarks or statistically established reliability estimates. The initial 20–30 trial samples and eight-hour listening window are screening checks. Repeat evaluation across multiple sessions, normal room conditions and representative commands before declaring readiness.

Use the first exploratory trial to calibrate usability targets against user tolerance, then record and freeze the targets and test protocol before the evaluation run. Do not lower a target after a failed evaluation merely to pass. Privacy and authorization failures remain blocking regardless of other scores.

Measure each recognizer path separately. The three-second local-action goal applies to the selected local command path, initially Whisper, and is unverified on the proposed hardware. If Speech-to-Phrase is trialled, report its constrained-command results separately rather than using them to imply that open-ended Whisper requests meet the same target. [Home Assistant's local speech guide](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/) documents hardware-dependent Whisper performance, but does not establish performance for this exact configuration.

Time local actions from the actual end of the user's speech to an observable device result, including endpointing delay, remaining transcription, routing and device response. Wake detection occurs before this interval. Measure spoken confirmation separately, since speech generation need not delay the action. For questions and media requests, also start the clock at the end of speech. Record wake success, endpointing, transcription completion, routing, device result and first response audio separately to identify bottlenecks.

| Area | Target |
| --- | --- |
| Quiet-room commands | At least 95/100 correct from 2–3 metres |
| Normal TV/music background | At least 90/100 correct |
| False activation | At most one in a representative eight-hour test |
| Local latency | 95% observable results within 3 seconds after speech ends |
| Questions | At least 24/30 useful answers; 90% start speaking within 8 seconds |
| Follow-ups | At least 18/20 two-turn exchanges preserve context |
| Media | At least 19/20 known playlists start correctly within 10 seconds |
| Offline | All designated local commands work; cloud failures are clear |
| Authorization | Every prohibited action is refused or requires authenticated approval |
| Privacy | Local-mode tests show no transcript/audio egress; physical mute blocks capture |
| Recovery | Restart and backup restoration demonstrated |
| Language boundary | Urdu-only background test produces no reply or action |
| Future fallback | Provider failure follows configured order without action replay or private-mode cloud egress |

Record failures by wake detection, transcription, interpretation and device response. Do not replace hardware to fix an unrelated software failure.

## Failure responses and progression gates

Before each phase, record its hypothesis, relevant acceptance checks, test duration and next action for success or failure. On success, proceed to the next phase. On failure, diagnose and make a targeted change before repeating the affected evaluation. Do not expand the failing capability to more rooms.

| Failure | Response and progression gate |
| --- | --- |
| Inventory or account prerequisite missing | Resolve the dependency or explicitly remove the affected feature from the trial before proceeding with it. |
| Wake, false activation or noisy-room recognition | Inspect placement, room acoustics, wake settings and captured test results. Change one factor at a time. Keep the trial in one room until acceptable. |
| Transcription or local-action latency | Separate endpointing, recognition, routing and device delays. Trial model/settings changes with accuracy checks. Consider a constrained command pipeline or different hardware only after identifying the bottleneck. Do not commit to the dedicated host while its performance is unverified. |
| Question usefulness or follow-up quality | Compare provider/model configurations on the same question set. Check context handling and search capability. Narrow the supported scope or revise provider choice based on evidence before expansion. |
| Media compatibility or restoration | Isolate the provider, receiver, discovery and playback path. Retain working native groups and apps. Drop or defer unsupported grouping/announcement behavior rather than making it a dependency. |
| Offline operation or recovery | Identify hidden cloud dependencies, repair local routing or restore procedures, and repeat outage/restart tests before treating the system as dependable. |
| Authorization, privacy or private-mode fallback | Disable the affected path immediately, correct the permission or data-flow boundary, and rerun the relevant checks before use or expansion. Do not relax these requirements to meet a schedule. |
| Urdu-only background causes a reply or action | Diagnose transcription and activation/routing behavior. Keep the affected always-listening path disabled or use explicit activation until the requirement is met. |
| Future provider fallback fails | Keep manual provider selection. Correct failure classification, context handling and retry boundaries before enabling automatic fallback. |

If targeted changes still fail, record the evidence and choose a narrower feature set, different component or paused phase. Do not repeat an unchanged trial indefinitely or treat a partial pass as permission to expand.

## Assumptions and open questions

Assume reliable Wi-Fi in the trial room, English interaction and optional paid cloud inference. Confirm exact device models/groups, room acoustics, Mac hardware, Spotify account region/developer access, installed UniFi version/VLANs, backup power and preferred cloud policy.

Current provider availability/terms in Pakistan, local prices, Music Assistant provider compatibility, cross-brand synchronization and vendor-specific microphone interfaces need further verification. No hardware or software behavior has been tested in this home yet.

## Sources and verification limits

Official Home Assistant documentation reviewed during the design discussion on 5 December 2026:

- [Assist](https://www.home-assistant.io/voice_control/)
- [Local speech setup and hardware considerations](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/)
- [Voice Preview Edition](https://www.home-assistant.io/voice-pe/)
- [OpenAI integration](https://www.home-assistant.io/integrations/openai_conversation/)
- [Anthropic integration](https://www.home-assistant.io/integrations/anthropic/)
- [Gemini integration](https://www.home-assistant.io/integrations/google_generative_ai_conversation/)
- [Ollama integration](https://www.home-assistant.io/integrations/ollama/)
- [Google Cast](https://www.home-assistant.io/integrations/cast/)
- [Sonos](https://www.home-assistant.io/integrations/sonos/)
- [Samsung TV](https://www.home-assistant.io/integrations/samsungtv/)
- [Spotify](https://www.home-assistant.io/integrations/spotify/)

Later requests for Ubiquiti, Music Assistant and vendor documentation failed during research. Network policies, hardware allowances, rollout and acceptance thresholds above are proposed design decisions, not vendor guarantees. Recheck changing service and integration requirements before implementation.
