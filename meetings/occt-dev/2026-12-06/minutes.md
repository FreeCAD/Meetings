# OCCT Dev Meeting: 2026-12-06

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Pieter
- GeeBee
- Jackson Oursland
- Dmitrii/@dpasukhi
- Louis / @Lgt2x
- Flaviu
- ddd

## Topics

### Contributor License Agreement (CLA) and legal considerations

Louis discussed submitting a CLA for his contributions, clarifying that he contributes as an individual outside of his employment. Dmitrii explained the legal nuances regarding French employment law but confirmed that an electronic submission with personal details is sufficient. He provided a link to the discussion containing the form.

Links from the meeting chat:

- <https://github.com/Open-Cascade-SAS/OCCT/discussions/1645>

### OCCT test failures in the IR branch

Louis reported test failures when running the latest OCCT-IR version, linking to a FreeCAD issue. Dmitrii noted that the IR branch is being prepared for a merge into master soon and suggested waiting for the new master branch to re-run tests, as the failures might be resolved or easier to diagnose then. Pieter agreed to wait until the merge is complete before investigating further.

Links from the meeting chat:

- <https://github.com/FreeCAD/FreeCAD/issues/34850>

### Meshing algorithm performance improvement

Louis presented a pull request that improves meshing performance by shuffling points randomly instead of sorting them by UV coordinates during Delaunay insertion. He reported a 20% speed increase and lower memory usage, though triangle counts vary slightly. Dmitrii reviewed the PR, approved the approach, and noted he would adjust the caching mechanism to use the internal OCCT cache before merging.

Links from the meeting chat:

- <https://github.com/Open-Cascade-SAS/OCCT/pull/1862>

### Hidden Line Removal (HLR) performance issues

The group discussed performance bottlenecks in Hidden Line Removal, particularly with overlapping cylinders. Louis mentioned a workaround in the FreeCAD TechDraw workbench using polygons for speed at the cost of accuracy. Dmitrii explained that recent improvements have been made but that precise HLR remains computationally expensive for parallel or perpendicular geometries. He warned against modifying signal handling code on Linux as he is currently reworking it.

### Contributing to OCCT and learning resources

Flaviu asked about the best way to learn OCCT internals and contribute effectively. Dmitrii advised that there are no formal classes, suggesting learning by doing and using AI tools cautiously. He recommended starting with 'good candidate' issues on GitHub, though noted many are old. He identified 'Shape Healing' as a good area for learning topology adaptation, while noting that fillets and chamfers are the most common but also the most complex and historically difficult parts of the code. He offered to discuss specific tasks via GitHub or Discord.

### Fillets, chamfers, and thickness operations

GeeBee discussed testing a patch for converting a cylinder to a sphere using fillets and issues with the 'thickness' operation failing on very small faces. The group referenced a specific GitHub issue regarding these behaviors. Dmitrii explained that while a major refactoring of the fillet/chamfer logic was planned, the high volume of community contributions in this area has caused him to pause the reorganization to avoid merge conflicts. He confirmed that many recent contributions come from users of various CAD kernels, not just FreeCAD.

Links from the meeting chat:

- <https://github.com/Open-Cascade-SAS/OCCT/issues/1177#issuecomment-7386305150>
- <https://github.com/Open-Cascade-SAS/OCCT/issues/1177>

### Draft and Loft regression fixes

Dmitrii reported fixing a regression introduced in version 8.0.0 affecting draft and loft operations, which caused wavy geometry due to incorrect angle calculations. He noted this fix was not included in the 8.0.2 release but will be in the upcoming 8.0.1 (or next) release. Pieter and GeeBee referenced related crash reports and issue threads.

Links from the meeting chat:

- <https://github.com/FreeCAD/FreeCAD/issues/32777>
- <https://github.com/Open-Cascade-SAS/OCCT/issues/1691>
- <https://discord.com/channels/870877411049357352/1463955499052433645/1553135140622835753>

### Python binary redistribution and STEP PMI support

Dmitrii provided an update on the development of a redistributable Python binary wrapper for OCCT. This library aims to support multiple platforms and include features like extracting Product Manufacturing Information (PMI) from STEP files. He expects this to be ready around the time of the OCCT 8.1 release in January.

### FOSDEM and FreeCAD Day attendance

Dmitrii confirmed his plan to attend FOSDEM and the FreeCAD Day event. He has submitted a talk proposal and is awaiting approval. He intends to speak for about 30 minutes on upcoming OCCT developments.

Links from the meeting chat:

- <https://meet.jit.si/FreeCAD-devs-meeting>

## Decisions

None recorded.

## Action items

- **Louis / @Lgt2x:** Submit the signed CLA form electronically via the contact form.
- **Pieter:** Re-run OCCT tests on the new master branch after Dmitrii merges the IR branch (expected Monday or Tuesday).
- **Louis / @Lgt2x:** Mark the meshing PR as ready for review so Dmitrii can apply final patches and merge it.
- **GeeBee:** Re-test the fillet/thickness issue using the latest OCCT master or IR branch to verify results before submitting changes.
