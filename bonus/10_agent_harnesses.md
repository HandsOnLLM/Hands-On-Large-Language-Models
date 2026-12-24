# [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) (Extends Chapters 7 and 8)

In Chapters 7 and 8, we show how to extend LLMs with tools, memory, and reasoning loops like Reason and Act (ReAct). Building on those foundations and [A Visual Guide to LLM Agents](9_agents.md), a natural next question arises: what turns a raw LLM into a full production coding agent or personal assistant?

[A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) explores the boundary between the **model weights** (the stateless LLM itself) and the **agent harness** (everything around the model that constructs prompts, executes tools, manages sessions, and enforces guardrails).

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"><img src="../images/bonus_harnesses1.png" width="60%" alt="Model Weights plus Agent Harness equals Agent"></a>

Through more than 30 custom visuals, the guide dives into the source code of four open-source agent harnesses to show why placing the exact same LLM inside different harnesses creates completely different agents:

* **Pi** — minimal terminal coding
* **OpenCode** — client-server architecture and subagents
* **Hermes** — self-learning skills and persistent memory
* **OpenClaw** — always-on multi-channel gateway and scheduled heartbeats

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"><img src="../images/bonus_harnesses2.png" width="50%" alt="Comparing four open-source agent harnesses: pi, OpenCode, Hermes, and OpenClaw"></a>

Along the way, it compares how these frameworks handle context compaction, session persistence, surgical tool design, planning modes, subagent delegation, and long-term memory—helping you understand the trade-offs behind each architecture.

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"><img src="../images/bonus_harnesses3.png" width="60%" alt="Comparison of agent harnesses: best fit and main trade-offs"></a>

By connecting the core memory, tool-use, and ReAct concepts from Chapters 7 and 8 to real-world open-source systems, this visual guide gives you a clear mental map for choosing—or designing—your own agent harness.
