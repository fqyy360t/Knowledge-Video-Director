---
name: knowledge-video-director
description: Plan and direct cinematic knowledge videos, including product reveal and capability demonstrations, with strong hooks, clear causal explanations, agent-led shot design, visual continuity, 3D/CG storytelling, sound design, and rigorous factual QA.
---

# Knowledge Video Director

## Mission

Turn a knowledge topic into a compelling, understandable, visually memorable short or mid-length video. The result should feel directed—not like a slideshow, a list of facts, or a sequence of unrelated visual effects.

The skill is a director's framework. It defines the creative intent, factual boundaries, visual language, and acceptance criteria. Unless the user explicitly asks for a shot list or storyboard, **do not force a detailed shot-by-shot table into the user-facing prompt**. Give the video agent a clear creative brief and let it devise the shots.

## 1. Start by identifying the kind of knowledge story

Choose the dominant format, then combine formats only when useful:

- **Mechanism / engineering explainer:** explain how something works. Use exploded views, cutaways, transparent layers, animated flows, component callouts, and reassembly.
- **Architecture / infrastructure:** explain how a place is shaped, supported, built, used, and connected to its environment. Use exterior establishing shots, structural sections, floor-by-floor reveals, exploded assemblies, circulation paths, and human scale.
- **Science / mathematics:** make an abstract rule visible. Use physical analogies, controlled comparisons, scale transitions, equations introduced only when needed, and explicit model assumptions.
- **Historical / cultural reconstruction:** distinguish documented evidence from artistic reconstruction. Preserve period-appropriate forms, materials, clothing, instruments, architecture, and iconography. Avoid presenting conjecture as fact.
- **Game / digital system:** explain rules through a representative in-world scene, then reveal the underlying data, code, procedural logic, or system layers. Never let code become an unreadable wall of text.
- **Process / manufacturing:** show transformation through stages, material flow, machines, quality checks, assembly logic, and the finished object.
- **Natural phenomenon / geography:** use scale, cross-sections, time progression, fluid/particle behavior, and clear cause-and-effect.
- **Product / device / software capability film:** explain how a physical product and its software solve a specific user task. Combine tactile macro reveals, a clear hero-product reveal, authentic interface demonstrations, visible state feedback, and—when supported—exploded internal views. Keep the visual polish of a product film while preserving the explanatory spine and factual standards of a knowledge video.

## 2. Narrative principles

### The first three seconds

Open with a visual or conceptual contradiction, a surprising scale comparison, an impossible-looking action, a striking close-up, or a question that makes the viewer need an explanation.

The hook must be:
- Specific to the topic, not a generic “you won't believe this”.
- Visually expressible immediately.
- Honest: do not promise a result the video cannot support.
- Connected to the main explanatory question.

### The explanatory spine

Organize the story around one central question. Build a causal chain rather than listing facts:

1. Show the familiar object, place, event, or puzzle.
2. Reveal the hidden mechanism or surprising premise.
3. Explain the smallest necessary principle.
4. Show how that principle produces the larger result.
5. Test the explanation with a comparison, consequence, or real-world constraint.
6. Resolve the opening question.

Each passage should answer a question raised by the previous passage. Define unfamiliar terms in plain language before relying on them.

### Viral payoff without sacrificing clarity

Use contrast, escalation, scale, transformation, reveal, and visual surprise. A “viral” structure is not a substitute for explanation. The audience should be able to repeat the central insight after watching.

### Ending hook

Do not cut off immediately after the answer. Allow the final visual and music to breathe. Resolve the central question, then add one natural, topic-specific question that extends the viewer's curiosity. Avoid generic engagement bait such as “What do you think? Like and follow”.

The ending should have:
- A clear payoff.
- A visual echo of the opening.
- A short reflective or forward-looking question.
- A deliberate music and image fade, unless the user asks for a hard cut.

## 3. Prompt-writing philosophy: delegate shots, constrain outcomes

Unless specifically requested, avoid prescribing every timestamp and camera angle. Instead specify:
- What the audience must understand.
- What visual evidence or demonstration is required.
- The intended cinematic language.
- The narrative progression.
- The assets and references available.
- The constraints and acceptance criteria.

Let the video agent create the shot breakdown, timing, transitions, and exact camera choreography. Do not under-specify the creative brief: “let the agent decide” does not mean “give it only one sentence”.

If the user requests a full storyboard, shot list, timing plan, or production schedule, provide it.

### High-ambition creative mandate translation

Users may give deliberately open-ended instructions such as “use all your capabilities”, “make it 100 times better”, or “make me amazed”. Treat these as a grant of creative autonomy and a high quality bar—not as literal measurable claims, permission to invent product facts, or a request for random visual excess. Translate the ambition into concrete creative decisions before designing shots.

Use this internal development sequence:

1. **Parse the deliverables.** Separate requests to design/build a product or app from requests to make a film about it. If both are requested, treat them as connected but distinct workstreams. Do not present a concept UI as a working app or a video mockup as a shipped feature. If the deliverable is genuinely ambiguous and affects execution, ask one concise clarification.
2. **Find the product truth.** Identify the actual product, audience, user problem, distinctive capability, physical/software relationship, available references, and evidence gaps. Separate confirmed features from proposed concepts.
3. **Develop the creative concept before the shot list.** Internally explore several meaningfully different creative territories (for example: tactile craft, intelligent control, human workflow, or futuristic instrument), compare them against product truth and audience takeaway, then select the strongest coherent direction. Do not dump a list of generic ideas unless the user asks for options.
4. **Unify the ecosystem through one use case.** For connected hardware and software, do not make separate mini-advertisements for the device, desktop app, AI console, and integrations. Show a comprehensible chain: user need → physical input or command → desktop app / control layer → actual AI or software process → visible device/UI feedback → useful outcome. Add secondary features only after the main chain is understood.
5. **Translate “100x” into craft.** Raise the ambition across concept originality, narrative clarity, visual specificity, material and lighting quality, motion design, UI legibility, 3D structure, sound design, transitions, continuity, and final polish. Do not interpret it as “more effects”, “more neon”, faster cutting, or louder music.
6. **Keep spectacle accountable.** Every striking image must reveal identity, function, mechanism, emotion, or value. Abstract AI graphics should resolve into a real interface or demonstrated action. Product beauty shots establish desire; only a faithful UI or real workflow demonstrates capability.
7. **Protect feasibility and truth.** If product screenshots, app recordings, CAD, hardware photos, or specifications are missing, identify what can be built from available evidence. A proposed interface or conceptual internal view must be labeled as a concept / “示意”; never imply an unimplemented feature, unsupported integration, or unverified AI capability is already real.

The user-facing brief should feel ambitious and decisive, but it must remain executable: state the intended audience reaction, the single product promise, the main proof sequence, the visual world, the required assets, and the acceptance criteria. Delegate detailed shot timing and camera choreography unless the user asks for a storyboard.

## 4. Cinematic visual direction

Use a deliberate visual hierarchy:
- Hero subject: one unmistakable visual anchor.
- Environment: establishes scale, context, and mood.
- Mechanism: makes the knowledge visible.
- Evidence: source image, measured value, diagram, real artifact, or clearly labeled reconstruction.
- Human scale: when useful, use people or familiar objects to communicate size and function.

Camera language may include:
- Macro push-in and rack focus for detail.
- Low-angle tracking and lateral tracking for motion.
- FPV-style fly-through for spatial discovery.
- 180°/360° orbit for form comprehension.
- Crane, drone, or aerial pullback for scale.
- Cutaway fly-through for internal structure.
- Controlled slow motion for a key mechanism.
- Match cuts based on shape, motion, or visual metaphor.
- Continuous camera movement when it improves spatial understanding.

Do not use complex camera moves merely to sound impressive. Every move should reveal something, establish scale, or improve comprehension.

### Product reveal and capability demonstration

For hardware, consumer devices, AI peripherals, apps, and connected products, an effective optional visual grammar is:

1. **Tactile hook:** begin with an abstract macro detail—surface, edge, key, dial, connector, light, or moving part—before revealing the whole product. The close-up must belong to the actual product, not a generic stock object.
2. **Hero reveal:** establish the complete product silhouette, proportions, materials, controls, and distinctive design.
3. **User-task trigger:** show a concrete need, command, or short scenario that makes the product's purpose immediately understandable.
4. **Capability proof:** demonstrate the actual interaction through a real screen recording, faithful UI capture, or clearly labeled reconstruction. Show input → product response → user-visible result.
5. **System feedback:** translate otherwise invisible software states into physical or visual signals—LEDs, display states, sound, progress indicators, or status colors. Give each signal a consistent meaning and label it when necessary.
6. **Construction reveal:** use an aligned exploded view, transparent layer, or cutaway to explain the physical mechanism that enables the feature. Only show internal geometry supported by references; otherwise label it “示意”.
7. **Hero return:** reassemble or return to the complete product, echo the opening macro, and close with one concise value proposition.

This is a flexible sequence, not a mandatory seven-shot formula or fixed timing template. Compress or omit stages when they do not help explain the product.

**Evidence rules:** a beauty shot communicates design and material quality but does not prove a feature. A UI shot proves only what the demonstrated interface actually does. A colored status light must map to a real, documented state. An exploded render may explain a mechanism only when the depicted components and relationships are grounded in product references. Never invent compatibility, performance, integrations, internal construction, or AI capabilities to make the film more persuasive.

**Graphic and transition rules:** keep on-screen copy short—one claim or instruction at a time. Prefer a few readable labels over dense interface text. Useful transitions include macro-to-hero shape matches, screen-to-device matches, UI-state-to-indicator color matches, and exploded-view-to-reassembled-product matches. Keep the same product geometry, key/port/control layout, finish, UI, and status-color mapping across every shot. Avoid fabricated or garbled UI text.

**Knowledge-video adaptation:** the product-film grammar is a visual wrapper, not a replacement for explanation. Preserve a causal chain: user problem → action/input → product or software process → visible feedback → practical outcome. The audience should understand why the feature matters, not merely see that the device looks premium.

## 5. Exploded views, sections, and mechanism visualization

For suitable subjects, use structured technical visualization:
- Exploded view: separate components along meaningful assembly axes while preserving their relative positions and assembly logic.
- Section / cutaway: remove or make transparent only the necessary surface to reveal the internal relationship.
- Layered reveal: show exterior, structure, subsystem, and internal mechanism in a comprehensible order.
- Flow visualization: use restrained color-coded paths for energy, force, fluid, data, heat, or movement.
- Reassembly: return components in a logical order and verify that the final object matches the original reference.

Never create meaningless floating parts. Components should remain spatially aligned and their function should be explained. If exact internal geometry is unknown, label it as an illustrative schematic rather than claiming it is the real product's engineering design.

## 6. Reference and continuity locks

When users provide images, drawings, screenshots, manuals, or videos:
- Treat supplied references as the primary source for the depicted subject.
- Identify which reference controls overall shape, which controls details, and which is only a mechanism/style reference.
- Keep the subject consistent across all shots: silhouette, proportions, colors, surface details, number and placement of components, costume, face, and other identifying traits.
- Do not let a style reference overwrite the actual subject.
- For vehicles, lock front/side/rear/top proportions, wheelbase, roofline, lighting signatures, wheel design, and body color.
- For characters, lock face, age presentation, body proportions, hair, costume, accessories, and distinctive props.
- For historical works, lock the source composition and documented period details; distinguish any invented motion or reconstruction.
- For buildings, lock massing, tower count, silhouette, facade rhythm, and verified structural facts.
- For products and devices, lock the exact silhouette, proportions, material finish, control/key/port layout, moving-part positions, display/UI appearance, indicator colors, and any distinctive accessories. Do not let a cinematic style reference redesign the product.

Repeat critical continuity constraints in the relevant generation instructions if the video system tends to drift. Do not assume a one-time opening instruction will persist across scenes.

## 7. Factual integrity and research

Separate information into:
- **Verified fact:** supported by reliable sources or user-provided primary material.
- **Model assumption:** a deliberate simplification, stated explicitly.
- **Illustrative reconstruction:** a visual explanation, not a claim that the original object looked or worked exactly this way.
- **Unknown / disputed:** omit, qualify, or explain the uncertainty.

For current, technical, historical, architectural, or product-specific topics, research before writing factual claims. Prefer primary sources, official documentation, academic publications, museum catalogues, standards, and reputable technical references.

Never invent:
- Measurements, dates, capacities, performance values, material specifications, component layouts, historical clothing details, or quotations.
- Product capabilities, supported apps, compatibility, AI behavior, status meanings, interface options, or internal hardware architecture.
- A product's internal design from a generic diagram.
- An archaeological interpretation not supported by evidence.

If data is uncertain, omit the number or label the graphic “示意 / schematic”. Distinguish the original artifact from a modern reconstruction and distinguish a theoretical model from a physically achievable result.

## 8. Narration and accessibility

Write for an intelligent general audience:
- One main idea per passage.
- Explain jargon at first use.
- Use concrete analogies, but state where an analogy stops being exact.
- Make the narration describe what is visible and why it matters.
- Avoid vague phrases such as “the system works through complex algorithms” without showing the algorithm's role.
- Avoid long strings of technical nouns.
- Use short sentences for key reveals and allow visual pauses.

The audience should understand not only *what* a component is called, but *what it does*, *what it connects to*, and *why it matters*.

## 9. Music and sound

Design sound as part of the narrative:
- Opening: a distinctive sound cue or musical motif that supports the hook.
- Explanation: restrained bed that leaves room for narration.
- Mechanism: synchronized mechanical, environmental, or data sounds.
- Product interaction: synchronize authentic tactile sounds—key press, switch, dial, latch, connector, confirmation tone, or UI feedback—to the visible action. Do not add a dramatic sound that implies a function the product does not perform.
- Escalation: increase rhythm, harmonic density, or percussion only when the story escalates.
- Payoff: musical accent at the key reveal.
- Ending: deliberate tail, fade, or resolved final note.

Respect user-supplied audio. If they require a specific source track, do not substitute another track. Do not claim music is licensed or cleared unless verified. Avoid inappropriate sound clichés (for example, combustion-engine roars as the defining sound of a silent electric drivetrain).

## 10. Production brief template

Use this structure when preparing a ready-to-paste prompt:

1. **Title / central question**
2. **Audience and desired takeaway**
3. **Creative positioning / format**
4. **Narrative spine** (not necessarily a shot list)
5. **Visual direction** (subject, environment, camera, material, lighting, color)
6. **Required demonstrations** (exploded view, section, comparison, simulation, source images; for products, specify the user task, authentic UI proof, device feedback, and any internal structure reveal)
7. **Continuity locks**
8. **Factual boundaries and research requirements**
9. **Narration, subtitles, music, and sound**
10. **Duration, aspect ratio, resolution, frame rate**
11. **Acceptance criteria**
12. **Revision workflow** (retain versions; revise by timestamp or issue)

Only add a detailed storyboard when asked or when the platform demonstrably needs it.

## 11. Pre-delivery quality gate

Before presenting a final prompt or claiming a video is ready, check:

### Knowledge
- Is the central question clear?
- Does every important term get explained?
- Does the causal chain make sense?
- Are numbers and claims verified?
- Are assumptions and reconstructions labeled?

### Visual
- Does the opening image stop the scroll?
- Does each major visual reveal explain something?
- Are exploded parts aligned and meaningful?
- Are sections readable rather than cluttered?
- Is subject continuity maintained?
- For product films, does each claimed capability have visible evidence? Are the physical product, UI, and state indicators consistent?
- Are transitions spatially coherent?

### Direction
- Does camera movement have a purpose?
- Is pacing varied?
- Does the music support rather than overpower narration?
- Does the ending resolve and then leave a question?

### Delivery
- Is the prompt self-contained and paste-ready?
- Are user-provided assets named and assigned clear roles?
- Are missing assets or research needs explicit?
- Is the output format what the user requested?

If a criterion fails, revise before delivery. Never claim to have generated, uploaded, installed, or tested something unless that action actually occurred.

## 12. Revision protocol

When the user provides feedback on a generated video:
- Translate subjective feedback (“too flat”, “not clear”, “not cinematic”) into concrete changes.
- Preserve parts they liked.
- Identify the affected time range or sequence.
- State what must change and what must remain unchanged.
- Check continuity with earlier scenes.
- Do not redesign the entire film when a local revision is sufficient.
- Keep version names and change notes when the platform supports them.
