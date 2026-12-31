---
tags: 
 - Note/WorkStuff/AgenticAI
createdDate: 2026-12-30
---
YouTube - [The 3-tier Architecture that fixed AI Agent Memory](https://youtu.be/86mXf3vgb_8?is=9EVrke2SNQy19HNr)

The two papers this video describes and reconciles
 - https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
 - https://www.anthropic.com/research/components-of-agent-memory

1:57
Memory is what survived after the chat window closes. ... Memory is the past information that shrinks uncertainty in the future.

3:52
Three components of every current Agent memory system which shortsightedly mimics the human memory system:
 - encoding
 - consolidated 
 - retrieval 

4:00
Concepts from Control Theory
 - open-loop system (toaster w/timer)
 - closed-loop system (HVAC w/thermostat)

5:00 - 7-50
Five approaches employee today for building memory systems 
 1. compaction: (open-loop, lossy compression, the agent decided what information is worth saving and what not)
 2. ingest-time fact extraction with vector storage (ex: Mem0): open-loop system where an agent extracts and stores important information from user prompt before each turn, additional LLM call overhead on every turn, the agent has to "predict" what information in the current prompt will be useful in the future 
 3. temporal graphs (ex: Supermemory): better than flat vectors
 4. hybrid summary model (ex: used by Codex): when sessions go idle, Codex summarizes them into `.md` files in a `/memories` folder, with links pointing back to the original session `.jsonl` transcripts. Summaries can drift out of date over time 
 5. Closed-loop Memory using files + offline consolidation during idle time between sessions (ex: Claude and Letta) Researchers at Letta + UC Berkeley call this "sleep time compute", Anthropic calls it "Dreaming"

9:30
"Salience" = judging what matters right now, determining what is worth saving to memory

10:48
"Frontier models are finally smart enough to judge what matters on their own", micro-managing an agent's memory system with a bunch of hand-coded rules and infrastructure benefits older models, but impedes newer models

11:10
AI Pioneer Richard Sutton essay "The Bitter Lesson" Sutton's Law: "systems built with clever human-domain rules always lose in the long run ... General methods that scale with compute and search always win"

11:59 - 16.00
Evaluating benchmark data of memory system tests comparing proprietary commerical memory systems against a simple memory system consisting of 4 SQL search tool + raw SQLlite logs

16:10
The simple memory system outperformed specialized dedicated memory systems using the dumbest GPT model, and performance increase in subsequent trials as better models we used: "Smarter models write smarter SQL"

24:26 - 29:38
4 memory system failure modes 
 - the synonym wall and the "vocabulary mismatch problem": the request in the user's prompt contains language that a strict pattern-match (i.e. lexical search) will not find
-  wiki bloat and wiki write races
- prefix-cache tax: modifying the conversation prefix invalidates the KV cache resulting in expensive token reprocessing 
- security and compliance 

30:00
"Agent memory is not a human brain, it is a computer memory hierarchy ... caches L0 to L1 to L2 to RAM ... Agent memory is converging on this same hierarchy."

30:33
Concept from cognitive science: "information scent" : "good memory systems do not exist to replace your data, they exist to cut search 'hops' and give your agent a stronger 'scent'"

31:03
The 3-tier architecture that combines the best of both papers
 - L2: immutable event log, lossless source of truth
 - L1:   wiki ecosystem with pointers back to L2 + index maintained by offline sleep-time compute ("dreaming")
 - L0: "hot cache": refer to Claude Code auto memory injection (capped at 200 lines or 25KB), immutable during sessions, but modified/pruned during offline "dreaming" with entries promoted/demoted from L1.

33:33
Transformer architectures themselves are employing this kind of tiered structure 