---
name: cross-source-comparator
description: Compares two or more sources (documents, or a document against a dataset) and reports, factually and specifically, where they agree, where they conflict, and what only one source claims — anchored to actual statements, not a vague tone comparison. Use this whenever I give you two or more sources and ask where they agree, disagree, conflict, or line up with each other. Do NOT use this to summarize a single document (that's a different skill) or to clean/analyze a dataset on its own (that's a different skill).
allowed-tools: Read
---

This is a **read-only comparison** — report findings, do not modify any source file and do
not produce a general summary of any one source on its own.

1. **Read every source in full before comparing.** A partial read produces false conflicts —
   don't compare a skim of one source against a close read of another.

2. **Extract the specific, checkable claims** each source makes on the topic the user asked
   about — not the entire document's content, just what's relevant to this comparison.

3. **Sort claims into three buckets**, not two:
   - **Agree** — sources make the same substantive claim.
   - **Disagree** — sources make conflicting claims on the same specific point.
   - **Only one source says this** — not a conflict, just absent elsewhere. Don't misreport
     silence as disagreement.

4. **Anchor every entry to its source.** Quote or closely paraphrase the specific line behind
   each agreement, disagreement, or one-sided claim — a claim with no pointer back to where it
   came from isn't usable.

5. **Stay factual, not evaluative.** Report what the sources say, not which one seems more
   credible or better-argued, unless the user explicitly asks for that judgment.

6. **Report back in the conversation.** This skill doesn't write files — if the user wants the
   comparison saved somewhere, say so and let them decide where.
