# Landing Page Notes — Active Recovery Companion

## Design Rationale

### Visual language
- **Calm, premium, trust-first palette**: deep indigo (`#1a1a2e`) on warm off-white (`#f8f7f4`) signals seriousness without clinical coldness. Avoids the bright-green "recovery app" clichés and the dark/aggressive look of blocker apps.
- **Serif for headings, sans for body**: Georgia headings add weight and warmth. Sans body keeps readability high on mobile. No external font requests — zero network cost, zero privacy risk.
- **Accent color (`#5c6bc0` indigo)**: calm but distinctive. Not red (alarm/shame), not green (gamification), not orange (urgency). Indigo reads as "thoughtful technology."
- **Sticky nav with blur**: keeps the primary CTA visible without being aggressive. Disappears into the background visually.
- **No hero image or illustration**: deliberate. Stock imagery of "recovery" or "freedom" would immediately feel generic. White space + typography does the work.

### Structure rationale
1. **Hero** → immediately names the wedge (active recovery, not blockers/streaks) before asking for anything.
2. **Problem** → validates the user's frustration with existing tools before introducing the product.
3. **How It Works** → named loop (Align/Anticipate/Interrupt/Review) gives the product a memorable structure.
4. **Mockup** → horizontal scroll of phone frames shows the daily loop concretely. Avoids static screenshots that would need updating; uses styled HTML mockups instead.
5. **Principles** → trust-building block placed before the CTA section. Separates safety/privacy claims from marketing language.
6. **Beta** → explains what "join beta" actually means (Telegram concierge, then mobile web). Sets honest expectations.
7. **FAQ** → addresses the five highest-risk objections: therapy confusion, blocker confusion, data privacy, faith compatibility, slip handling. Also adds a crisis resources question.
8. **Footer** → disclaimer is prominent, specific, and legally grounded.

---

## Copy Choices

### Hero headline: "The daily practice that blockers can't replace."
- Positions against the obvious competitor category (blockers) rather than against competing recovery apps — most users know blockers, fewer know the app category.
- "Daily practice" signals commitment and repetition without using "habit" (overused) or "routine" (clinical).
- Avoids: "freedom," "overcome," "battle," "defeat" — all shame-adjacent war metaphors.

### "Slips are data, not identity failure"
- Directly addresses the most common reason people abandon recovery tools: shame spiral after a slip.
- "Data" reframes the episode as information for the system. Borrowed from behavior science framing.

### "Research-informed, not clinically proven"
- Used consistently across hero note, principles section, FAQ, and footer disclaimer.
- The phrase is precise: it acknowledges the scientific grounding without making efficacy claims that would require clinical evidence.

### "Not a blocker. Not a streak app. Not AI therapist."
- Embedded in hero note and implied throughout. Differentiates from the three most common user mental models.

### Beta section: "We learn what actually helps before we build at scale."
- Transparent about the founder-led stage. Builds credibility by acknowledging what's NOT built yet rather than overpromising.

---

## Claim-Safety Guardrails

### What the page avoids explicitly
| Avoided claim | Why | Safe alternative used |
|---|---|---|
| "X% of users saw improvement" | Fabricated/unverifiable | No statistics at all |
| "Proven to reduce porn use" | Clinical efficacy claim | "Research-informed" |
| "Helps with addiction" | Medical/clinical term | "Problematic porn use" |
| "Cures / treats / heals" | FDA red-flag language | Not used anywhere |
| "Clinically validated" | Requires RCT evidence | Explicitly disclaimed in FAQ |
| Testimonials with outcomes | Fake social proof | No testimonials |
| Success stories with numbers | Anecdotal claims | Not used |

### What the page includes as non-negotiable safety copy
- Footer disclaimer: product is not a medical device, not a clinical treatment, not a licensed therapeutic service.
- FAQ: explicit "Is this therapy? No." and "Is this proven? No."
- FAQ: crisis resources (988, SAMHSA, Befrienders) with statement that they're always free and never paywalled.
- Principles section: "research-informed, not medically proven" and "crisis support is never paywalled."

### Language to monitor as product evolves
- If user outcomes data is collected, don't publish aggregate numbers without IRB review of the methodology.
- If testimonials are added later, avoid outcome-specific claims ("I stopped after 3 weeks") and include standard disclosures.
- "Recovery" is used deliberately as a user-owned term, not a clinical diagnostic one.

---

## Suggested A/B Variants

### Hero headline
| Variant | Hypothesis |
|---|---|
| "The daily practice that blockers can't replace." (current) | Appeals to users frustrated with existing tools |
| "Your values, present every day—not just on good days." | Appeals to identity/values frame rather than tool comparison |
| "Build the awareness that makes urges manageable." | More literal benefit, may resonate with skeptics of emotional language |

### Hero CTA button copy
| Variant | Hypothesis |
|---|---|
| "Request Beta Access" (current) | Honest, low-commitment framing |
| "Join the Early Cohort" | Community signal, may increase sense of belonging |
| "Get Early Access" | Slightly more urgent, standard growth pattern |

### Problem section framing
| Variant | Hypothesis |
|---|---|
| "Why blockers and streaks aren't enough" (current) | Existing-tool critique, validates frustration |
| "What actually changes behavior" | Positive frame, targets users who've already concluded existing tools don't work |

### Beta section primary CTA
| Variant | Hypothesis |
|---|---|
| "Request Beta Access" (current) | Low-commitment, transparent |
| "Start with a conversation" | Frames the Telegram concierge as the product itself, not a waiting room |

### FAQ ordering
- Test moving "What if I slip?" to the top — it may be the highest-anxiety question even if users don't consciously label it.

### Footer disclaimer length
- Current: verbose and specific (legally grounded). A/B: short with a "Read full disclaimer +" expand. Shorter may reduce friction but risks missing key coverage.

---

## Intentional Omissions

- **No email capture form**: reduces friction, avoids GDPR/CAN-SPAM compliance during beta, routes directly to human conversation.
- **No analytics pixel**: no Google Analytics, no Meta Pixel, no tracking. Consistent with the "minimal sensitive data" principle and sets a trust-building precedent.
- **No pricing**: premature at beta stage, and pricing transparency matters in this category.
- **No app store links**: nothing to link to yet; honest absence is better than a placeholder.
- **No social proof section**: no fake testimonials, no logos, no "as seen in." Too early, and the trust model here is transparency-first.
