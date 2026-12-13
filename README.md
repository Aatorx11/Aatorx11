![Tianheng Zhao — Medical AI and software engineering, Sydney, Australia](cover.svg)

I’m **Tianheng Zhao**, a research student at the **University of Technology Sydney (UTS)**. I study how to evaluate AI-generated medical reports. I also build data pipelines, decision tools and real-time simulations in Python, JavaScript and C++.

[Software & data](#software--data) · [Research](#research) · [Games & optimisation](#games--optimisation) · [简体中文](https://github.com/Aatorx11/Aatorx11/blob/main/README.zh-CN.md)

## Software & data

### [Sydney apartment valuation](https://github.com/Aatorx11/microburbs-task5)

I worked on data cleaning, feature extraction and clustering design for a Microburbs Hackathon team. I also co-authored the [technical report](https://github.com/machiyuan03/history-aware-apartment-valuation-hackathon-2026#technical-report). [Team credits](https://github.com/machiyuan03/history-aware-apartment-valuation-hackathon-2026/blob/main/CONTRIBUTORS.md)

My JavaScript sample shows why a July sale published in September must stay out of an August valuation. The [integration test](https://github.com/Aatorx11/microburbs-task5/blob/main/policy.test.mjs) follows that sale from the input filter to the final estimate.

| Project | Stack | Design decision |
| --- | --- | --- |
| [Agent coordination](https://github.com/Aatorx11/agent-coordination) | Python, SQLite | Record the intended action before sending it. If the reply is lost, check the outcome before allowing another dispatch. |
| [Council review workflow](https://github.com/Aatorx11/council-workflow) | Python | Keep reviewer votes, the chair’s decision and approval of the minutes separate. Repeated approvals produce one record. |
| [Desktop launcher](https://github.com/Aatorx11/desktop-companion) | JavaScript, Electron | Capture the pointer during a drag, stop intercepting clicks as the button fades and keep drafts when the editor closes. |

## Research

### [Verifying edits to generated reports](https://github.com/Aatorx11/report-edit-validation)

Can an edit log explain every change in a rewritten report? I reconstruct the revised text from the original and reject ambiguous or overlapping edits. The [Python example](https://github.com/Aatorx11/report-edit-validation/blob/main/demo.py) uses a fictional inspection report. It catches unrecorded changes. Whether a recorded change is factually correct still requires review.

## Games & optimisation

| Project | Stack | What the code demonstrates |
| --- | --- | --- |
| [Loadout Lab](https://github.com/Aatorx11/loadout-optimizer) | Python, NumPy | Search constrained equipment combinations in batches. Check the Pareto frontier against exhaustive comparisons on 300 seeded inputs. |
| [Stillwater](https://github.com/Aatorx11/stillwater) | C++20 | Simulate a fishing session in fixed time steps and check that different frame schedules produce the same catches. |
| [Blade / Ascent](https://github.com/Aatorx11/blade-ascent) | C++20 | Use the same geometry for a warning and the collision check, including movement near walls and pillars. |
| [Jewellery simulator](https://github.com/Aatorx11/jewellery-simulator) | JavaScript | Account for processing costs, material loss and changes in value without charging twice for lost mass. |
| [Pairing engine](https://github.com/Aatorx11/pairing-engine) | JavaScript | Find compatible pairs in either direction using ordered rules and binary search. |
| [Interface sketchpad](https://github.com/Aatorx11/stillwater/tree/main/ui-sketch) | JavaScript | Keep the point under the cursor fixed during zoom and select the topmost shape across overlapping layers. |

<details>
<summary>Stillwater · Windows prototype</summary>

![Stillwater prototype showing the lakeside view and a live underwater panel](stillwater.webp)

The underwater panel reads the same simulation that determines the catch. The public C++ sample runs independently of Unreal Engine.

</details>

Each repository includes a focused code sample and instructions for running the tests. I use AI coding tools for implementation and testing.
