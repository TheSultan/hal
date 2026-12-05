# Hal: current design findings

Recorded 5 December 2026. Requirements live in [README.md](../README.md). This document separates observed behavior, research and proposed next steps. No custom assistant has been deployed, no paid API trial started and no speaker purchased.

## Current direction

Evaluate a ready-made Google assistant before building a replacement. The user liked the earlier Google Home experience and accepts fixed-provider cloud intelligence. The purpose is useful conversations and reliable media control, not custom software or provider independence for its own sake.

The absence of a Google Home Premium benefit does not exclude basic Gemini for Home features. The TV assistant, phone apps and Google/Nest speaker assistant are separate interaction paths. Success or failure on one must not be treated as conclusive evidence about another.

If the Google speaker path meets the requirements, use it. If it has a narrow device-control gap, investigate a targeted bridge before replacing the entire voice stack. If activation or essential functions fail, reconsider the Home Assistant candidate using the clarified cloud-friendly requirements.

## Existing equipment and observations

Read-only local discovery found Master Bedroom TV advertising as Google TV Streamer, Dad's Bedroom TV advertising as Chromecast, and Sonos Roam 2. Chromecast generation is unconfirmed. Another Chromecast is powered off. Google/Nest speakers at another location are not readily available, so a speaker trial requires procurement. Network identifiers and account screenshots are intentionally not included in the repository.

| Test | Observed result | What it establishes |
| --- | --- | --- |
| Bedroom TV connection | Streamer connects directly to TV | No receiver or soundbar in this connection |
| Phone power control | Google Home on iPhone turns TV on and off; waking displays Streamer | Existing network power path works, consistent with HDMI-CEC; future integrations still require tests |
| Netflix baseline | Remote opens Netflix and starts selected content | Existing playback works |
| Roam baseline | Spotify Premium from iPhone via Spotify Connect | Existing music playback works |
| Google account | Google AI Plus (2 TB); no Home Premium among seven benefit cards | Included Home Premium not established |
| Google Home settings | Google Assistant shown, no visible Gemini activation or Home Premium option | Speaker activation remains unresolved; cause not isolated |
| Streamer settings | Gemini, Gemini's voice and Connected Apps visible | Existing TV offers a Gemini test path |
| Conversation | Three spoken turns about vegetarian dinner, mushroom avoidance and advance preparation retained context | Initial spoken Q&A/continuity success, not broad quality validation |
| Netflix named title | Initially profile selection; with active profile, slowly opened title but did not autoplay | Title navigation partially works; complete title-to-playback flow not proven |
| Netflix pause/resume | Both voice commands worked after remote-started playback | TV-path transport control works in that tested state |
| TV voice volume | Gemini declined direct control and suggested settings | Unresolved MVP gap on TV path |
| Follow-up “Play” | Consent/search prompt, then Netflix searched for “clay” | Recognition/search-routing failure, not a clean playback capability test |
| TV Connected Apps | User listed Google Home, Photos, Play, Netflix and YouTube Music | Spotify was not among reported entries; enabled states not fully recorded |
| Sonos linking | Works with Google linked Sonos; Roam added to Master Bedroom | Device discovery/linking works |
| Roam app controls | After adding/revealing main-screen controls, Google Home pauses and adjusts volume | Corrects the earlier report of no controls |
| Roam voice control from TV | First response said “Rome 2 isn't playing” and suggested Dad's room; retry reverted to Streamer rather than Roam | App controls work but TV voice routing failed; speaker voice routing remains untested |

All interactive results above were reported by the user. Local discovery was performed by the agent. No change to Google account region, subscription or firmware was made by the agent.

## What research supports, and what remains uncertain

- Google documents questions, continued conversation and media/home control without Home Premium. Gemini Live requires an eligible subscription and device. Nest Mini 2nd gen is listed among supported devices. Pakistan is absent from the current supported-country list, which does not by itself establish whether this user's configuration will function. [Gemini for Home](https://support.google.com/googlehome/answer/16618650?hl=en)
- Google lists Home Premium bundles for eligible AI Pro/Ultra members. The user's AI Plus account has no visible benefit. An upgrade is not a demonstrated fix for activation. [Subscription eligibility](https://support.google.com/googlehome/answer/14674938?co=GENIE.Platform%3DiOS&hl=en)
- Google documents Gemini on Google TV, including the Streamer, as a separate experience. This user's screenshots and successful conversation test provide stronger evidence of TV availability than assumptions based on region lists. [Google TV Gemini](https://support.google.com/googletv/answer/16522213?hl=en)
- Netflix voice and TV controls are documented, but exact behavior depends on the interaction path. [Google media controls](https://support.google.com/googlehome/answer/7214982)
- Sonos documents external Google Assistant control and requires the same music service in both ecosystems for music initiation. This is not an explicit guarantee of every Gemini path. Account-service linkage still needs confirmation before testing voice-started Spotify. [Sonos setup](https://support.sonos.com/en/article/set-up-a-google-assistant-device-to-control-sonos)

No evidence currently establishes Gemini speaker activation with this account in Lahore, reliable Roam control from that speaker, or final across-room behavior over normal media volume.

## Local speaker purchasing leads

These are research snapshots, not live inventory guarantees, seller endorsements or purchase authorization. Some search-index prices could not be confirmed at checkout. Recheck stock, generation, condition, included adapter and delivered price before ordering.

| Seller | Listing observed | Caveat |
| --- | --- | --- |
| [ShopHive](https://www.shophive.com/google-nest-mini-speaker/) | Nest Mini, Rs 15,999, out of stock | Preferred known-retailer lead if restocked |
| [Daraz / Automiza Techs](https://www.daraz.pk/products/google-nest-mini-home-mini-2nd-generation-new-latest-model-google-smart-speaker-with-voice-assistant-i385490688.html) | Nest Mini 2nd gen, Rs 11,500, out of stock | Third-party seller |
| Daraz / Daniyal0776 Store | Search index: Nest Mini 2nd gen, Rs 25,000, 4.6/5 from 22 ratings | Direct live product availability unverified; search exact title and seller in Daraz |
| [KARTiN / Laptop Links](https://www.kartin.shop/products/google-nest-mini-2nd-generation-smart-speaker-white-used) | Used Nest Mini 2nd gen, Rs 6,000, listed in stock | LG-03 Hafeez Centre, Lahore; stated seven-day warranty, seller not independently vetted |
| [Home Point](https://homepoint.pk/google-nest-mini-2nd-generation-in-pakistan.html) | Nest Mini 2nd gen, Rs 24,000, listed in stock | Lahore pickup advertised; change-of-mind return requires unused condition |
| [Omni Cloud Solutions](https://omnicloudsolutions.com/brand/google-nest/?filter_category=smart-home-speakers) | Nest Mini 2nd gen, Rs 14,500, listed in stock | Physical stock not confirmed |
| [Tejar](https://www.tejar.pk/google-nest-mini-smart-speaker-for-any-room-2nd-gen-charcoal) | Mini: chalk Rs 17,999, charcoal Rs 24,299 | Warehouse location unconfirmed; opened non-defective returns excluded |
| [DiscountStore](https://discountstore.pk/products/google-nest-audio-wireless-speaker) | Nest Audio from Rs 33,999 | Page specifies 15-day international shipping, not confirmed local shelf stock |

Return references: [Home Point](https://homepoint.pk/home-point-refund-and-exchange-policy), [Tejar](https://www.tejar.pk/returns). The user accepts some purchase risk at these prices but has not chosen or authorized a purchase. Prefer a Nest Mini 2nd gen for a modest-cost experiment, conditional on current availability. Music quality is secondary because the Roam remains the music target.

## Next meaningful experiment

Repeating Roam commands through the TV is unlikely to resolve whether a separate speaker works. Test an actual Google/Nest speaker in the user's Home and account. A seller-only demonstration does not validate the user's activation path.

1. Confirm exact hardware, current software and account eligibility. Record whether it runs Google Assistant or Gemini. Do not represent an Assistant-only pass as a Gemini pass.
2. If a migration is offered, explain its household scope and any irreversible switch before activation.
3. Repeat the three-turn conversation test and several user-chosen questions.
4. With Spotify playing on Roam, test explicit-target pause/resume, skip and volume. Confirm music-service links, then start one predefined playlist by voice.
5. Test bedroom TV on/off, Netflix launch, pause/resume and volume. Separately test named-title playback and room defaults as longer-term capabilities.
6. Test normal media volume and representative room positions. Log each command, interpreted destination, result and approximate latency.

Success means required operations work repeatedly on the actual account and devices, not just that setup completes. If conversations work and only one integration fails, investigate a narrow bridge. If activation or essential controls cannot be made dependable, return to the Home Assistant/cloud trial. No new API charges are needed merely for these existing-device checks.

## Remaining specification work

The requirements are substantially clearer, but an independently executable build specification still needs a platform decision, host/runtime details if applicable, exact playlist mappings, session expiry, audio retention, volume limits, credentials provisioning and test procedures. Any paid API path must enforce the US$10 aggregate trial ceiling before use. Do not conflate the spending allowance with approval for hardware purchases or VPS changes.

The original design review remains in [Claude's feedback](design-proposal-feedback.md). Its older comments about missing summary, failure responses, provider rationale and ambiguous wording were addressed in the candidate proposal. Later requirements supersede the original emphasis on local transcription and offline operation.
