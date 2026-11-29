# Evidence register

Evidence IDs in the report refer to the records below. The source fingerprints and the fingerprints of the public files are in [manifest.json](evidence/manifest.json). A fingerprint for a retained package identifies the exact local artifact inspected during preparation. Independent readback was performed by a separate native process. Human observations come from one researcher and are qualitative.

## Technical evidence

| ID | Experiment | Public evidence |
| --- | --- | --- |
| E01 | SpawnMap.ai archive and August 2026 bot observer | [Runtime summary](evidence/records/spawnmap-runtime.json), [map provenance](evidence/records/spawnmap-provenance.json) and the archive map fingerprint |
| E02 | Earlier GUI-backed Tactical Ops round trip and commandlet save failures | [Round-trip excerpt](evidence/records/to-canary.txt) |
| E03 | Relay Chamber native brush addition, saved UNR and reload | [First editor transcript excerpt](evidence/records/relay-editor.txt) and [replay receipt](evidence/records/relay-replay.json) |
| E04 | Typed face material and light edit, with independent UCC readback | [Readback delta](evidence/records/relay-typed.diff) and [receipt](evidence/records/relay-typed.json) |
| E05 | Aurora Observatory construction, spatial QA and precise revision | [Native build/readback receipt](evidence/records/aurora-technical.json), [runtime probes](evidence/records/aurora-gameplay.json) and [courtyard](evidence/figures/aurora-courtyard.png) and [glacier](evidence/figures/aurora-glacier.png) client views |
| E06 | Frostline build, UCC export, client navigation and timing | [Native build](evidence/records/frostline-build.json), [UCC excerpt](evidence/records/frostline-ucc.txt), [client probes](evidence/records/frostline-client.json), [timing samples](evidence/records/frostline-timing.json) and [switchyard](evidence/figures/frostline-switchyard.png) |
| E07 | The Keeper's Flat trial, corrected reference and repeat build | [Trial routes](evidence/records/keepers-trial.json), [reference](evidence/records/keepers-reference.json), [replay](evidence/records/keepers-replay.json), [client probes](evidence/records/keepers-client.json) and [sitting area](evidence/figures/keepers-flat-living.png) |
| E08 | Rotating support, Northwatch bridge–rail–beacon route and discrete jump sweep | [Ascending rotor](evidence/records/rotor-ascending.json), [descending rotor](evidence/records/rotor-descending.json), [route receipt](evidence/records/northwatch-crown.json), [runtime excerpt](evidence/records/northwatch-crown.txt), [direct jump controls](evidence/records/northwatch-direct.txt) and [12 input samples](evidence/records/northwatch-window.json) |
| E09 | Solstice Station native round trips and persisted rewards | [Native build](evidence/records/solstice-build.json) and [travel and persistence receipt](evidence/records/solstice-travel.json) |
| E10 | Local two-client Jazz Battle Mode and distinct duel fixtures | [Connection and spawn excerpt](evidence/records/jazz-network.txt), [two-client receipt](evidence/records/jazz-network.json), [bot duel](evidence/records/jazz-duel.json) and [cover and bounce probes](evidence/records/jazz-snow.json) |

The JSON selections omit launch commands, machine-local paths and, where indicated, private configuration and implementation fingerprints. Text excerpts select labeled lines from original logs or source reports. Public excerpt hashes are separate from the hashes of the full originals. Figures are byte-for-byte copies of the selected native captures.

## Experience Hunter observations

| ID | Evidence type | Dated account and scope |
| --- | --- | --- |
| H01 | Runtime records | 28 November. Native Jazz mutation was recorded as a Codex progress report. A separate completed hunt recorded the exact typed edit and the unchanged geometry. E03 and E04 carry the technical evidence. |
| H02 | Researcher self-report | 28 November. Aurora was played and felt like a coherent hub. The researcher remarked on its sky and coins. Frostline was played and its skybox and bot behavior received positive feedback, with negative feedback about scale, repetition and speed. |
| H03 | Researcher self-report and linked technical checks | 28 November. The Keeper's Flat read as a believable home containing meaningful everyday details. The source record distinguishes those observations from the measured clearance, native replay and Frostline timing checks. |
| H04 | Recorded native experiments | 28 November. The Solstice Station hunt records contact-triggered travel, two unique rewards and persistence. The Northwatch hunt records mission choice, cancellation, distinct arrivals, return and post-restart readback. |
| H05 | Researcher self-report | Recorded 29 November. The researcher reported playing Jazz3D Battle Mode. The loopback connection, skins and distinct starting positions are separately supported by E10. |

The public register paraphrases the observations. Raw Experience Hunter records and their identifiers remain in the private provenance ledger. Human observations with no recorded package hash are attributed to the named scene or mode, rather than to a specific binary.



## Four-environment plate

The [four-environment plate](evidence/figures/agented-four-environments.png) arranges the four native client captures from this register into a labeled figure. Its SHA-256 and the four source SHA-256 values appear in the manifest.

The original report and supporting documentation are licensed under CC BY 4.0 to the extent Raynor Eissens holds the rights. In-client captures are included to document the experiments. Third-party game characters, interface elements, artwork and marks visible in the captures remain the property of their respective rights holders and are excluded from that license. This independent publication is not endorsed by the game or engine rights holders.
