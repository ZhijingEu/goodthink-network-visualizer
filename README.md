# How Crowds Get Smart: An Interactive Network Visualizer

**What if the same people could think and act differently simply by changing who connects with whom?**

An unofficial, beginner-friendly interactive sandbox inspired by Damon Centola’s book ***Goodthink: The New Science of Collective Intelligence*** (MIT Press, 2026). Explore why the network that helps a group solve one problem might be less useful for another.

**[Explore the sandbox](https://zhijingeu.github.io/goodthink-network-visualizer/)**

Built by **Z (Zhijing Eu)** — [zhijingeu.github.io](https://zhijingeu.github.io/). The core concepts are drawn from Centola’s work; this is an independent educational interpretation, not an official companion or validated reproduction of his research.

## Why I built this

I started reading *Goodthink* and got hooked on the intuition—and the underlying network science—behind how groups get smarter or stumble together. Centola’s argument challenges everyday assumptions like “just hire smarter people” or “just communicate more”: who gets heard, how behaviours acquire social legitimacy, and how independently ideas can develop all depend in part on how people connect.

Seeing the same people respond differently to different wiring makes these ideas tangible. Originally co-built with **Gemini (Gemini 3 Flash)**, with subsequent refinements assisted by ChatGPT, this sandbox is an invitation to explore the ideas before diving into the book or research. It is a starting point for human curiosity, critique and conversation—not a tool for prescribing how real communities should be organised.

## Explore in three steps

1. **Pick** one of four collective intelligence challenges.
2. **Rewire** the crowd by adjusting the structural preferences.
3. **Observe** how a signal or behaviour spreads. Tap a person, choose a spread mode, and compare the outcome with a previous run.

The same people and positions are preserved when rewiring. You can also change the crowd size (10–100 people) or shuffle to explore a fresh arrangement.

### Four illustrative network archetypes

| Challenge | Network shape | Why it may help |
|---|---|---|
| Choosing | Egalitarian mesh | More balanced influence can help preserve independent judgments. |
| Coordination | Centralized hub | A well-connected source can distribute a common signal quickly. |
| Cooperation | Tight clusters and overlapping bridges | Multiple sources of reinforcement can help behaviours cross between groups. |
| Creativity | Semi-isolated pockets | Partial separation can preserve diversity and independent exploration. |

These are illustrative starting points, not universally optimal topologies. The dynamic archetype label is heuristic; it is not a validated network classifier. Severely disconnected networks have a distinct amber fragmentation state; less severe disconnection is flagged with a warning.

### Three guided experiments

- **Does a hub spread news faster?** Compare starting a simple ripple from the highest-degree person and a less-connected person on the same network.
- **Why isn't hearing something enough?** Compare simple and complex spread using the same three starting people and the same graph.
- **Can a behaviour cross a narrow bridge?** Try complex spread with low versus high cross-group connectivity. Replay the same starting people and compare the final adoption counts and rounds.

Use **Keep result for comparison** once a run has settled. Results are temporary and disappear on refresh or page closure. Outcomes depend on the actual wiring and initial adopters; the experiments are not designed to guarantee a particular result.

## Spread modes

| Mode | Rule in this toy |
|---|---|
| Simple | At least one distinct connected adopter is sufficient. |
| Complex | At least two distinct connected adopters are required. |
| Two ideas | Each colour propagates independently using the chosen threshold; purple indicates exposure to both. |

Tap one person to seed a ripple, or select the three-nearby-people option to start with a larger seed. A single seed cannot initiate further adoption under the two-neighbour rule; this is intentional. When starting a new two-idea experiment in complex mode, each colour starts with three distinct people; replaying preserves the original seed sets. The model uses deterministic, synchronous, irreversible adoption; real-world contagion can involve heterogeneous thresholds, probabilities, forgetting and changing ties.

## Network controls and measurements

The first three sliders set **generator preferences**, not actual measured percentages. The fourth sets a target average degree. Changing one preference can affect multiple measured properties.

| Control | Meaning |
|---|---|
| Hub Dominance | Preference for ties to a focal hub rather than an even distribution of degrees. |
| Local Clustering Preference | Preference for nearby ties and triangles within groups. |
| Cross-group Connectivity | Budget for inter-group ties, with a preference for overlapping sources of reinforcement at higher settings. Zero prohibits cross-group ties. |
| Connections per Person | Target mean degree; the target may be infeasible at extreme settings or small crowd sizes. |

The live readout reports **measured degree centralization** (Freeman normalization), **mean local clustering coefficient** (averaged over nodes with degree at least two), **mean shortest path among reachable pairs** (via BFS), **average degree**, **cross-group edge share**, and **reachable-pair share**. Average degree is not graph density: the latter is the fraction of all possible edges present. Node sizes depict relative degree, not demonstrated influence.

## How the Code & Algorithms Work

Everything lives in a single `index.html` file using HTML5 Canvas, embedded CSS and vanilla JavaScript. There is no build step or external graph or simulation library (`networkx`, `d3`, etc. are not used). Google Fonts and the book cover use externally hosted resources.

### 1. Network Generation & Rewiring (`rebuildEdgesAndInfluence`)

- **People stay put (`generatePeople` & `position`):** People are anchored in four neighborhood pockets using normalized coordinates (`nx`, `ny`). Switching presets or adjusting wiring preferences changes who is connected to whom without moving the people themselves. This lets you isolate the effect of *wiring* versus *who is in the room*.
- **Target links and edge budgets:** Connections per Person sets a target average degree. For 30 people with an average of 4 connections each, the target is 60 undirected links, since each link counts for both endpoints. The algorithm allocates separate budgets for within-group and cross-group ties.
- **Wiring preferences:** Hub Dominance favors edges incident to a focal hub; Local Clustering Preference favors nearby ties and triangle closure; Cross-group Connectivity allocates inter-group edges and rewards overlapping exposure; Connections per Person sets the target edge budget. Zero cross-group connectivity prohibits inter-group ties, and the requested average degree may be infeasible at some settings.
- **How the four archetypes are generated:**
  - **Choosing (Egalitarian Mesh):** Favors a balanced distribution of connections, limiting individual hub dominance.
  - **Coordination (Centralized Hub):** Favors a focal person with many direct ties, creating potential shortcuts for distributing a common signal.
  - **Cooperation (Tight Clusters + Wide Bridges):** Favors local triangles and overlapping cross-group ties, enabling multiple distinct sources of reinforcement.
  - **Creativity (Semi-Isolated Pockets):** Favors within-group ties with fewer bridges. The default preset reserves connecting edges within and between groups to preserve network connectivity; custom settings can still produce isolated pockets.
- **Reproducible wiring:** Stable, seeded pseudorandom pair scores make it possible to reproduce the same network with the same crowd and settings. Shuffle People refreshes the arrangement and wiring seed.

These are generator preferences, not prescribed measured percentages. They interact, and individual measured metrics need not change monotonically with every slider. The generator is a heuristic educational model rather than a formal, empirically calibrated graph model.

### 2. Measuring the Network (`computeNetworkMetrics`)

The Live Group Readout derives actual properties from the generated adjacency sets rather than repeating the slider settings.

- **Degree Centralization — Concentration of direct ties:** Freeman's normalized degree centralization measures how unevenly direct connections are distributed relative to the most connected person. A star has maximal centralization; a graph in which every person has the same degree has zero degree centralization.
- **Clustering Coefficient — Neighborhood tightness:** Measures how often someone's neighbors are connected to each other. If all your friends know one another, your local coefficient is 1; if none know one another, it is 0 (for at least two neighbors). The displayed mean excludes people with fewer than two connections.
- **Average Shortest Path — Hops apart:** Measures the mean shortest number of links needed to reach another person, calculated only for reachable pairs.
- **Average Degree — Connections per person:** Measures the actual average number of direct connections. This is distinct from graph density, the fraction of all possible edges that exist.
- **Cross-group Ties:** Percentage of edges linking different neighborhoods. The arrangement of these ties matters as much as their number: cross-group edge share alone is not a formal measure of bridge width.
- **Reachable Pairs:** Proportion of all possible unordered pairs connected by any path. Separate islands can have short internal paths while remaining disconnected from one another.

Larger nodes represent greater relative degree, not measured social influence.

### 3. Dynamic Archetypes & Fragmentation (`detectArchetype`)

While you adjust sliders, throttled updates recalculate the network, metrics, color-coded banner and Field Guide. Increasing cross-group connectivity in a clustered network may change its illustrative classification from Creativity to Cooperation; increasing hub dominance may shift it toward Coordination.

For custom wiring, the classifier uses a combination of settings and measured graph properties. The selected preset is otherwise retained unless severe fragmentation takes precedence. When fewer than 45% of all possible pairs can reach one another, the amber **Fragmented / Disconnected Crowd** condition appears. Less severe disconnection still generates a warning.

These thresholds are educational heuristics, not scientifically established tipping points. Real networks do not necessarily switch abruptly between four discrete collective intelligence modes.

### 4. Contagion & Spread (`startSingle`, `startRun`, `nextAdopters`, `stepRipple`)

- **Starting a ripple:** Tap a person to activate them at round 0, or enable the three-nearby-people option to activate that person and the two nearest people in the normalized visual layout. These need not be direct network neighbors.
- **Synchronous adoption:** Approximately every 420 milliseconds, the simulation checks who meets the selected adoption rule. All newly adopting people become active together, and influence others only in subsequent rounds. A round is a model step, not a real-world time unit.
- **Simple Spread:** At least **one distinct connected adopter** is enough to activate a person, illustrating the diffusion of awareness or low-cost signals.
- **Complex Spread:** At least **two distinct connected adopters** are required, illustrating why some behaviors need social reinforcement. One initial adopter cannot trigger further spread under this rule; starting with multiple adopters enables exploration of reinforcement and overlapping bridges.
- **When the ripple settles:** The run stops when no additional person meets the adoption rule, whether everyone has adopted, the network is disconnected, or remaining people lack sufficient reinforcing contacts.

The two-neighbor threshold is deliberately simplified. Actual adoption may involve heterogeneous thresholds, uncertainty, changing beliefs and different types of reinforcement.

### 5. How BFS Relates to Hops & Spread

**Breadth-First Search (BFS)** is the graph-walking algorithm used to calculate shortest hop distances. Starting with one person, it explores all direct neighbors first (1 hop), then their neighbors (2 hops), and so on in outward layers.

This relates directly to the animated ripple:

- Under **Simple Spread**, a person adopts as soon as the signal reaches them. Their adoption round equals the shortest hop distance from the nearest initial adopter, for reachable people.
- Under **Complex Spread**, proximity alone is not sufficient. A person may be only one or two hops away from the starting group yet never adopt, because they lack two distinct connected adopters.

This illustrates a central insight from Centola's work: a network that transmits information quickly is not necessarily best for spreading behaviors requiring social reinforcement.

### 6. Two Ideas: Red + Blue → Purple (`startDual`, `stepRipple`)

The two-idea experiment introduces red and blue signals in different parts of the crowd. Each spreads independently using the selected adoption threshold. When a new dual-idea experiment starts in complex mode, each color begins with three distinct people; replay preserves the existing seeds even if the mode changes.

People who receive both signals turn purple. This visual metaphor illustrates overlapping exposure, not creative synthesis or idea quality. Under Simple Spread, both colors eventually reach everyone in a connected network.

### 7. Comparing Experiments

Once a ripple stops, select **Keep result for comparison**. Then change a wiring preference or adoption rule and run again. **Replay same starting people** preserves initial adopters for a more meaningful comparison.

The comparison records adoption counts and percentages, rounds, and selected context such as spread mode, cross-group edge share and seed information. One previous result is retained in JavaScript memory, not local storage or a database; it disappears when the page is refreshed or closed.

The purpose is controlled experimentation: change one factor, observe the outcome, and consider why it changed.

## Model scope and limitations

This is a **structural intuition aid**, not a comprehensive simulation of collective intelligence. It directly models diffusion and reinforcement, not whether a group chooses the correct answer, agrees on a mutually beneficial standard, develops trust, cooperates strategically or produces a creative breakthrough. Balanced degree does not establish equal social influence, and overlapping ties do not prove trust. No empirical calibration or predictive claim is made.

The network is static, undirected and unweighted during a run. Group membership and thresholds are simplified. The number of cross-group ties is not itself a formal measure of bridge width: the arrangement and number of distinct reinforcing sources matter. The illustrative generator favours overlap but cannot guarantee propagation under all settings.

Real collective intelligence also involves processes beyond this toy model:

- **Interdependent learning over time:** People continually revise beliefs, trade-offs and interpretations rather than merely switching between adopted and unadopted states.
- **Diversity of thought and non-averaging:** Distinct perspectives and sheltered pockets can explore different aspects of a problem before convergence; intelligence is not simply the averaging or transmission of existing ideas.
- **Long-term organizational and social adaptation:** Membership, relationships, norms and incentives evolve over time.

## References and inspiration

- Damon Centola, *Goodthink: The New Science of Collective Intelligence* (MIT Press, 2026) — [MIT Press Direct](https://direct.mit.edu/books/book/6226/GoodthinkThe-New-Science-of-Collective)
- Damon Centola and Michael Macy (2007), “Complex Contagions and the Weakness of Long Ties,” *American Journal of Sociology* — [DOI](https://doi.org/10.1086/521848)
- Damon Centola (2010), “The Spread of Behavior in an Online Social Network Experiment,” *Science* — [DOI](https://doi.org/10.1126/science.1185231)
- [Damon Centola — Annenberg School faculty profile](https://www.asc.upenn.edu/people/faculty/damon-centola-phd)
- [Penn Today: Damon Centola on Smarter Teams & Network Connections](https://penntoday.upenn.edu/news/damon-centola-secret-smarter-teams-how-you-connect-them)
- [Good Think: The Science of Smarter Teams (podcast interview)](https://youtu.be/u4Dl1raWCR8?si=dg7MgxpOiDfKxKpc)
- Visual inspiration: [Nicky Case — The Wisdom and/or Madness of Crowds](https://ncase.me/crowds/)