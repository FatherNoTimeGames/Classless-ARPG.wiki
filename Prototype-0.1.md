# Prototype 0.1

## Purpose — Confirmed

Prove that classless build choices produce noticeably different, enjoyable combat on a controller.

Use a small, repeatable combat arena to exercise the integrated loop: fight, level up, choose a talent, experience its effect, then respecialize and compare builds.

## Scope — Confirmed

| Component | What the prototype should demonstrate |
|---|---|
| Movement, basic autoattack, universal dash | Responsive control and deliberate positioning |
| Health, mana, energy | Resource costs influence ability use |
| A small selection of active abilities and interacting passives | Different choices change how combat plays |
| Early leveling and unified talent selection | Existing level 2 and level 3 rules work |
| Free respecialization | Players can compare builds easily |
| A few contrasting enemy behaviors | Builds face meaningful combat situations |
| Controller access to every learned active ability | Learning more abilities never makes earlier ones inaccessible |

These goals do not yet define implementation-ready mechanics or complete acceptance criteria. Follow the existing [combat](Game-Design-Overview#4-combat-system), [resource](Game-Design-Overview#5-resource-system), [progression](Game-Design-Overview#6-character-progression), and [talent](Game-Design-Overview#7-classless-talent-system) rules. Do not infer approval of particular abilities, formulas, targeting rules, or control schemes from this scope.

## Ability-access stress test — Confirmed

Include a separate test scenario with many learned active abilities, beyond the small early-game toolkit, to evaluate controller access as the toolkit grows.

This is a usability test fixture, not a new progression rule or a requirement to produce a large final ability roster for Prototype 0.1. The test-toolkit size and controls have not been agreed.

## Presentation direction — Confirmed

The intended game presentation is low-poly 3D with pixel textures and an elevated camera. Valheim is the visual inspiration; its lighting techniques need not be reproduced, and lower-cost lighting is preferred for the target hardware. The current camera testing baseline is recorded below; it is provisional rather than a final release commitment. Preserve the existing requirements for readable combat, dark fantasy presentation, and performance on Steam Deck and low-spec PC.

The user conditionally permits an early 2D top-down prototype if transitioning to the intended 3D presentation would be easy. No 2D implementation path has been selected. The orthographic camera baseline does not settle every camera detail or independently select an early 2D implementation path.

## Camera — Testing Baseline

Use an elevated, fixed-orientation orthographic camera for now. This replaces the previously unresolved choice of camera orientation and projection for prototype testing, while remaining revisable after evaluation.

Camera angle, view size, and follow behavior have not been agreed. The directional-aiming baseline below is separate from the camera choice; neither establishes a stationary world-space camera or an enemy-selection mechanic.

## Active-ability count and synergies

**Confirmed:** Count talent-acquired active abilities separately from the basic starting autoattack and universal dash. Those two starting capabilities are excluded from the typical active-ability metric.

**Testing Baseline:** Balance around **6–8 talent-acquired active abilities** in a typical synergy-focused build, alongside meaningful passive investments. This replaces the earlier arbitrary fewer-than-10 expectation.

**Confirmed:** Players may learn as many active abilities as their eventual total talent-point cap/budget and normal eligibility rules allow. Ten has no special significance as a threshold. Every learned active remains accessible. The tag system must make relevant synergies understandable so that players can make informed choices between actives and passives.

No final character level cap or talent-point budget follows from this baseline. The larger-toolkit stress test remains required; normal shortcut capacity must not become an equipped-ability cap.

## Controller shortcuts — Testing Baseline

| Shortcut group | Talent-acquired ability shortcuts |
|---|---|
| Two dedicated face buttons without a modifier | 2 |
| Four face buttons with a modifier | 4 |
| Initial total | 6 |

Autoattack and dash are additional baseline capabilities with bindings still to be designed. Two unmodified plus four modified shortcuts provide six, rather than eight, immediate ability shortcuts. The balance range remains 6–8 actives; trigger use may expand access and lead to a balance revision later, but no trigger layout has been selected.

Specific button assignments, modifier behavior, detailed enemy-assistance rules, ground targeting, and access to learned abilities beyond these shortcuts remain unresolved. The six-shortcut direction does not authorize restricting learned abilities to six equipped slots. Complete these details and usability criteria before implementation.

## Directional aiming — Testing Baseline

Direction selection follows this priority:

1. **Aim input held:** Use the held aim direction, even while moving. Movement can therefore strafe without turning attacks toward travel.
2. **No aim input, movement active:** Use movement-facing attacks. Releasing aim while already moving restores movement-facing attacks; a new movement press is not required.
3. **Neither input active:** Retain the last facing direction. A stationary player can release aim and press a face-button ability without maintaining stick pressure.

Right-stick direction is the default manual aim input. **Confirmed:** Remapping must preserve independent, simultaneous movement and directional aim, including strafing. This behavior belongs to the input actions, not to a hardcoded physical stick/button combination. Exact bindings and deadzones remain to be designed.

Enemy-selection assistance uses the separate testing baseline below. Persistent target retention/stickiness, autoattack activation, dash direction, and ground-target placement are not settled by the directional-input baseline.

### Required behavior checks

These checks describe the agreed design; they have not been executed in a game implementation.

| Input situation | Expected attack direction |
|---|---|
| Move without manual aim | Movement direction |
| Hold aim in a different direction while moving | Held aim direction; movement can strafe |
| Release aim while still moving | Movement direction |
| Aim while stationary, then release aim without moving | Retained facing direction |
| Remap aim and movement to other supported bindings, then hold both | Same independent aim/movement priority and strafing behavior |

![Directional aiming priority and strafing](diagrams/directional-aiming.svg)

*Purple shows held manual aim; blue shows movement-facing fallback; grey shows retained facing when both inputs are inactive. Held aim has priority over movement, including after remapping. This diagram describes direction selection only, not hit detection or enemy selection. [Zoomable SVG](diagrams/directional-aiming.svg) · [Editable Graphviz source](diagrams/directional-aiming.dot).*

## Directional target assistance — Testing Baseline

Test gentle target assistance toward an **eligible enemy closest to the intended aim direction, within the ability's range**. Favor directional alignment rather than simply selecting whichever enemy is nearest to the character.

The intended direction comes from the existing directional-input priority: held manual aim, otherwise movement-facing aim, otherwise retained facing. This assistance is not tab targeting or an agreement to persistent enemy lock-on.

The baseline establishes selection intent, not guaranteed hits or a complete targeting algorithm. Assistance strength, angular limits, detailed eligibility/obstruction rules, tie-breaking, between-cast target retention/switching, and applicability to individual ability types remain Open. No numeric parameters have been agreed.

### Required behavior checks

These are future validation expectations, not executed gameplay tests:

- A candidate must be eligible for the ability and within its range.
- A nearer enemy should not be preferred solely for proximity over a better-aligned eligible candidate.
- Assistance uses the direction produced by the agreed aim/movement priority, including after remapping.

![Directional target-assistance baseline](diagrams/target-assistance.svg)

*Solid arrows show the agreed inputs and selection preference. The amber note identifies details still requiring design. No-target casting is documented separately below; persistent lock-on has not been selected. [Zoomable SVG](diagrams/target-assistance.svg) · [Editable Graphviz source](diagrams/target-assistance.dot).*

## Casting without an eligible target — Confirmed

When no eligible target is available to the ability and it is otherwise usable:

| Ability type | Behavior |
|---|---|
| Directional attack, such as a projectile or melee swing | Execute along the intended aim direction; the attack can miss. Lack of an assisted enemy does not prevent activation. |
| Ability requiring a specific target | Play the cast animation and spend the resource cost, but produce no ability effects. Lack of a target does not prevent the cast or refund the resource cost. |

This rule does not waive other casting requirements. It does not give every ability a resource cost or establish a new resource type; use that ability's defined cost.

**Confirmed:** No-target casts consume the ability's normal cooldown as well as its defined resource cost. The cast commits those normal costs regardless of whether it connects; lacking a target does not waive or refund them. This does not assign a cooldown to an ability that otherwise has none. Exact cost/cooldown commitment timing still requires design.

**Confirmed feedback requirements:** Clearly indicate the assisted target before casting, including whether an eligible assisted target is available. Give distinct feedback when a target-required cast produces no ability effects. This is presentation feedback, not a substitute gameplay effect or a refund. Exact markers, colors, text, sounds, and other presentation choices remain Open.

**Open:** Resource/cooldown commitment timing, detailed target-validity conditions, and exact feedback presentation. Target selection and pre-release validation follow the confirmed rule below.

### Required behavior checks

These describe agreed behavior for future validation; no gameplay implementation has been tested:

- Without an eligible assisted enemy, a directional attack still executes in the resolved aim direction and may miss.
- Without an eligible target, an otherwise usable target-required ability plays its cast animation, spends its defined resource cost, consumes its normal cooldown, and applies no ability effects.
- A no-target directional attack consumes its normal defined costs/cooldown even if it misses.
- The player can identify the assisted target, or its absence, before casting and distinguish a target-required cast with no effects from a successful application.

![Casting without an eligible target](diagrams/no-target-casting.svg)

*The branches distinguish a directional attack executing into empty space from a target-required cast producing no effects. Normal cooldown/resource costs and feedback requirements are confirmed; exact commitment timing and presentation remain Open. [Zoomable SVG](diagrams/no-target-casting.svg) · [Editable Graphviz source](diagrams/no-target-casting.dot).*

## Cast target retention and projectile interception — Confirmed

### Target-required cast-time abilities

Select the intended target when casting begins and retain that target for the cast. Revalidate the selected target before releasing the ability effects. If the selected target has become invalid, the cast finishes without ability effects and without refunding its normal resource or cooldown costs. Do not silently select a different enemy during the cast.

This is retention for one cast, not persistent enemy lock-on between casts. It does not override the separate rule allowing directional attacks to execute along aim without an assisted enemy. Detailed validity conditions and exact resource/cooldown commitment timing remain Open.

![Cast target retention and pre-release validation](diagrams/cast-target-retention.svg)

*The selected target is retained for the cast. Invalidity before release produces no effects and no refund; it does not silently redirect the cast to another enemy. [Zoomable SVG](diagrams/cast-target-retention.svg) · [Editable Graphviz source](diagrams/cast-target-retention.dot).*

### Projectile interception

After a projectile is released, another enemy entering its path can intercept it and receive its projectile hit. The original selected enemy is not a guaranteed hit recipient. An intervening enemy does not silently replace the selected target; interception is determined by projectile collision.

Selecting a target therefore does not authorize a projectile to ignore other enemies in its path.

**Confirmed shared projectile properties:** All projectiles have steering-strength and contact-radius properties. Ordinary projectile defaults use light steering/drift toward the selected enemy and a baseline contact radius; homing projectiles use the high end of both properties. Exact values and supported ranges remain Open. Contact radius governs forgiving hit contact; it is separate from target-acquisition range and area-damage radius.

**Confirmed default trajectory direction:** Use light steering/drift toward the selected enemy to reduce repeated misses against moving targets. Ordinary projectile use should not require the player to precisely lead the enemy. This refines the previously unresolved trajectory choice; the proposed strictly straight-flight default was not adopted.

The light correction preserves collision and interception. It does not guarantee that the original selected enemy is hit or authorize switching the selected target in flight. Untargeted directional projectiles can still execute along the intended aim without a selected enemy; this rule does not assign them a new enemy automatically.

**Confirmed ordinary-projectile defaults:**

- Stop at the first enemy or blocking terrain hit.
- If the selected enemy dies after launch, continue along the current heading without acquiring a new target.
- Piercing, chaining, and stronger homing must be explicit ability properties or modifiers, not hidden behavior of every ordinary projectile.

**Open:** Steering/contact-radius values and limits; projectile speed/lifetime; post-launch invalidity cases other than target death; and detailed modifier interactions. Piercing continuation and its one-hit-per-enemy rule are recorded below; piercing does not grant passage through blocking terrain.

![Projectile interception after release](diagrams/projectile-interception.svg)

*Default projectiles lightly drift toward their selected enemy, while collision still permits interception by another enemy. Ordinary shots stop on the first enemy/blocking terrain hit; if their target dies in flight, they continue along their current heading. Special-modifier behavior remains separate. [Zoomable SVG](diagrams/projectile-interception.svg) · [Editable Graphviz source](diagrams/projectile-interception.dot).*

### Required behavior checks

These are design expectations for future validation, not executed gameplay tests:

- Beginning a target-required cast selects its target; a newly better-aligned enemy does not silently replace it during that cast.
- If the selected target becomes invalid before release, the cast finishes with no ability effects and no normal resource/cooldown refund.
- An enemy entering a released projectile's path can intercept the hit even when a different enemy was originally selected.
- With a selected moving enemy, a default projectile lightly corrects its flight so ordinary use does not require precise player leading; assess the strength during gameplay testing.
- Light correction preserves collision with intervening enemies rather than guaranteeing arrival at the selected enemy.
- An ordinary projectile stops on its first enemy or blocking terrain hit.
- If the selected enemy dies after launch, the projectile continues along its current heading without acquiring a new target.
- A directional attack without an assisted target still executes along the intended direction; target-required cast validation does not suppress all untargeted projectiles.

## Projectile modifier exploration

Explicit ability properties/modifiers can alter ordinary defaults. The following mechanical directions are **Confirmed**; no specific talent acquisition, cost, or modifier-combination resolution order follows from them.

| Property/modifier | Confirmed behavior | Still Open |
|---|---|---|
| Shared projectile properties | Every projectile has steering strength and contact radius. Ordinary projectiles use baseline values. | Numeric values, supported ranges, and contact-resolution details. |
| Homing | Use the high end of both shared properties: steering strength and contact radius. This refines the earlier steering-only testing direction. | Exact high-end settings and tuning; no unconditional hit or obstacle bypass has been approved. |
| Piercing | Survive an enemy hit, apply its hit, and continue; hit each enemy at most once per projectile. The projectile may hit multiple different enemies. | Penetration limits/lifetime, repeat-hit identity across chained segments, and interaction order with homing/chaining. Blocking terrain remains blocking. |
| Projectile chaining | Chaining can be a modifier on a projectile and triggers on hit. Traveling projectile behavior retains the projectile rules. | Detailed hop validation/traversal, numeric bounce radius/hop limit, and interaction with piercing; selection follows the testing baseline below. |
| Target-required chaining | Support a target-required form such as chain lightning, using the shared specific-target spell rules. | Detailed hop validation, timing, obstruction/interception rules, numeric bounce radius/hop limit, and cost policy; selection follows the testing baseline below. |

### Chain target selection — Testing Baseline

For both projectile chaining and target-required chaining:

1. Search within a configurable bounce radius measured from the last enemy hit.
2. Choose the nearest eligible enemy not already hit by that chain.
3. End the chain if no eligible new enemy is available or its configured hop limit is reached.

The baseline visits new enemies rather than bouncing back to previous recipients (for example, A → B → A). Exact bounce radius, hop count, tie-breaking, detailed eligibility/validation, and shared hit-history rules for piercing/chaining combinations remain Open. This selection baseline does not add a resource cost or cooldown to each hop.

The per-projectile piercing rule means **one hit per enemy for each projectile**, not one enemy total. How a chain segment shares projectile identity or hit history is not yet decided.

The earlier optional idea of guaranteeing a homing hit is refined into higher steering/contact-radius settings. A separate unconditional guarantee is not approved. Shared contact radius does not by itself cause area damage or waive enemy interception and ordinary terrain blocking.

![Shared projectile properties, homing, piercing, and chaining](diagrams/projectile-properties.svg)

*Solid arrows describe confirmed shared properties and supported behavior forms; dashed lines identify unresolved tuning and composition dependencies. This is a design relationship diagram, not a final scene/script architecture. [Zoomable SVG](diagrams/projectile-properties.svg) · [Editable Graphviz source](diagrams/projectile-properties.dot).*

### Required behavior checks

These are future validation expectations, not executed gameplay tests:

- Ordinary and homing projectiles expose the same steering-strength and contact-radius properties, with homing using the high end of both.
- A piercing projectile can hit two different enemies, but cannot apply its projectile hit repeatedly to the same enemy merely by overlapping it over multiple updates.
- A projectile's chaining modifier triggers on hit; the traveling projectile form retains collision/interception behavior.
- The target-required chain-lightning form follows the agreed target-required casting rules, including costs/cooldown and no-effects feedback when cast without an eligible target.

## Utility and buff exploration

The user requested exploration of inexpensive, single-purchase utility and buff talents that are broadly useful and competitive with higher-tier focused choices, while remaining optional for effective builds. This is an **Open** exploration topic, not an approved prototype ability roster or talent-tier structure. Follow the [talent-system constraint and exploration note](Game-Design-Overview#76-broadly-useful-utility-and-buff-purchases).

## Deferred from this milestone

Equipment progression, loot generation, and dungeon structure are deferred to later prototypes. A starting weapon and repeatable arena encounters support this milestone's purpose. These systems remain part of later Free Mode design; this deferral does not remove them from release scope.

Draft Mode implementation remains deferred until Free Mode 1.0 is complete.

## Existing testing baselines

One talent point per level beginning at level 2, and banking points subject to the first-active requirement, retain their existing **Testing Baseline** status. Neither has been promoted to a confirmed progression rule.

## Design gate

The milestone remains in Wiki Design. Complete its mechanics, dependencies, and acceptance criteria collaboratively before production implementation. Approval of this purpose and scope does not close that design gate.

[Home](Home) · [Project Status](Project-Status) · [Development lifecycle](Game-Design-Overview#17-development-lifecycle)
