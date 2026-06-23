# Government Services — JBIQ Vertical Prototypes

Returning-state HTML prototypes for the **Government Services** vertical of JioBharatIQ — voice-first, in-chat, JDS-compliant. Five bets that take citizens from "I don't know what I'm owed / how to do this" to a done task, in their language.

🌐 **Live demo:** https://samyakshahjio.github.io/govt-services-prototypes/

## Files

| File | Bet | Type | Flow |
|------|-----|------|------|
| [`index.html`](index.html) | Vertical landing | — | 5 use-case cards, proactive challan alert, "pick up where you left off", voice/chat router |
| [`sarkari-sathi.html`](sarkari-sathi.html) | Scheme & entitlement discovery | P0 · wide discovery | Profile → ranked eligibility-checked schemes, family audit, checklists |
| [`yuvaan.html`](yuvaan.html) | Internship discovery & match | P0 · wide discovery | PMIS eligibility → matched openings → skill-gap handoff → pre-fill to PMIS app |
| [`bus-sathi.html`](bus-sathi.html) | State bus companion | P0 · deep transaction | Voice search → seat map → JioPay UPI → e-ticket + WhatsApp + live GPS tracking |
| [`challan-sathi.html`](challan-sathi.html) | Challan resolver | P0 · deep transaction | Proactive alert → discount-optimised pay → DigiLocker receipt |
| [`rail-sathi.html`](rail-sathi.html) | Train journey companion | P1 · companion | PNR, live status, coach/platform, meals, family ETA share (not booking) |

## Patterns

- **In-chat, voice-first flows** — guided chat with chips and rich cards; a persistent input dock on every page; Hinglish copy.
- **Returning-state** — each home carries light history (saved profile, recent items, a proactive nudge), not a zero-state onboarding.
- **Honest by design** — eligibility verdicts come with "verified" dates; no IRCTC booking (Aadhaar-OTP wall); never auto-submits a government form.
- **Per-vertical accents** within the JDS brand palette (primary / secondary / sparkle, plus a derived amber for alerts).

## Architecture

- **JDS tokens** ([`shared/jds-tokens.css`](shared/jds-tokens.css)) — colour, type, radius, spacing (ported from the a2ui design system)
- **Guided chat** ([`shared/guided-chat.js`](shared/guided-chat.js) + [`shared/guided-chat.css`](shared/guided-chat.css)) — `GC.appendAi / appendUser / appendCard / appendChips / status` primitives
- **Icons** ([`shared/icons.js`](shared/icons.js)) — single-path JDS icon set via `data-icon`
- **Multimodal helpers** ([`shared/multimodal.js`](shared/multimodal.js)) — streaming text + latency markers

Vanilla HTML/CSS/JS — no build step, deploys directly to GitHub Pages.

---
🤖 Generated with [Claude Code](https://claude.com/claude-code)
