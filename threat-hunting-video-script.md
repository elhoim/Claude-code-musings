# GHOST IN THE LOGS — Threat Hunting, Cyberpunk Anime
**Runtime:** ~5:00 | **Format:** 16:9, 24 fps | **VO:** ~620 words at ~135 wpm, with breathing room for music and visual beats

## Style bible
- **Look:** Late-90s/2000s cel anime meets neon cyberpunk. Hard black ink lines, flat cel shading, halation glow on neon, film grain, CRT scanlines, occasional chromatic-aberration glitch on cuts.
- **Palette:** Void navy `#070B1A`, magenta `#FF2E88`, electric cyan `#19E3FF`, acid yellow `#F5FF3D` (reserved for *anomalies only*), warning red `#FF3B3B` (reserved for the adversary).
- **Type:** Condensed mono for HUD and log text; bold katakana-style display for chapter cards.
- **Music:** Synthwave and dark ambient. Slow pulse in Act I, driving arpeggio in Act II, a stripped-back breakdown at the reveal, then a resolved major-key lift.
- **Recurring motif:** Everything *normal* is cyan. The moment a hunter spots something abnormal, a single yellow pixel-block flickers. By the end, the viewer learns to spot it before Rin does.

## Cast
- **RIN KAZAMA** — threat hunter, mid-20s. Silver bob, cybernetic left eye (cyan iris ring), oversized jacket with a patch reading `ASSUME BREACH`. Calm, curious.
- **SIGMA** — Rin's AI partner, a floating holographic fox-spirit made of scrolling log lines. Dry humor. Knows data, not intent.
- **THE GHOST** — adversary. Never seen directly, only as a red glitch silhouette and flickering Unicode artifacts.
- **MERIDIAN ARCOLOGY** — the vertical megacity that is also the network. Districts map to systems: Gate District (perimeter), Market Level (endpoints), Undercity (servers), Core Spire (crown jewels).

---

## COLD OPEN — "The Silence" (0:00–0:25)
**VISUAL:** Rain over Meridian Arcology at night. Billboards flicker advertising security products. A giant holographic dashboard reads **ALERTS TODAY: 0** in calm cyan. Slow push-in on Rin on a rooftop, noodle cup in hand, watching the city. Her cyber-eye twitches. A single yellow pixel-block flickers in the skyline, gone in one frame.

**SFX:** Rain, distant hover traffic, low synth drone. A faint electronic *tick*.

**RIN (VO):** Zero alerts. Everyone downstairs thinks that means we're safe.

**RIN (VO):** But zero alerts only means the *detectors* are quiet. It doesn't mean the *attacker* is.

**TITLE CARD (0:18):** glitch-in neon **GHOST IN THE LOGS**. Subtitle: *a story about threat hunting*.

---

## ACT I — THE PREMISE

### Scene 1 — "Assume Breach" (0:25–1:00)
**VISUAL:** Rin drops into the Hunt Den, a cramped neon-lit room of floating screens. SIGMA materializes as a fox of scrolling log text and circles her. Split screen shows two icons. **DETECTION:** a turnstile that only blocks known bad faces. **HUNTING:** Rin's eye scanning a crowd and picking out one person walking wrong.

**RIN:** Detection is a security guard with a list of known faces. Smart. Necessary. But the list only holds attackers someone has already caught.

**SIGMA:** And the ones who aren't on the list?

**RIN:** They walk right through. Quietly. For weeks. Sometimes months. The industry calls that time *dwell time*.

**VISUAL:** A countdown clock labeled **DWELL TIME** ticks from 0 to 200+ days, with tiny red footprints appearing across a map of the arcology.

**RIN:** Threat hunting flips the question. We stop asking "did something trigger?" and start asking, "if I were already inside, what would that look like?"

### Scene 2 — "The Hypothesis" (1:00–1:40)
**VISUAL:** Rin pulls a glowing card from the air: **HYPOTHESIS**. SIGMA stamps a **MITRE ATT&CK** style matrix on the wall, a grid of columns lighting up as Rin reads. A detective-style corkboard assembles itself: string, sticky notes, a photo labeled *Market Level terminals*.

**RIN:** Hunting isn't random digging. It starts with a hypothesis. A testable, specific guess.

**VISUAL:** Text on card types out: *"An attacker who phished a Market Level worker would launch a script from an office document."*

**RIN:** I borrow from known attacker behavior, ATT&CK techniques, threat intel, and the stories of other people's worst days. Then I ask my data a pointed question.

**SIGMA:** And if the data says no?

**RIN:** Then I've learned something. A hunt that finds nothing still proves where the attacker *isn't*.

**VISUAL:** Rin's hands sweep across the air and the hunt loop appears as a glowing ring: **HYPOTHESIZE → INVESTIGATE → UNCOVER → AUTOMATE**. It rotates slowly behind her.

---

## ACT II — THE HUNT

### Scene 3 — "Into the Market Level" (1:40–2:30)
**MUSIC:** Arpeggio kicks in. Tempo up.

**VISUAL:** Rin and SIGMA jack in. A dive sequence: the camera falls through data streams into Market Level, a neon bazaar where every stall is an endpoint and every shopper is a process. Overlay labels: **EDR TELEMETRY · DNS LOGS · AUTH LOGS · PROXY LOGS**.

**RIN:** First, I need eyes. Endpoint telemetry. DNS. Authentication logs. The attacker can hide their *intent*, but they can't hide that they touched a machine.

**VISUAL:** SIGMA projects a process tree. Normal chains glow cyan: `explorer.exe → chrome.exe`, `explorer.exe → winword.exe`. Rin swipes through hundreds in a blur.

**RIN:** Most of what I see is routine. Hunting is mostly learning what *normal* looks like, so the abnormal stands out.

**VISUAL (anomaly beat):** Yellow block flickers. Zoom on one chain: `winword.exe → powershell.exe → rundll32.exe`. The parent-child line pulses yellow. Chromatic aberration on the cut.

**SIGMA:** Word launching PowerShell. Not illegal.

**RIN:** Not normal either. Attackers love using tools that already live on the system. Living off the land. If you use what the admins use, you blend in. So I don't hunt the tool. I hunt the *behavior*.

### Scene 4 — "Stacking the Long Tail" (2:30–3:10)
**VISUAL:** A visual of **stacking**: thousands of identical shoppers form a huge glowing pillar, with a few lonely figures far down the long tail of the chart. Rin points at the thin end.

**RIN:** One of my favorite tricks is called long-tail analysis. I count how often every process, every domain, every command appears, then look at the *rarest* ones. Rare isn't always bad. But bad is almost always rare.

**VISUAL:** SIGMA zooms into the rare end. A terminal on Market Level is making network calls. A waveform shows a callback every 60 seconds, give or take a few, a perfect pulse with a tiny wobble.

**SIGMA:** Sixty seconds. Plus or minus a few.

**RIN:** Beaconing. The malware is checking in with its controller like a heartbeat. The attacker adds jitter to look human, but humans don't phone home on a schedule, even a fuzzy one.

**VISUAL:** The pulse graph is overlaid with a human browsing graph (random bursts). The mismatch is obvious. The red glitch silhouette of **THE GHOST** briefly appears in the reflection of Rin's eye.

### Scene 5 — "Pivot" (3:10–3:50)
**MUSIC:** Drops to bass and a ticking clock. Tension.

**VISUAL:** Rin follows the red thread through the arcology. Camera rides a rail through Undercity. A service account logs in at 3:12 AM from a terminal that has never touched a server. SIGMA flashes a **baseline** vs **today** comparison: one hour of activity versus thirty days.

**RIN:** Now I pivot. Which accounts touched this machine? Where did they log in next? Hunting is pulling a thread. Each answer becomes the next question.

**SIGMA:** Lateral movement. Undercity, then Core Spire.

**VISUAL:** The thread is heading toward the Core Spire. A shimmering vault door labeled **CROWN JEWELS**. A yellow warning triangle appears. The Ghost silhouette *looks back* at Rin from a monitor, red eyes flicker, then the feed cuts to static.

**RIN:** I've got them. And they know I've got them.

---

## ACT III — THE PAYOFF

### Scene 6 — "Contain" (3:50–4:20)
**MUSIC:** Peak intensity. Full synth lead.

**VISUAL:** Rapid action montage in anime style: speed lines, Rin's hands flying, SIGMA splitting into multiple fox-shaped agents. They isolate the Market Level terminal (a cyan force-field drops around it), revoke the compromised account (a key shatters), and block the beacon domain (a red line to the sky severs). The Core Spire vault door slams shut milliseconds before the Ghost's silhouette reaches it.

**RIN:** Isolate the host. Kill the credentials. Cut the callback. Preserve the evidence.

**VISUAL:** The Ghost silhouette dissolves into red pixels and falls like digital rain.

**SIGMA:** Dwell time: eleven days. Not two hundred.

### Scene 7 — "Close the Loop" (4:20–4:50)
**MUSIC:** Resolves into a warm, major-key lift. Dawn light creeps across the arcology.

**VISUAL:** Back in the Hunt Den. SIGMA writes the hunt into a **detection rule** (a glowing scroll labeled `Office app → script interpreter → network call`) and hands it to a robotic sentry that stamps it into the turnstile list from Scene 1. The hunt loop ring completes at **AUTOMATE** and lights up.

**RIN:** This is the part people miss. A good hunt doesn't end with catching the attacker. It ends with *teaching the detectors*. Next time, the guard recognizes the face. And I get to hunt something new.

**VISUAL:** The dashboard on the wall flips: **HUNTS COMPLETED: 1 · NEW DETECTIONS: 1 · COVERAGE GAPS CLOSED: 3**.

### Scene 8 — "The Quiet After" (4:50–5:00)
**VISUAL:** Rin back on the rooftop at sunrise. The dashboard in the skyline reads **ALERTS TODAY: 0** again. This time Rin smirks. A tiny yellow pixel flickers far away. SIGMA's ears perk up. Rin sets down the noodle cup.

**RIN:** Zero alerts. Let's go find out why.

**END CARD:** Neon type: **ASSUME BREACH. HUNT ANYWAY.** Then small text: *Hypothesis · Investigate · Uncover · Automate.*

---

## Production notes
- **Pacing:** The two quiet, talky acts (I and III) bookend the action-heavy middle. If the cut runs long, trim Scene 4's stacking explanation first. If short, extend Scene 6's montage.
- **Accuracy checks:** Dwell-time figures vary by year and report; if you want to cite a real number, replace "two hundred" with a current figure from a named source. The process chain (Office → PowerShell → rundll32) and jittered beaconing are common, well-documented ATT&CK-style patterns (T1059.001, T1071, T1218.011), but present them as *examples*, not universal rules.
- **Accessibility:** Use on-screen log text sparingly and keep all VO mirrored in captions. Do not rely on yellow vs. cyan alone to convey anomalies: pair the color shift with a shape or motion change.
- **Voice casting:** Rin: calm, slightly husky, understated. SIGMA: lighter, wry, quick. The Ghost never speaks.
- **HyperFrames build idea:** Each scene maps to a composition. Neon/CRT/glitch overlays, kinetic type and the HUD cards can come from the registry blocks; character art and backgrounds need generated or illustrated stills (media-use).

## Runtime budget
| Section | Time |
|---|---|
| Cold open | 0:00–0:25 |
| Scene 1: Assume Breach | 0:25–1:00 |
| Scene 2: Hypothesis | 1:00–1:40 |
| Scene 3: Market Level | 1:40–2:30 |
| Scene 4: Long Tail | 2:30–3:10 |
| Scene 5: Pivot | 3:10–3:50 |
| Scene 6: Contain | 3:50–4:20 |
| Scene 7: Close the Loop | 4:20–4:50 |
| Scene 8: Quiet After | 4:50–5:00 |
