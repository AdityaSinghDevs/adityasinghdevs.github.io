---
layout: default
title: "Projects | Aditya Pratap Singh: LLM, ML Systems & Interpretability Tools"
description: "Projects by Aditya Pratap Singh: NanoLens, Tesseract, Mimir and more, from mech interp research tools to ML systems and open source, early prototypes included."
sitemap: true
permalink: /projects/
last_updated: 2026-12-10
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://adityasinghdevs.github.io/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Projects",
      "item": "https://adityasinghdevs.github.io/projects/"
    }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "CollectionPage",
  "name": "Projects by Aditya Pratap Singh",
  "description": "Research tools, systems and open-source contributions by Aditya Pratap Singh, from mechanistic interpretability tooling to ML inference systems.",
  "url": "https://adityasinghdevs.github.io/projects/",
  "isPartOf": {
    "@type": "WebSite",
    "@id": "https://adityasinghdevs.github.io/#website"
  },
  "hasPart": [
    {
      "@type": "SoftwareSourceCode",
      "name": "NanoLens",
      "description": "A glass-box interpretability tool for character-level transformers: inspect hidden states, attention patterns, and update norms layer by layer.",
      "codeRepository": "https://github.com/AdityaSinghDevs/nanolens",
      "programmingLanguage": "Python",
      "author": {
        "@id": "https://adityasinghdevs.github.io/#person"
      }
    },
    {
      "@type": "SoftwareSourceCode",
      "name": "Tapeloom",
      "description": "A glass-box autodiff library for transformers: a tiny, NumPy-only reverse-mode autograd engine with exactly the operations a GPT needs.",
      "codeRepository": "https://github.com/AdityaSinghDevs/tapeloom",
      "programmingLanguage": "Python",
      "author": {
        "@id": "https://adityasinghdevs.github.io/#person"
      }
    },
    {
      "@type": "SoftwareSourceCode",
      "name": "Tesseract",
      "description": "A text-to-3D inference system: a production-grade pipeline wrapping Shape-E with FastAPI, benchmarked for latency and memory use.",
      "codeRepository": "https://github.com/AdityaSinghDevs/tesseract",
      "programmingLanguage": "Python",
      "author": {
        "@id": "https://adityasinghdevs.github.io/#person"
      }
    },
    {
      "@type": "SoftwareSourceCode",
      "name": "Reddit-Persona",
      "description": "A system that extracts structured persona profiles from Reddit activity using LLaMA-3.3-70B via Groq, with a Streamlit interface.",
      "codeRepository": "https://github.com/AdityaSinghDevs/Reddit-Persona",
      "programmingLanguage": "Python",
      "author": {
        "@id": "https://adityasinghdevs.github.io/#person"
      }
    }
  ]
}
</script>

{::nomarkdown}
<!--
  HOW TO ADD A PROJECT
  1. Copy a whole <article class="pj-card"> block into the right section.
  2. Give it a new id ("project-yourname") and update aria-controls / the body id to match.
  3. Add one <li><a href="#project-yourname">Name</a></li> to the left nav.
  4. Images: one <figure class="pj-thumb"> for the card thumbnail. For a slider, add a
     <div class="pj-slider"> with 2+ <figure><img></figure> inside the body (see ORCA).
  Remember: nested HTML must stay inside this {::nomarkdown} block or kramdown will mangle it.

  LAYOUT NOTE
  .pj-page breaks out of the theme's narrow column to the full window width (the JS at the
  bottom sets --pj-vw so the scrollbar doesn't cause sideways scrolling). Inside it, .pj-inner
  holds everything at max 1280px: sidebar on the left, cards centred at 760px.
  Below 1000px wide the sidebar turns into a row of pills above the cards.
-->
<style>
.pj-page{
  --pj-border:rgba(128,128,128,.35);
  --pj-surface:rgba(128,128,128,.08);
  --pj-muted:currentColor;
  /* break out of the theme's narrow column */
  width:var(--pj-vw,100vw);
  max-width:none;
  margin-left:calc(50% - var(--pj-vw,100vw) / 2);
  padding:32px 20px 72px;
  font-family:'Alegreya',Georgia,'Times New Roman',serif;
  line-height:1.65;
}
@supports (color: color-mix(in srgb, red, blue)){
  .pj-page{
    --pj-border:color-mix(in srgb, currentColor 15%, transparent);
    --pj-surface:color-mix(in srgb, currentColor 3%, transparent);
    --pj-muted:color-mix(in srgb, currentColor 72%, transparent);
  }
}
.pj-page *{box-sizing:border-box}
.pj-page{box-sizing:border-box}
.pj-inner{max-width:1280px;margin:0 auto}
.pj-page a:focus-visible,.pj-page button:focus-visible,.pj-track:focus-visible{outline:2px solid currentColor;outline-offset:3px;border-radius:4px}
@media (prefers-reduced-motion:no-preference){html{scroll-behavior:smooth}}

.pj-page h1{margin:0 0 .6rem;font-family:inherit;font-size:2.4rem;font-weight:600;line-height:1.2;text-align:center}
.pj-lead{max-width:640px;margin:0 auto;font-size:1.15rem;line-height:1.65;text-align:center;color:var(--pj-muted)}

/* ---------- Layout: sidebar in the left margin, cards centred on the page ---------- */
.pj-layout{
  display:grid;
  grid-template-columns:minmax(180px,1fr) minmax(0,760px) minmax(180px,1fr);
  column-gap:32px;
  margin-top:2.6rem;
  align-items:start;
}
.pj-nav{grid-column:1;justify-self:start;width:100%;max-width:210px}
.pj-content{grid-column:2;min-width:0}

.pj-nav{position:sticky;top:88px;align-self:start;max-height:calc(100vh - 110px);overflow-y:auto;padding-right:4px;font-size:1rem}
.pj-nav-label{margin:0 0 12px;font-size:.78rem;letter-spacing:.12em;text-transform:uppercase;color:var(--pj-muted)}
.pj-nav-group{margin:0 0 20px}
.pj-nav ul{list-style:none;margin:0;padding:0}
.pj-nav a{color:inherit;text-decoration:none}
.pj-nav-head{display:block;padding:4px 0 4px 12px;border-left:2px solid transparent;font-weight:700;font-size:1.02rem;line-height:1.3;color:var(--pj-muted)}
.pj-nav-head.is-active,.pj-nav-head.is-group-active{color:inherit}
.pj-nav-head.is-active{border-left-color:currentColor}
.pj-nav ul a{display:block;padding:3px 0 3px 12px;border-left:2px solid var(--pj-border);color:var(--pj-muted);transition:color .2s ease,border-color .2s ease}
.pj-nav ul a:hover{color:inherit}
.pj-nav ul a.is-active{color:inherit;font-weight:700;border-left-color:currentColor}
.pj-nav-foot{margin:6px 0 0;padding-left:12px;font-size:.95rem}
.pj-nav-foot a{text-decoration:underline;text-underline-offset:4px;text-decoration-thickness:1px}

/* ---------- Sections ---------- */
.pj-section{scroll-margin-top:88px}
.pj-section + .pj-section{margin-top:3rem;padding-top:2.2rem;border-top:1px solid var(--pj-border)}
.pj-section h2{margin:0 0 .25rem;font-family:inherit;font-size:1.9rem;font-weight:600;line-height:1.2}
.pj-sub{margin:0 0 1.3rem;font-size:1.08rem;color:var(--pj-muted)}

/* ---------- Cards ---------- */
.pj-card{margin:0 0 20px;padding:20px 22px;border:1px solid var(--pj-border);border-radius:8px;background:var(--pj-surface);box-shadow:0 2px 4px rgba(0,0,0,.05);scroll-margin-top:88px;transition:border-color .25s ease}
.pj-card:hover,.pj-card.is-open{border-color:color-mix(in srgb, currentColor 30%, transparent)}
.pj-top{display:grid;grid-template-columns:200px minmax(0,1fr);gap:22px;align-items:start}
.pj-top--noimg{grid-template-columns:minmax(0,1fr)}
.pj-thumb{margin:0}
.pj-thumb img{display:block;width:100%;height:150px;object-fit:cover;border-radius:6px}
.pj-thumb--contain img{object-fit:contain;background:var(--pj-surface)}
.pj-meta{margin:0 0 4px;font-size:.95rem;color:var(--pj-muted)}
.pj-tag{margin-right:4px;font-style:italic;color:inherit}
.pj-tag::after{content:" ·"}
.pj-title{margin:0 0 8px;font-family:inherit;font-size:1.4rem;font-weight:700;line-height:1.3}
.pj-summary{margin:0 0 10px;font-size:1.08rem;line-height:1.6}
.pj-result{margin:0 0 10px;font-size:1.02rem;line-height:1.55}
.pj-result span{margin-right:6px;font-size:.78rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--pj-muted)}
.pj-links{display:flex;flex-wrap:wrap;gap:6px 18px;margin:0;font-size:1.02rem}

/* ---------- Animated expand ---------- */
.pj-toggle{display:inline-flex;align-items:center;gap:8px;margin-top:14px;padding:0;background:none;border:0;color:inherit;font:inherit;font-size:1.02rem;font-weight:600;cursor:pointer;text-decoration:underline;text-decoration-thickness:1px;text-underline-offset:4px}
.pj-chev{display:inline-block;width:.5em;height:.5em;border-right:1.5px solid currentColor;border-bottom:1.5px solid currentColor;transform:rotate(45deg) translateY(-2px);transition:transform .3s ease}
.pj-card.is-open .pj-toggle:not(.pj-close) .pj-chev{transform:rotate(-135deg) translateY(-2px)}
.pj-close .pj-chev{transform:rotate(-135deg) translateY(-2px)}

.pj-collapse{display:grid;grid-template-rows:0fr;opacity:0;visibility:hidden;transition:grid-template-rows .38s cubic-bezier(.4,0,.2,1),opacity .25s ease,visibility 0s linear .38s}
.pj-card.is-open .pj-collapse{grid-template-rows:1fr;opacity:1;visibility:visible;transition:grid-template-rows .38s cubic-bezier(.4,0,.2,1),opacity .3s ease .06s,visibility 0s}
.pj-collapse-inner{min-height:0;overflow:hidden}
.pj-body{margin-top:14px;padding-top:16px;border-top:1px solid var(--pj-border)}
.pj-body h4{margin:1.1rem 0 .3rem;font-family:inherit;font-size:1.1rem;font-style:italic;font-weight:600}
.pj-body h4:first-child{margin-top:0}
.pj-body p{margin:0 0 .8rem;font-size:1.05rem;line-height:1.65}
.pj-look{margin:1.1rem 0 0;padding:10px 14px;border-left:3px solid currentColor;background:var(--pj-surface);font-style:italic}
.pj-close{margin-top:6px}

@media (prefers-reduced-motion:reduce){
  .pj-collapse,.pj-chev,.pj-card,.pj-nav ul a{transition:none}
}

/* ---------- Slider ---------- */
.pj-slider{margin:0 0 1.3rem}
.pj-track{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-width:none;-webkit-overflow-scrolling:touch;border:1px solid var(--pj-border);border-radius:6px;background:var(--pj-surface)}
.pj-track::-webkit-scrollbar{display:none}
.pj-track figure{flex:0 0 100%;margin:0;aspect-ratio:16/10;scroll-snap-align:center}
.pj-track img{display:block;width:100%;height:100%;object-fit:contain}
.pj-slider-ui{display:flex;align-items:center;justify-content:center;gap:12px;margin-top:8px}
.pj-arrow{width:30px;height:30px;padding:0;border:1px solid var(--pj-border);border-radius:50%;background:none;color:inherit;font:inherit;line-height:1;cursor:pointer}
.pj-arrow:hover:not(:disabled){border-color:currentColor}
.pj-arrow:disabled{opacity:.35;cursor:default}
.pj-dots{display:flex;gap:8px}
.pj-dot{width:9px;height:9px;padding:0;border:1px solid currentColor;border-radius:50%;background:none;cursor:pointer;opacity:.5;transition:opacity .2s ease,background .2s ease}
.pj-dot.is-on{background:currentColor;opacity:1}
.pj-count{min-width:3.2em;text-align:center;font-size:.92rem;color:var(--pj-muted)}

.pj-updated{margin:3rem 0 0;font-size:.95rem;text-align:center;color:var(--pj-muted)}

/* ---------- Narrower screens: sidebar becomes a pill row above the content ---------- */
@media (max-width:1000px){
  .pj-layout{grid-template-columns:minmax(0,1fr);gap:0;margin-top:1.8rem}
  .pj-nav,.pj-content{grid-column:auto;max-width:760px;margin-left:auto;margin-right:auto;width:100%}
  .pj-nav{position:static;max-height:none;overflow:visible;margin-bottom:1.8rem;padding:0}
  .pj-nav-group{margin:0 0 10px}
  .pj-nav-head{padding:0;border:0;margin-bottom:4px;font-size:.78rem;letter-spacing:.12em;text-transform:uppercase;font-weight:600}
  .pj-nav-head.is-active{border:0}
  .pj-nav ul{display:flex;flex-wrap:nowrap;gap:8px;overflow-x:auto;padding-bottom:6px}
  .pj-nav ul a{border:1px solid var(--pj-border);border-radius:999px;padding:3px 12px;white-space:nowrap;font-size:.95rem}
  .pj-nav ul a.is-active{border-color:currentColor}
  .pj-nav-foot{display:none}
}
@media (max-width:700px){
  .pj-page h1{font-size:2rem}
  .pj-top{grid-template-columns:1fr;gap:14px}
  .pj-thumb img{height:170px}
}
</style>

<div class="pj-page">
<div class="pj-inner">

<h1>Projects</h1>
<p class="pj-lead">My papers and write-ups live on the <a href="{{ site.baseurl }}/work/">Work</a> page. This is everything I’ve built, including the early prototypes, which I’ve kept in on purpose: they show where I started, and each one says what I’d do differently today.</p>

<div class="pj-layout">

<!-- ===================== LEFT NAV ===================== -->
<nav class="pj-nav" aria-label="On this page">
  <p class="pj-nav-label">On this page</p>
  <div class="pj-nav-group">
    <a class="pj-nav-head" href="#research-tools">Research tools &amp; experiments</a>
    <ul>
      <li><a href="#project-nanolens">NanoLens</a></li>
      <li><a href="#project-mimir">Mimir v0</a></li>
    </ul>
  </div>
  <div class="pj-nav-group">
    <a class="pj-nav-head" href="#systems-engineering">Systems &amp; engineering</a>
    <ul>
      <li><a href="#project-tapeloom">Tapeloom</a></li>
      <li><a href="#project-tesseract">Tesseract</a></li>
      <li><a href="#project-reddit-persona">Reddit-Persona</a></li>
      <li><a href="#project-openvino">OpenVINO &amp; Datumaro</a></li>
    </ul>
  </div>
  <div class="pj-nav-group">
    <a class="pj-nav-head" href="#early-prototypes">Early prototypes</a>
    <ul>
      <li><a href="#project-orca">ORCA v0</a></li>
      <li><a href="#project-vulkyrie">Vulkyrie v1</a></li>
      <li><a href="#project-skysentinel">SkySentinel-X</a></li>
    </ul>
  </div>
  <p class="pj-nav-foot"><a href="{{ site.baseurl }}/work/">Papers &amp; write-ups →</a></p>
</nav>

<!-- ===================== CONTENT ===================== -->
<div class="pj-content">

<!-- ============ RESEARCH TOOLS & EXPERIMENTS ============ -->
<section class="pj-section" id="research-tools" aria-labelledby="h-research">
  <h2 id="h-research">Research tools &amp; experiments</h2>
  <p class="pj-sub">Built to study models, and to check my own claims.</p>

  <!-- NanoLens -->
  <article class="pj-card" id="project-nanolens">
    <div class="pj-top">
      <figure class="pj-thumb pj-thumb--contain"><img src="{{ '/images/nanolens-img.png' | relative_url }}" alt="NanoLens running in a terminal on a laptop" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta"><span class="pj-tag">Research tool</span>2026 · Weights released · Python, PyTorch</p>
        <h3 class="pj-title">NanoLens</h3>
        <p class="pj-summary">A 25M-parameter, decoder-only transformer trained at the character level on Dostoevsky, built so that every attention head and hidden state can be inspected in a single forward pass. It is the model behind my preprint <em>At the Threshold</em>.</p>
        <p class="pj-result"><span>Result</span>64 heads sorted into six circuit types; converging evidence for a Layer 3 threshold.</p>
        <p class="pj-links"><a href="https://github.com/AdityaSinghDevs/nanolens" target="_blank" rel="noopener noreferrer">GitHub ↗</a><a href="{{ site.baseurl }}/work/at-the-threshold.html">Write-up →</a><a href="https://doi.org/10.5281/zenodo.21812447" target="_blank" rel="noopener noreferrer">Preprint (Zenodo) ↗</a></p>
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-nanolens"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-nanolens" role="region" aria-label="NanoLens details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <h4>Problem</h4>
          <p>Interpretability work on large models can only ever sample a few heads. I wanted a model small enough to inspect completely, every head in every layer, but large enough to develop real structure, so I could test whether attention analysis and hidden-state analysis tell the same story.</p>
          <h4>What I built</h4>
          <p>A modular 8-layer, 8-head, 512-dimension transformer (25.4M parameters) with a 100-character vocabulary, trained for 5,000 steps on about 4.4M characters of Dostoevsky with AdamW and a cosine learning-rate schedule. The architecture is inspired by nanoGPT, with the underlying components reimplemented. A YAML-driven configuration lets the architecture scale. Inspection works two ways at once: attention maps are pulled out of every head, and PyTorch forward hooks push hidden states out of each block, so all 64 heads and 8 hidden-state tensors come from one forward pass without modifying the model code. The checkpoint, configs and tooling are released for one-command reproduction.</p>
          <h4>What I found</h4>
          <p>Using it, I sorted the 64 heads into six circuit types and found converging evidence for a computational threshold at Layer 3 (see <a href="{{ site.baseurl }}/work/at-the-threshold.html">At the Threshold</a>). Validation loss finished close to training loss (1.114 against 1.061), so the model was not simply memorising its corpus.</p>
          <h4>Limits &amp; what I’d change</h4>
          <p>It is one model and one checkpoint, analysed mostly on a single inspection sentence, and I labelled the head taxonomy by hand. Next I’d repeat the analysis across seeds and prompts and add causal tests, such as ablating the first-token position and patching activations layer by layer.</p>
        </div>
      </div>
    </div>
  </article>

  <!-- Mimir -->
  <article class="pj-card" id="project-mimir">
    <div class="pj-top pj-top--noimg">
      <div>
        <p class="pj-meta"><span class="pj-tag">Evaluation study</span>2026 · v0 complete · Python, Qwen2.5-3B</p>
        <h3 class="pj-title">Mimir v0 — Reasoning and hallucination in incident diagnosis</h3>
        <p class="pj-summary">A small controlled study of whether asking a model to reason in structured steps changes how often it hallucinates when diagnosing software incidents. The early result is non-monotonic: structure helped when ambiguity was low and hurt when it was high.</p>
        <p class="pj-result"><span>Result</span>Hallucination fell from 33% to 0% at low ambiguity and rose to 50% at high (12 trials, pilot scale).</p>
        <!-- Add when you have it: <p class="pj-links"><a href="PASTE_MIMIR_REPO_URL" target="_blank" rel="noopener noreferrer">GitHub ↗</a></p> -->
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-mimir"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-mimir" role="region" aria-label="Mimir v0 details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <h4>Problem</h4>
          <p>Incident diagnosis rewards careful reasoning, but fluent models can confidently invent causes the evidence doesn’t support. I wanted to know whether forcing structured diagnostic reasoning reduces that, and when it backfires.</p>
          <h4>What I built</h4>
          <p>A synthetic incident dataset built from real outage patterns (GitHub, Cloudflare, GitLab), varying in causal complexity and ambiguity; a four-metric evaluation framework covering accuracy, hallucination rate, evidence grounding and reasoning quality; and a deterministic, reproducible multi-run pipeline around Qwen2.5-3B comparing freeform and structured prompting.</p>
          <h4>What I found</h4>
          <p>Across 12 controlled trials (4 scenarios × 2 prompting conditions), structured reasoning cut hallucination from 33% to 0% under low ambiguity but raised it to 50% under high ambiguity. It improved reasoning quality (1.58 against 1.17 out of 2) at the cost of accuracy (16.7% against 25.0%). The failure modes I saw were premature hypothesis fixation and over-constrained reasoning.</p>
          <h4>Limits &amp; what I’d change</h4>
          <p>Twelve trials on a small synthetic dataset and one 3B model is pilot scale, so these results are hypotheses to test, not conclusions. The planned next phase adds retrieval (RAG) and a larger evaluation.</p>
        </div>
      </div>
    </div>
  </article>
</section>

<!-- ============ SYSTEMS & ENGINEERING ============ -->
<section class="pj-section" id="systems-engineering" aria-labelledby="h-systems">
  <h2 id="h-systems">Systems &amp; engineering</h2>
  <p class="pj-sub">Taking models out of notebooks.</p>

  <!-- Tapeloom -->
  <article class="pj-card" id="project-tapeloom">
    <div class="pj-top pj-top--noimg">
      <div>
        <p class="pj-meta"><span class="pj-tag">Systems</span>2026 · In progress · Python, NumPy</p>
        <h3 class="pj-title">Tapeloom</h3>
        <p class="pj-summary">A glass-box autodiff library for transformers: a tiny, NumPy-only reverse-mode autograd engine with exactly the operations a GPT needs, every backward pass derived by hand and checked with finite-difference gradient checks and parity tests against PyTorch as each operation lands. It is a teaching and verification tool, not a PyTorch replacement, so there is no GPU support and there are no speed claims.</p>
        <p class="pj-result"><span>Status</span>In progress; v0.1 not yet tagged.</p>
        <p class="pj-links"><a href="https://github.com/AdityaSinghDevs/tapeloom" target="_blank" rel="noopener noreferrer">GitHub ↗</a></p>
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-tapeloom"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-tapeloom" role="region" aria-label="Tapeloom details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <h4>Problem</h4>
          <p>Frameworks hide the backward pass behind an abstraction I haven’t taken apart. I want to understand, and be able to demonstrate, exactly how gradients flow through every operation a transformer uses.</p>
          <h4>What I’m building</h4>
          <p>The v0.1 scope is the core engine, the transformer’s operations and layers, a small GPT, SGD and AdamW, gradient checking, PyTorch parity tests, four diagnostic plots, two worked examples, derivation notes and CI, in a core of roughly 400–600 lines.</p>
          <h4>Where it stands</h4>
          <p>v0.1 is in progress. I’ll tag it once every operation passes both the gradient checks and the PyTorch parity tests.</p>
          <h4>Scope &amp; limits</h4>
          <p>Out of scope by design: GPU support, speed work, extra layers such as convolutions and RNNs, new optimisers, and anything not needed for a character-level GPT. After v0.1 is tagged, the next step is activation caching and patching hooks, an interpretability bridge for the causal experiments my papers still promise.</p>
        </div>
      </div>
    </div>
  </article>

  <!-- Tesseract -->
  <article class="pj-card" id="project-tesseract">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/tesseract.gif' | relative_url }}" alt="Text-to-3D mesh generated by Tesseract" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta"><span class="pj-tag">Systems</span>2025 · Completed · Python, PyTorch, Shape-E, FastAPI</p>
        <h3 class="pj-title">Tesseract — Text-to-3D inference system</h3>
        <p class="pj-summary">A text-to-3D generation system built to learn what separates a notebook demo from a service: OpenAI’s Shape-E behind an async FastAPI service and a config-driven CLI, with GPU/CPU fallback, latent caching and mesh export. A benchmarking study of the system was published in Towards AI.</p>
        <p class="pj-result"><span>Result</span>CPU inference about 330× slower than GPU; inference is 81–83% of end-to-end latency.</p>
        <p class="pj-links"><a href="https://github.com/AdityaSinghDevs/tesseract" target="_blank" rel="noopener noreferrer">GitHub ↗</a><a href="https://pub.towardsai.net/treating-ml-inference-as-a-system-not-a-function-call-0935e9781931" target="_blank" rel="noopener noreferrer">Towards AI article ↗</a></p>
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-tesseract"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-tesseract" role="region" aria-label="Tesseract details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <h4>Problem</h4>
          <p>Research models like Shape-E usually ship as fragile scripts that are hard to reproduce, integrate, or recover when something fails. I wanted to see what it takes to make one reliable, scriptable and usable through real interfaces.</p>
          <h4>What I built</h4>
          <p>A stateless, asynchronous FastAPI service for job-based generation, plus a CLI with explicit flags for prompts, batching, output formats and dry runs. It has YAML-driven configuration, structured logging, OBJ/PLY/GLB export, and latent caching so a failed decode or render resumes instead of restarting the diffusion run. Shape-E’s codebase was too tightly coupled to prune safely, so I vendored it whole and built clean boundaries around it.</p>
          <h4>What I found</h4>
          <p>Benchmarking the system, CPU inference was about 330× slower than GPU (6.06 s against 1,662 s), and inference accounted for 81–83% of end-to-end latency. Latency scaled linearly with batch size and sampling steps, and prompt complexity had a negligible effect.</p>
          <h4>Limits &amp; what I’d change</h4>
          <p>I evaluated system behaviour, not output quality, and had no quantitative mesh-quality metric; I judged meshes by inspection. The structure is container-friendly (Docker and Kubernetes compatible), but I have not run it under production load. Next time I’d define the quality metric before writing the pipeline.</p>
        </div>
      </div>
    </div>
  </article>

  <!-- Reddit-Persona -->
  <article class="pj-card" id="project-reddit-persona">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/reddit.png' | relative_url }}" alt="Reddit-Persona output showing a structured persona" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta"><span class="pj-tag">Systems</span>2025 · Completed · Python, PRAW, Streamlit, LLaMA-3.3-70B via Groq</p>
        <h3 class="pj-title">Reddit-Persona — Structured personas from Reddit activity</h3>
        <p class="pj-summary">An LLM pipeline that turns a Reddit user’s scattered public activity into structured, evidence-grounded personas, run from a CLI or a Streamlit interface. It began as a pre-interview internship assignment, and I extended it to study how chunking and output structure affect persona quality.</p>
        <p class="pj-result"><span>Result</span>Chunked prompting kept personas more distinct than one large prompt (qualitative; no benchmark).</p>
        <p class="pj-links"><a href="https://github.com/AdityaSinghDevs/Reddit-Persona" target="_blank" rel="noopener noreferrer">GitHub ↗</a></p>
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-reddit-persona"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-reddit-persona" role="region" aria-label="Reddit-Persona details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <h4>Problem</h4>
          <p>How do you turn a user’s posts and comments, spread across topics, tones and years, into a structured, interpretable persona without overwhelming the model or losing behavioural signal?</p>
          <h4>What I built</h4>
          <p>A modular pipeline that scrapes public activity with PRAW, filters deleted and low-signal content, splits it into topic-consistent chunks of about 2,000 characters, and sends each chunk to LLaMA-3.3-70B (via Groq) to produce a persona block with traits, motivations, frustrations, goals and supporting quotes. An optional ranking step picks the most insight-rich block and explains why.</p>
          <h4>What I found</h4>
          <p>Feeding all of a user’s activity into one prompt consistently degraded persona quality, while chunk-level reasoning preserved distinct behavioural signals. Generating several personas then raised a new problem, deciding which one to trust, which motivated the ranking step.</p>
          <h4>Limits &amp; what I’d change</h4>
          <p>Evaluation was qualitative: I compared personas across chunks and checked that traits were grounded in quotes, so there are no benchmark numbers. Because it builds profiles from real people’s data, I don’t host it publicly, and users supply their own API keys. It lacks advanced logging and configuration separation, which I addressed in later projects.</p>
        </div>
      </div>
    </div>
  </article>

  <!-- OpenVINO -->
  <article class="pj-card" id="project-openvino">
    <div class="pj-top pj-top--noimg">
      <div>
        <p class="pj-meta"><span class="pj-tag">Open source</span>December 2024 – February 2025 · Python</p>
        <h3 class="pj-title">OpenVINO &amp; Datumaro — Open-source contributions</h3>
        <p class="pj-summary">Contributions to Intel’s open-source OpenVINO ecosystem: restored broken experiment-logging integrations, and extended Datumaro’s video pipelines for memory-efficient frame selection.</p>
        <p class="pj-result"><span>Result</span>Logging integrations for Weights &amp; Biases, MLflow, TensorBoard and Comet restored.</p>
        <p class="pj-links"><a href="https://github.com/search?q=author%3AAdityaSinghDevs+%28org%3Aopenvinotoolkit+OR+org%3Aopen-edge-platform%29&amp;type=pullrequests" target="_blank" rel="noopener noreferrer">Pull requests ↗</a></p>
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-openvino"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-openvino" role="region" aria-label="OpenVINO and Datumaro details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <h4>Context</h4>
          <p>OpenVINO’s evaluation infrastructure had broken metric-logging pipelines, which made experiment tracking and reproducibility hard for distributed training workflows. Datumaro, Intel’s dataset-management framework, needed memory-efficient frame selection across multi-source video datasets.</p>
          <h4>What I did</h4>
          <p>I implemented external logger integrations (Weights &amp; Biases, MLflow, TensorBoard and Comet) that re-enabled experiment tracking, and extended Datumaro’s transformation pipelines to select frames across multi-source video datasets of more than 100k frames.</p>
          <h4>What I took from it</h4>
          <p>Navigating a large production codebase, and iterating through multiple rounds of maintainer review.</p>
        </div>
      </div>
    </div>
  </article>
</section>

<!-- ============ EARLY PROTOTYPES ============ -->
<section class="pj-section" id="early-prototypes" aria-labelledby="h-early">
  <h2 id="h-early">Early prototypes</h2>
  <p class="pj-sub">Built earlier in my degree. Rougher, and kept on purpose: this is where the habits in my later work started.</p>

  <!-- ORCA -->
  <article class="pj-card" id="project-orca">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/orca 1.png' | relative_url }}" alt="ORCA wearable vision glasses prototype" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta"><span class="pj-tag">Prototype</span>College research project · Python, OpenCV, PyTorch, ESP32-CAM</p>
        <h3 class="pj-title">ORCA v0 — Low-cost wearable vision aid</h3>
        <p class="pj-summary">ORCA (Omni-purpose Real-time Computer-vision Assistant) explores whether open-source vision models can be composed into a low-cost, privacy-preserving wearable aid for visually impaired users. An ESP32-CAM (about ₹800) streams video to a local machine that runs object detection, face recognition and depth estimation in parallel and returns visual and audio feedback.</p>
        <p class="pj-result"><span>Result</span>Roughly 8 FPS end to end on a consumer PC, fully local.</p>
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-orca"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-orca" role="region" aria-label="ORCA v0 details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <div class="pj-slider" role="group" aria-roledescription="carousel" aria-label="ORCA prototype images">
            <div class="pj-track" tabindex="0">
              <figure><img src="{{ '/images/orca 1.png' | relative_url }}" alt="ORCA wearable vision glasses prototype" loading="lazy" decoding="async"></figure>
              <figure><img src="{{ '/images/orca 2.png' | relative_url }}" alt="ORCA prototype, image 2" loading="lazy" decoding="async"></figure>
              <figure><img src="{{ '/images/orca 3.png' | relative_url }}" alt="ORCA prototype, image 3" loading="lazy" decoding="async"></figure>
              <figure><img src="{{ '/images/orca 4.png' | relative_url }}" alt="ORCA prototype, image 4" loading="lazy" decoding="async"></figure>
            </div>
          </div>
          <h4>Problem</h4>
          <p>Assistive smart glasses typically cost ₹1–3 lakh and depend on closed hardware and cloud inference. Could commodity hardware and open-source models deliver real-time, multi-purpose assistance locally?</p>
          <h4>What I built</h4>
          <p>A hybrid edge architecture: the ESP32-CAM streams frames over HTTP, and a local PC runs parallel pipelines for object detection (YOLOv10 or NanoDet), face detection and recognition (YuNet and S-Face), and monocular depth estimation (MiDaS or Depth Anything V2). It composes existing open-source models rather than training new ones. INT8 quantisation cut memory use by about 40–50% and allowed roughly 8 FPS end to end, with no cloud calls.</p>
          <h4>What I found</h4>
          <p>Measured end to end, the pipeline ran at roughly 8 FPS on a consumer PC with sub-second latency and no cloud calls. I also logged detection, face-recognition and depth figures during testing, but I no longer have the measurement setup documented, so I don't present them as results.</p>
          <h4>Limits</h4>
          <p>Performance degrades in low light, depth estimation adds significant latency, and configuration is partly hard-coded. It remains a prototype and would need more capable edge hardware to be truly wearable.</p>
          <p class="pj-look">Looking back: today I’d record how every number is measured as I go, centralise configuration and logging from the start (the gap that shaped Tesseract), and validate depth against known distances before quoting an error.</p>
        </div>
      </div>
    </div>
  </article>

  <!-- Vulkyrie -->
  <article class="pj-card" id="project-vulkyrie">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/vulkyrie 1.png' | relative_url }}" alt="Vulkyrie hardware setup with an ESP32 and colour sensor" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta"><span class="pj-tag">Prototype</span>College project &amp; hackathon · ESP32, TCS3200, scikit-learn</p>
        <h3 class="pj-title">Vulkyrie v1 — Edge-deployed contamination screening</h3>
        <p class="pj-summary">A field-deployable early-warning system for diclofenac contamination, a chemical linked to the collapse of India’s vulture population. A TCS3200 colour sensor on an ESP32 reads the colour of a chemical test, a pruned random forest reduced to threshold logic maps it to a risk level, and readings feed a web dashboard that maps contamination hotspots.</p>
        <p class="pj-result"><span>Result</span>Proof of concept on 24 samples; no held-out test set.</p>
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-vulkyrie"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-vulkyrie" role="region" aria-label="Vulkyrie v1 details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <div class="pj-slider" role="group" aria-roledescription="carousel" aria-label="Vulkyrie prototype images">
            <div class="pj-track" tabindex="0">
              <figure><img src="{{ '/images/vulkyrie 1.png' | relative_url }}" alt="Vulkyrie hardware setup with an ESP32 and colour sensor" loading="lazy" decoding="async"></figure>
              <figure><img src="{{ '/images/vulkyrie 2.png' | relative_url }}" alt="Vulkyrie prototype, image 2" loading="lazy" decoding="async"></figure>
            </div>
          </div>
          <h4>Problem</h4>
          <p>Laboratory tests cost roughly ₹600–₹1,200 per sample, which makes frequent field monitoring impractical. Can colour sensing plus lightweight machine learning work as a cheap early-warning screen on hardware under about ₹1,000?</p>
          <h4>What I built</h4>
          <p>I collected the data myself through physical chemical tests, trained a pruned random forest regressor (15 trees, depth 5) on RGB readings from the sensor, and translated it into threshold logic small enough for the ESP32. Predicted concentration maps to four risk levels: negative, low, moderate and high. A Node.js and Express API with PostgreSQL stores readings, and a React and Leaflet dashboard maps them geographically.</p>
          <h4>What I found</h4>
          <p>On 24 physically collected samples, expanded to 72 with controlled RGB-noise augmentation, predictions agreed qualitatively with known concentration levels. Hardware costs about ₹800–₹1,000 once, and each test about ₹100.</p>
          <h4>Limits</h4>
          <p>Evaluation was qualitative: I did not hold out a separate test set or report an error metric, so agreement with known concentrations shows the pipeline runs, not that it is accurate. This is a proof of concept for screening, not a validated detector, and it is not production-grade.</p>
          <p class="pj-look">Looking back: today I’d collect more than 24 samples, keep a held-out set that never touches augmentation, and report an actual error metric.</p>
        </div>
      </div>
    </div>
  </article>

  <!-- SkySentinel-X -->
  <article class="pj-card" id="project-skysentinel">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/skysentinel 1.png' | relative_url }}" alt="Micro-Doppler spectrograms used in SkySentinel-X" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta"><span class="pj-tag">Prototype</span>Smart India Hackathon · PyTorch, FastAI</p>
        <h3 class="pj-title">SkySentinel-X — Micro-Doppler bird-versus-drone classification</h3>
        <p class="pj-summary">A prototype that turns FMCW radar returns into micro-Doppler spectrograms (via STFT) and classifies aerial targets with a transfer-learned ResNet-50, reaching 94.71% accuracy on an 813-sample dataset, with the caveats below. It was built for a Smart India Hackathon problem statement and cleared the college-level selection round.</p>
        <p class="pj-result"><span>Result</span>94.71% accuracy on 813 spectrograms; split not checked for recording-level leakage.</p>
      </div>
    </div>
    <button class="pj-toggle" type="button" aria-expanded="false" aria-controls="pj-body-skysentinel"><span class="pj-toggle-label">Read more</span><span class="pj-chev" aria-hidden="true"></span></button>
    <div class="pj-collapse" id="pj-body-skysentinel" role="region" aria-label="SkySentinel-X details">
      <div class="pj-collapse-inner">
        <div class="pj-body">
          <h4>Problem</h4>
          <p>Low-altitude radar monitoring struggles to tell birds from small drones, and handcrafted-feature pipelines fail under real-world variability. Can time–frequency spectrograms of radar returns serve as a robust input for CNN-based classification of aerial targets?</p>
          <h4>What I built</h4>
          <p>A signal-processing-to-vision pipeline: STFT spectrograms treated as images; ResNet-50 transfer learning with fine-tuning limited to later layers; class-weighted cross-entropy with early stopping; and hierarchical inference that aggregates five classes (bird, drone, RC plane, long-blade rotor, short-blade rotor) into bird versus drone with a confidence estimate.</p>
          <h4>What I found</h4>
          <p>Overall accuracy was 94.71% with a macro F1 of 0.9479 on 813 labelled spectrograms. Biological and mechanical targets separated almost perfectly, and most confusion was between similar rotor configurations.</p>
          <h4>Limits</h4>
          <p>Splits were stratified by class, but I haven't checked whether spectrograms from the same recording ended up on both sides, so 94.71% may be optimistic: it shows the pipeline learns something, not how it would do on an unseen recording. It is also a notebook prototype, not a modular system.</p>
          <p class="pj-look">Looking back: today I’d split by recording session instead of by sample, augment only the training set, report per-class results on a properly held-out set, and move the notebook into a reproducible training script.</p>
        </div>
      </div>
    </div>
  </article>
</section>

<p class="pj-updated">Updated {{ page.last_updated | date: "%B %Y" }}</p>

</div><!-- /.pj-content -->
</div><!-- /.pj-layout -->
</div><!-- /.pj-inner -->
</div><!-- /.pj-page -->

<script>
(function () {
  var page = document.querySelector('.pj-page');
  if (!page) return;
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var behavior = reduce ? 'auto' : 'smooth';
  var cards = [].slice.call(page.querySelectorAll('.pj-card'));

  /* ---------- Full-width breakout: use the real viewport width (no scrollbar overflow) ---------- */
  function setVw() {
    page.style.setProperty('--pj-vw', document.documentElement.clientWidth + 'px');
  }
  setVw();
  window.addEventListener('resize', setVw);

  /* ---------- Expand / collapse ---------- */
  function setOpen(card, open) {
    var btn = card.querySelector('.pj-toggle');
    card.classList.toggle('is-open', open);
    btn.setAttribute('aria-expanded', open ? 'true' : 'false');
    btn.querySelector('.pj-toggle-label').textContent = open ? 'Read less' : 'Read more';
  }
  function collapse(card) {
    setOpen(card, false);
    if (card.getBoundingClientRect().top < 70) {
      card.scrollIntoView({ behavior: behavior, block: 'start' });
    }
  }
  cards.forEach(function (card) {
    var btn = card.querySelector('.pj-toggle');
    btn.addEventListener('click', function () {
      if (card.classList.contains('is-open')) { collapse(card); } else { setOpen(card, true); }
    });
    var inner = card.querySelector('.pj-collapse-inner');
    var close = document.createElement('button');
    close.type = 'button';
    close.className = 'pj-toggle pj-close';
    close.innerHTML = '<span class="pj-toggle-label">Read less</span><span class="pj-chev" aria-hidden="true"></span>';
    close.addEventListener('click', function () { collapse(card); });
    inner.appendChild(close);
  });

  /* ---------- Deep links: /projects/#project-x or ?project=x ---------- */
  function openFromLocation() {
    var id = null;
    var m = /^#(project-[\w-]+)/.exec(window.location.hash);
    if (m) { id = m[1]; }
    else {
      var p = new URLSearchParams(window.location.search).get('project');
      if (p) { id = 'project-' + p; }
    }
    if (!id) return;
    var card = document.getElementById(id);
    if (!card || !card.classList.contains('pj-card')) return;
    setOpen(card, true);
    setTimeout(function () { card.scrollIntoView({ behavior: behavior, block: 'start' }); }, 150);
  }
  openFromLocation();
  window.addEventListener('hashchange', openFromLocation);

  /* ---------- Left nav: smooth jump + active highlight ---------- */
  var nav = page.querySelector('.pj-nav');
  var navLinks = [].slice.call(nav.querySelectorAll('a[href^="#"]'));
  navLinks.forEach(function (a) {
    a.addEventListener('click', function (e) {
      var target = document.getElementById(a.getAttribute('href').slice(1));
      if (!target) return;
      e.preventDefault();
      target.scrollIntoView({ behavior: behavior, block: 'start' });
    });
  });
  var tracked = [].slice.call(page.querySelectorAll('.pj-section, .pj-card'));
  function linkFor(el) { return nav.querySelector('a[href="#' + el.id + '"]'); }
  var ticking = false;
  function updateActive() {
    ticking = false;
    var current = tracked[0];
    for (var i = 0; i < tracked.length; i++) {
      if (tracked[i].getBoundingClientRect().top <= 140) { current = tracked[i]; }
    }
    if (window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 4) {
      current = tracked[tracked.length - 1];
    }
    navLinks.forEach(function (a) { a.classList.remove('is-active', 'is-group-active'); });
    var link = linkFor(current);
    if (link) link.classList.add('is-active');
    var section = current.classList.contains('pj-section') ? current : current.closest('.pj-section');
    var head = section ? linkFor(section) : null;
    if (head && head !== link) head.classList.add('is-group-active');
  }
  window.addEventListener('scroll', function () {
    if (!ticking) { ticking = true; window.requestAnimationFrame(updateActive); }
  }, { passive: true });
  window.addEventListener('resize', updateActive);
  updateActive();

  /* ---------- Image sliders (2+ real images only) ---------- */
  [].forEach.call(page.querySelectorAll('.pj-slider'), function (slider) {
    var track = slider.querySelector('.pj-track');
    var slides = track.children;
    var n = slides.length;
    if (n < 2) return;

    var ui = document.createElement('div');
    ui.className = 'pj-slider-ui';
    var prev = document.createElement('button');
    prev.type = 'button'; prev.className = 'pj-arrow'; prev.setAttribute('aria-label', 'Previous image'); prev.textContent = '‹';
    var next = document.createElement('button');
    next.type = 'button'; next.className = 'pj-arrow'; next.setAttribute('aria-label', 'Next image'); next.textContent = '›';
    var dots = document.createElement('div');
    dots.className = 'pj-dots';
    var count = document.createElement('span');
    count.className = 'pj-count';
    count.setAttribute('aria-live', 'polite');

    var dotEls = [];
    for (var i = 0; i < n; i++) {
      (function (idx) {
        var d = document.createElement('button');
        d.type = 'button'; d.className = 'pj-dot';
        d.setAttribute('aria-label', 'Go to image ' + (idx + 1));
        d.addEventListener('click', function () { go(idx); });
        dots.appendChild(d); dotEls.push(d);
      })(i);
    }
    ui.appendChild(prev); ui.appendChild(dots); ui.appendChild(next); ui.appendChild(count);
    slider.appendChild(ui);

    function current() { return Math.round(track.scrollLeft / track.clientWidth); }
    function go(i) {
      i = Math.max(0, Math.min(n - 1, i));
      track.scrollTo({ left: i * track.clientWidth, behavior: behavior });
    }
    function sync() {
      var i = Math.max(0, Math.min(n - 1, current()));
      dotEls.forEach(function (d, k) { d.classList.toggle('is-on', k === i); });
      prev.disabled = i === 0;
      next.disabled = i === n - 1;
      count.textContent = (i + 1) + ' / ' + n;
    }
    prev.addEventListener('click', function () { go(current() - 1); });
    next.addEventListener('click', function () { go(current() + 1); });
    track.addEventListener('keydown', function (e) {
      if (e.key === 'ArrowLeft') { e.preventDefault(); go(current() - 1); }
      if (e.key === 'ArrowRight') { e.preventDefault(); go(current() + 1); }
    });
    var t = false;
    track.addEventListener('scroll', function () {
      if (!t) { t = true; window.requestAnimationFrame(function () { t = false; sync(); }); }
    }, { passive: true });
    window.addEventListener('resize', sync);
    sync();
  });
})();
</script>
{:/nomarkdown}