# AgentEd — Agent-Native Level Engineering for Unreal Engine 1

**Raynor Eissens**, initiator and researcher, in collaboration with **OpenAI Codex**  
**Version 0.1** · Published **29 November 2026** · Technical breakthrough on **28 November 2026** · Follow-on observations through **29 November 2026**

## Abstract

AgentEd gave Codex programmatic control of original Unreal Engine 1 editor technology on Windows. A separate worker opened an existing Jazz Jackrabbit 3D level, added solid geometry, rebuilt derived data and saved a native level package. A fresh process reopened the package and a separate UCC process exported the saved geometry. Subsequent work produced native levels for Jazz Jackrabbit 3D and Tactical Ops 3.4, compared intended changes with serialized results and used in-client measurements to locate and correct defects. This report records the first breakthrough and the immediately following traversal and multiplayer experiments. It combines versioned technical evidence with first-person playtest reports from one researcher.

## 1. SpawnMap.ai and the route to native control

SpawnMap.ai explored reference-image-to-map workflows for Tactical Ops. The archived GraffitiFruit v3 revision of Suzhou Canal has compiled UNR, T3D and browser-inspection artifacts. Its provenance describes a bounded edit of an existing UNR, with gameplay geometry preserved. An August 2026 bot-only session linked 1,553 of 1,554 observed coordinate locations to semantic regions, recorded 1,492 movement samples and observed both teams eventually leaving spawn. The semantic flow graph represented observed movement. The session left the map and native navigation unchanged, and no map edits were made automatically from telemetry. The single short session supplies little evidence about balance or human experience. The static browser archive preserves the map presentation and historical telemetry. [E01]

A later native round-trip canary in Tactical Ops 3.4 used the GUI editor for import, BSP, light and path rebuild and save, followed by BatchExport, PackageDump and an eight-second server smoke check. Batch commandlet trials completed rebuilds and failed at save. Diagnostics implicated a transient viewport reference during serialization. The project also encountered package-internal references when reimporting an official map under a new name. Retrospective playtest records mention oversized and repetitive spaces, clipping, weak joins, skybox issues and bot navigation problems across earlier attempts. The cause of each older map problem remains open. [E02, H02–H03]

## 2. Editor discovery and first native writes

Comparing the original Jazz editor frontend and DLL exports identified an x86 bridge for initialization, command execution, property queries and shutdown. On 28 November an isolated worker used that bridge directly. The original editor executable, its Visual Basic frontend and simulated UI input were absent from the control path. The experiment ran on a Windows desktop. Fully windowless operation remains untested.

The worker reopened Relay Chamber, imported the polygons of a 128 × 96 × 64 Unreal-unit (UU) step into the builder brush, added the step as solid CSG, rebuilt BSP, lighting and paths, and saved a new UNR. Placed brushes increased from 2 to 3, BSP surfaces from 11 to 16 and BSP nodes from 14 to 24. Those counts survived clean reload. A separate Jazz UCC export confirmed the new brush and its eight vertices. The retained replay checked the source files by SHA-256. The earlier Relay Chamber human playtest used the source map. [E03, H01]

A second experiment changed the material on one top face and reduced StartLight brightness from 176 to 143. A separate UCC process exported the level and the new texture. After normalization of the local package name and two engine-generated fields, the authored diff contained exactly those two changes. Eleven actors, twelve authored faces and fourteen BSP nodes were retained. The typed request used a base SHA-256, stable authored IDs and expected old values. The Jazz adapter applied the edit through a T3D projection of the authored state, and the native editor rebuilt and saved the package. [E04, H01]

The Tactical Ops path used a separate x86 SDK-based C++ host and version-specific runtime profile. Its native pipeline bound texture references, rebuilt BSP and lighting, built paths and saved a package that separate UCC and client processes could open. Across both adapters, T3D served as an interchange representation. Independent readback means a separate process read the saved package outside the build session. The process used the target's native tooling, so it does not constitute an independently implemented parser or external replication. Unreal Tournament is a potential future compatibility target. [E04–E07]

## 3. Native levels, automated playtesting and correction

**The Aurora Observatory, Jazz Jackrabbit 3D (Jazz400).** The saved level reopened with 97 placed brushes, two zones, 610 BSP surfaces and 1,846 nodes. Separate UCC readback counted 732 authored faces and 28 light actors and exported ten texture objects from the atlas. A revision changed one face material, one light intensity and one actor position. The runtime harness passed 28 floor contacts and three capsule-clearance checks and confirmed that an ice wall obstructed a selected sightline. An early probe returned an incorrect floor normal on the east bridge. Lowering the platform top by 16 UU removed a coplanar contact with the tower floor, and the revised probe passed. The native client also confirmed movement, jumping, landing and a projectile. The researcher reported playing the observatory and responded positively to its hub-like space and night sky. Coverage of the full routes and objectives was unmeasured. [E05, H02]

**Operation Frostline, Tactical Ops 3.4.** A native build and separate UCC readback verified 248 authored actor IDs and 658 authored faces with materials and UVs. Engine readback recorded three zones, 520 BSP surfaces, 1,415 nodes, 484 lightmaps and 676 reachability specifications. A six-texture skybox used a SkyZone and Fake Backdrop surfaces. The agent revised lighting and texture projection after client inspection. With an eight-texel border and revised UVs, the seam lines disappeared in the sampled release views. Probes prompted corrections to three route anchors. The tested walk network connected twelve starts and 88 anchors bidirectionally. Both teams' bots moved and exchanged fire, with one bot remaining near its start during the sample. [E06]

The researcher reported working bots, no visible geometry glitches, a convincing mountain skybox and oversized, repetitive architecture. The fast pace was initially estimated at four times normal by feel. A controlled repeat measured 2.189 simulation seconds per wall-clock second with the old launcher, 1.099 with the stock client and 1.100 after the fix. A QA speed command had persisted to launcher configuration. Separating play and QA profiles restored the measured baseline. [E06, H02–H03]

These examples document agent-directed test and correction cycles. Each cycle ties a specific diagnosis to a revision and a measured result. Selected traces and scripted runs sample coverage, so they leave longer-duration play, balance and aesthetic judgment open.

## 4. Inside-Out Environmental Design

**The Keeper's Flat** tested a design sequence that starts with a resident's daily actions, places objects and furniture in functional groups, and builds rooms and openings around use and movement. The TO player capsule gave a scale reference of 78 UU standing height and 36 UU diameter. The scene groups a coat rack and boots at the entrance, a radio and radiator at the sitting area, and work and sleeping areas around their furniture.

The first trial found three clearance problems around a chair and two doorways. After route and threshold corrections, ten selected routes passed. A fresh native build reproduced the authored and UCC readback snapshots of 237 actors and 1,382 faces, repeated the route checks and produced five in-client views. The original UNR and UTX have fixed hashes. Snapshot agreement across rebuilds is the replay criterion because package bytes can vary. The researcher described the flat as a convincing lived-in space. This is a positive qualitative observation from one reviewer. A controlled comparison of design sequences and the transfer of the full approach to another game remain hypotheses. [E07, H03]

![The Keeper's Flat. Native Tactical Ops client capture of the sitting area.](evidence/figures/keepers-flat-living.png)

## 5. Dynamic traversal in Jazz400

A small moving-brush experiment established that Jazz could board a rotating support, remain based while being carried up or down, and detach using the stock jump. The ascending sample recorded 9.406 UU of carry and approximately 645 UU/s upward velocity on detachment. UCC readback preserved the authored mover configuration. This measured a near-horizontal boarding window. [E08]

On 28 November, a continuous native run on a Northwatch variant completed a turning bridge, a rail and a beacon jump from a roof departure. Separate direct jumps attempted with each support disabled missed at the tested inputs. In a later build, a rail-fed fixture swept four trigger positions and three jump-hold settings. At 0.045 seconds the two earlier triggers missed and the two later ones yielded edge grabs. At a 0.250-second hold, a trigger at Y=6,380 UU produced a direct landing. These are discrete samples conditioned on the scripted entry and the specific map build. They establish feasible sequences and adjacent failure samples. Human learnability, tolerance under free play and all possible shortcuts remain open. [E08]

![The Aurora Observatory. Native Jazz400 client capture of the courtyard.](evidence/figures/aurora-courtyard.png)

## 6. Follow-on gameplay and multiplayer

A native Jazz400 campaign experiment used two contact volumes in the new Solstice Station hub to travel to a byte-identical copy of Aurora and back. Each objective granted one persistent seal. A new process read both rewards, and repeating the tested objective left the save bytes unchanged. Northwatch later exercised an explicit world-portal choice, cancellation, distinct Aurora arrivals and return to the hub. The contact and persistence tests used controlled native processes. [E09, H04]

A 29 November loopback Battle Mode probe connected two native clients to a local server. It recorded two distinct spawn positions and green and red textures on the same Jazz model. The researcher separately reported playing Battle Mode. A local player-versus-bot duel fixture confirmed movement, damage in both directions, a score increment and bot respawn. A separate snow variant tested projectile interception by breakable cover, restored line of fire after it broke, bot cover selection and a detour on loss of cover. A native probe also measured a bounce from the market awning. Each result belongs to its own revision and test fixture. Internet hosting, co-op, sustained multiplayer stability and complete match coverage remain unverified. [E10, H05]

## 7. Evidence and reproducibility

The [evidence register](EVIDENCE.md) maps claims to observations, selected log lines, in-client captures, input samples and SHA-256 fingerprints. Fingerprints identify specific retained bytes. Public excerpts support inspection of reported outcomes. Full execution of the experiments requires the version-matched local game installations and private test implementation. The publication is a research record of selected experiments. External replication and quantitative conclusions about human experience remain open.

Raynor Eissens initiated the work, set research and design direction, and supplied the human playtest observations. OpenAI Codex collaborated on implementation, experimental execution, evidence analysis and documentation.



## Figure and rights

![Four native client views. Aurora courtyard, Aurora glacier, Frostline switchyard, and The Keeper's Flat sitting area.](evidence/figures/agented-four-environments.png)

The original report and supporting documentation are licensed under CC BY 4.0 to the extent Raynor Eissens holds the rights. In-client captures are included to document the experiments. Third-party game characters, interface elements, artwork and marks visible in the captures remain the property of their respective rights holders and are excluded from that license. This independent publication is not endorsed by the game or engine rights holders.
