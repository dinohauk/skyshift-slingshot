# Skyshift Slingshot â€” Studio 01 Plan

**Orbit Kite Studio** Â· *Aim high. Shift the sky.*  
**Game:** *Skyshift Slingshot* Â· **Genre:** one-screen physics puzzle Â· **First device:** desktop browser with mouse/pointer controls

![Orbit Kite Studio and Skyshift Slingshot logo](skyshift-logo.jpg)

## Studio identity: three directions, one choice

1. **Orbit Kite Studio / Skyshift Slingshot** â€” bright arcade physics and shifting gravity; sling-and-orbit mark. **Chosen.** It connects the core control to the unusual rule.
2. **Cloudpin Games / Updraft** â€” breezy sky puzzles; pinwheel and cloud mark. Simple, but less clear about the slingshot action.
3. **Red Comet Works / Fourfold Flight** â€” punchy sci-fi shots; four-arrow comet mark. Memorable, but suggests a larger action game.

I chose Direction 1 and refined it with a compact sling/comet icon, a two-color game accent (coral bird and blue sky), and a short slogan. The readable mark and title make the changing direction feel like the studio's signature.

## One-page game idea sheet

**The pitch:** Pull back a red bird and launch it at three green targets on a small block tower. After every launch, gravity rotates 90 degrees clockwise. Each shot changes both the bird's path and how loose debris moves, so the player plans a sequence instead of repeating one shot.

**A normal turn:** Check the target count, launch count, and current gravity direction â†’ pull the bird back to aim â†’ release â†’ watch the bird and any loose debris react to gravity â†’ inspect the changed board before the next shot.

**Goal and finish:** Knock all three targets out of the play area or hit them hard enough to remove them, using no more than five launches. Clear all targets to win; spend all five without clearing them and the round ends. Reset or play again to try a different sequence.

**What makes it challenging:** Each launch advances gravity through down, left, up, and right. The player must account for target placement, blocks, pull direction, and the next gravity direction with a limited number of attempts.

**Why try again:** Different pull strength and launch order can produce different collisions. The gravity cycle invites experiments, and quick restarts make the next plan easy to test.

**Look and feel:** One-screen side view, simple original shapes, bright sky, clear red launch object, green targets, readable direction arrow, elastic sling animation, and satisfying impact cues.

**Audience and device:** Main audience: ages 10â€“14 who like quick arcade challenges and experimenting with cause and effect. First device: desktop browser, using mouse or pointer drag and release. Future touch support can wait until the desktop controls feel solid.

### Storyboard: three connected moments

![Three moments from Skyshift Slingshot](skyshift-storyboard.jpg)

| Moment | Action | Player choice | Result |
|---|---|---|---|
| Opening | The player sees the sling, tower, three targets, and gravity arrow, then pulls the bird back. | Choose the pull angle and distance. | The aiming arc previews the shot before release. |
| Normal play | The bird hits the tower; debris moves as gravity shifts to the next direction. | Decide whether to use a high, low, or strong shot next. | The tower changes and the HUD shows the updated shot count and gravity. |
| Tense / exciting | One launch remains and one target is still on the tower. | Aim to use the current gravity and a falling block together. | The last target flies out; a clear win burst and target counter confirm success. |

The panels keep the same side-view level and targets. In a fake-gameplay video, show the pull first, the gravity shift after launch, and the last target clearing the screen. Hold the win cue long enough to read it.

## Players and comparisons

### Example player profiles

| Player | Interests and needs | Design response |
|---|---|---|
| **Riley, 10** | Likes quick rounds and clear feedback; plays on a shared laptop; may not remember a rule after one explanation. | Big controls, visible shot count, current and next gravity indicators, short restart path, no tiny text. |
| **Sam, 14** | Likes physics experiments and finding efficient strategies; wants outcomes to feel earned. | Show pull direction, make gravity changes consistent, keep the five-shot limit, and make hits/debris easy to read. |

### Three game comparisons

| Game | Shared appeal | How Skyshift Slingshot differs |
|---|---|---|
| **Angry Birds** | Pull-back slingshot aiming and knocking down targets. | Gravity rotates after every launch, changing the bird and debris movement. |
| **Peggle** | Clear shot setup, collision feedback, and a satisfying final hit. | Skyshift uses a destructible block tower and a player-planned four-direction gravity cycle. |
| **Worms** | Aim and power choices matter because projectiles follow physics. | Skyshift is a compact solo puzzle with fixed targets and no opponents or weapons menu. |

## Feature limits

### Five must-haves

1. One-screen level with sling, launch object, blocks, three targets, and clear boundaries.
2. Mouse/pointer drag-and-release controls with pull-direction and power feedback.
3. Consistent 90-degree gravity rotation after each valid launch; apply it to the launched bird and loose debris.
4. HUD for remaining targets, launches used (out of five), and current/next gravity direction.
5. Clear target hit/removal, win/loss state, reset, and play-again flow.

### Three can-wait features

1. More levels with varied tower layouts and target placement.
2. Sound settings and extra impact/debris effects.
3. Touch controls, level select, and optional challenge medals.

### Two cuts

1. **Online multiplayer or leaderboards:** adds accounts and support needs without strengthening the first puzzle.
2. **Power-ups or multiple bird types:** makes it harder to tell whether gravity or a special ability caused the result.

## Studio jobs and handoffs

| Job | Owner (small studio) | Main work and handoff |
|---|---|---|
| Design | Game designer | Rules, tower layouts, shot limits â†’ gives level specs to code and art. |
| Code | Gameplay programmer | Input, collision, gravity, HUD, reset â†’ checks rules with design and integrates art/sound. |
| Art | 2D artist / UI designer | Bird, sling, blocks, targets, HUD â†’ exports readable shapes to code and checks hit feedback with design. |
| Sound | Audio designer | Sling, launch, impact, gravity-shift, win/loss cues â†’ syncs with animation and accessibility. |
| Testing | QA tester | Controls, gravity sequence, collision outcomes, resets â†’ files steps-to-reproduce for code/design. |
| Ads | Marketing designer | Store image, short trailer, audience pitch â†’ uses final art and verified features. |
| Player support | Community/support lead | FAQ, feedback inbox, issue triage â†’ sends bugs to QA/code and confusing rules to design. |
| Project management | Producer | Scope, schedule, task board, decisions â†’ tracks dependencies and shares changes with the team. |

**How the jobs connect:** If design changes gravity from rotating after every shot to rotating only when a target is hit, code must change the physics trigger, art/UI must communicate the rule, QA must retest shot sequences, and the producer must move dependent tasks. Marketing must wait for the final verified rule. Player feedback about confusion goes to support, then design clarifies it, code updates the HUD/tutorial, and QA checks the result.

## Work board

| Stage | Task | Owner | Done when |
|---|---|---|---|
| Try it | 1. Explain the sling and gravity rule in one sentence | Design | A new player can say what changes after each launch. |
| Try it | 2. Sketch three tower layouts on paper | Design + Art | Each has three targets and at least two plausible shots. |
| Try it | 3. Ask five classmates to choose a shot from a mockup | Testing | Record confusion about pull, power, and gravity. |
| Try it | 4. Revise the rule card and HUD sketch | Design + Producer | Current and next gravity are unmistakable. |
| Make it | 5. Define gravity cycle and valid-launch rules | Design + Code | Down â†’ left â†’ up â†’ right sequence is documented. |
| Make it | 6. Implement drag, aim, release, and one launch | Code | Pull direction and release produce a readable shot. |
| Make it | 7. Add targets, blocks, and collision response | Code + Design | Hits and target removals work consistently. |
| Make it | 8. Draw original game objects and HUD | Art | Bird, sling, blocks, targets, arrows, and counters are legible. |
| Test it | 9. Check each gravity direction and restart | QA | Four directions cycle correctly and reset restores the round. |
| Test it | 10. Playtest shot limits and target feedback | Testing + Design | Players understand win/loss and target counter. |
| Test it | 11. Check keyboard/pointer access, contrast, and sound cues | Art + QA | Core information remains readable without color alone. |
| Release it | 12. Capture accurate store images and a short trailer | Marketing + Art | Assets show the real gravity shift and controls. |
| Release it | 13. Prepare FAQ and a feedback route | Support | Players can find controls and report a problem. |
| Release it | 14. Complete build, known-issues, and launch checklist | Producer + Code + QA | Build is checked and support handoff is ready. |

## Challenge the plan: three weak spots and one fix

1. **Rotating gravity could feel random.** A player might think the game changed physics without warning. **Chosen fix:** show both current and next gravity direction in the HUD, and teach the four-step cycle in a short first-round prompt. This updates the must-have HUD, the try-it mockup, and the test task.
2. **The physics could make outcomes hard to predict.** Keep collision feedback visible and use simple, consistent block behavior; test shots at different pull strengths.
3. **A single board could become repetitive.** Add layout variety only after the core board is readable; levels and medals remain later features.

The main change is a clear next-gravity indicator and first-round prompt. The weak spot was that a player could not plan for a direction change they did not know was coming. Showing it before release makes the signature rule feel strategic and gives the player a fair chance to choose a shot.

## Project note

This folder is prepared for the existing second repo, **[dinohauk/skyshift-slingshot](https://github.com/dinohauk/skyshift-slingshot)**. The repo README describes the same rotating-gravity slingshot concept. Add these files under `01-plan/` so the plan remains with the later studio work. No files have been published to GitHub yet.

