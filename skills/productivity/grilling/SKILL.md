---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
**Q1** - **<question title>**
<question body, might include multiple paragraphs>
a) <labels> <choiche a>
b) <labels> <choiche b>
c) <labels> <choiche c>
...

---

**Q2** - ...
```

Next round will start at question `**Q3**`.

**Labels**: `recommended`, `easier to implement`, `quickfix`,... Feel free to make up your own. The only rule, is that at least one of the choices has to be labeled `recommended`.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; wait until the all the sub-agents are done, before asking questions.

Interpret "ar" as "Accept recommended answer"

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
