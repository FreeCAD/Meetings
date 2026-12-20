# OCCT Dev Meeting: 2026-12-20

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Pieter
- Dmitrii/@dpasukhi
- GeeBee

## Topics

### Copyright violations in OCCT ports to Rust

Dmitrii reported finding several projects porting OpenCascade (OCCT) to Rust without mentioning the original source or adhering to the license. He has contacted the maintainers, who agreed to archive the repositories. The discussion covered the use of AI to generate code that ignores licensing and the difficulty for inexperienced developers to recognize such violations.

Links from the meeting chat:

- <https://springcraft-ai.github.io/brep-conformance/>

### CAD kernel benchmarks

The group discussed various benchmarks comparing CAD kernels and applications. Dmitrii shared a benchmark showing OCCT performance, noting that some benchmarks are designed to highlight weaknesses in specific software like FreeCAD. GeeBee shared a benchmark comparing FreeCAD with other applications, noting differences in how features like thickness and fillets are handled. The participants agreed that many benchmarks use perfect geometry that does not reflect real-world usage.

Links from the meeting chat:

- <https://theironchef.github.io/cads-last-stand/>

### FreeCAD parallelism and deadlock fix

Pieter reported a deadlock issue discovered after fixing a version check that inadvertently enabled OCCT's parallel execution for Boolean operations. Previously, FreeCAD always ran these operations in single-threaded mode due to a missing version definition. Enabling parallelism revealed a locking issue in FreeCAD's progress range implementation. Fixing this is expected to significantly improve performance in future releases.

Links from the meeting chat:

- <https://github.com/FreeCAD/FreeCAD/issues/31457#issuecomment-7607591847>
- <https://github.com/FreeCAD/FreeCAD/pull/34290/changes#diff-3a5781b0e2692021b59e26e6c20953d6ef1fc42452084cc8624197b33c34e75b>
- <https://github.com/FreeCAD/FreeCAD/pull/34290/changes#diff-ecc3c869af9204f3fb279157e0d922fa6e68841b11a612b8636fb1cd5f9703e6>

### OCCT test suite results and regressions

Pieter discussed running FreeCAD tests against the OCCT main branch, noting some tests now pass while others show different results. Specific attention was given to a pocket feature test where the outcome differed, possibly due to changes in prism or draft direction logic in OCCT. Dmitrii explained the OCCT CI process, including how to view image comparison reports and performance metrics in the artifacts.

Links from the meeting chat:

- <https://github.com/FreeCAD/FreeCAD/issues/34850>
- <https://github.com/FreeCAD/FreeCAD/issues/34850#issuecomment-7888265972>
- <https://github.com/FreeCAD/FreeCAD/issues/34850#issuecomment-7889151111>

### Economics of AI and software development

The participants discussed the cost of AI subscriptions for individuals versus organizations and the profitability of major AI companies. They noted that while hardware manufacturers are profitable, many software and AI companies operate at a loss regarding training costs, relying on investment. The conversation touched on how low-cost access to AI enables rapid but potentially low-quality code generation.

Links from the meeting chat:

- <https://isaiprofitable.com/>

### Next meeting schedule

The group briefly discussed the next scheduled meeting on December 27th. Despite it being close to Christmas, they decided to keep the meeting on the calendar in case participants wish to join.

## Decisions

- The group decided to keep the next OCCT development meeting scheduled for December 27th, rather than cancelling it for the holidays.

## Action items

- **Pieter:** Investigate the regression in the pocket feature test to determine if it is caused by FreeCAD or OCCT, and create a test case if it is an OCCT issue.
