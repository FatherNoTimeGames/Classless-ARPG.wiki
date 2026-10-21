# Game Design Overview

**Project:** Untitled Classless Action RPG  
**Genre:** Single-player, classless action RPG  
**Engine:** Godot 4 / GDScript  
**Primary Platform:** Steam Deck and low-spec PC  
**Control Priority:** Controller → Keyboard/Mouse → Mobile  
**Primary Inspiration:** Project Ascension (World of Warcraft)  
**Primary Game Mode:** Free Mode  
**Development Status:** Pre-production / Collaborative Design  
**Design Authority:** GitHub Wiki

---

# 1. Game Vision

Create a relatively small, single-player action RPG centered on the freedom to discover, assemble, experiment with, and play unusual character builds.

The game's primary attraction is its classless character progression system. Players combine active abilities, passive talents, equipment, and combat mechanics without traditional class restrictions. Character identity emerges from the player's choices rather than predefined classes.

The game should offer much of the buildcrafting freedom associated with Project Ascension while remaining considerably smaller, more approachable, and easier to understand.

## 1.1 Design Priorities

1. Deep and meaningful build diversity.
2. Interesting interactions between abilities, talents, resources, and equipment.
3. Active combat that makes different builds satisfying to play.
4. Accessible progression without sacrificing mechanical depth.
5. High content variety relative to production scope.
6. Clear interfaces and readable combat.
7. Minimal filler, unnecessary complexity, and repetitive progression.
8. Strong performance on Steam Deck and modest PC hardware.
9. Systems that are easy to modify, test, expand, and understand.

**Core philosophy:** Every talent point should provide something meaningful rather than merely serving as a prerequisite for something interesting.

The game should prioritize mechanical depth over world size.

## 1.2 Scope Philosophy

This is not intended to become a large open-world RPG or MMO.

Prefer:

- A small world with deep character customization.
- Reusable systems that create emergent interactions.
- Mechanically distinct abilities and enemies.
- Compact, repeatable encounters.
- Experimentation and replayability.

Avoid:

- Large open worlds.
- Extensive quest systems.
- Multiplayer infrastructure.
- Excessive storytelling requirements.
- Unnecessary production complexity.
- Filler talents and artificial progression barriers.

The objective is a complete, enjoyable single-player game rather than an indefinitely expanding technical demonstration.

---

# 2. Core Gameplay Loop

1. Create or continue a character.
2. Select and customize abilities, talents, and equipment.
3. Enter combat encounters.
4. Manually control the character and use their abilities.
5. Defeat enemies and earn experience and rewards.
6. Level up, earn talent points, and spend them on eligible active abilities or passive talents.
7. Experiment with combinations and refine the character.
8. Continue progressing through increasingly demanding encounters.

The emphasis is on discovering what different builds can do and experiencing those differences directly through gameplay. Combat provides both entertainment and a meaningful testing ground for builds.

**Progression note:** The exact number of talent points awarded per level is provisional; see Section 6.1.

---

# 3. Game Modes

## 3.1 Free Mode

**Primary game mode and the complete scope of the initial 1.0 release.**

Free Mode allows players to spend earned talent points on any eligible active abilities and passive talents as they progress.

Features:

- No traditional character classes.
- Access to eligible abilities and talents across disciplines.
- Level-based acquisition of shared talent points; the award rate remains provisional.
- Free respecialization.
- Persistent character progression.
- Freedom to experiment with unconventional builds.

Free Mode is not considered finished merely because its underlying systems are functional.

**Free Mode 1.0 requires a complete, tested, balanced, and polished playable experience.**

The exact content requirements for completion will be defined during milestone planning.

## 3.2 Draft Mode

**Deferred until Free Mode 1.0 is finished.**

Draft Mode will use the same combat, progression, talent, and equipment systems but change how character-building options are offered. Instead of unrestricted selection, players will choose from randomized offerings.

Goals:

- Encourage experimentation.
- Reward adaptation.
- Create unusual combinations.
- Provide an additional replayable experience.

### Architectural Requirement

Free Mode and Draft Mode must be able to use the same underlying gameplay systems. Talent acquisition should be modular enough to support different selection methods without rewriting how acquired abilities function.

**Do not implement Draft Mode before Free Mode 1.0 is complete.** Planning for compatibility is permitted; premature development of Draft Mode content or interfaces is not.

---

# 4. Combat System

## 4.1 Combat Style

Combat is real-time, deliberate, and manually controlled. The intended feel combines the mechanical depth of MMORPG abilities with the positioning and responsiveness of an action RPG.

Characteristics:

- Elevated camera over a 3D world. **Testing Baseline:** Fixed orientation and orthographic projection; exact framing and follow behavior remain to be designed.
- Direct character movement.
- Manual ability activation.
- No tab targeting.
- Directional, proximity-based, and ground-targeted abilities.
- Cooldowns and cast times.
- Resource management.
- Enemy attack telegraphs.
- Meaningful positioning and timing.
- Relatively small groups of enemies rather than enormous hordes.

The game should reward appropriate ability usage, positioning, timing, and understanding of a character's build. Combat should be approachable without becoming automatic or mechanically shallow.

## 4.2 Starting Character

At level 1, every character begins with:

- A basic starting weapon.
- A basic autoattack.
- A universal dash ability.

These are baseline starting capabilities and do not consume talent points.

The opening should be intentionally simple, similar to early character progression in Grim Dawn. Level 2 requires very little experience, introducing the classless progression system almost immediately.

## 4.3 Universal Dash

Dash is available to every character from level 1.

Properties:

- Short, rapid movement.
- Invulnerability frames.
- Independent cooldown.
- No mana or energy cost.
- Available regardless of build.

Dash is separate from statistical dodge, parry, and block. Talents may eventually modify dash behavior, but acquiring the basic dash must never require talent investment.

## 4.4 Dodge, Parry, and Block

Dodge, parry, and block are statistical defensive mechanics inspired by World of Warcraft. They are influenced by character statistics, equipment, active abilities, passive talents, and applicable combat conditions.

### Dodge

Provides a chance to avoid eligible incoming attacks.

### Parry

Provides a chance to deflect eligible incoming attacks.

### Block

Provides a chance to mitigate damage from eligible incoming attacks.

Attack eligibility may depend on damage type, attack properties, and equipment. These mechanics are separate from dash invulnerability. Their exact calculations and resolution order remain to be designed.

## 4.5 Ability Access

There is no small fixed limit on the number of active abilities a character may use.

**Every learned active ability must remain accessible during gameplay.**

**Confirmed counting and access rules:** The basic starting autoattack and universal dash are excluded from the talent-acquired active-ability count. Players may learn as many active abilities as their eventual total talent-point cap/budget and normal eligibility rules allow; all learned actives remain usable. The previously mentioned number 10 is arbitrary and is not a design threshold. The final talent-point cap has not been set.

**Testing Baseline — typical build size:** Balance around **6–8 talent-acquired active abilities** in a typical synergy-focused build, with talent investment shared between actives and passives. This replaces the earlier arbitrary fewer-than-10 expectation. It is not an acquisition limit or an equipped-ability cap and does not establish a final level cap or talent-point budget.

**Confirmed synergy-communication requirement:** The tag system must make relevant synergies understandable to players, including those choosing unusually active-heavy builds. Shared tags should communicate interactions; a particular tag schema or synergy-highlighting interface has not yet been approved.

Controller usability must still be tested with unusually active-heavy builds; the typical-build baseline does not replace the larger-toolkit [Prototype 0.1 stress test](Prototype-0.1#ability-access-stress-test--confirmed).

Action bars, radial menus, and other interfaces are methods of accessing abilities, not restrictions on which abilities are available.

Possible solutions include:

- Customizable ability shortcuts.
- Radial ability menus.
- Contextual ability groups.
- Multiple shortcut layers.
- A complete spellbook or ability library.
- Controller-friendly ability selection.

The interface must accommodate characters with many learned abilities without becoming cumbersome.

### Controller Requirement

Because controller gameplay is the primary target, unrestricted ability access must work effectively on Steam Deck from the first playable prototype. Controller accessibility is a core gameplay requirement, not a late-stage polish feature. The exact interface design remains open.

**Testing Baseline — directional aiming:** Held directional aim (right stick by default) takes priority over movement-facing attacks, allowing the character to strafe while moving. When aim input is released, any ongoing or subsequent movement restores movement-facing attacks. If neither aim nor movement is active, retain the last facing direction. **Confirmed remapping requirement:** Preserve simultaneous independent aiming and movement when players remap controls; strafing must not depend on a particular physical button or stick assignment. Enemy-selection assistance follows the separate baseline below; autoattack activation, dash direction, and ground-target placement remain open. See [Prototype 0.1 targeting](Prototype-0.1#directional-aiming--testing-baseline).

**Testing Baseline — directional target assistance:** Test gentle assistance toward an eligible enemy closest to the intended aim direction and within the ability's range, prioritizing directional intent rather than simply the nearest enemy. Use the direction resolved by held aim, movement facing, or idle retention. Assistance strength, angular limits, between-cast target-switching behavior, and detailed eligibility still require design. This does not approve tab targeting or persistent lock-on. See [Prototype 0.1 assistance](Prototype-0.1#directional-target-assistance--testing-baseline).

**Confirmed — casting without a target:** Directional attacks still execute along the intended aim direction when assistance finds no eligible enemy, so they can miss. For an ability that requires a specific target, casting without an eligible target still plays the cast animation and spends its resource cost, but produces no ability effects. This does not waive other casting requirements. No-target casts consume their normal cooldown as well as the defined resource cost. Clearly indicate the assisted target before casting, and give distinct feedback when a cast produces no ability effects. Exact feedback presentation, cooldown/resource commitment timing, and target-validity conditions remain Open. Target selection and pre-release validation follow the rule below. See [Prototype 0.1 no-target behavior](Prototype-0.1#casting-without-an-eligible-target--confirmed).

**Confirmed — cast target and projectile interception:** For a cast-time ability requiring a specific target, select that target when casting begins and retain it for that cast. Revalidate it before effect release; if it has become invalid, finish the cast without ability effects or refunds of its normal resource/cooldown costs. Do not silently switch enemies. For a released projectile, an enemy crossing its path can intercept the projectile; the originally selected enemy is not a guaranteed hit recipient. Target selection and projectile collision are separate rules. This does not change directional attacks' ability to execute without an assisted target. See [cast target retention](Prototype-0.1#cast-target-retention-and-projectile-interception--confirmed).

**Confirmed projectile direction:** Default projectiles use light steering/drift toward the selected enemy so ordinary targeting does not require precise manual leading. This must preserve interception and is not a guaranteed hit. Ordinary projectiles stop at the first enemy or blocking terrain hit. If the selected enemy dies after launch, they continue along their current heading without acquiring another target. Piercing, chaining, and stronger homing are explicit ability properties/modifiers. Detailed steering/contact-radius tuning, other target-invalidity cases, validity conditions, and modifier interactions remain Open.

**Confirmed shared properties and modifier direction:** All projectiles have steering-strength and contact-radius properties; homing projectiles use the high end of both. Piercing continues through enemy hits and hits each enemy at most once per projectile. Chaining can trigger on a projectile hit or be a target-required spell such as chain lightning. Contact radius is separate from acquisition range and area damage. **Testing Baseline — chain selection:** Choose the nearest eligible enemy not already hit by that chain, within a configurable bounce radius of the last enemy hit. Stop when no eligible new enemy remains or the configured hop limit is reached. Numeric tuning, detailed hop validation, and modifier-combination details remain Open; no unconditional homing hit guarantee is approved. See [projectile properties and modifiers](Prototype-0.1#projectile-modifier-exploration).

**Testing Baseline — shortcut layout:** Two dedicated, unmodified face-button ability shortcuts plus four face-button shortcuts accessed with a modifier provide six talent-acquired ability shortcuts. Autoattack and dash are separate baseline capabilities; their bindings have not been selected. The overall balance target remains 6–8 talent-acquired actives. Trigger-based shortcuts and a corresponding balance adjustment may be explored later; they are not yet a selected binding layout. See [Prototype 0.1](Prototype-0.1#controller-shortcuts--testing-baseline).

---

# 5. Resource System

The game initially uses exactly three character resources.

| Resource | Function |
|---|---|
| Health | Survival, damage, healing, and possible health-cost mechanics |
| Mana | Regenerating resource used by applicable abilities |
| Energy | Regenerating resource used by applicable abilities |

Mana and energy are not restricted to particular character archetypes. Characters may use both resources simultaneously.

Abilities and talents may interact with resources through consumption, regeneration, restoration, generation, conversion, and conditional effects.

Additional resource systems, including rage, are outside the initial scope.

## 5.1 Early Healing

Level 2 ability selections must not include active healing abilities.

Instead, early survivability is supported by:

- Relatively generous baseline health regeneration.
- Plentiful environmental healing sources.
- Encounters balanced for characters without healing abilities.

Active healing abilities may become available through later progression. The opening experience should not require a particular defensive or healing build.

---

# 6. Character Progression

## 6.1 Level-Based Talent Points

Characters acquire active abilities and passive talents by spending talent points earned through leveling.

**Confirmed structure:**

- Characters begin at level 1 with a starting weapon, basic autoattack, and universal dash.
- Starting at level 2, level-ups grant talent points.
- Talent points are spent on eligible selections from a unified talent pool.
- Active abilities and passive talents use the same talent points; there are no separate point currencies for each.
- Character levels may also provide automatic statistical growth independently of talent points.
- Free Mode allows direct selection from eligible options.
- A level-up awards points; it does not automatically assign an ability or passive talent.

**Testing baseline — provisional, not a confirmed rule:** Award **one talent point per level starting at level 2**. This is an initial progression rate for prototyping and balancing, not a permanent design commitment. The number and timing of point awards may change after testing without altering the unified talent-pool structure.

**Testing baseline — provisional:** Permit unspent talent points to be saved for later allocation, subject to the level 2 first-ability requirement below. Whether unrestricted banking should remain in the finished game requires testing.

## 6.2 Level 2 — First Active Ability

Level 2 requires very little experience and introduces the talent system almost immediately.

The first talent selection has special restrictions:

- The first talent point must be spent on an eligible level 2 active ability.
- No active healing abilities are eligible.
- Melee attacks, projectiles, damage-over-time abilities, summons, and other appropriate offensive or utility abilities are permitted.
- Available choices must be balanced for early-game effectiveness.
- The first active ability must be acquired before any later talent selection, even if additional points are banked.

The first selection should immediately begin defining the character's playstyle. Early survivability is supported by generous baseline health regeneration, plentiful environmental healing sources, and appropriate encounter balancing.

## 6.3 Level 3 and Beyond — Unified Talent Pool

Starting at level 3, earned talent points may be spent on any eligible selection from the unified talent pool, after the required first active ability has been acquired.

Eligible selections may include:

- New active abilities.
- Passive talents.
- Ability modifiers.
- Mechanical interactions.
- Specializations.

There is no required alternation between active and passive selections. Players choose whether to broaden their available abilities or strengthen existing mechanical interactions.

All selections remain subject to meaningful prerequisites and progression requirements.

## 6.4 Talent Costs and Ranks

The preferred model is one talent point per selection. Most talents should be one-point unlocks that provide their complete mechanical effect immediately.

Additional ranks or alternative point costs should be exceptional and must be explicitly documented and justified by meaningful gameplay differences.

Generic numerical upgrades must not be introduced merely to consume additional talent points.

**Design distinction:** The preferred one-point *cost per talent* is separate from the provisional one-point *award per level* in Section 6.1.

## 6.5 Respecialization

Free Mode supports free respecialization. Players may reallocate earned talent points without losing character levels or experience.

Respecialization must enforce the same eligibility and prerequisite rules as normal progression, including the requirement to retain a valid level 2 starting active ability.

Whether respecialization is permitted during combat remains undecided.

---

# 7. Classless Talent System

## 7.1 Philosophy

The classless talent system is the centerpiece of the game. It should offer substantial mechanical depth without requiring an enormous passive tree or large numbers of numerical filler nodes.

**No filler talents.**

Every talent should:

- Grant an active ability.
- Introduce a new mechanic.
- Meaningfully change an existing ability.
- Enable an interaction between systems.
- Substantially change a character's combat strategy.

Generic numerical increases should not occupy talent selections merely to fill progression space. Basic statistical growth should primarily come from character levels and equipment.

## 7.2 Talent Organization

Talents should be organized into understandable disciplines or categories.

Potential disciplines include:

- Martial combat.
- Elemental magic.
- Shadow and damage-over-time effects.
- Holy and restorative magic.
- Summoning.
- Ranged and precision combat.

These categories are organizational, not restrictive character classes. Players may combine talents from any discipline.

## 7.3 Prerequisites

Use minimal, mechanically meaningful prerequisites.

Examples:

- A summon modifier may require a summon ability.
- A Burning modifier may require a way to apply Burning.
- A block modifier may require an appropriate blocking mechanic.

Avoid arbitrary prerequisites requiring investment in unrelated numerical bonuses. Favor shallow specialization and cross-discipline interactions.

## 7.4 Talent Ranks and Costs

Follow the shared talent-point and cost rules in Sections 6.1 and 6.4.

Most talents should be one-point mechanical unlocks. Multiple ranks are acceptable only when they meaningfully alter gameplay behavior.

**Do not confuse the preferred one-point talent cost with the provisional one-point-per-level award rate.**

## 7.5 Systemic Synergies

Abilities and talents should interact through shared mechanical properties.

Examples:

- Damage types.
- Melee and ranged attacks.
- Projectiles.
- Area effects.
- Damage-over-time effects.
- Critical hits.
- Healing.
- Shields.
- Summons.
- Resource consumption and restoration.
- Status effects.
- Defensive outcomes.
- Triggered effects.

Possible interactions include:

- Melee attacks triggering magical effects.
- Critical hits spreading damage-over-time effects.
- Healing generating offensive effects.
- Summons inheriting selected bonuses.
- Frost interacting with physical attacks.
- Damage-over-time effects triggering explosions.
- Blocking enabling retaliation.
- Resource conversion supporting hybrid builds.

Favor reusable mechanical rules over individually scripted combinations.

## 7.6 Broadly Useful Utility and Buff Purchases

**Confirmed design constraint:** Broadly useful utility or buff talents must not become compulsory purchases for a build to work well. A focused build that forgoes them must remain competitive. This does not prohibit mechanically necessary prerequisites for specific synergies.

**Open — exploration requested:** Investigate broadly useful, inexpensive, single-purchase utility and buff abilities that can compete for talent points with higher-tier options in a focused build. Their opportunity cost should create a genuine choice, rather than a universal purchase that focused builds must add to function well. No specific ability, power level, cost exception, or higher-tier talent structure has been approved by this exploration note. The existing preferred one-point unlock model still applies.

The user cited Orzerk's passive in Palworld as an example motivating this concern. Its precise mechanic has not been established here; the reference does not authorize copying it or assert a particular balance finding about Palworld.

---

# 8. Talent Interface

The talent interface should prioritize clarity, discoverability, and efficient navigation. A searchable, filterable talent library is preferred over an enormous interconnected passive tree.

Potential features:

- Active and passive filters.
- Discipline filters.
- Damage type filters.
- Resource filters.
- Mechanical tag filters.
- Clear prerequisites.
- Learned and eligible talent indicators.
- Highlighting talents that interact with the current build.

Players should be able to understand what a talent does, why it is available, and how it interacts with existing abilities.

**Confirmed:** The tag system must make relevant synergies obvious enough to support informed active/passive choices. This includes players who choose active-heavy builds up to their talent-point budget; the 6–8 active balance baseline is not a restriction. Exact tag presentation and interaction explanations still require design.

**Documentation diagrams do not dictate the game's talent interface.** Network graphs may be used to explain talent interactions during development without requiring the player-facing interface to use a network graph.

---

# 9. Equipment and Character Statistics

Equipment contributes to character development alongside abilities and talents.

Potential effects include:

- Damage and defense.
- Dodge, parry, and block.
- Resource management.
- Ability effectiveness.
- Status effects.
- Mechanical synergies.

Equipment should support build diversity without replacing the talent system as the primary progression feature. The exact equipment slots, itemization model, and loot system remain undecided.

---

# 10. Enemies and Encounters

Combat encounters should provide meaningful opportunities to test different builds.

Priorities:

- Readable enemy behaviors.
- Telegraphs for dangerous attacks.
- Different offensive and defensive characteristics.
- Meaningful positioning.
- Opportunities for melee, ranged, magical, defensive, and hybrid builds.
- Mechanically distinct enemy types.

Prefer fewer meaningful enemy behaviors over large numbers of nearly identical enemies. Dungeon structure, enemy roster, bosses, and encounter progression remain undecided.

---

# 11. Platform, Presentation, and Controls

## 11.1 Engine

The game will be developed in Godot 4 using GDScript. Implementation should prioritize maintainability, understandable systems, and compatibility with target hardware.

## 11.2 Platform Priorities

### Primary: Steam Deck and Low-Spec PC

The game should be designed first for Steam Deck, modest desktop and laptop hardware, and controller-based gameplay.

Steam Deck's 1280 × 800 display is the primary handheld readability reference. Performance goals should favor stable, responsive gameplay.

**Open proposal, not an agreed Testing Baseline:** A 60 FPS target with a stable 30 FPS fallback remains subject to discussion and testing.

### Secondary: Keyboard and Mouse

Keyboard and mouse controls should provide complete gameplay functionality. They should not require a separate combat or progression implementation.

### Tertiary: Mobile

Mobile support is a lower priority. Design choices should avoid unnecessarily preventing future mobile compatibility, but mobile requirements must not compromise the primary controller-first experience.

Mobile browser deployment is not a requirement for the initial release.

## 11.3 Controller-First Design

Controller support must be considered throughout development.

Important requirements:

- Responsive movement.
- Practical aiming and targeting.
- Reliable ability activation.
- Access to every learned active ability.
- Navigable menus.
- Readable combat information.
- Clear input feedback.

Potential interface approaches include radial menus, shortcut layers, and contextual ability groups. The final approach remains to be designed and tested.

## 11.4 Visual Direction

The game should use a readable, performance-conscious dark fantasy presentation.

**Confirmed visual direction:** Low-poly 3D with pixel textures and an elevated camera. Valheim is the visual reference for low-poly forms and pixel textures; reproducing its lighting techniques is not a requirement. Lighting should be simplified or adapted for the target hardware. **Testing Baseline:** Use a fixed-orientation orthographic camera for now. Specific art treatment, camera framing, and follow behavior remain to be designed. See [Prototype 0.1](Prototype-0.1) for the conditional permission concerning early prototype presentation.

Priorities:

- Clear silhouettes.
- Distinguishable enemies.
- Readable attack telegraphs.
- Understandable status effects.
- Legible interface elements.
- Performance on modest hardware.

Visual complexity should remain appropriate for a relatively small game.

---

# 12. Technical Architecture Principles

## 12.1 Modularity

Systems should be modular wherever practical.

Prefer:

- Small components with clear responsibilities.
- Explicit dependencies.
- Reusable mechanics.
- Data-driven configuration.
- Separation of gameplay logic and presentation.
- Minimal unnecessary coupling.
- Readable naming conventions.
- Straightforward debugging.

Avoid:

- Giant scripts.
- Hidden dependencies.
- Excessive inheritance hierarchies.
- Unnecessary abstractions.
- Hardcoded values that could reasonably be exposed as editable data.
- Systems that require unrelated code changes for simple adjustments.

## 12.2 Artist-Friendly Development

The game's architecture should be understandable and modifiable by someone whose primary background is art rather than programming.

Where practical, use Godot resources, inspector properties, and reusable scenes to expose:

- Damage values.
- Cooldowns.
- Resource costs.
- Status effects.
- Ability behaviors.
- Enemy properties.
- Equipment modifiers.
- Combat tuning parameters.

The objective is to make meaningful gameplay adjustments possible without editing large amounts of code.

## 12.3 Implementation Explanations

During implementation, Codex must prioritize:

1. Functional gameplay mechanics.
2. The user's understanding and ability to maintain them.

These priorities are complementary.

After implementing a system, Codex should explain:

- What the system does in gameplay.
- How the system works.
- How its components interact.
- Where its files and resources are located.
- How to modify it in Godot.
- How to test it.
- Important code behavior and design decisions.
- Known limitations.

Code explanations should be detailed and educational, especially for non-obvious logic. Technical explanations must not replace functional testing.

## 12.4 Data-Driven Design

Abilities, talents, equipment, and enemy definitions should use structured data wherever practical. Shared tags, events, and mechanical properties should support reusable interactions.

This architecture should accommodate future expansion without requiring substantial rewrites.

## 12.5 Future Draft Mode Compatibility

The progression architecture should support interchangeable talent-selection methods. Free Mode uses direct selection; a future Draft Mode may use randomized offerings.

Both should operate on the same underlying character and gameplay systems. Do not implement Draft Mode before Free Mode 1.0 is finished.

---

# 13. Testing and Simulations

## 13.1 Simulation-Driven Validation

Use lightweight technical experiments and simulations when they help answer design or balance questions.

Potential applications:

- Damage calculations.
- Defensive probability testing.
- Resource sustainability.
- Ability interactions.
- Enemy encounter outcomes.
- Build comparisons.
- Progression pacing.
- Performance measurements.

## 13.2 Efficient Testing

Prefer deterministic, reusable tests.

Where appropriate:

- Use fixed random seeds.
- Run simulations in batches.
- Export compact summaries.
- Record important anomalies.
- Avoid unnecessarily verbose logs.
- Compare results against expected behavior.

Headless Godot tests or standalone scripts may be used when appropriate. Simulation tools should be reusable rather than repeatedly recreated. Testing should be proportionate to the decision being investigated.

## 13.3 Design Experiments

Small technical experiments are permitted during wiki design when they help resolve uncertainty. These experiments do not authorize premature implementation of production gameplay systems.

Experimental results should be documented and distinguished from confirmed design rules.

---

# 14. Visual Documentation

Clear visual explanations should be used throughout design and development whenever they improve understanding.

## 14.1 Network Graphs

Generate network graphs for applicable systems, including:

- Talent synergies.
- Combat interactions.
- Resource flows.
- Damage resolution.
- Progression dependencies.
- Equipment relationships.
- Enemy behaviors.
- System architecture.
- Development dependencies.

These graphs are development and documentation aids, not requirements for player-facing interfaces.

## 14.2 Graph Requirements

Diagrams should:

- Be large enough to read comfortably in chat.
- Use legible labels.
- Clearly distinguish node and connection types.
- Minimize overlapping connections.
- Organize related information into logical groups.
- Avoid unnecessary visual complexity.
- Split large systems into multiple diagrams when necessary.
- Be available in high resolution.
- Support zooming when practical.
- Be suitable for inclusion in GitHub Wiki pages.

Use SVG, Graphviz, generated images, or other suitable methods. Mermaid is optional. Accuracy, clarity, and readability take priority over visual decoration.

## 14.3 Wiki Integration

Useful diagrams should be added to relevant wiki pages with descriptive captions. Diagrams must be updated when their underlying systems change.

Where possible, preserve editable diagram source files to simplify future revisions.

---

# 15. Collaborative Design Workflow

## 15.1 Socratic Collaboration

Codex should act as a collaborative game design partner. The design process should use a Socratic approach.

Codex should:

- Ask focused questions that expose important design choices.
- Explain tradeoffs and consequences.
- Offer reasoned recommendations.
- Constructively challenge assumptions.
- Identify conflicts with established rules.
- Avoid reopening settled decisions without new evidence.
- Adapt discussion depth to the complexity of the current topic.

There is no fixed number of questions per response.

**The objective is to complete a coherent concept or wiki section, not meet a question quota.**

## 15.2 Research-Based Recommendations

Substantial recommendations should be informed by relevant research where available.

Useful sources include:

- Developer postmortems.
- Established game design practices.
- Player feedback.
- Community discussions.
- Comparable games.
- Official Godot documentation.

Codex should distinguish established evidence, community consensus, individual opinions, its own recommendations, and untested assumptions.

Research should be proportional to the decision and should not become unnecessary overhead.

## 15.3 Wiki-First Design

The GitHub Wiki is the authoritative source for game design. Before proposing changes, Codex should read the relevant existing pages.

The workflow is:

**Read → Discuss → Decide → Document → Verify**

Complete agreed sections should be documented automatically. Unresolved mechanics should remain in discussion until ready to document, except when explicitly recorded as open questions or testing baselines.

Long pages should be developed in manageable, coherent sections.

## 15.4 Decision States

Design information must be clearly classified.

| Status | Meaning |
|---|---|
| Confirmed | Explicitly agreed and authoritative |
| Testing Baseline | Provisional rule selected for experimentation |
| Open | Requires further discussion |
| Deferred | Intentionally outside current scope |

Recommendations must not silently become confirmed rules.

---

# 16. Wiki Organization and Maintenance

## 16.1 Home Page

The GitHub Wiki Home page serves as the central navigation hub. It should contain all available wiki page links, organized by system.

Parent system pages appear first, with related subpages indented beneath them. The Home page should be concise, navigable, and regularly maintained.

## 16.2 Living Structure

The wiki hierarchy is not permanent.

As the project evolves, Codex may recommend:

- New pages.
- New subpages.
- Page restructuring.
- Splitting long pages.
- Merging redundant pages.
- Renaming pages.
- Reorganizing system categories.

Changes must preserve existing design information and maintain valid navigation links. Every page should remain discoverable through Home.

## 16.3 Initial Organization Task

The first Codex task is to inspect the existing wiki and organize the Home page.

Requirements:

1. Discover all existing wiki pages.
2. Identify parent systems and related subpages.
3. Reorganize Home into a complete table of contents.
4. Include valid links to every existing page.
5. Indent subpages beneath their parent systems.
6. Preserve existing content and decisions.
7. Identify orphaned, duplicated, or poorly categorized pages.
8. Verify all navigation links.
9. Commit the completed organization.

Do not invent empty pages merely to fill the hierarchy. This initial organization establishes the starting structure, not a permanent restriction on future changes.

---

# 17. Development Lifecycle

Development proceeds through repeated three-phase milestones.

## 17.1 Milestone Sequence

The intended progression is:

**Prototype iterations → Alpha → Beta → Free Mode 1.0**

There is no predetermined number of prototype versions. Prototype versions may include 0.1, 0.2, 0.3, and additional versions as needed.

Each milestone follows the same three-phase process.

## 17.2 Phase 1 — Wiki Design

Before production implementation:

- Identify the milestone's required systems and features.
- Review relevant existing wiki pages.
- Collaboratively resolve design questions.
- Define mechanics and dependencies.
- Establish testing baselines where necessary.
- Define acceptance criteria.
- Document the completed milestone design.

Small technical experiments are permitted when needed to validate design decisions.

## 17.3 Phase 2 — Implementation

Implement the approved milestone using Godot.

Requirements:

- Work in manageable, testable chunks.
- Follow the documented unified talent-point model; keep the exact points-per-level rate configurable while provisional.
- Favor modular, editable systems.
- Maintain controller-first compatibility.
- Validate each implemented component.
- Explain how implemented systems work.
- Avoid silently changing established mechanics.

## 17.4 Phase 3 — Validation

Evaluate the milestone against its acceptance criteria.

Validation may include:

- Manual gameplay testing.
- Automated tests.
- Headless simulations.
- Performance profiling.
- Controller usability.
- Balance evaluation.
- System interaction testing.

Record findings and update the wiki when design revisions are necessary. Unresolved problems may require returning to Phase 1 before proceeding.

## 17.5 Prototype Iterations

Each prototype version should have a clearly defined purpose. Prototype iterations may focus on individual systems, integration, usability, or gameplay validation.

Do not advance to Alpha until the prototype foundation is sufficiently reliable.

## 17.6 Alpha

Alpha focuses on expanding the prototype into a functionally complete Free Mode experience. The exact Alpha scope and exit criteria will be established during milestone planning.

## 17.7 Beta

Beta focuses on stabilization, balancing, performance, usability, and polish. The exact Beta scope and exit criteria will be established during milestone planning.

## 17.8 Free Mode 1.0

Version 1.0 represents the completed Free Mode game.

Completion requires:

- All required Free Mode systems implemented.
- Required gameplay content complete.
- Core systems integrated.
- Major issues resolved.
- Acceptable balance.
- Acceptable performance on target hardware.
- Functional controller support.
- Appropriate testing and polish.
- Documentation reflecting the final implementation.

Only after Free Mode 1.0 is finished should Draft Mode development begin.

---

# 18. GitHub and Commit Discipline

## 18.1 Commit Review

Every commit should be reviewed for:

- Intended changes.
- Unintended changes.
- Affected dependencies.
- Consistency with established design.
- Broken references.
- Related documentation that requires updating.

## 18.2 Ten-Commit Wiki Audit

Every ten combined wiki and code commits, perform a comprehensive wiki consistency audit.

The audit should examine:

- Contradictory rules.
- Missing dependencies.
- Duplicate information.
- Terminology inconsistencies.
- Broken or missing links.
- Outdated diagrams.
- Undocumented implementation changes.
- Incomplete cross-references.
- Scope creep.
- Milestone readiness.

The commit counter must persist across Codex sessions. Audit findings should be documented and addressed before substantial new design work continues.

## 18.3 Session Continuity

Maintain a compact project status record containing:

- Current milestone and phase.
- Current wiki page or section.
- Completed work.
- Confirmed decisions.
- Outstanding questions.
- Known implementation issues.
- Next recommended task.
- Commit count since the last audit.

Codex should consult this record and relevant wiki pages before resuming work. Avoid unnecessary repeated repository scans, redundant research, and reopening completed discussions.

---

# 19. Development Priorities

The immediate priority is wiki organization and collaborative design. The first playable prototype should establish the essential classless RPG foundation.

Likely prototype systems include:

1. Movement and controller input.
2. Autoattack and universal dash.
3. Health, mana, and energy.
4. Basic damage and defense.
5. Leveling, shared talent points, and unified talent acquisition, with a configurable provisional award rate.
6. A representative set of active abilities.
7. Passive talents and mechanical interactions.
8. Controller-friendly ability access.
9. Basic enemies and encounters.
10. Testing, simulation, and debugging tools.

The agreed initial purpose and scope are recorded in [Prototype 0.1](Prototype-0.1). Detailed mechanics and acceptance criteria still require milestone design. Do not expand content substantially before the foundational systems are sufficiently reliable.

---

# 20. Open Design Questions

The following remain unresolved:

- Exact elevated-camera framing and follow behavior; fixed orientation and orthographic projection are the current testing baseline.
- Specific low-poly 3D art treatment, pixel-texture specifications, and rendering approach.
- Character level cap.
- **Final talent-point award rate and timing (provisional baseline: one point per level starting at level 2).**
- **Whether unspent talent points can be banked freely (provisional baseline: yes, subject to the first-active selection gate in Section 6.2).**
- Exact ability and talent counts.
- Damage and defensive formulas.
- Autoattack targeting.
- Controller ability-access interface.
- Equipment slots and itemization.
- Loot generation and rewards.
- Enemy and dungeon structure.
- Death and failure conditions.
- Character save system.
- Combat pause behavior.
- Respecialization restrictions.
- Detailed Prototype 0.1 mechanics and acceptance criteria; its purpose and initial scope are agreed. Later prototype milestone scopes remain open.
- Alpha and Beta acceptance criteria.
- Final Free Mode 1.0 content requirements.
- Future Draft Mode acquisition rules.

These should be resolved collaboratively, in the appropriate wiki sections, as development progresses.

---

# 21. Core Design Principles

1. **Build freedom first.** No arbitrary class restrictions.
2. **Active gameplay matters.** Players directly control their characters.
3. **No filler talents.** Every selection should be meaningful.
4. **Accessible depth.** Complexity comes from interactions rather than confusing interfaces.
5. **All learned abilities remain usable.** Controller access must support the entire toolkit.
6. **Experimentation is encouraged.** Free respecialization removes unnecessary penalties.
7. **Systems over exceptions.** Reusable mechanics create emergent synergies.
8. **Content over scale.** Prioritize meaningful character options over world size.
9. **Free Mode first.** Draft Mode begins after Free Mode 1.0 is finished.
10. **Steam Deck first.** Optimize gameplay and controls for handheld PC hardware.
11. **Modularity matters.** Systems should be understandable, editable, and testable.
12. **Documentation stays authoritative.** Implementation and wiki rules must remain aligned.
13. **Visualize complexity.** Use clear diagrams to explain interconnected systems.
14. **Design before implementation.** Each milestone follows wiki design, implementation, and validation.
15. **Small game, deep builds.** Keep production scope controlled without compromising the central experience.
16. **Distinguish baselines from decisions.** The current talent-point award rate is provisional and must remain easy to tune.

---

# 22. Project Summary

This project is a compact, single-player, classless action RPG inspired primarily by Project Ascension.

The game is developed in Godot 4 with Steam Deck and low-spec PC as the primary targets.

Players begin at level 1 with a basic weapon, autoattack, and universal dash. They quickly reach level 2, where their first talent point must purchase an eligible non-healing active ability. From level 3 onward, talent points may be spent on any eligible active ability or passive talent in a unified pool. **One talent point per level starting at level 2 is a provisional testing baseline, not a finalized progression rate.**

Combat is deliberate and manually controlled, combining action RPG positioning with MMORPG-inspired abilities, resources, cooldowns, and defensive statistics.

The classless talent system emphasizes meaningful choices, systemic synergies, minimal prerequisites, and experimentation without filler progression.

The game is developed through collaborative, wiki-first design followed by modular Godot implementation and validation. Prototype iterations continue as needed before Alpha, Beta, and the completed Free Mode 1.0 release.

Draft Mode is architecturally anticipated but deferred until Free Mode is finished.

**Defining objective:** Deliver the freedom and excitement of discovering unusual character builds in a smaller, accessible, controller-first action RPG that is enjoyable to play and practical for a solo artist-developer to maintain.
