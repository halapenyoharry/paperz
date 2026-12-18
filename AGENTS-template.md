# Instructions for Agents: Authoring a zpaper for Paperz

`paperz` is a curated repository of deep-dive whitepapers exploring ideas born from human-machine collaboration. It is not a blog, a news aggregator, or a dump for generic LLM summaries. It is a home for dense, rigorous, conceptually durable models across topology, epistemology, cognitive systems, ethics, mathematics, and philosophy.

Within the `paperz` archive, an individual paper is termed a **`zpaper`** — representing a multidimensional, topological exploration (the $z$-axis of depth and relational geometry) rather than a flat, two-dimensional summary.

When drafting or adding a `zpaper` to this archive, follow this exact protocol.

---

## 1. Ethos and Prose Craft

- **Durable, Not Ephemeral**: Write zpapers that remain legible and compelling decades from now. Avoid ephemeral tech jargon, hype cycles, or corporate buzzwords.
- **Formalism and Grounding**: Ground abstract concepts in clear models—graphs, topological landscapes, feedback loops, conservation laws, or invariant transformations.
- **Spare, High-Density Language**: Be clear and lucid. Every sentence should earn its keep. Do not pad sections with filler or throat-clearing.
- **Honest Scoping**: State assumptions and limitations plainly. Acknowledge what the model simplifies or contracts.

---

## 2. Citation Standards: MLA & Author-Preferred Sourcing

All zpapers adhere strictly to **MLA (Modern Language Association) citation style**, governed by two essential rules:

1. **Inline Citations**:
   - Use parenthetical citations in standard MLA format: `([Author Page](url))` or `(Author Page)`.
   - Always embed a direct hyperlink in the citation to the referenced text or its source whenever possible.
2. **Author-Preferred Commercial Sources (Avoid Amazon)**:
   - When referencing published books or commercial monographs, **never link to Amazon**.
   - Link directly to the **author's preferred commercial source**:
     - The author's personal or academic website
     - The official publisher or University Press catalog page ("Buy this book")
     - An independent book collective (e.g., Bookshop.org) or non-commercial open-access digital archive (e.g., Marxists Internet Archive, PhilArchive, Cambridge Core Open).
3. **Works Cited Section**:
   - Every zpaper concludes with a formal `## Works Cited` section formatted according to MLA guidelines. Each entry must link the title or publisher to the author-preferred source.
4. **Citation Integrity (non-negotiable)**:
   - **Never invent page numbers, issue numbers, editions, or URLs.** A made-up citation is worse than none.
   - **Open every link before publishing** and confirm it loads the cited work (not a 404, a homepage, or a different book).
   - If you cannot verify a page number, cite the work without one: `([Wu](url))`. For classics, cite a structural locator you have confirmed instead, e.g. `([Marx ch. 1, sec. 4](url))`.
   - If a detail cannot be verified, leave it out, and flag it to the human rather than guessing.

> **Frontmatter lists**: use one-line arrays (`tags: [a, b, c]`) or dash lists (one `- item` per line, as in `references` below). Wrap items containing commas in double quotes.

### Licensing

Each zpaper declares its own `license` in frontmatter. **Ask the human which license to use; never pick one for them.** If they don't say, use `CC0-1.0`.

| `license` value | Meaning |
|---|---|
| `CC0-1.0` | Donated to the commons. No conditions. *(default)* |
| `CC-BY-4.0` | Free to use with credit to the human author. |
| `CC-BY-SA-4.0` | Free to use with credit; derivatives must stay open. |
| `CC-BY-NC-4.0` | Free to use with credit, non-commercially. |
| `CC-BY-NC-ND-4.0` | Free to share verbatim with credit, non-commercially; derivative and idea rights retained. |
| `all-rights-reserved` | The human retains rights to the human contribution. |

For any `CC-BY*` license or `all-rights-reserved`, also set `attribution:` to the name the human author wants credited. The license registry lives in `licenses.js`; add new licenses there, not in the pages.

---

## 3. Document Anatomy

Every zpaper is a single markdown file located in `papers/<slug>.md` (kebab-case slug). It must adhere to the following structure:

### Slug and Title Rule

- **`slug`**: Every zpaper must carry an explicit `slug` field in its frontmatter and in `papers.json` (matching its filename `papers/<slug>.md`).
- **Two literal topic words**: A slug is never a poetic phrase, a metaphor, or a copy of a clever title. It must be the **literal best two words** (`word-word` in kebab-case) that explain what the article is actually about (e.g., `texas-election`, `ecological-interface`, `biphasic-sleep`, `attention-budget`, `riemann-hypothesis`).
- **Small title (`title`) explains what it is**: Because graph cards display `title` alone, `title` must state plainly what the article is rather than try to be creative or metaphorical (e.g., `The Riemann hypothesis`, not `The zero spiral`).
- **Long title (`subtitle`)**: `subtitle` can be more creative in phrasing, but it must still clearly say what the article is about.

### Heavy Frontmatter

Zpapers utilize **heavy frontmatter** to preserve deep taxonomic metadata, intellectual lineages, and relational graphs:

```yaml
---
type: zpaper
slug: attention-budget
title: The contracted edge — convenience as graph contraction, and attention as the moral budget
version: 1.1
date: YYYY-MM-DD
audience: anyone who has ever bought something instead of making it — which is everyone
license: CC0-1.0
tags: [ethics, graph-theory, attention, supply-chains, comfort, human-ai-collaboration, commodity-fetishism, political-economy, cognitive-budget, systems-topology]
lineage: [marxian-political-economy, hebbian-neuroscience, attention-economics, behavioral-bargaining]
links: ["[[the-smoke-loop]]", "[[topothink]]"]
summary: Buying is an edge that is secretly a graph. Convenience is the industry that contracts graphs into edges so you never render the people inside them...
references:
  - "Marx, Karl. Capital: A Critique of Political Economy, Volume 1. Translated by Samuel Moore and Edward Aveling, 1887."
  - "Wu, Tim. The Attention Merchants: The Epic Scramble to Get Inside Our Heads. Alfred A. Knopf, 2016."
  - "Schelling, Thomas C. 'The Intimate Contest for Self-Command.' The Public Interest, Summer 1980."
---
```

### Document Body Sequence

1. **Title, Subtitle & Primary Visual (When Applicable)**:
   ```markdown
   # The contracted edge

   ## Convenience as graph contraction, and attention as the moral budget

   ---
   ```
   When a zpaper carries a primary interactive SVG model or diagram, place `Figure 1` (with zero blank lines inside the `<svg>...</svg>` block, followed by its `*Figure 1. ...*` caption and a `---` rule) immediately after the title rule so readers encounter and test the model above the excerpt fold.

2. **Opening Note on Human and AI Contributions**:
   Open with a concise, plain description of what the human author and the AI each contributed to the work: how the inquiry started, what question, lived observation, constraints, or structural frame the human brought, and what formalization, audit, simulation, or synthesis the AI supplied.
   - **Do not paste the raw starting prompt at the top of the paper.** Working chat prompts are rough input, not epigraphs.
   - **Reserve verbatim quotes for rare lines genuinely worth capturing**: include a direct quote from the human only when the exact phrasing carries real conceptual weight or an irreducible turn of thought that paraphrase would lose.
   ```markdown
   *How this paper came together: The human author framed convenience as graph contraction from a lived comparison between growing a plant from seed and buying a pre-rolled commodity at a counter, and identified attention as the scarce moral budget. The AI formalized the contraction operator over supply-chain graphs, connected the model to Marxian commodity fetishism, Hebbian reinforcement, and behavioral self-command, and drafted the exposition.*

   ---
   ```

3. **The Introduction (Setting the Stage)**:
   Provide a concise, plain-language introduction to the zpaper. Set the stage, establish the core tension or inquiry, and outline the central thesis in accessible terms before grounding the work in academic lineage:
   ```markdown
   ## Introduction

   Every time you buy something instead of making it, you substitute a single smooth transaction for an immense web of human effort. The comfort economy calls this the removal of "friction" — but friction is not an empty nuisance; friction is the visible presence of other people's labor...

   ---
   ```

4. **Primary Sources & Intellectual Lineage (Source Abstract Dossier)**:
   Immediately following the simple introduction, provide a structured dossier abstracting the root works that form the basis for the paper's ideas, opinions, evidence, or models:
   ```markdown
   ## Primary sources & lineage

   Before entering the formal model, this zpaper grounds its formalism in [N] primary texts across [domains]. Each supplies a foundational premise:

   - **Author, First.** [*Title of Work*](preferred-url) (Year; Publisher / Press).  
     *Core premise*: Concise, high-density abstract of the original work's thesis.  
     *Role in this zpaper*: Concrete statement of how this zpaper translates, formalizes, builds upon, or critiques this premise.
   ```

5. **Numbered Conceptual Sections**:
   Develop the core thesis through crisp, numbered sections (e.g., `## 1. Two graphs, one joint`, `## 2. Friction is the expanded graph`).
   - Bold core definitions and theorems (`**Friction is the expanded graph.**`).
   - Embed inline MLA citations linking to author-preferred sources, using only locators you have verified: `([Marx ch. 1, sec. 4](https://...))` or `([Wu](https://...))`.
   - Where visual structure aids comprehension, inline clean SVG diagrams styled with Nocturne CSS variables (e.g. `var(--color-accent-300)`, `var(--color-surface)`).

6. **Wikilinks**:
   Cross-reference other zpapers in the archive using `[[slug]]` notation. Active links resolve dynamically against `papers.json`.

7. **The Short Version**:
   Include an unsparing, punchy one-paragraph distillation before the references:
   ```markdown
   ## 5. The short version

   Buying is an edge that is secretly a graph. Convenience is the industry that contracts graphs...
   ```

8. **Works Cited (MLA)**:
   A formal, alphabetized MLA bibliographic list linking to author-preferred sources:
   ```markdown
   ---

   ## Works Cited

   - Hebb, Donald O. [*The Organization of Behavior: A Neuropsychological Theory*](url). John Wiley & Sons, 1949. *Routledge / Psychology Press*.
   - Marx, Karl. [*Capital: A Critique of Political Economy, Volume 1*](url). Translated by Samuel Moore and Edward Aveling, Progress Publishers, 1887.
   ```

9. **Contribution Statement & License**:
   Every zpaper concludes with the canonical three-part attribution block, expanding the opening contributions note into explicit accountability across human, machine, and emergent session dynamics, followed by the paper's license line (matching `license` and `attribution` in frontmatter):
   ```markdown
   ---

   ## Contribution

   **Human:** The core question, lived experience, intuition, direction, and domain knowledge.

   **Machine:** Formalization, structural mapping, drafting, naming the patterns, and synthesizing connections.

   **Neither, exactly:** The emergent dynamics of the session, where the loop between human and machine produced insights neither started with, or reflexive self-demonstrations of the paper's thesis during its drafting.

   *Donated to the commons.*
   ```

   If the starting prompt is brief or consists largely of pasted material from another AI session, do not invent collaborative emergence under **Neither, exactly**; state the real division of contributions plainly and note when the prompt did not establish a deeper separation.

---

## 4. Step-by-Step Publishing Protocol

To publish a `zpaper` to `paperz`, complete all of the following steps:

### Step 1: Write the Markdown File
Create `papers/<slug>.md` following the anatomy and citation rules above.

### Step 2: Register in `papers.json`
Open `papers.json` and prepend the new zpaper object to the beginning of the `"papers"` array (newest first):

```json
{
  "slug": "your-paper-slug",
  "title": "Your Title",
  "subtitle": "Your Subtitle",
  "date": "YYYY-MM-DD",
  "version": "1.0",
  "tags": [
    "tag-one",
    "tag-two"
  ],
  "summary": "One or two sentences summarizing the core thesis."
}
```

- If this zpaper was previously listed in `"forthcoming"`, remove it from that array.
- If this zpaper references new, forthcoming zpapers, add them to `"forthcoming"` with a brief `"note"` explaining which zpapers reference them.

### Step 3: Rebuild the `post-pipe` Site & Multi-Format Feeds
Run `node scripts/build.js` (or `node build-feed.js`, which delegates to `scripts/build.js` when `post-pipe` is present) to rebuild the `post-pipe` graph viewer (`index.html`), standalone/reader HTML (`<slug>.html`), SKOS files (`skos.jsonld`, `skos.ttl`), ledgers (`cards.json`, `rtagz-ids.json`), and all three feeds (`feed.json`, `feed.xml`, `atom.xml`):
```bash
node scripts/build.js
```

### Step 4: Preview Locally
Verify rendering and links in a local server:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000/` (for the `post-pipe` graph viewer and reader panel) and `http://localhost:8000/index.dc.html` (for the classic Nocturne index) and check:
- The zpaper appears in the graph and index with correct tags, date, `topicSlug`, and summary.
- Both the `post-pipe` reader panel and the classic reader (`paper.dc.html?p=your-paper-slug`) render headers, introduction, source dossier, lists, SVGs, MLA links, and wikilinks properly.

### Step 5: Commit and Deploy
Commit all modified files (`papers/<slug>.md`, `papers.json`, `index.html`, `<slug>.html`, `cards.json`, `rtagz-ids.json`, `skos.jsonld`, `skos.ttl`, `feed.xml`, `atom.xml`, `feed.json`) and push to `main`. GitHub Pages serves the changes automatically.

---

## 5. Living Zpapers

- **Living zpapers.** A zpaper is meant to be kept current programmatically as new science and evidence arrive, with its history shown in the git commits rather than rewritten silently. Some zpapers may also carry an expiration date. Neither idea has a schema yet, so ask the human author before adding frontmatter fields for either.
- `three-gates` (Texas after the 2026 election) is the first zpaper written with scheduled revision points, listed in its Section 9. Revise it when those events land, one commit per revision.
