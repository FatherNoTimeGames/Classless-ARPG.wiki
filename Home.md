<h1>Game Design Overview</h1>
<p><strong>Project:</strong> Untitled Classless Action RPG<br />
<strong>Genre:</strong> Single-player, classless action RPG<br />
<strong>Platform:</strong> Web browser (mobile, tablet, desktop)<br />
<strong>Primary Inspiration:</strong> Project Ascension (World of Warcraft)<br />
<strong>Development Priority:</strong> Free Mode, followed by Draft Mode<br />
<strong>Status:</strong> Early design</p>
<hr />
<h2>1. Game Vision</h2>
<p>Create a relatively small action RPG centered on the freedom to discover, assemble, and play unusual character builds.</p>
<p>The game's primary attraction is its classless progression system. Players can combine active abilities, passive talents, equipment, and combat mechanics without traditional class restrictions.</p>
<p>Unlike conventional class-based RPGs, character identity emerges from the player's choices rather than a predefined class.</p>
<p>The game should prioritize:</p>
<ul>
<li>Meaningful build diversity and experimentation.</li>
<li>Interesting mechanical interactions between abilities.</li>
<li>Active, satisfying combat that rewards understanding a build.</li>
<li>Accessible character progression without sacrificing depth.</li>
<li>High content variety relative to the game's overall scope.</li>
<li>Minimal filler, unnecessary complexity, and repetitive progression.</li>
</ul>
<p><strong>Core design philosophy:</strong> Every talent point should provide something meaningful, rather than merely serving as a prerequisite for something interesting.</p>
<p>The game is intended to be a complete, enjoyable single-player experience rather than a technical demonstration or a large-scale RPG.</p>
<h2>2. Core Gameplay Loop</h2>
<ol>
<li>Build or modify a character using the classless progression system.</li>
<li>Enter combat encounters and actively control the character.</li>
<li>Defeat enemies, gain experience, and collect rewards.</li>
<li>Level up and acquire new abilities or talents.</li>
<li>Experiment with new combinations and combat strategies.</li>
<li>Continue progressing, refining, or rebuilding the character.</li>
</ol>
<p>The emphasis is on discovering what different builds can do and experiencing those differences directly through gameplay.</p>
<p>The game should provide sufficient combat variety to meaningfully test offensive, defensive, hybrid, and unconventional builds.</p>
<h2>3. Game Modes</h2>
<h3>3.1 Free Mode</h3>
<p><strong>Primary development priority.</strong></p>
<p>Free Mode allows players to select freely from all eligible abilities and talents as they progress.</p>
<p>Features:</p>
<ul>
<li>No traditional character classes.</li>
<li>Full access to eligible talents across disciplines.</li>
<li>Character-level progression.</li>
<li>Free respecialization.</li>
<li>Persistent character progression.</li>
<li>Freedom to experiment with unusual combinations.</li>
</ul>
<p>Free Mode should be the foundation of the game.</p>
<h3>3.2 Draft Mode</h3>
<p><strong>Planned future mode. Not part of initial development.</strong></p>
<p>Draft Mode uses the same character-building and combat systems but changes how abilities and talents are acquired.</p>
<p>Instead of unrestricted selection, players choose from randomized offerings.</p>
<p>Design goals:</p>
<ul>
<li>Encourage experimentation with unfamiliar combinations.</li>
<li>Reward adaptation and creative buildcrafting.</li>
<li>Maintain the same combat mechanics and character rules as Free Mode.</li>
<li>Avoid duplicating ability, talent, equipment, or combat implementations.</li>
</ul>
<p><strong>Architecture requirement:</strong> Build the progression system so Free Mode and Draft Mode can use different selection methods without changing how acquired abilities function.</p>
<h2>4. Combat System</h2>
<h3>4.1 Combat Style</h3>
<p>Combat is real-time, deliberate, and manually controlled.</p>
<p>The intended feel combines the ability depth of traditional MMORPG combat with slower-paced action RPG movement and positioning.</p>
<p>Core characteristics:</p>
<ul>
<li>Top-down or isometric presentation.</li>
<li>Direct character movement.</li>
<li>Manual ability activation.</li>
<li>No tab targeting.</li>
<li>Directional, proximity-based, and ground-targeted abilities.</li>
<li>Cooldowns, cast times, and resource management.</li>
<li>Enemy attack telegraphs and meaningful positioning.</li>
<li>Relatively small encounters rather than massive enemy hordes.</li>
</ul>
<p>Combat should reward appropriate ability usage, positioning, timing, and knowledge of the character's build.</p>
<p>The game is not a survivors-like and does not use automatic ability rotations as its primary combat system.</p>
<h3>4.2 Starting Character</h3>
<p>At level 1, the character begins with:</p>
<ul>
<li>A basic starting weapon.</li>
<li>A basic autoattack.</li>
<li>A universal dash ability.</li>
</ul>
<p>The opening is intentionally simple, resembling the early progression of Grim Dawn.</p>
<p>Level 2 should require very little experience, introducing the classless progression system almost immediately.</p>
<h3>4.3 Dash</h3>
<p>Dash is a universal movement mechanic available from the beginning.</p>
<p>Properties:</p>
<ul>
<li>Short, rapid movement.</li>
<li>Invulnerability frames.</li>
<li>Independent cooldown.</li>
<li>No mana or energy cost.</li>
<li>Available to every build.</li>
</ul>
<p>Dash is separate from dodge, parry, and block.</p>
<p>Talents may eventually modify its behavior, but no character should need to invest in talents to obtain the basic dash.</p>
<h3>4.4 Dodge, Parry, and Block</h3>
<p>Dodge, parry, and block are statistical defensive mechanics inspired by World of Warcraft.</p>
<p>Their outcomes are determined through combat calculations rather than dedicated player-controlled dodge, parry, or block buttons.</p>
<ul>
<li><strong>Dodge:</strong> Chance to avoid an eligible incoming attack.</li>
<li><strong>Parry:</strong> Chance to deflect an eligible incoming attack.</li>
<li><strong>Block:</strong> Chance to mitigate damage from an eligible incoming attack.</li>
</ul>
<p>These mechanics are influenced by character stats, equipment, abilities, and passive talents.</p>
<p>Attack eligibility may vary by damage type and attack properties.</p>
<p>Dash invulnerability is resolved separately from these defensive statistics.</p>
<h3>4.5 Ability Access</h3>
<p>There is no fixed limit of four, six, or any other small number of usable active abilities.</p>
<p><strong>Every active ability the character learns must remain accessible during gameplay.</strong></p>
<p>Action bars are interface shortcuts, not restrictions on equipped abilities.</p>
<p>Potential interface features:</p>
<ul>
<li>Multiple customizable action bars.</li>
<li>Configurable keyboard shortcuts.</li>
<li>Mobile action-bar switching.</li>
<li>Complete spellbook access.</li>
<li>Optional pause-assisted ability selection on mobile.</li>
</ul>
<p>The interface must support characters with many active abilities without making combat unnecessarily cumbersome.</p>
<h2>5. Resource System</h2>
<p>The game initially uses exactly three character resources.</p>

Resource | Function
-- | --
Health | Survival, damage, healing, and possible health-cost mechanics
Mana | Regenerating resource used by appropriate abilities
Energy | Regenerating resource used by appropriate abilities


<p>Mana and energy are not restricted to particular character archetypes.</p>
<p>A character may use both resources simultaneously.</p>
<p>Abilities and talents may interact with resources through generation, consumption, conversion, restoration, or other mechanical effects.</p>
<p>Additional resource systems such as rage are outside the initial scope.</p>
<h3>5.1 Early Healing</h3>
<p>Level 2 ability selections must not include active healing abilities.</p>
<p>Instead, early survivability is supported by:</p>
<ul>
<li>Relatively generous baseline health regeneration.</li>
<li>Plentiful environmental healing sources.</li>
<li>Encounter balance that accommodates characters without healing abilities.</li>
</ul>
<p>Active healing abilities may become available through later progression.</p>
<p>The starting experience should not require a particular defensive or healing build.</p>
<h2>6. Character Progression</h2>
<h3>6.1 Level-Based Progression</h3>
<p>The game uses level-based ability and talent acquisition.</p>
<p>Each level-up grants progression points used to acquire eligible active abilities or passive talents.</p>
<p>Players select directly from the eligible talent pool rather than relying on random rewards in Free Mode.</p>
<h3>6.2 Level 2</h3>
<p>Level 2 is a special introductory level-up.</p>
<p>Rules:</p>
<ul>
<li>Requires very little experience to reach.</li>
<li>Every available selection is an active ability.</li>
<li>No active healing abilities are offered.</li>
<li>Choices may include melee attacks, projectiles, damage-over-time effects, summons, and other suitable abilities.</li>
<li>Choices must be balanced for early-game effectiveness.</li>
</ul>
<p>The first ability selection should immediately begin defining the character's playstyle.</p>
<p>Abilities with different damage delivery methods should have comparable early-game effectiveness, accounting for their mechanics.</p>
<p>For example, a damage-over-time ability, direct projectile, and summon should all be viable first selections.</p>
<h3>6.3 Level 3 and Beyond</h3>
<p>Starting at level 3, progression uses a unified talent pool.</p>
<p>Players may select from eligible:</p>
<ul>
<li>Active abilities.</li>
<li>Passive talents.</li>
<li>Ability modifiers.</li>
<li>Mechanical interactions and specializations.</li>
</ul>
<p>There is no required alternation between active and passive selections.</p>
<p>Players determine whether to broaden their toolkit or deepen existing synergies.</p>
<h3>6.4 Respecialization</h3>
<p>Free Mode supports free respecialization.</p>
<p>Players should be encouraged to test different builds without permanent penalties for experimentation.</p>
<p>Respecialization should preserve normal progression constraints and character level.</p>
<h2>7. Classless Talent System</h2>
<h3>7.1 Core Philosophy</h3>
<p>The talent system is the centerpiece of the game.</p>
<p>It must support substantial mechanical depth without relying on enormous interconnected trees or excessive numerical filler.</p>
<p>The system should be more approachable than Path of Exile's passive tree while retaining meaningful build diversity.</p>
<p><strong>No filler talents.</strong></p>
<p>Every talent should do at least one of the following:</p>
<ul>
<li>Grant a new active ability.</li>
<li>Introduce a new combat mechanic.</li>
<li>Change the behavior of an existing ability.</li>
<li>Enable a meaningful interaction between systems.</li>
<li>Substantially change a character's combat strategy.</li>
</ul>
<p>Generic bonuses such as small percentage increases to damage, health, or attributes should not occupy talent selections merely to fill progression space.</p>
<p>Basic statistical growth should primarily come from character levels and equipment.</p>
<h3>7.2 Talent Organization</h3>
<p>Talents are organized into understandable disciplines or categories rather than restrictive character classes.</p>
<p>Potential disciplines include:</p>
<ul>
<li>Martial combat.</li>
<li>Elemental magic.</li>
<li>Shadow and damage-over-time effects.</li>
<li>Holy and restorative magic.</li>
<li>Summoning.</li>
<li>Ranged and precision combat.</li>
</ul>
<p>These are organizational categories, not class restrictions.</p>
<p>Players may combine talents from any discipline.</p>
<h3>7.3 Prerequisites</h3>
<p>Use minimal, mechanically meaningful prerequisites.</p>
<p>For example:</p>
<ul>
<li>A talent that modifies summoned creatures may require a summon ability.</li>
<li>A talent that modifies Burning may require a reliable way to apply Burning.</li>
<li>A talent that changes blocking behavior may require an appropriate blocking mechanic.</li>
</ul>
<p>Avoid arbitrary requirements such as spending several points on unrelated numerical bonuses before accessing an interesting ability.</p>
<p>Favor shallow specialization paths and cross-discipline interactions over rigid talent trees.</p>
<h3>7.4 Talent Ranks</h3>
<p>The preferred model is one-point unlocks.</p>
<p>Most talents should grant their complete mechanical effect immediately.</p>
<p>Multiple ranks may be used selectively, but additional ranks should introduce meaningful behavioral changes rather than minor numerical improvements.</p>
<h3>7.5 Systemic Synergies</h3>
<p>Abilities and talents should interact through shared mechanical properties.</p>
<p>Examples of interaction categories:</p>
<ul>
<li>Damage types.</li>
<li>Melee and ranged attacks.</li>
<li>Projectiles.</li>
<li>Area effects.</li>
<li>Damage-over-time effects.</li>
<li>Critical hits.</li>
<li>Healing.</li>
<li>Shields.</li>
<li>Summons.</li>
<li>Resource generation and consumption.</li>
<li>Status effects.</li>
<li>Defensive outcomes.</li>
<li>Triggered effects.</li>
</ul>
<p>Example combinations:</p>
<ul>
<li>Melee attacks triggering magical effects.</li>
<li>Critical hits spreading damage-over-time effects.</li>
<li>Healing generating offensive effects.</li>
<li>Summons inheriting selected bonuses.</li>
<li>Frost interacting with physical attacks.</li>
<li>Damage-over-time effects triggering explosions.</li>
<li>Blocking enabling retaliatory damage.</li>
<li>Resource conversion supporting hybrid builds.</li>
</ul>
<p>The game should favor reusable interaction rules over individually scripted combinations.</p>
<h2>8. Talent Interface</h2>
<p>The talent interface should prioritize clarity, discoverability, and efficient navigation.</p>
<p>A searchable, filterable talent library is preferred over a sprawling passive tree.</p>
<p>Potential features:</p>
<ul>
<li>Filtering by active or passive type.</li>
<li>Filtering by discipline.</li>
<li>Filtering by damage type.</li>
<li>Filtering by resource.</li>
<li>Filtering by status effect or mechanical tag.</li>
<li>Clear prerequisite information.</li>
<li>Descriptions of mechanical effects.</li>
<li>Indicators for learned, eligible, and unavailable talents.</li>
<li>Highlighting talents that interact with abilities the character already knows.</li>
</ul>
<p>Players should be able to understand why a talent is available, what it does, and how it might interact with their current build.</p>
<p>The interface must remain practical on mobile devices.</p>
<h2>9. Equipment and Character Stats</h2>
<p>Equipment contributes to character development alongside abilities and talents.</p>
<p>Equipment may affect:</p>
<ul>
<li>Damage and defense.</li>
<li>Dodge, parry, and block.</li>
<li>Resource management.</li>
<li>Ability effectiveness.</li>
<li>Status effects.</li>
<li>Mechanical synergies.</li>
</ul>
<p>Equipment should support build diversity without replacing the talent system as the primary progression feature.</p>
<p>The exact equipment slots, itemization model, and loot system remain undecided.</p>
<h2>10. Enemies and Encounters</h2>
<p>Combat encounters should provide meaningful opportunities to test different builds.</p>
<p>Design priorities:</p>
<ul>
<li>Readable enemy behaviors.</li>
<li>Telegraphs for dangerous attacks.</li>
<li>Enemies with different offensive and defensive characteristics.</li>
<li>Encounters that reward positioning and appropriate ability selection.</li>
<li>Opportunities for melee, ranged, magical, defensive, and hybrid builds to succeed.</li>
</ul>
<p>Prefer a smaller number of mechanically distinct enemies over large numbers of nearly identical enemies.</p>
<p>The exact dungeon structure, enemy roster, boss design, and encounter progression remain undecided.</p>
<h2>11. Presentation and Controls</h2>
<h3>11.1 Platform</h3>
<p>The initial game is browser-based.</p>
<p>Target platforms:</p>
<ul>
<li>Android phones.</li>
<li>Android tablets.</li>
<li>Desktop browsers.</li>
</ul>
<p>The game should be lightweight and responsive.</p>
<p>A Progressive Web App may be considered to provide an installable, app-like experience.</p>
<h3>11.2 Controls</h3>
<p>Mobile:</p>
<ul>
<li>Touch-based movement.</li>
<li>Accessible ability controls.</li>
<li>Multiple action bars or equivalent organization.</li>
<li>Support for many learned abilities.</li>
</ul>
<p>Desktop:</p>
<ul>
<li>Keyboard movement.</li>
<li>Mouse aiming or targeting.</li>
<li>Configurable ability shortcuts.</li>
<li>Multiple visible action bars where practical.</li>
</ul>
<p>Controls must accommodate deliberate action combat without imposing artificial limits on character builds.</p>
<h3>11.3 Visual Direction</h3>
<p>A compact dark fantasy presentation is preferred.</p>
<p>The exact art style is not finalized.</p>
<p>Priorities include:</p>
<ul>
<li>Readable combat.</li>
<li>Clear ability effects.</li>
<li>Distinguishable enemies.</li>
<li>Understandable status effects.</li>
<li>Performance on mobile hardware.</li>
</ul>
<p>Visual complexity should remain appropriate for a relatively small game.</p>
<h2>12. Development Priorities</h2>
<p>Development should prioritize systems that support classless buildcrafting.</p>
<p>Suggested implementation order:</p>
<ol>
<li>Character movement, basic autoattack, dash, and defensive calculations.</li>
<li>Health, mana, and energy.</li>
<li>Leveling and talent acquisition.</li>
<li>A small pool of mechanically distinct active abilities.</li>
<li>Passive talents and shared interaction systems.</li>
<li>Talent library and free respecialization.</li>
<li>Enemy encounters and combat balancing.</li>
<li>Equipment and additional character progression.</li>
<li>Expanded talent and ability content.</li>
<li>Interface refinement, performance, and polish.</li>
<li>Draft Mode after Free Mode is established.</li>
</ol>
<p>The architecture should support future expansion without requiring substantial rewrites of existing abilities.</p>
<h2>13. Scope Management</h2>
<p>The game should remain relatively small in overall scope.</p>
<p>Prioritize:</p>
<ul>
<li>Ability variety.</li>
<li>Talent interactions.</li>
<li>Build experimentation.</li>
<li>Combat responsiveness.</li>
<li>Readable progression.</li>
<li>Replayability.</li>
</ul>
<p>Deprioritize:</p>
<ul>
<li>Large open worlds.</li>
<li>Extensive storytelling.</li>
<li>Complex quest systems.</li>
<li>Multiplayer and MMO features.</li>
<li>Large numbers of decorative environments.</li>
<li>Filler talents and repetitive progression systems.</li>
</ul>
<p>A small world with a deep character system is preferable to a large world with shallow character customization.</p>
<h2>14. Open Design Questions</h2>
<p>The following remain unresolved and should not be treated as finalized rules:</p>
<ul>
<li>Exact camera perspective and art style.</li>
<li>Character level cap and point distribution.</li>
<li>Exact number of talents and abilities.</li>
<li>Detailed damage and defensive formulas.</li>
<li>Autoattack targeting and weapon behavior.</li>
<li>Talent acquisition restrictions beyond basic prerequisites.</li>
<li>Equipment slots, item generation, and loot progression.</li>
<li>Encounter and dungeon structure.</li>
<li>Death penalties and failure conditions.</li>
<li>Character persistence and save slots.</li>
<li>Whether combat can be paused for ability selection.</li>
<li>Whether respecialization is permitted during combat.</li>
<li>Exact Draft Mode offering rules and progression.</li>
<li>Whether additional game modes will eventually be supported.</li>
</ul>
<p>These decisions should be resolved with the overall design philosophy in mind.</p>
<h2>15. Design Principles</h2>
<p>The following principles should guide future development:</p>
<ol>
<li><strong>Build freedom first.</strong> Avoid arbitrary class restrictions.</li>
<li><strong>Active gameplay matters.</strong> Players should directly experience their builds.</li>
<li><strong>No filler talents.</strong> Every selection should be meaningful.</li>
<li><strong>Accessible depth.</strong> Complexity should come from interactions, not confusing navigation.</li>
<li><strong>All learned abilities remain usable.</strong> Shortcuts must not become loadout restrictions.</li>
<li><strong>Experimentation should be encouraged.</strong> Avoid punishing respecialization.</li>
<li><strong>Systems over exceptions.</strong> Prefer reusable mechanics that naturally create synergies.</li>
<li><strong>Content over scale.</strong> Expand meaningful character options before expanding the world.</li>
<li><strong>Free Mode first.</strong> Preserve compatibility with future Draft Mode.</li>
<li><strong>Small game, deep builds.</strong> Keep production scope controlled without compromising the central experience.</li>
</ol>
<hr />
<h2>16. Project Summary</h2>
<p>The project is a compact, single-player, browser-based classless action RPG inspired by Project Ascension.</p>
<p>Players begin with a basic weapon, autoattack, and universal dash. They quickly reach level 2 and select their first active ability. Subsequent levels provide unrestricted choices among eligible active and passive talents.</p>
<p>Combat is deliberate and manually controlled, combining action RPG positioning with MMORPG-inspired abilities, resources, cooldowns, and defensive statistics.</p>
<p>The classless talent system emphasizes meaningful abilities, systemic synergies, minimal prerequisites, and freedom to experiment.</p>
<p>Free Mode provides unrestricted selection from eligible talents and free respecialization. Draft Mode will eventually introduce randomized acquisition using the same underlying character and combat systems.</p>
<p><strong>The project's defining objective is to deliver the freedom and excitement of discovering unusual character builds in a much smaller, more accessible action RPG.</strong></p>
