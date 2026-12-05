# What blind users actually need, and where The Eye falls short

Written December 2026. The first half covers what published studies and blind users' own forum
discussions say about navigation aids. The second half audits this app's code against those
findings. The last section ranks the improvements by how much they matter to a blind user.

---

## 1. What the field says

### Most blind people do not use phone apps for obstacles, and they say why

- In a 2025 survey of blind and low-vision smartphone users, **only 12% used any app for obstacle
  detection**. The main reason, given by 62% of respondents, was that they already use something
  else for it: a cane or a guide dog.
  ([Disability & Rehab: AT, 2025](https://www.tandfonline.com/doi/full/10.1080/17483107.2025.2544942))
- Users on AppleVis say the same thing about NOA, WeWALK and Glide: **nothing replaces ground
  contact**, and they would not trust a device that might let them trip on a curb or step.
  ([AppleVis on Biped NOA](https://www.applevis.com/forum/assistive-technology/bipedai-smart-copilot-blind-visually-impaired))

**What this means for The Eye:** don't compete with the cane. The existing `POSITIONING.md`
already argues this, and the research backs it up. The app is most valuable for head and torso
height obstacles, glass, gaps, and questions like "what's ahead". The ground directly in front of
the user should stay the cane's job.

### Hands-free is not optional

- 61.9% of respondents in a 2026 survey preferred **wearable, hands-free** systems over a phone
  held in the hand.
  ([Navigating Independence, ICCHP 2026](https://arxiv.org/abs/2606.00025))
- A blind pedestrian already has one hand on the cane or the dog's harness. Asking them to hold a
  phone tilted at 25-30° with the other hand leaves them no free hand at all.

**What this means for The Eye:** the README says "we tested it handheld". A chest mount or a
lanyard harness is part of the product, not an accessory.

### Hearing is a safety sense, so don't cover it

- Headphones over the ears cover up traffic, footsteps and echoes. Usability studies of navigation
  apps flag this as a safety problem.
  ([MDPI usability study, PMC9227192](https://pmc.ncbi.nlm.nih.gov/articles/PMC9227192/))
- Bone-conduction headsets leave the ear canal open. Guide Dogs UK and RNIB both recommend them
  ([Guide Dogs UK](https://www.guidedogs.org.uk/getting-support/information-and-advice/how-can-technology-help-me/headphones/)).
  Even so, distracting audio over bone conduction still lowers awareness
  ([Applied Ergonomics 2017](https://pubmed.ncbi.nlm.nih.gov/28237013/)), so the app still needs
  to keep speech to a minimum.
- Users asked for **haptic feedback** because speech doesn't work in noisy or crowded places.
  ([arXiv 2504.20976](https://arxiv.org/html/2504.20976v1))
- One AppleVis user worried NOA would cause **sensory overload** because it relies so heavily on
  audio.

**What this means for The Eye:** the "vibration carries state, speech carries change" rule in
`SpeechManager` is the right one. It needs to go further: let users set how talkative the app is,
and route audio correctly to the device they choose.

### Why people abandon assistive tech

The main reasons are cost, lack of support, **stigma** and self-consciousness, perceived
**complexity**, and **poor fit to the user's needs as they change**.
([PMC12832816](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12832816/),
[Bennett, Kingston](https://eprints.kingston.ac.uk/id/eprint/53346/1/Bennett-R-53346-AAM-1.pdf))
In The Eye's favour, a phone carries less stigma than a dedicated device.

### Latency and trust

- Users report **too little time to react** and delays in direction updates when obstacles move.
  ([ICCHP 2026](https://arxiv.org/abs/2606.00025), [arXiv 2504.20976](https://arxiv.org/html/2504.20976v1))
- Glide users trusted it *despite* its limitations, and no single control mode won in every
  situation. ([arXiv 2301.02336](https://ar5iv.labs.arxiv.org/html/2301.02336))
- Depth sensing gets worse in the dark.

---

## 2. Audit of The Eye against those findings

| # | Problem | Where | Why it matters to a blind user |
|---|---|---|---|
| 1 | **The app can stop protecting the user without saying so.** If ARCore tracking pauses, the keep-screen-on flag is cleared. When the screen then times out, `onPause()` stops haptics, speech and the session, and nothing is spoken. The same happens if the user presses the power button or a phone call comes in. | `TrackingStateHelper.updateKeepScreenOnFlag`, `HelloArActivity.onPause` | This breaks the app's own core rule that silence must never mean "clear". The user hears nothing and walks on. |
| 2 | **The start screen can't be used without sight.** The layouts have no `contentDescription` or live regions. The mode menu and START button are only described visually, and the menu says "the wearer never sees it". | `activity_menu.xml`, `activity_main.xml`, `MenuActivity` | A blind user can't launch the app alone, and a sighted helper has to set it up. With TalkBack on, the HUD and its direction bar are silent. |
| 3 | **It's handheld only.** The tilt rule (25-30° down) is enforced by asking the user. There is no mount and no hands-free mode. | README "Honest limits" | One hand is on the cane, so the user has no hand left for the phone. |
| 4 | **There are no comfort or verbosity settings.** Speech rate, voice, how often it speaks, and vibration strength are all hard-coded. | `SpeechManager`, `HapticEngine` | People who use screen readers often listen at 2-3x speed, and needs change over time. Not being able to adapt is a known cause of abandonment. |
| 5 | **Audio routing isn't managed.** Text-to-speech uses default media attributes without requesting audio focus, while haptics use `USAGE_ALARM`. | `SpeechManager` | Turning media volume down or playing music can silence or bury warnings. Bone-conduction users need warnings to come through and duck other audio. |
| 6 | **It only speaks English.** Romanian was tried and dropped because the device voice was poor. | `SpeechManager` | Many users won't be comfortable in English, so this limits who can use it. |
| 7 | **There's no battery or heat warning.** ARCore, two ML models at 5 Hz and a camera at 30 Hz drain the battery fast and heat the phone. Nothing warns the user before the phone throttles or shuts down. | none | The aid dies halfway through a walk, often far from home. |
| 8 | **The "look" gesture needs the camera to see the user's hand.** The reverse-L hand shape has to happen in front of the lens at arm's length. | `VisionDetector` | That's awkward with a cane in the other hand, and it conflicts with a chest mount. A volume-key or shake trigger would work without seeing the hand. |
| 9 | **Scene description sends camera images to the cloud and has a key built into the APK.** | `SceneDescriber`, `app/build.gradle` | The privacy of bystanders and the user's home isn't addressed, and it doesn't work offline. |
| 10 | **The OpenAI key is baked into the app.** | `app/build.gradle` | It's fine for a demo but can't be shipped. A small proxy server is needed. |
| 11 | **No blind user or orientation-and-mobility (O&M) instructor has tested it.** | README | This is the biggest gap. Every number above comes from sighted testers. |
| 12 | **It's weak in the dark, with glass, and with moving people.** These are measured limits of depth-from-motion. | `MEASUREMENTS.md`, `POSITIONING.md` | They are already partly covered by the vision channel, but the user is never told when it's dark. |

---

## 3. What to build, in order

**Tier 1: safety and independence. Do these first.**

1. **Never go quiet without warning.** Keep the screen on for the whole session. Speak "The Eye
   paused" with a distinct long vibration in `onPause`, and "protection resumed" in `onResume`.
   Handle phone calls the same way. Run a watchdog that says "sensor stalled" if no frame
   arrives for 1.5 seconds.
2. **Full TalkBack support.** Add content descriptions and live regions, announce the mode menu
   when the app opens, let a double-tap anywhere start the session, and make the HUD readable
   with TalkBack.
3. **Audio that cuts through without taking over.** Speak warnings as
   `USAGE_ASSISTANCE_NAVIGATION_GUIDANCE`, use transient audio focus with ducking, and add a
   setting for bone-conduction or speaker output.
4. **Battery and heat warnings.** Announce at 20% and 10% battery and when the phone gets hot,
   and switch automatically to a low-power mode with fewer ML passes per second.

**Tier 2: comfort and adaptability.**

5. A settings screen usable by voice and TalkBack: speech rate, verbosity (silent, alerts only,
   or chatty), vibration strength, and the user's shoulder width (used by `ApertureScan`).
6. A hands-free trigger for "look": double-press volume-down or a deliberate shake, alongside
   the hand gesture.
7. A guided spoken tutorial on first launch that lets the user feel each vibration pattern and
   learn the voice commands.
8. A spoken warning when it's too dark for depth to work reliably.

**Tier 3: reach and trust.**

9. More languages, with a fallback to the best installed voice.
10. A backend proxy for the scene description so the API key leaves the APK, plus an offline
    fallback using on-device labels only.
11. A mount spec, such as a chest harness or lanyard at a fixed tilt, so the 25-30° angle holds
    without a hand.
12. **A session with real blind users and an O&M instructor.** Nothing else on this list can
    replace that.
