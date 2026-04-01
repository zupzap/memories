# LoCoMo Paper Discussion — Long-Term Conversational Memory of LLM Agents

**Paper:** "Evaluating Very Long-Term Conversational Memory of LLM Agents" (Maharana et al., arXiv 2402.17753, Feb 2024)
**Date:** 2026-04-02

---

## Paper Summary

**What it is:** A benchmark (LoCoMo) for evaluating LLM long-term conversational memory. 50 very long dialogues — avg 300 turns, 9K tokens, up to 35 sessions spanning months.

**How dialogues are built (human-machine pipeline):**
1. **Persona** — each agent gets a rich persona expanded from seed attributes
2. **Temporal event graph** — causally linked life events over 6-12 months (e.g., "enrolled in hotel course" -> "uploaded course video" -> "got gaming company invite")
3. **Reflect & respond** — agents use short-term memory (session summaries) + long-term memory (observations database) to generate responses grounded in history
4. **Human editing** — annotators fix ~15% of turns for long-range consistency

**Three evaluation tasks:**
1. **Question answering** — 5 types: single-hop, multi-hop, temporal reasoning, commonsense/world knowledge, adversarial (trick questions that should be unanswerable)
2. **Event summarization** — summarize a speaker's life events from conversation, measured with FactScore (precision/recall of atomic facts)
3. **Multimodal dialogue generation** — generate contextually appropriate responses with images

**Key findings:**
- Base LLMs (4K context) score 32.1 overall vs human 87.9 on QA — massive gap
- Long-context helps but hallucinates — GPT-3.5-turbo-16K improves to 37.8 but adversarial accuracy drops to 2.1% (vs 70.2% for GPT-4-turbo base)
- RAG works best when storing observations (assertive facts about speakers), not raw dialogue or summaries — 5% improvement but signal-to-noise ratio matters
- Temporal reasoning and open-domain knowledge are hardest for all approaches
- Long-context actually hurts event summarization — 3% precision drop, 8.7% recall drop vs base model
- 5 error types in summaries: missing info, hallucinations, misread dialog cues (humor/sarcasm), wrong speaker attribution, saliency errors

**Memory architecture that works best:**
- Short-term: Session summaries (iteratively conditioned on previous summary)
- Long-term: Observations — factual assertions about each speaker extracted per-turn, stored with turn IDs for provenance
- RAG over observations > RAG over dialogue > RAG over summaries

---

## Deep Analysis & Opinions

### 1. The Observation Finding Is the Entire Paper

Everything else is window dressing. The single most important result:

**RAG over observations > RAG over dialogue > RAG over summaries**

Think about what this means. When you extract *observations* — "Joanna is allergic to pets," "Nate enjoys action and sci-fi movies" — you're doing something very specific: **converting episodic memory into semantic memory at write time.** You're interpreting raw experience into factual assertions *before* you need them.

This mirrors exactly how human memory works. You don't remember the exact words your friend said three months ago. You remember *what you learned* from that conversation. The compression isn't lossy — it's the point. The act of interpretation during storage is what makes retrieval useful later.

But the paper stops here. They don't ask the obvious follow-up: **when is episodic detail essential and semantic summary insufficient?** If someone says "remember that conversation where you told me about your dog?" — you need the episode, not the fact. Memory systems need both modes and need to know when to reach for which.

---

### 2. The Adversarial Collapse Is a Safety Problem, Not a Performance Problem

This is the result that should alarm people:

- GPT-4-turbo (4K context): **70.2%** on adversarial questions
- GPT-3.5-turbo-16K (16K context): **2.1%**

With 4x more context, the model becomes **33x worse** at saying "I don't know." It doesn't just fail to reject trick questions — it actively fabricates answers with high confidence because it has more material to hallucinate from.

This isn't a scaling problem. It's an architectural one. **More context makes the model more suggestible, not more knowledgeable.** The model treats the presence of related-but-irrelevant information as license to confabulate. This is the exact opposite of what a memory system should do — a good memory should increase your ability to distinguish what you know from what you don't.

The implication for anyone building long-context agents: **the "just put everything in the context window" approach is actively dangerous.** It trades recall for hallucination in the worst possible way — you get more plausible-sounding wrong answers.

---

### 3. Time Is the Missing Dimension, and Nobody Has It

Humans score 92.6% on temporal reasoning. Best model: 37.2%. That's not a gap. That's a different capability.

The paper treats this as "LLMs are bad at temporal reasoning" but the real issue is deeper: **LLMs have no native representation of time.** Dates are just tokens. "March 2022" and "October 2022" have no inherent distance relationship — the model has to calculate it from token patterns every single time. There's no temporal index, no sense of "this was recent" vs "this was ages ago."

Human memory is *organized* by time. Recency, duration, temporal proximity — these are structural features of how memories are stored and retrieved, not post-hoc calculations. When someone asks "how long did it take to write the book?", you don't scan your entire life history and subtract dates. You have a felt sense of the episode's duration.

**Bold claim:** Until memory systems have a first-class time dimension — not timestamps as metadata, but time as an organizational axis for storage and retrieval — temporal reasoning will remain broken. Embeddings don't capture temporal distance. You need explicit temporal indexing.

---

### 4. The Signal-to-Noise Finding Kills the "Just Retrieve More" Approach

Top-5 observations: best performance. Top-25: performance *degrades*.

This is RAG's dirty secret. Retrieval doesn't just add signal — it adds noise. And models are bad at filtering noise from retrieved context. They treat all retrieved content as equally trustworthy and relevant, which means irrelevant retrievals don't just waste tokens — they actively mislead.

The paper's framing is polite: "it is important to reduce the signal-to-noise ratio." Bolder framing: **current retrieval systems are dumb pipes that don't know what's important.** They retrieve by semantic similarity, but relevance != similarity. The question "What's Joanna's allergy?" is semantically similar to discussions about food, pets, and health — but only the pet allergy observation matters.

What's actually needed: **retrieval that understands salience, not just similarity.** This is where the temporal event graph should come in — it encodes causal relationships and importance. But they only use it for generation, not retrieval. Massive missed opportunity.

---

### 5. Long-Context Hurting Summarization Is the "Lost in the Middle" Problem Weaponized

GPT-3.5-turbo (4K) outperforms GPT-3.5-turbo-16K on event summarization. Having the full conversation makes the model *worse* at identifying what matters.

This is the "lost in the middle" finding (Liu et al., 2024) but applied to salience judgment rather than retrieval. When the model sees everything, it loses the ability to prioritize. It treats a greeting ("Hey, what's been up?") with similar weight to a life event ("I finished my screenplay"). **More context flattens the importance hierarchy.**

Human memory doesn't have this problem because human memory *forgets*. Forgetting isn't a bug — it's the primary mechanism for maintaining signal-to-noise ratio. We naturally decay unimportant details and reinforce significant ones through emotional weighting and rehearsal.

**The implication:** a good memory system needs to actively *discard* information, not just accumulate it. Current approaches — whether long-context or RAG — only add. Nobody's building systems that forget on purpose.

---

### 6. The Five Error Types Map to Five Architectural Gaps

The paper catalogs errors but doesn't connect them to what's missing:

| Error | What's Actually Missing |
|-------|------------------------|
| Missing information | No causal chain traversal — model can't follow event -> consequence across sessions |
| Hallucination | No source grounding — model can't distinguish "I read this" from "I inferred this" |
| Misunderstanding dialog cues | No pragmatic reasoning — sarcasm, humor, understatement are all literal to the model |
| Speaker attribution | No identity tracking — "who said what" degrades with distance |
| Saliency errors | No importance weighting — everything is equally flat in attention |

These aren't five separate problems. They're five symptoms of one problem: **LLMs process conversations as text, not as social interactions between people with identities, emotions, intentions, and histories.**

---

### 7. What This Paper Doesn't Test (and Should Have)

**Memory updating.** What happens when Joanna gets a pet despite her allergies? Can the model handle belief revision? Real conversations involve people changing their minds, correcting past statements, evolving preferences. Static observations break here.

**Memory consolidation.** Do repeated references strengthen retrieval? If Joanna mentions her allergy in 5 separate sessions, is it more retrievable than something mentioned once? It should be, but semantic similarity search doesn't capture frequency.

**Emotional weighting.** The event where Joanna says "Unfortunately, allergies make it so I can't have any" — the "unfortunately" signals emotional weight. This should make it more memorable. Current systems ignore affect entirely.

**Proactive memory.** The paper only tests reactive recall (asked a question -> retrieve answer). But good conversational memory is often proactive: "Oh, you're going to a farm? Didn't you mention you're allergic to animals?" This requires background monitoring of relevance, not query-triggered retrieval.

---

### The Bottom Line

The paper proves that neither long-context nor RAG solves long-term memory. But it doesn't articulate why clearly enough: **these approaches treat memory as an information retrieval problem when it's actually a cognitive architecture problem.**

Real memory involves:
- **Encoding** with interpretation (observations, not raw dialogue)
- **Organization** by time, causality, and emotional weight (not just embeddings)
- **Active forgetting** to maintain signal-to-noise
- **Belief revision** when facts change
- **Proactive surfacing** without being asked
- **Source tracking** to distinguish knowledge from inference

Nobody has all of these. The paper lights up the gaps beautifully, even if it doesn't frame them this boldly.
