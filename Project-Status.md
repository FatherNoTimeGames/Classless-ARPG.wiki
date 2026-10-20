# Project Status

- **Milestone:** Prototype 0.1; purpose and initial scope agreed.
- **Phase:** Wiki Design / ordinary projectile defaults and modifier exploration.
- **Current page/section:** [Prototype 0.1](Prototype-0.1); ordinary shots stop on first enemy/blocking terrain hit; after target death in flight they keep their current heading without reacquisition. Homing uses shared steering at maximum as a Testing Baseline; a hit-assistance radius, chain targeting details, and piercing continuation details remain Open.
- **Completed:** Organized Home and originally preserved its design document verbatim as [Game Design Overview](Game-Design-Overview); subsequent agreed design updates are recorded in Git. Completed [Wiki Audit 001](Wiki-Audit-001) across every current page, diagram/source, and both project histories. The code repository remains empty.
- **Confirmed decisions:** Existing design remains authoritative, with agreed revisions recorded below. Level 1 starts with weapon, autoattack, and dash; level 2 first selection is an eligible non-healing active; level 3 onward uses a unified active/passive pool. Free respecialization and controller access to every learned active ability remain requirements. Draft Mode implementation is deferred until Free Mode 1.0 is complete.
- **New confirmed decisions:** Integrated arena loop to test classless build diversity on a controller; separate ability-access stress test; intended low-poly 3D presentation with pixel textures and an elevated camera. Early 2D is only conditionally permitted if transition is easy; no prototype implementation path is selected. Equipment progression, loot generation, and dungeon structure wait for later prototypes.
- **Testing Baseline:** One talent point per level from level 2; banking points subject to the first-active requirement; fixed-orientation orthographic camera; 6–8 talent-acquired actives in a typical synergy-focused build, excluding autoattack/dash; two unmodified face-button shortcuts plus four modified shortcuts (six total); directional aim priority: held aim permits strafing, movement restores attack facing when aim is released, and idle retains facing; gentle target assistance favors eligible enemies within ability range closest to the intended aim direction. These remain provisional. Typical count is not an acquisition or loadout cap; all learned actives remain accessible.
- **New confirmed casting rule:** Without an eligible target, otherwise usable directional attacks execute along aim and can miss; target-required abilities play their cast animation and spend resources but produce no ability effects. No-target casts consume normal cooldowns. Pre-cast assisted-target indication and distinct no-effect feedback are required; exact presentation and commitment timing remain Open.
- **Open:** [Existing design questions](Game-Design-Overview#20-open-design-questions), including detailed Prototype 0.1 mechanics and acceptance criteria. Purpose/scope approval does not authorize unspecified mechanics.
- **Blockers / implementation issues:** No game implementation exists in the selected code repository. Prototype design must be completed before production implementation.
- **Next task:** Resolve homing proximity-hit assistance while preserving interception/terrain, chaining target/traversal rules, and piercing hit-repeat/continuation rules. Then complete detailed validity, between-cast assistance, ground targeting, casting commitment timing, feedback presentation, bindings/overflow access, camera framing/follow, and milestone acceptance criteria. Normal costs and ordinary projectile defaults are agreed. Utility/buff purchases remain Open exploration; no specific ability approved. Implementation remains gated by incomplete milestone design.

## Organization findings

- Original inventory: one page, Home.md; no repository instructions or prior status/audit record were present in the checkouts.
- Current inventory: Home, Game Design Overview, Project Status, Prototype 0.1, Wiki Audit 001. All are reachable from Home.
- No duplicate pages or orphaned pages were found. Repeated summaries and rules inside the overview are preserved, including progression/talent cost reminders and Draft Mode restrictions.
- Navigation uses section links into the maintained overview; most systems are not separate pages yet. Split pages when useful, updating Home and cross-references together.
- Existing numbered section references remain valid because the overview was preserved intact. Historical external links to old Home section anchors may need to use Game-Design-Overview instead.

## Persistent audit counter

- **Combined commits through this update: 16** (sixteen wiki commits including this update; no code commits exist at inspection).
- **Last comprehensive audit:** [Wiki Audit 001](Wiki-Audit-001), covering combined commits 1–10 and all current wiki content.
- **Commits since last audit: 6.**
- **Next comprehensive audit:** Combined commit 20, after four further wiki/code commits. Count status-only and audit-only commits too.
- **Resume procedure:** Read this status, the latest audit, relevant wiki pages, and repository instructions. Compare both Git histories against the update identified by “Confirm ordinary projectile defaults and track modifier proposals” to count intervening commits. Review changes and affected documentation before committing.
