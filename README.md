![Tianheng Zhao — Medical AI and software engineering, Sydney, Australia](cover.svg)

I'm **Tianheng Zhao**, a research student at the **University of Technology Sydney (UTS)**. I study how to evaluate AI-generated medical reports. Outside research, I build desktop software, optimisation tools and games.

[Software & AI](#software--ai) · [Research](#research) · [Games & optimisation](#games--optimisation) · [简体中文](README.zh-CN.md)

## Software & AI

<img align="right" src="dragon.png" alt="The white and violet dragon companion writing in a notebook" width="112">

### Dragon Companion

`Electron` `JavaScript`

A hidden chat button can still block the window underneath it. I adapted an existing desktop companion so the button holds onto the pointer during a drag and stops catching clicks the moment it begins to fade.

<details>
<summary>How I tested the interaction</summary>

I checked that dragging the button didn't open a chat, that its position survived a layout change, and that reopening the chat preserved the draft. Chromium reproduced four failures before the change. Six checks passed afterwards, with some cursor input simulated.

This adaptation builds on the desktop and chat features of Sutera and Joenardo.

</details>

### Council

`Python` `AI agents`

Six AI reviewers examine a proposal from different angles. The human chair decides what to do. I separated that decision from approval of the written minutes so the chair can correct the record before it is saved.

<details>
<summary>What happens if the chair sends a proposal back?</summary>

The workflow archives the earlier round and starts another review. It checks the order of each step. If the same approval arrives twice, the second request returns without writing another copy.

</details>

### Sydney apartment valuation

`Microburbs Hackathon` `Team project`

A sale can take place before a valuation and only show up in the data years later. I worked on data cleaning, feature extraction and clustering design, and co-authored the team report.

<details>
<summary>How much history was visible at the time?</summary>

When the team delayed records until the later transaction that revealed them, the share of properties with no visible prior sale rose from **18.79% to 30.30%** in an earlier development cohort.

</details>

[Technical report](https://github.com/machiyuan03/history-aware-apartment-valuation-hackathon-2026#technical-report) · [Contributors](https://github.com/machiyuan03/history-aware-apartment-valuation-hackathon-2026/blob/main/CONTRIBUTORS.md)

## Research

### Medical report quality checks

`Python` `Data validation`

I study how to check what changes when a model rewrites a medical report. One useful test is to replay the proposed edits against the original text and check whether they reproduce the result.

<details>
<summary>Where automation stops</summary>

Consider the invented sentence “The finding is unchanged.” If two proposed edits both replace “unchanged”, applying them in a different order could change the result. The tool flags the overlap for review. Even a perfectly replayable edit can change the meaning, so this check alone cannot establish clinical accuracy.

</details>

## Games & optimisation

### Loadout Lab

`Python` `Multi-objective optimisation`

How much damage would you trade for extra health? My optimiser respects locked gear and shows the choices where improving one stat costs you another. One local run checked **3,958,752 combinations** and found **108 distinct trade-offs**.

<details>
<summary>Try a four-build example</summary>

Maximise both damage and health, with a minimum health of 100. These values are illustrative.

| Build | Damage | Health | Decision |
| --- | ---: | ---: | --- |
| A | 90 | 120 | Keep for health |
| B | 100 | 105 | Keep for damage |
| C | 85 | 110 | A beats C on both measures |
| D | 110 | 95 | Below the health minimum |

Raising the minimum to 110 leaves only A on the Pareto frontier. The large run compared equipment stats. Combat simulation was a separate experiment.

</details>

### Stillwater

`Unreal Engine` `C++`

Two empty casts can mean different things. A fish might never approach, or it might take the bait and escape. I tied the underwater view to the simulation so the player can see which happened.

<details>
<summary>See the Windows prototype and save test</summary>

![The lakeside fishing prototype with a live underwater view on the right](stillwater.webp)

A packaged-build test caught two fish, moved them into the aquarium and restarted the game. Both returned with matching IDs and weights.

</details>

---

I use AI coding tools to help implement and test my prototypes.
