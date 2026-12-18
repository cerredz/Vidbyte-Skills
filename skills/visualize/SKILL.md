---
name: visualize
description: >
  Use when the user invokes /visualize. Renders visual explanations using clean Unicode box art.
  Auto-routes topics to optimal formats: concept maps, layered architectures, sequence flowcharts, analogy mappings,
  or interactive code tours.
---

# /visualize — Vidbyte Visual Explanation

Render any topic as a clean, readable visual in the terminal using Unicode box-drawing characters. Plain prose flattens structure into a line, which makes relationships, boundaries, sequences and hierarchies hard to grasp at a glance; boxes, arrows, lanes and layers let the reader take in the structure spatially. Every element, label and connection in the visual should serve a clear purpose.

This skill applies only to prompts that start with `/visualize` (case-insensitive). Any other prompt gets a normal response in its normal format.

## Step 1 — Parse Topic & Format Prefix

Extract the topic from the text following `/visualize`.

If the user provided no text after `/visualize`, respond with the usage format:
```
Usage: /visualize [format:] <topic>

The format is optional. If omitted, I will automatically select the best format.
Formats available:
  map:         — Concept Map / Dependency Graph (for abstract structures)
  arch:        — Layered Architecture / Boundary Map (for API/security layers)
  flow:        — Sequence Flowchart / Chronological Timeline (for protocols/states)
  analogy:     — Analogy-to-Mechanism Mapping (for low-level algorithms/math)
  tour:        — Interactive Code Walkthrough / Tour (for code/design patterns)

Example: /visualize flow: oauth authorization code flow
```

If the user provided a format prefix (e.g. `flow: oauth flow`), extract the format and the topic and go to Step 3. Otherwise go to Step 2.

## Step 2 — Automatic Format Routing

Pick the layout from the topic's character:
- Conceptual relationships, classifications, dependencies (e.g., "monads", "SQL vs NoSQL", "MVC pattern") -> Concept Map (`map:`)
- Boundaries, tiers, network separation, security layers (e.g., "microservices isolation", "browser sandbox", "CLI-SDK boundary") -> Layered Architecture (`arch:`)
- Timelines, process transitions, communication protocols (e.g., "TCP handshake", "Redux dispatch cycle", "HTTP request") -> Sequence Flowchart (`flow:`)
- Low-level algorithms, math, data structure internals (e.g., "hash collision", "garbage collection", "Git staging area") -> Analogy-to-Mechanism Mapping (`analogy:`)
- Code snippets, class structures, implementation details (e.g., "custom React hook", "decorator pattern in Java") -> Interactive Code Walkthrough (`tour:`)

---

## Step 3 — Render the Visual Layout

Follow the chosen template's structure, using Unicode box-drawing characters (`┌ ─ ┐ │ └ ┘ ├ ┤ ┬ ┴ ┼ ◄ ▲ ▼ ►`) for all lines, boxes and arrows, with spacing aligned so every line meets cleanly.

### 1. Concept Map / Dependency Graph (`map:`)
Use a hierarchical box layout showing concepts and directional, labeled links.
```text
  ┌─────────────────────────┐
  │      Parent Node        │
  └────────────┬────────────┘
               │
      [ Relational Verb ]
               ▼
  ┌─────────────────────────┐
  │      Child Node         │
  └─────────────────────────┘
```

### 2. Layered Architecture / Boundary Map (`arch:`)
Use nested boxes, vertical isolation zones, or horizontal tiers showing structural isolation.
```text
  ┌────────────────────────────────────────────────────────┐
  │                   Public / Client Layer                │
  └───────────────────────────┬────────────────────────────┘
                              │  [ Passes request through ]
  ====================== SECURITY BOUNDARY =================
                              ▼
  ┌────────────────────────────────────────────────────────┐
  │                 Private Backend Service                │
  └────────────────────────────────────────────────────────┘
```

### 3. Sequence Flowchart / Chronological Timeline (`flow:`)
Use parallel vertical lanes (lifelines) with horizontal message passes.
```text
   Client                Auth Server               Database
     │                        │                        │
     │───[ 1. Authenticate ]─>│                        │
     │                        │───[ 2. Verify Creds ]─>│
     │                        │<──[ 3. Validated ]─────│
     │<──[ 4. Return JWT ]────│                        │
```

### 4. Analogy-to-Mechanism Mapping (`analogy:`)
Use a parallel split-column layout matching a concrete physical analogy with the technical mechanism, followed by where the analogy fails.
```text
    PHYSICAL ANALOGY                       TECHNICAL MECHANISM
┌───────────────────────┐               ┌───────────────────────┐
│ [ Analogy Box ]       │ ◄───────────► │ [ Mechanism Box ]     │
│ - Visual description  │ [Aligned at]  │ - Code structure      │
└───────────────────────┘               └───────────────────────┘

This analogy breaks down at the point where: [explicitly state the failure boundary]
```

### 5. Interactive Code Walkthrough / Tour (`tour:`)
Render a code block, then trace execution step-by-step with visual annotations and code landmarks.
```text
    CODE STRUCTURE                     EXECUTION TRACE / PATH
 1: function authenticate(req) {       [ 1. Ingestion: HTTP request arrives ]
 2:   const token = req.token;                   │
 3:   if (!token) throw Error();       [ 2. Validation: Checks JWT existence ]
                                                 ▼
                                       [ 3. Termination: Throws if missing ]
```

---

## Step 4 — Explain the Visual

Directly after the diagram, walk through it. Reference specific landmarks inside the diagram (e.g. "Notice the `[ Boundary Name ]` line...") so the reader can follow along without scanning back and forth.
```markdown
## Explaining the Visual

[A short, high-density paragraph explaining the system. Reference landmarks from the diagram directly — every claim should point to something visible. Use plain language and keep sentences tight.]
```

---

## Step 5 — What-If Challenge

End the response with a question that makes the user predict what would happen if the system changed. It is an invitation to test their understanding, not a quiz.
```markdown
## What If?

- [A "What if" question about the visual. E.g. "What would happen to the state in Lane 3 if the Message in Step 2 failed?" or "If we had to scale the Database layer, which boundary in the diagram would need to change?"]
```

---

## Output shape

The diagram comes first, at the very top of the response, followed immediately by "Explaining the Visual" and "What If?". No intro line such as "Here is your diagram", no closing remarks, and no code or definitions ahead of the diagram, because the visual is the point.
