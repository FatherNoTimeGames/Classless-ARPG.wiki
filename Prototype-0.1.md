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

Camera angle, view size, follow behavior, and aiming controls have not been agreed. Do not infer a stationary world-space camera, a specific controller mapping, or a targeting mechanic from fixed orientation.

## Typical active-ability count — Testing Baseline

A typical synergy-focused build should have fewer than 10 active abilities, with investment distributed between active abilities and passives and interactions made understandable through the tag system.

This is a provisional expectation for build design, not a maximum learned/equipped ability count. Every learned active remains accessible. The larger-toolkit stress test remains required, including builds beyond the typical count. No final character level cap or talent-point budget follows from this baseline; whether baseline starting capabilities count toward the metric still requires clarification.

## Deferred from this milestone

Equipment progression, loot generation, and dungeon structure are deferred to later prototypes. A starting weapon and repeatable arena encounters support this milestone's purpose. These systems remain part of later Free Mode design; this deferral does not remove them from release scope.

Draft Mode implementation remains deferred until Free Mode 1.0 is complete.

## Existing testing baselines

One talent point per level beginning at level 2, and banking points subject to the first-active requirement, retain their existing **Testing Baseline** status. Neither has been promoted to a confirmed progression rule.

## Design gate

The milestone remains in Wiki Design. Complete its mechanics, dependencies, and acceptance criteria collaboratively before production implementation. Approval of this purpose and scope does not close that design gate.

[Home](Home) · [Project Status](Project-Status) · [Development lifecycle](Game-Design-Overview#17-development-lifecycle)
