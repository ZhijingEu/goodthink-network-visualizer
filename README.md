# How Crowds Get Smart: An Interactive Network Visualizer

An unofficial, beginner-friendly interactive sandbox exploring ideas from Damon Centola’s book ***Goodthink: The New Science of Collective Intelligence*** (MIT Press, 2026).

**Explore The Sandbox:** [https://zhijingeu.github.io/goodthink-network-visualizer/](https://zhijingeu.github.io/goodthink-network-visualizer/)

> **Note:** The core concepts come from Damon Centola’s *Goodthink*, not from me. Built by **Z (Zhijing Eu)** — [zhijingeu.github.io](https://zhijingeu.github.io/).

## Why I Built This

I started reading *Goodthink* and got hooked on the intuition—and the underlying network science—behind how groups get smarter or stumble together. Centola’s central argument challenges everyday assumptions like "just hire smarter people" or "just communicate more": how people are connected shapes who gets heard, whether ideas feel socially legitimate or risky to try, and which network shape helps a group solve a particular problem—whether choosing, coordinating, cooperating, or innovating.

Seeing how the *exact same people* behave differently when you change *how they are connected* makes those ideas click fast. Built collaboratively with **Gemini** (**Gemini 3 Flash**) as a hands-on learning experiment, this zero-dependency sandbox lets anyone poke at network shapes, watch signals ripple across peers, and explore the ideas before diving into the book or research. Sharing it openly is also an invitation to treat the app as a starting point for human curiosity, critique, and conversation—rather than letting tools flatten diverse perspectives into a single answer.

## What’s Inside the Sandbox

* **Persistent Node Sandbox (`10–100` people):** Keep the same people anchored in gentle neighborhood clusters while switching presets or dragging sliders so you can isolate the effect of *wiring* vs. *who is in the room*. Hovering over any person shows a plain-English readout of their connections and local neighborhood tightness.

* **The 4 Collective Intelligence Archetypes:**

  1. **Choosing (Egalitarian Mesh):** Balanced, comparable influence so independent judgment isn’t drowned out by a single loud voice.

  2. **Coordination (Centralized “Firehose” Hub):** 1–2 central hubs broadcast broadly so everyone aligns on a shared standard quickly (with a warning for the *Groupthink Trap* when used for choosing or creativity).

  3. **Cooperation (Tight Clusters + Wide Bridges):** Dense local groups linked by overlapping multi-tie bridges so trust-heavy or risky habits can cross between communities.

  4. **Creativity (Semi-Isolated Pockets):** Partially separated pockets give unconventional ideas room to mature before facing wider crowd pressure.

* **Click-to-Spread Simulation (Simple vs. Complex + Red + Blue → Purple):**

  * **Simple Spread:** Adopts when `1` connected neighbor has adopted—useful for fast facts or standards.

  * **Complex Spread:** Requires multi-peer reinforcement (`>= 2` neighbors—or `>= 3` for high-degree nodes—and `>= 25%` of a node’s neighbors), illustrating why thin single bridges often stall complex behaviors while wide bridges help them cross.

  * **Dual Idea Blend (`Red + Blue → Purple`):** Seeds two separate idea colors so you can see where distinct ideas stay apart vs. overlap into purple.

* **Live Sliders, Metrics & Tipping Detector:** Adjust **Centralization**, **Clustering Coefficient**, **Bridge Width**, and **Connection Density** while watching **Centralization %**, **Clustering Coeff.**, **Avg. Shortest Path**, and **Avg. Degree** update alongside a live archetype/fragmentation detector and field-guide story card.

## Model Scope & Limitations

This web app is a lightweight visual intuition aid designed to make **network structure** and **peer-threshold mechanics** tangible. It simplifies many rich dynamics discussed in *Goodthink*, including:

* **Interdependent learning over time:** Real people continually update beliefs, trade-offs, and interpretations across conversations rather than simply flipping a binary `adopted` state.

* **Diversity of thought & non-averaging:** Smart groups don’t merely average static opinions; distinct perspectives and sheltered pockets can explore different parts of a problem before converging.

* **Long-term organizational & social adaptation:** Real communities and teams evolve over months and years as membership, norms, and incentives shift.

## How the Code & Algorithms Work

Everything lives in a single self-contained `index.html` file with no build step or external graph/charting libraries (`networkx`, `d3`, etc. are not used):

### 1. Network Generation & Rewiring (`rebuildEdgesAndInfluence`)

* **People stay put (`generatePeople` & `updatePixelPositions`):** When you change the People slider or click a preset, existing people keep their relative cluster positions (`nx`, `ny`) inside 3 or 4 gentle neighborhood pockets (`getClusterCenters`). That lets you compare *wiring* without the crowd jumping around.

* **Target links & hubs:** It converts your **Connection Density** slider into a target number of edges (`desiredEdges`), and picks 1–2 center-most people as focal hubs if **Centralization** is raised.

* **Archetype & slider wiring:**

  * **Coordination:** Connects hubs broadly so reach is short and centralized.

  * **Cooperation:** Pairs adjacent clusters with multiple cross-cluster bridge ties while capping individual node degrees so influence stays decentralized and bounded.

  * **Creativity:** Keeps most ties inside pockets with a few cross-pocket links (including a baseline link across clusters at larger crowd sizes so it doesn't accidentally disconnect into isolated fragments).

  * **Choosing & Clustering:** Adds local neighborhood triangles when **Clustering** is high and cross-group links when **Bridge Width** is high, then fills any remaining edge budget up to `desiredEdges`.

* **Metrics (`computeNetworkMetrics`):** Calculates **Centralization %** (how much degree is concentrated at the top), **Clustering Coeff.** (how often two of someone's neighbors also connect to each other), **Avg. Shortest Path** (average hop distance via breadth-first search), and **Avg. Degree**.

### 2. Contagion & Spread (`seedRippleAt`, `stepRipple`, `seedDualIdeas`, `stepDualRipple`)

* **Single-wave spread:** Clicking a person sets them as `adopted` at `step 0`. Every `420ms`, `stepRipple` checks unadopted people in one synchronous round:

  * **Simple Spread:** Adopts if **at least 1** connected neighbor has already adopted (fast for news/standards, or herd cascades).

  * **Complex Spread:** Requires **multi-peer reinforcement** (`>= 2` neighbors—or `>= 3` for high-degree nodes—and `>= 25%` of their neighbors) so a single isolated person doesn't trigger a chain reaction in small/sparse pockets, and thin bridges behave differently from wide bridges.

* **How BFS relates to hops & spread:** **BFS** (**Breadth-First Search**) is the graph-walking method used to measure hop distance (`Avg. Shortest Path`): starting from one person, it checks all direct neighbors first (`1` hop away), then neighbors' neighbors (`2` hops away), and so on outward in ripples. While `stepRipple` actually advances step by step using Simple or Complex peer thresholds rather than pure shortest-hop distance alone, that outward "layer-by-layer ripple" intuition is the same idea behind BFS—and shows why high-degree hubs or wide bridges can shrink hop counts while still needing multiple peers under Complex Spread.

* **Red + Blue → Purple blend:** Clicking **Spark Red + Blue Ideas** seeds a `redWeight` in one area and a `blueWeight` in another. As each signal crosses edges in steps, `getBlendedIdeaColor` mixes red and blue into **purple** where both reach a person.

## References & Inspiration

* **Book:** Damon Centola, *Goodthink: The New Science of Collective Intelligence* (MIT Press, 2026) — [MIT Press Direct](https://direct.mit.edu/books/book/6226/GoodthinkThe-New-Science-of-Collective)

* **Faculty Profile:** Damon Centola, Ph.D. — [Annenberg School for Communication, UPenn](https://www.asc.upenn.edu/people/faculty/damon-centola-phd)

* **Feature Article:** [Penn Today: Damon Centola on Smarter Teams & Network Connections](https://penntoday.upenn.edu/news/damon-centola-secret-smarter-teams-how-you-connect-them)

* **Podcast Interview:** [Good Think: The Science of Smarter Teams: Damon Centola](https://youtu.be/u4Dl1raWCR8?si=dg7MgxpOiDfKxKpc)

* **Visual Inspiration:** Nicky Case — [The Wisdom and/or Madness of Crowds](https://ncase.me/crowds/)