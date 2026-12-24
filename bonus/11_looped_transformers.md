# [A Visual Guide to Looped Transformers](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers) (Extends Chapters 3 and 12)

In Chapter 3, we look inside standard decoder-only Transformer LLMs, where tokens flow once through a stack of unique decoder layers, each with its own weights. Traditionally, scaling LLM performance meant either stacking more unique layers (requiring more VRAM) or generating longer reasoning chains at test time.

[A Visual Guide to Looped Transformers](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers) explores a third approach through over 30 custom visuals: instead of passing tokens through unique layers only once, a looped transformer splits its stack into a **Prelude**, a looped **Core** that repeats multiple times using shared weights, and a **Coda**.

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers"><img src="../images/bonus_looped1.png" width="60%" alt="Rolled vs Unrolled Looped Transformer with Prelude, Core, and Coda"></a>

By looping over the same decoder weights, the model iteratively refines its hidden states inside a fixed sequence length—enabling a form of **latent reasoning** that scales effective depth and test-time compute without increasing parameter memory.

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers"><img src="../images/bonus_looped2.png" width="60%" alt="Comparing Chain-of-Thought, Latent Space reasoning, and Looped Transformers"></a>

Naively looping decoder layers can quickly cause hidden states to drift out of distribution. The guide breaks down how modern architectures like **Inkling 2 Mini** (using Prelude restarts and Block Attention Residuals with rank-64 gates) and **GLM-5.4** (using per-token update gates) keep activations stable across loops.

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers"><img src="../images/bonus_looped3.png" width="60%" alt="Comparing Prelude Anchor, Inkling 2 Mini rank-64 gates, and GLM-5.4 update gates"></a>

It also dives into one of the biggest practical bottlenecks of looping—the **KV cache**—and shows how techniques like 5:1 local-to-global hybrid attention and shared global caches with local sliding windows keep long-context memory manageable.

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-looped-transformers"><img src="../images/bonus_looped4.png" width="60%" alt="Comparing KV cache strategies across Naive Looping, Inkling 2 Mini, and GLM-5.4"></a>

By building directly on the Transformer decoder and KV-caching fundamentals from Chapter 3 alongside the scaling ideas in Chapter 12, this visual guide gives you an intuitive look at how recurrent depth unlocks a new axis of LLM scaling.
