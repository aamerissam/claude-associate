# Learning methodology

D = Domain; L = Layer; S = Section; C = Concept. Stable ID: D01-L01-S01-C01.

- L01 — Map: understand what a capability is and why it exists.
- L02 — Operate: configure and execute it.
- L03 — Discriminate: choose among alternatives in scenarios.

Every concept includes academic and plain-language explanations, mental model, synthetic example, limitations, exam distinctions, official source references and an original 5–10 question quiz. Reveal answers after the learner attempts the quiz. Record misconceptions and retest as needed. Default mastery target: 80%, adjustable; not an official exam passing score.

Rationale: hierarchical organization supports retrieval, active recall reveals gaps, and transfer exercises test application. Simply: understand, practise, test, correct, repeat.

## Mandatory L01 opening: domain mind map

Every domain's `Layer 01 - Map.md` starts, immediately after its title, with a genuine inline Mermaid `mindmap` block. The root is the domain, first-level branches are sections, and leaves are concepts or planned topic groups. Use concise labels, stable section/concept identifiers when established, and explicit hierarchy markers (🟣 domain, 🔵 section, 🟢 concept/topic group) so color meaning survives theme differences. Use simple syntax for Obsidian compatibility; no additional plugin or separate canvas is required. Branch fill colors depend on the installed renderer and theme. Do not require unsupported depth-color settings.

Follow the mind map with only the important cross-branch relationships and distinctions, plus links to concept headings and the coverage matrix. Use a separate small flowchart only when a process or causal mechanism is clearer as a sequence. Maintain the map as the single canonical L01 overview; avoid duplicate diagrams and do not let map editing substitute for study.

At the start of a domain, preview the map briefly to establish scope. During learning, update it only when a meaningful relationship or missing concept is discovered. At the end, reconstruct the map from memory (without looking), compare with the original, and retest gaps. Revisit the map and practice questions after increasing intervals; adapt intervals to errors and exam date rather than following a rigid timetable.

Academic rationale: an advance organizer helps integrate new information into an existing schema; retrieval and reconstruction test whether that schema is actually available from memory. Karpicke and Blunt (2011), [retrieval practice and concept mapping](https://pubmed.ncbi.nlm.nih.gov/21252317/), found retrieval benefits for comprehension and inference in their experiments. A map is a navigation and recall aid, not proof of mastery. In simple terms: preview the big picture, learn the details, then close the notes and rebuild the picture yourself.

## Physical vault structure (mandatory)

Use one domain folder and exactly three primary Markdown layer files inside it: `Layer 01 - Map.md`, `Layer 02 - Operate.md`, `Layer 03 - Discriminate.md`. An optional `index.md` introduces the domain and links its layers. Do not create folders for layers, sections or concepts; do not create individual section or concept notes by default. Keep each section as a level-two heading and each concept as a level-three heading in its layer file. Use level-four headings for detailed concept blocks. Retain stable D/L/S/C identifiers; section-local concept numbering is allowed. Record concept status inline. Keep the mandatory Mermaid domain mind map first in Layer 01; use relationships, distinctions and cumulative validation without unnecessary duplicate files. This restores the original MS-102 convention.

Academic rationale: separate the logical knowledge hierarchy from the filesystem to reduce navigation overhead and context switching. Simply put: a deep knowledge structure does not require deep folders.

Canonical methodology: [Layer-Based Learning Approach](https://github.com/aamerissam/layer-based-learning).

## Canonical LBLA v1.1.0 and authoring standard

Use the [canonical Skill](https://github.com/aamerissam/layer-based-learning/blob/main/SKILL.md). Do not mistake an outline for a complete learning layer. Every domain index must provide a global vision, roadmap, relationships, source references and exit criteria. Every concept must have a conceptual explanation, matching practical exercise with verification, and a worked discrimination scenario or explicit nonapplicability reason. Distinguish CORE guide objectives, supporting explanations and version-sensitive reference details; source grounding and coverage audits are separate from learner mastery. Preserve the active position and existing validated notes. Record theory-only practice, gaps, corrections and retests. Use the public Academy and Help Center where partner lesson bodies are inaccessible, label independent material, and preserve the official outline and outstanding evidence gaps.

## Domain index functional model (mandatory for this vault)

Every domain `index.md` includes a global vision, a link to the canonical L01 mind map, a distinct `## Functional model` Mermaid flowchart, an academic explanation followed by plain language, one running synthetic example, roadmap, relationships or conceptual distinctions, and layer exit criteria. The functional model shows meaningful inputs, mechanisms, dependencies, decision gates, feedback loops and outputs as appropriate; it is not a second mind map or an invented internal implementation diagram. Use the D01 functional color convention: blue inputs (`#dbeafe`), teal mechanisms/decisions (`#ccfbf1`), purple outputs (`#f3e8ff`). Make source and scope limitations explicit. Preserve all existing domain content and identifiers; do not treat diagrams as evidence of mastery.

Academic rationale: hierarchical maps support schema organization, whereas functional diagrams expose dependencies and process relationships that support causal reasoning and transfer. Simply: the mind map tells you what you will learn; the functional model tells you how the parts work together.
