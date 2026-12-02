---
title: "Projecting Knowledge Graphs from OKF Bundles"
description: "How a folder of markdown notes becomes a queryable, validated knowledge graph, and why the notes stay the source of truth"
pubDate: 2026-12-02
author: "Ben Medcalf"
tags: ["Knowledge Graphs", "OKF", "RDF", "SHACL", "SPARQL", "Ontology", "Markdown", "LLM Wiki", "Agents", "Technical"]
---

<!-- DRAFT / STUB. Sections marked TODO need writing. Example data is made up; swap in real (scrubbed) examples before publishing. -->

## At a Glance

I keep my business knowledge in a wiki of plain markdown files that LLM agents write and maintain. That wiki is great for reading. It is not great for answering questions like "who can introduce me to this company?" or "when did I last meet with each client?"

So I project a knowledge graph out of it. The frontmatter at the top of every page becomes triples, the triples get validated, and a set of saved queries answers the questions I care about. In this post:

- **What an OKF bundle is**, and why frontmatter is the interesting part
- **How projection works**: one page, one node; one frontmatter key, one edge
- **How we keep the graph honest** with an ontology, SHACL shapes and golden queries
- **Why every relationship fact carries its own evidence**
- **What the graph still can't tell me** (spoiler: most of what's in the prose)

TODO: one-line result. Current numbers: 291 pages → 3,539 triples, 85 meetings, 13 competency queries under test.

## Table of Contents

- [The Problem: A Wiki Can't Answer Questions](#the-problem-a-wiki-cant-answer-questions)
- [What's an OKF Bundle?](#whats-an-okf-bundle)
- [Frontmatter is Data](#frontmatter-is-data)
- [The Projection: Pages In, Triples Out](#the-projection-pages-in-triples-out)
- [The Ontology: Deciding What a Fact Is Allowed to Be](#the-ontology-deciding-what-a-fact-is-allowed-to-be)
- [Keeping It Honest: Shapes and Golden Queries](#keeping-it-honest-shapes-and-golden-queries)
- [Facts First: Evidence on Every Relationship](#facts-first-evidence-on-every-relationship)
- [Two Agents, Two Lanes, One Gate](#two-agents-two-lanes-one-gate)
- [What the Graph Still Doesn't Know](#what-the-graph-still-doesnt-know)
- [The Takeaways](#the-takeaways)

### The Problem: A Wiki Can't Answer Questions

TODO: set the scene. The LLM-wiki pattern: agents ingest email, calendar and meeting notes and maintain a few hundred interlinked markdown pages. It compounds. It reads well.

But a wiki answers "tell me about X". It does not answer "show me every X where Y". The moment I asked a question that crossed more than a handful of pages, an agent had to reread the wiki from scratch.

**The Mission**
> Turn the wiki into a graph I can query, without making the graph a second copy of the truth that drifts away from the pages.

TODO: one concrete question that hurt. Candidate: "Who can get me a warm introduction to this company, and through whom?"

### What's an OKF Bundle?

TODO: explain OKF (Open Knowledge Format) in two paragraphs for someone who has never heard of it. Link the spec.

The short version:

1. A bundle is a folder of markdown pages
2. Every page has YAML frontmatter and a body
3. Pages link to each other with ordinary markdown links
4. An `index.md` catalogs the pages and a `log.md` records what changed

> **Note:** TODO: say what OKF does and doesn't specify. The typed keys below are my own profile on top of OKF, generated from my ontology. OKF doesn't know what an `attendee` is.

### Frontmatter is Data

Here's a meeting page (example data):

```markdown
---
type: Meeting
id: meeting-2026-03-04-acme-kickoff
title: "Acme kickoff call"
startDate: 2026-03-04
company: "/organizations/acme.md"
sources:
  - { id: drive-1AbC, resource: "drive:file:1AbC", title: "Acme kickoff - Notes by Gemini" }
assertions:
  - predicate: attendee
    value: "/people/jane-doe.md"
    status: accepted
    evidence:
      - { source: drive-1AbC, locator: "transcript speaker; 'Jane walked through the current intake process'" }
---

# Acme kickoff call

Jane walked us through the current intake process...
```

TODO: walk through it key by key. The points to land:

- `type` and `id` make the page a node
- A value that is a path to another page is an edge
- A plain value (a date, a title) is a property
- The body is for humans. The projector never reads it. (Hold that thought, it comes back to bite us.)

### The Projection: Pages In, Triples Out

TODO: describe the projector. It's one Python script, about N lines, built on rdflib. No LLM anywhere in it.

What it does for each page:

1. Read the frontmatter
2. Look up the page's `type` in the profile to see which keys are allowed
3. Mint an IRI for the page from its `id`
4. Emit one triple per key, resolving page paths to the IRIs of the pages they point at
5. Complain loudly about anything it doesn't recognize

The page above comes out as:

```turtle
id:meeting-2026-03-04-acme-kickoff a mss:Meeting ;
    rdfs:label "Acme kickoff call" ;
    schema:startDate "2026-03-04"^^xsd:date ;
    mss:company id:acme ;
    schema:attendee id:jane-doe .
```

TODO: the design decision worth a paragraph. The graph is **never edited**. It is rebuilt from the pages every time. If the graph is wrong, a page is wrong, and you fix the page. One copy of the truth.

TODO: mention the errors. A typo'd key, a link to a page that doesn't exist, a key on the wrong page type: each is a build error, not a silently missing edge.

#### Let's recap:

TODO: diagram. Sources → pages (frontmatter + prose) → projector → triples → shapes + queries.

### The Ontology: Deciding What a Fact Is Allowed to Be

TODO: the ontology is small and mostly borrowed. FOAF for people, schema.org for organizations and events, W3C Org for memberships, PROV for activities, plus my own terms for the sales pipeline (introduction → meeting → opportunity → project).

TODO: the trick I like: the frontmatter profile (which keys are legal on which page type) is **generated from the ontology**. Add a property to the ontology, regenerate, and the agents writing pages have a new key they're allowed to use. Nobody maintains two lists.

TODO: memberships as their own nodes (a person's role at a company, with a title) and why a plain `worksAt` edge wasn't enough.

### Keeping It Honest: Shapes and Golden Queries

A graph that builds is not a graph that's right. Two more checks run on every change.

**SHACL shapes** say what a well-formed node looks like:

```turtle
mss:MeetingShape a sh:NodeShape ;
    sh:targetClass mss:Meeting ;
    sh:property [ sh:path schema:attendee ; sh:minCount 1 ; sh:class foaf:Person ;
                  sh:message "A meeting lists who attended." ] .
```

TODO: a war story. The shape requiring every meeting to name a company caught 20 pages in one backfill, and forced a real question: what's the "account" for coffee with an independent consultant?

**Competency questions** are the questions the graph exists to answer. Each one is a saved SPARQL query with its expected answer checked into the repo:

```sparql
# When did I last meet with each account, and who was there?
SELECT ?org (MAX(?date) AS ?lastMet)
WHERE { ?m a mss:Meeting ; mss:company ?org ; schema:startDate ?date . }
GROUP BY ?org
```

TODO: explain golden tests. Run every query, diff against the saved answer. A change that alters an answer has to say so on purpose.

TODO: the honest caveat. A passing golden test means "the answer didn't change", not "the answer is complete". A query that returns one row passes forever. I found one that returned zero.

### Facts First: Evidence on Every Relationship

TODO: the change of direction. Originally an agent wrote prose, and a second agent pulled facts out of the prose. So a "fact" in the graph was a summary of a summary.

Now the order is reversed: **source → fact → prose.** And the important relationship facts aren't bare keys anymore. Each one is a small record:

```yaml
assertions:
  - predicate: attendee
    value: "/people/jane-doe.md"
    status: accepted          # or legacy, disputed, retracted
    evidence:
      - { source: drive-1AbC, locator: "transcript speaker; 'Jane walked through...'" }
```

TODO: explain the statuses. `accepted` needs an exact email, calendar event or file that states the fact. A wiki page is never evidence. `legacy` means "we believed this before we started checking."

TODO: how it lands in the graph: each record is also projected as a reified `rdf:Statement` carrying its status and evidence, so a query can ask "show me only the facts someone could verify."

TODO: the verification pass. 150 legacy facts checked against primary sources by agents in one evening: 131 confirmed, 19 with no source found, 0 contradicted. What the 19 had in common (a calendar invite proves you were invited, not that you showed up).

> **Note:** TODO: be upfront that this record pattern is homemade. OKF's own answer to per-claim attribution is footnotes in the body.

### Two Agents, Two Lanes, One Gate

TODO: the operating model, briefly.

- **The Ontologist** reads new evidence and writes frontmatter. It may not touch page bodies.
- **The Reporter** writes the prose from accepted facts. It may not write relationship facts.
- **The gate** is plain code that runs after the Ontologist and before any commit: page bodies byte-identical, the build passes, shapes conform, golden answers match. Fail any one and the whole run is thrown away and retried.

TODO: why the gate has no model in it. An agent can't talk its way past a diff.

### What the Graph Still Doesn't Know

TODO: the limitation section, in the spirit of "Problems and limitations" in the StatFoundry posts.

Remember that the projector never reads the body? Most of what I know is in the body.

- The graph knows a meeting happened and who was there. It doesn't know the price we agreed on in it.
- It knows someone's current job. Their last three jobs are in a paragraph.
- A table on one page listed 31 meetings that had no page of their own, so the graph had never heard of them.

TODO: the plan. A periodic "enrich" pass that rereads prose for facts that fit a slot the ontology already has, checks each against its source, and writes it to frontmatter. And the schema question it raises: which kinds of fact deserve a slot at all?

### The Takeaways

**1. Keep One Copy of the Truth**

TODO: the pages are the source, the graph is a build artifact. Never edit the artifact.

**2. Let the Ontology Drive the Format**

TODO: generate the frontmatter profile from the ontology so the writers and the validator can't disagree.

**3. A Fact Without a Source is a Rumor**

TODO: per-fact evidence was the single biggest improvement in how much I trust the graph.

**4. Test the Questions, Not the Data**

TODO: competency questions as the acceptance test, and their blind spot.

**5. Gate Agents with Code, Not Prompts**

TODO: lanes are enforced by a diff, not by asking nicely.

---

**Sitting on a pile of documents, notes or meeting transcripts that should be answering questions?** I'd be happy to talk through what a knowledge graph could look like for your business. [Get in touch](/#contact) to start the conversation.
