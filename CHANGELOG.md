# Changelog

All notable changes to **AudioVisualCombatRework (AVCR)** are documented here.
With progression starting from **RealisticDeathAnimations (RDA)** to **VisualCombatRework (VCR)** and finally **AudioVisualCombatRework (AVCR)**.
The data is based off local data and nexusmods stats page of the mod: https://www.nexusmods.com/stalker2heartofchornobyl/mods/1427?tab=stats
15 updates over 15 months, averaging 1 update a month with 7 content updates and 8 fixes/performance updates.

---

# Realistic Death Animations - 1.0.0 (June 25th 2025)

initial (test) release
- Better entry wound dreep for head
- Exit wound added for head
- Blood pools added for head and lower body
- blood mist adjusted for head
- sfx added
- slight animation changes
- impact vfx built into headshot added
- added gore vfx on lower body
- slight physics changes
- optimization
- adjusted dreep vfx for head
- adjusted large blood pool for lower body

---

# Realistic Death Animations - 1.0.1 (June 26th 2025)

- Slowed down most animations to be more realistic.
- Fine tuned some details in some animations to not be so "glitchy".
- Adjusted moment of ragdoll in few animations to compensate for adjustments in velocity and weight.
- Severely reduced mod size by removing redundant files.

---

# Realistic Death Animations - 1.1.0 (July 3th 2025)

- Reworked 3 animations (2 front, 1 right)
- Slowed down all animations a bit more
- Fine tuned other existing animations a bit more
- Added some more detail in nearly all animations
- Adjusted ragdoll blend
- Adjusted physical atributes

---

# Realistic Death Animations - 1.2.0 (July 21st 2025)

- Redo of ALL headshot animations
- NO animations being played now after headshot
- Implemented FULL ragdoll physics immediatly after death
- NPC now shut up when dying from headshot, no more "dies" or "ahh" or whatever
- Change of initial pose for ALL headshot animations to counter weird flying ragdoll
- Change of initial pose for ALL headshots to have more feel of impact before ragdoll commences
- Redo of 2 death animation initial poses for ragdoll
- Cleaner initial pose for varied ragdoll
- Redo of all speeds of animations so ragdoll doesnt propulse so fast
- Small rework of all other animations besides the 2 redos so ragdoll favors the right direction

---

# Realistic Death Animations - 1.2.1 (Sep 28th 2025)

- Fixed t-posing caused by shotgun and sniper rifle kills
- Slowed down play rate of some animations for smoother experience on higher framerate
- Redo of 2 front direction animations for more viseral and lights out feeling
- Cleanup of other animations used in mod
- Severely reduced file size by removing redundant files

---

# Realistic Death Animations - 1.2.2 (Oct 11th 2025)

- Parity update for stalker 2 version 1.7 and mod version 1.2 to not cause crashes
- Removed critical directions for this version due to issues, will possibly return in 2.0

---

# Realistic Death Animations - 1.2.2 (Nov 19th 2025)

- Fixed accidental no-recoil on weapons (removed excess folders not part of RDA that caused it)

---

# Transition of Realistic Death Animations into Visual Combat Rework

---

# Visual Combat Rework - 1.0.0 (Dec 4th 2025)

- Better entry wound dreep for head
- Exit wound added for head
- Blood pools added for head and lower body
- blood mist adjusted for head
- sfx added
- slight animation changes
- impact vfx built into headshot added
- slight physics changes
- optimization
- adjusted reflection of materials
- adjusted dreep vfx for head
- adjusted large blood pool for lower body
- added dreep trail and decals to head
- added exit wound splat

---

# Visual Combat Rework - 1.0.1 (Jan 21st 2026)

- Added bloodtrails module, generates a blood trail on critical hits that apply stains on surfaces for a fixed duration, each critical hit generates 1 (a crit is when they make a sound and move backwards or to side a little).
- Added Explosive based dismemberment (bloody explosives).
- Added droplet particles spawn to impacts to generate blood on surfaces nearby depending on direction of hit.
- Added Underneath body blood on hit for more visual feedback in combat.
- Added more rare sfx.
- Reduced chances of certain sfx to trigger.
- Added more minor vfx (lower body for instance).
- Added bloodpools (was also in 1.0.0A).
- Adjusted physics weight of human body.
- Enabled Ragdoll collision for human body.
- Adjusted logic behind bloodsplats (when, how big, etc).
- Adjusted material and texture of bloodsplats.
- Adjusted certain vfx for optimization.
- Made blood slighty darker.
- Added exit wound splats from brain material on nearby very close surfaces.
- And more minor changes for overal feel, feedback and visual gameplay loop.
- Added more weight to certain limbs.
- Reduced inertia on certain limbs.
- Bodies now are more fixed and less floaty on the ground and react less violently to small arms fire.
- Added 2 new start poses for ragdoll

---

# Visual Combat Rework - 1.0.2 (Jan 28th 2026)

- Fixed jitter of bodies after death
- optimization on distance and collision
- optimization on mesh of AI human

---

# Visual Combat Rework - 1.1.0 (Jan 31st 2026)

- Removed death animations and collections from 0- VCR By Shay & Cazanu
- Remaining files in 0- version are: physics, blueprints, cfg for silencing death sounds on headshot
- Animations are now handled on BloodFX side, animations might differ from 1- file

---

# Visual Combat Rework - 1.2.0 (Feb 3rd 2026)

- Optimized Realistic Death animations bleed stains
- Optimized Realistic Death Animations pools
- Optimized Bloody Explosives animations
- Optimized Bloody Explosives blood dreep vfx
- Optimized Bloody Explosives blood pool vfx
- Optimized Bloody Explosives meat meshes vfx
- Optimized Bloody Explosives blood splats vfx
- Optimized Impacts amount of droplets
- Optimized Impacts duration of droplets
- Optimized Impacts resolution of droplets
- Optimized Impacts culling logic for droplets
- Reduced Impacts visual amount of droplets
- Optimized bloodsplats texture resolution
- Optimized blood trails duration and spawn count

---

# Visual Combat Rework - 2.0.0 (Feb 27th 2026)

- Complete re-do of the physics based on materials worn
- SFX & VFX for added details and variety
- 1 new body parts with 8 directions, each direction having atleast 2 start poses/animations for ragdoll bringing total to 32 animations of which 18 are brand new/reworked for 2.0
Impacts Blood normal:
- Slight increase in mesh size
- slight decrease in blood particle spawns
- longer duration splatter from impacts
- removed close range splatter
- better quality splatter texture
  Impacts Blood High:
- longer duration impact splatter
- more blood particles spawned
- close range splatter
- 4k splatter texture
  Bloodtrails Normal:
- more variation in stain
- slightly longer duration for stain
  Bloodtrails High:
- even longer duration of stain
  Bloodsplats Normal:
- Update to 5.5 engine
- better quality bloodsplatter texture
  Bloodsplats High:
- guaranteed bloodsplatter spawn
- 50% more distance allowed for bloodsplatter spawn
- longer duration for bloodsplatter
- more max amount of bloodsplatter
  Explosive Dismemberment:
- longer duration for blood vfx
- more varied blood vfx
- longer meat particles duration
- slightly smaller meat particles
- limb bone mesh duration increased
- slight chance for blood dreeping out cut limb
- adjusted ragdoll timing of death animation
  Explosive Dismemberment High:
- even longer duration blood vfx
- even longer meat particles duration
- even longer limb bone mesh duration
- higher chance for blood dreeping out cut limb

# Transition of Visual Combat Rework into Audio Visual Combat Rework

---

# Audio Visual Combat Rework - 2.0.0 (Aug 20th 2026)
## Added a large amount of modular features with 2-3 performance settings.
Gun Effects Normal 1.0.0:
- Removed most of gsc effect
- added 5 micro-effects for complete experience (flash, initialSmoke, mainSmoke, postSmoke, lightInitial, lightPost, Sparks)
- Each micro-effect varying per weapon type and soon per weapon.
- actual light emitters supported by megalights
- npc muzzle flashes with almost identical logic as player with almost no performance impact
  Gun Effects High 1.0.0:
- Longer duration smoke
- more guaranteed spawnchance/minimum amount for micro-effects
- inceased npc muzzle flash effects
- the same light emitters supported by megalights for minimal performance impact
  Impacts Blood normal 2.0.0:
- Slight increase in mesh size
- slight decrease in blood particle spawns
- longer duration splatter from impacts
- removed close range splatter
- better quality splatter texture
  Impacts Blood High 2.0.0:
- longer duration impact splatter
- more blood particles spawned
- close range splatter
- 4k splatter texture
  Impacts Materials 1.0.0:
- enhanced all 29 different material impact vfx
- slight chance for ricochet of bullets vfx
- adjusted mesh size of vfx
- adjusted particle spawn amount of vfx
- increased most dust sizes of vfx
  Bloodsplats Normal 2.0.0:
- Update to 5.5 engine
- better quality bloodsplatter texture
  Bloodsplats High 2.0.0:
- guaranteed bloodsplatter spawn
- 50% more distance allowed for bloodsplatter spawn
- longer duration for bloodsplatter
- more max amount of bloodsplatter
  Bloodtrails Normal 2.0.0:
- more variation in stain
- slightly longer duration for stain
  Bloodtrails High 2.0.0:
- even longer duration of stain
  Explosive Dismemberment 2.0.0:
- longer duration for blood vfx
- more varied blood vfx
- longer meat particles duration
- slightly smaller meat particles
- limb bone mesh duration increased
- slight chance for blood dreeping out cut limb
- adjusted ragdoll timing of death animation
  Explosive Dismemberment High 2.0.0:
- even longer duration blood vfx
- even longer meat particles duration
- even longer limb bone mesh duration
- higher chance for blood dreeping out cut limb
  NPC Hit Reactions Normal 1.0.0:
- upper body bullet hit reactions caused by player and other npc
- direction based
  NPC Hit Reactions High 1.0.0:
- even stronger bullet hit reactions caused by player and other npc
  Rda 3.0.0:
- Added upper body (last unmodded bodypart)
- added around 16 new animations for upper body
- adjusted ragdoll transition timings
- adjusted playrate animation
- adjusted physics to account for new avcr modules
- adjusted sfx chance to trigger (reduced)
- better positioning of vfx blood spawns
- duration adjustments to vfx blood spawns depending on setting chosen
- amount adjustments to vfx blood spawns depending on setting chosen
- removed 2 lower body death animations and replaced with new ones
  Rda Low 3.0.0:
- removed all blood vfx such as bloodpools
- severely reduced blood timers of remaining blood effects
  RDA High 3.0.0:
- 4k blood textures
- even longer blood vfx duration
- even more blood vfx
  HIncapColParRag 1.0.0:
- incapacitation with 3 stages starting at 5% hp or below
- twitching after death
- chance for audio to trigger (enhanced with rda audio)
- wounded state remains functional
- dead body collision
- slight ragdoll physics
  HIncapColFulRag 1.0.0:
- incapacitation with 3 stages starting at 15% hp or below
- harder twitching after death
- bigger chance death audio
- no wounded state anymore
- dead body collision
- strong ragdoll physics
  HIncapColExRag 1.0.0:
- incapacitation with 3 stages starting at 50% hp or below
- even harder twitching after death
- much bigger chance death audio
- no wounded state anymore
- dead body collision
- very strong ragdoll physics
  Impacts audio 1.0.0:
- enhanced ricochet sound
- enhanced shell sounds
- enhanced impact sounds
  RDA audio 1.0.0:
- select assortiment of agonizing death sounds

---

# Audio Visual Combat Rework - 2.0.1 (Aug 21st 2026) 

- removed dead body collision temporarily as it was causing bugs with dlc01 anomaly

---

# Audio Visual Combat Rework - 3.0.0 Alpha 1 (Sep 1st 2026)
- Porting 2.0.0 modular files to combined mod with runtime controls.
- Added Bloodtrails as first ported module with several user controlled visuals like stain amounts, duration, velocity,...

---

# Audio Visual Combat Rework - 3.0.0 Alpha 2 (Sep 2nd 2026)
- Porting 2.0.0 modular files to combined mod with runtime controls.
- Added Dismemberment as second ported module with several user controlled visuals like stain size, disfigured limb mesh duration, meat part amounts,...

---

# Audio Visual Combat Rework - 3.0.0 Alpha 3 (Sep 4th 2026)
- Porting 2.0.0 modular files to combined mod with runtime controls.
- Added Impacts - Blood as third ported module with several user controlled visuals like impact mesh size, splatter spawn amount, duration, size,...

---

# Audio Visual Combat Rework - 3.0.0 Alpha 4 (Sep 7th 2026)
- Porting 2.0.0 modular files to combined mod with runtime controls.
- Added Realistic Death Animations as fourth ported module with several user controlled visuals like entry wound velocity, exit wound stain amount, audio,...
- minor feature for dismember: 100% guaranteed agonizing audio due to cut of limbs.

---

# Audio Visual Combat Rework - 3.0.0 Alpha 5 (Sep 11th 2026)
- Porting 2.0.0 modular files to combined mod with runtime controls.
- Added Incapacitation as fifth ported module with several user controlled visuals like twitch strength, velocity of ragdoll, collission,...

---

# Audio Visual Combat Rework - 3.0.0 Alpha 6 (Sep 13th 2026)
- added slow-mo cam option
- possible fixes for npc hit reactions
- other technical related changes/fixes

# Realised i need to rework Incapacitation module to support future features of the mod without making to big changes to mcm and installed versions from 3.0.0
## Reworked incapacitation and started laying groundwork for 4.0.0

---

# Audio Visual Combat Rework - 3.0.0 Beta 1 (Oct 14th 2026)
- Resuming from Alpha 4 with reworked logic and groundwork in place for future updates
- Almost all body animations reworked in preparation for future updates
- physics reworked in preparation for future updates

---

# Audio Visual Combat Rework - 3.0.0 Beta 2 (Oct 15th 2026)
- fixed bouncing body, replaced with another animation pose

---

# Audio Visual Combat Rework - 3.0.0 Beta 3 (Oct 16th 2026)
- Removed AI files

---

# Audio Visual Combat Rework - 3.0.0 Beta 4 (Oct 20th 2026)
- Small performance improvements
- latest bpatch method across all cfg files
- minimize other modders work needed to create compatibility files for avcr in future
- small physics adjustments for headshots

---

# Audio Visual Combat Rework - 3.0.0 Beta 5 (Oct 20th 2026)
- Removed slowmotion player death for now

---

# Audio Visual Combat Rework - 3.0.0 (Nov 20th 2026)
- Porting 2.0.0 modular files to combined mod with runtime controls.
- Added Bloodtrails as first ported module with several user controlled visuals like stain amounts, duration, velocity,...
- Added Dismemberment as second ported module with several user controlled visuals like stain size, disfigured limb mesh duration, meat part amounts,...
- Added Impacts - Blood as third ported module with several user controlled visuals like impact mesh size, splatter spawn amount, duration, size,...
- Added Realistic Death Animations as fourth ported module with several user controlled visuals like entry wound velocity, exit wound stain amount, audio,...
- minor feature for dismember: 100% guaranteed agonizing audio due to cut of limbs.
- technical changes related to the 4 modules
- Almost all body animations reworked in preparation for future updates
- physics reworked in preparation for future updates
- Small performance improvements
- latest bpatch method across all cfg files
- minimize other modders work needed to create compatibility files for avcr in future
- small physics adjustments for headshots

---

# Audio Visual Combat Rework - 3.0.1 (Nov 26th 2026)
- Fixed crashes with zulu and controllers/phantoms (removed npc dead body collision) see NOVOAVCR file for new features and more info
- Fixed headshot exit wound bloodsplatter having missing decals and portraying squares on occasion with RDA module (due to separation of main file, main file is no issue)

---

# Audio Visual Combat Rework - 4.0.0 Alpha 1 (Nov 26th 2026)
- Initial release (Dead body collision, NPC Hit reactions)