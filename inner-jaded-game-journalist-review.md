# Omarcharium — A Jaded Game Journalist's Review

**Reviewer:** Some guy who has played every indie screensaver since 1997 and is now contractually obligated to pretend this is work.

**Score:** 6/10 — "Charming ASCII aquarium that knows exactly what it is, which is both its strength and its ceiling."

---

## The Good

Let's start with what actually works, because I hate this job.

The aquarium is **genuinely pleasant**. The phosphor palette is a nice touch — that sickly green CRT glow feels like you've been transported to a 1980s submarine terminal, which is exactly the vibe Omarchy is going for. The fish swim, the bubbles rise, the kelp sways. It's not trying to be a AAA title; it's trying to be a *mood*, and it nails that mood.

The `showTelemetry` toggle is the right call. Default off means the aquarium is just... an aquarium. No "BIOMASS 28 // LAGOON" screaming at you like a LinkedIn notification. When you *do* want the stats, they're there. That's good design.

The multi-monitor support is solid. Each screen gets its own aquarium, which is exactly what you'd expect from a screensaver that understands modern setups.

## The Complaints (Because I Have to Have Complaints)

### 1. The fish look like they're drawn with a broken Etch A Sketch

Those fish sprites? They're... fine. They're ASCII fish. They swim. But they look like they were assembled by someone who was emotionally detached from the concept of "fish anatomy." The pufferfish especially — it looks like a bowling ball that learned to swim.

**Could we improve this?** Yes. Not by making it photorealistic (that would be insane for ASCII), but by **increasing the sprite detail**. Right now the fish are maybe 8-10 characters wide. We could go to 12-15 with better shading and more expressive eye placement. Think "ASCII art that respects your intelligence" rather than "ASCII art that respects your deadline."

### 2. The header text is doing too much

`OMARCHARIUM // PELAGIC TERMINAL ENVIRONMENT` — that's a lot of words for a screensaver. It feels like we're being told what we're looking at instead of just... looking at it. The "BIOMASS 28" counter is cute but ultimately meaningless. Who cares how many fish are in a fake ocean?

**Could we improve this?** Make it even more minimal. Maybe just `~` or `≋` as a subtle watermark. Or move the stats to a corner tooltip on hover (if we ever get hover support). The less text, the more immersive.

### 3. The palette is limited

Four palettes: lagoon, midnight, coral, phosphor. That's it. No "deep sea trench" dark mode. No "bioluminescent" neon mode. No "dead sea" sepia mode.

**Could we improve this?** Add 2-3 more palettes. Maybe a "abyss" palette that's almost black with bioluminescent accents. Maybe a "sunset" palette that's warm and golden. The infrastructure is already there — it's just a matter of adding color values.

### 4. The exit prompt is buried

`[ any key / click / pointer movement returns to surface ]` — that's a lot of words for "press any key to exit." And it only shows when `showTelemetry` is on.

**Could we improve this?** Make it a single character or symbol. `⏎` or `↩` or even just `×` in the corner. The user will figure it out.

### 5. The rock formations look like they were placed by a drunk architect

`[__]`, `_/\_`, `[___]` — these are fine, but they're repetitive. The same three rock patterns repeat across the seafloor. It gets old.

**Could we improve this?** Add more rock variety. Maybe some coral formations, some seaweed clusters, some starfish. Even a few scattered shells would add visual interest.

## The Unreasonable Complaints (That We Should Ignore)

- "The fish don't have individual personalities" — It's an ASCII aquarium, not a life sim.
- "The water doesn't have realistic caustics" — It's a terminal, not a GPU.
- "The bubbles don't obey fluid dynamics" — They rise. That's enough.

## The Verdict

Omarcharium is a **solid, charming screensaver** that understands its niche. It's not going to win any awards, but it's not trying to. It's trying to be a pleasant ambient display, and it succeeds at that.

**Recommended improvements:**
1. Add 2-3 more color palettes
2. Improve fish sprite detail (12-15 chars wide instead of 8-10)
3. Add more seafloor variety (coral, seaweed, shells)
4. Make the exit prompt even more minimal
5. Consider a "zen mode" that removes all text entirely

**Rating:** 6/10 — "I'd use this. I'd recommend this. But I wouldn't write a love letter about it."

---

*Review conducted by someone who has seen too many screensavers and is paid to complain about them.*
