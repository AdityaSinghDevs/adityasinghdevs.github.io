---
layout: default
title: Projects | Aditya Pratap Singh
description: Research tools, systems and open-source contributions by Aditya Pratap Singh, from mechanistic interpretability tooling to ML inference systems, with early prototypes kept in on purpose.
sitemap: true
permalink: /projects/
last_updated: 2026-12-10
---

{::nomarkdown}
<style>
.pj-page{
  --pj-border:rgba(128,128,128,.35);
  --pj-surface:rgba(128,128,128,.08);
  --pj-muted:currentColor;
  max-width:860px;
  margin:0 auto;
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
.pj-page a:focus-visible,.pj-page summary:focus-visible{outline:2px solid currentColor;outline-offset:3px;border-radius:4px}
@media (prefers-reduced-motion:no-preference){html{scroll-behavior:smooth}}

.pj-page h1{margin:0 0 .6rem;font-family:inherit;font-size:2.4rem;font-weight:600;line-height:1.2;text-align:center}
.pj-lead{max-width:640px;margin:0 auto;font-size:1.15rem;line-height:1.65;text-align:center;color:var(--pj-muted)}

/* Index */
.pj-index{list-style:none;margin:2rem 0 0;padding:0;border-top:1px solid var(--pj-border)}
.pj-index li{border-bottom:1px solid var(--pj-border)}
.pj-index a{display:grid;grid-template-columns:78px 190px minmax(0,1fr) 100px;gap:14px;align-items:baseline;padding:10px 6px;color:inherit;text-decoration:none}
.pj-index a:hover{background:var(--pj-surface)}
.pj-i-year{font-size:.95rem;color:var(--pj-muted)}
.pj-i-name{font-weight:700;font-size:1.08rem}
.pj-i-line{font-size:1.02rem;color:var(--pj-muted)}
.pj-i-status{font-size:.92rem;text-align:right;color:var(--pj-muted)}

/* Sections */
.pj-section{margin-top:3rem;padding-top:2.2rem;border-top:1px solid var(--pj-border)}
.pj-section h2{margin:0 0 .25rem;font-family:inherit;font-size:1.9rem;font-weight:600;line-height:1.2}
.pj-sub{margin:0 0 1.3rem;font-size:1.08rem;color:var(--pj-muted)}

/* Cards */
.pj-card{margin:0 0 20px;padding:20px 22px;border:1px solid var(--pj-border);border-radius:8px;background:var(--pj-surface);box-shadow:0 2px 4px rgba(0,0,0,.05);scroll-margin-top:88px}
.pj-top{display:grid;grid-template-columns:200px minmax(0,1fr);gap:22px;align-items:start}
.pj-top--noimg{grid-template-columns:minmax(0,1fr)}
.pj-thumb{margin:0}
.pj-thumb img{display:block;width:100%;height:150px;object-fit:cover;border-radius:6px}
.pj-thumb--contain img{object-fit:contain;background:var(--pj-surface)}
.pj-meta{margin:0 0 2px;font-size:.95rem;color:var(--pj-muted)}
.pj-title{margin:0 0 8px;font-family:inherit;font-size:1.4rem;font-weight:700;line-height:1.3}
.pj-summary{margin:0 0 10px;font-size:1.08rem;line-height:1.6}
.pj-links{display:flex;flex-wrap:wrap;gap:6px 18px;margin:0;font-size:1.02rem}

/* Expandable detail */
.pj-more{margin-top:14px}
.pj-more summary{display:inline-flex;align-items:center;gap:6px;list-style:none;cursor:pointer;font-size:1.02rem;font-weight:600;text-decoration:underline;text-decoration-thickness:1px;text-underline-offset:4px}
.pj-more summary::-webkit-details-marker{display:none}
.pj-more summary::after{content:'▾';font-size:.85em}
.pj-more[open] summary::after{content:'▴'}
.pj-more .pj-less{display:none}
.pj-more[open] .pj-moretext{display:none}
.pj-more[open] .pj-less{display:inline}
.pj-body{margin-top:14px;padding-top:14px;border-top:1px solid var(--pj-border)}
.pj-body h4{margin:1.1rem 0 .3rem;font-family:inherit;font-size:1.1rem;font-style:italic;font-weight:600}
.pj-body h4:first-child{margin-top:0}
.pj-body p{margin:0 0 .8rem;font-size:1.05rem;line-height:1.65}
.pj-look{margin:1.1rem 0 0;padding:10px 14px;border-left:3px solid currentColor;background:var(--pj-surface);font-style:italic}
.pj-gallery{display:grid;grid-template-columns:repeat(auto-fill,minmax(170px,1fr));gap:10px;margin-top:14px}
.pj-gallery img{display:block;width:100%;height:120px;object-fit:cover;border-radius:6px}

.pj-updated{margin:3rem 0 0;font-size:.95rem;text-align:center;color:var(--pj-muted)}

@media (max-width:700px){
  .pj-page h1{font-size:2rem}
  .pj-top{grid-template-columns:1fr;gap:14px}
  .pj-thumb img{height:170px}
  .pj-index a{grid-template-columns:70px minmax(0,1fr)}
  .pj-i-line{grid-column:1/-1}
  .pj-i-status{display:none}
}
</style>

<div class="pj-page">

<h1>Projects</h1>
<p class="pj-lead">My papers live on the <a href="{{ site.baseurl }}/work/">Work</a> page. This is everything I’ve built, including the early prototypes, which I’ve kept in on purpose: they show where I started, and each one says what I’d do differently today.</p>

<ol class="pj-index" aria-label="All projects">
  <li><a href="#project-nanolens"><span class="pj-i-year">2026</span><span class="pj-i-name">NanoLens</span><span class="pj-i-line">A 25M-parameter transformer built for complete inspection</span><span class="pj-i-status">Released</span></a></li>
  <li><a href="#project-tapeloom"><span class="pj-i-year">2026</span><span class="pj-i-name">Tapeloom</span><span class="pj-i-line">NumPy-only autograd for transformers, derived by hand</span><span class="pj-i-status">In progress</span></a></li>
  <li><a href="#project-mimir"><span class="pj-i-year">2026</span><span class="pj-i-name">Mimir v0</span><span class="pj-i-line">Does structured reasoning change hallucination in incident diagnosis?</span><span class="pj-i-status">v0 complete</span></a></li>
  <li><a href="#project-tesseract"><span class="pj-i-year">2025</span><span class="pj-i-name">Tesseract</span><span class="pj-i-line">A text-to-3D inference system with an async API</span><span class="pj-i-status">Completed</span></a></li>
  <li><a href="#project-reddit-persona"><span class="pj-i-year">2025</span><span class="pj-i-name">Reddit-Persona</span><span class="pj-i-line">Structured personas from a Reddit history</span><span class="pj-i-status">Completed</span></a></li>
  <li><a href="#project-openvino"><span class="pj-i-year">2024–25</span><span class="pj-i-name">OpenVINO &amp; Datumaro</span><span class="pj-i-line">Logging integrations and video pipelines in Intel’s ecosystem</span><span class="pj-i-status">Contributed</span></a></li>
  <li><a href="#project-skysentinel"><span class="pj-i-year">Earlier</span><span class="pj-i-name">SkySentinel-X</span><span class="pj-i-line">Bird-versus-drone classification from radar spectrograms</span><span class="pj-i-status">Prototype</span></a></li>
  <li><a href="#project-orca"><span class="pj-i-year">Earlier</span><span class="pj-i-name">ORCA v0</span><span class="pj-i-line">A low-cost wearable vision aid</span><span class="pj-i-status">Prototype</span></a></li>
  <li><a href="#project-vulkyrie"><span class="pj-i-year">Earlier</span><span class="pj-i-name">Vulkyrie v1</span><span class="pj-i-line">Low-cost contamination screening on an ESP32</span><span class="pj-i-status">Prototype</span></a></li>
</ol>

<!-- ===================== RESEARCH TOOLS ===================== -->
<section class="pj-section" id="research-tools">
  <h2>Research tools &amp; experiments</h2>
  <p class="pj-sub">Built to study models, and to check my own claims.</p>

  <article class="pj-card" id="project-nanolens">
    <div class="pj-top">
      <figure class="pj-thumb pj-thumb--contain"><img src="{{ '/images/work/at-the-threshold.svg' | relative_url }}" alt="Attention circuit distribution across the layers of NanoLens, from the At the Threshold preprint" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta">2026 · Weights released · Python, PyTorch</p>
        <h3 class="pj-title">NanoLens</h3>
        <p class="pj-summary">A 25M-parameter, decoder-only transformer trained at the character level on Dostoevsky, built so that every attention head and hidden state can be inspected in a single forward pass. It is the model behind my preprint <em>At the Threshold</em>. The architecture is inspired by nanoGPT, with the underlying components reimplemented.</p>
        <p class="pj-links"><a href="https://github.com/AdityaSinghDevs/nanolens" target="_blank" rel="noopener noreferrer">GitHub ↗</a><a href="{{ site.baseurl }}/work/at-the-threshold.html">Write-up →</a><a href="https://doi.org/10.5281/zenodo.21812447" target="_blank" rel="noopener noreferrer">Preprint (Zenodo) ↗</a></p>
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
      <div class="pj-body">
        <h4>Problem</h4>
        <p>Interpretability work on large models can only ever sample a few heads. I wanted a model small enough to inspect completely, every head in every layer, but large enough to develop real structure, so I could test whether attention analysis and hidden-state analysis tell the same story.</p>
        <h4>What I built</h4>
        <p>A modular 8-layer, 8-head, 512-dimension transformer (25.4M parameters) with a 100-character vocabulary, trained for 5,000 steps on about 4.4M characters of Dostoevsky with AdamW and a cosine learning-rate schedule. A YAML-driven configuration lets the architecture scale. Inspection works two ways at once: attention maps are pulled out of every head, and PyTorch forward hooks push hidden states out of each block, so all 64 heads and 8 hidden-state tensors come from one forward pass without modifying the model code. The checkpoint, configs and tooling are released for one-command reproduction.</p>
        <h4>What I found</h4>
        <p>Using it, I sorted the 64 heads into six circuit types and found converging evidence for a computational threshold at Layer 3 (see <a href="{{ site.baseurl }}/work/at-the-threshold.html">At the Threshold</a>). Validation loss finished close to training loss (1.114 against 1.061), so the model was not simply memorising its corpus.</p>
        <h4>Limits &amp; what I’d change</h4>
        <p>It is one model and one checkpoint, analysed mostly on a single inspection sentence, and I labelled the head taxonomy by hand. Next I’d repeat the analysis across seeds and prompts and add causal tests, such as ablating the first-token position and patching activations layer by layer.</p>
      </div>
    </details>
  </article>

  <article class="pj-card" id="project-tapeloom">
    <div class="pj-top pj-top--noimg">
      <div>
        <p class="pj-meta">2026 · In progress · Python, NumPy</p>
        <h3 class="pj-title">Tapeloom</h3>
        <p class="pj-summary">A glass-box autodiff library for transformers: a tiny, NumPy-only reverse-mode autograd engine with exactly the operations a GPT needs. Every backward pass is derived by hand, implemented, then verified with finite-difference gradient checks and parity tests against PyTorch. It is a teaching and verification tool, not a PyTorch replacement, so there is no GPU support and there are no speed claims.</p>
        <p class="pj-links"><a href="https://github.com/AdityaSinghDevs/tapeloom" target="_blank" rel="noopener noreferrer">GitHub ↗</a></p>
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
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
    </details>
  </article>

  <article class="pj-card" id="project-mimir">
    <div class="pj-top pj-top--noimg">
      <div>
        <p class="pj-meta">2026 · v0 complete · Python, Qwen2.5-3B</p>
        <h3 class="pj-title">Mimir v0 — Reasoning and hallucination in incident diagnosis</h3>
        <p class="pj-summary">A small controlled study of whether asking a model to reason in structured steps changes how often it hallucinates when diagnosing software incidents. I built a synthetic incident dataset from real outage patterns, a four-metric evaluation framework, and a reproducible pipeline around Qwen2.5-3B. The early result is non-monotonic: structure helped when ambiguity was low and hurt when it was high.</p>
        <!-- Add when you have it: <p class="pj-links"><a href="PASTE_MIMIR_REPO_URL" target="_blank" rel="noopener noreferrer">GitHub ↗</a></p> -->
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
      <div class="pj-body">
        <h4>Problem</h4>
        <p>Incident diagnosis rewards careful reasoning, but fluent models can confidently invent causes the evidence doesn’t support. I wanted to know whether forcing structured diagnostic reasoning reduces that, and when it backfires.</p>
        <h4>What I built</h4>
        <p>A synthetic dataset of incident scenarios modelled on real outages (GitHub, Cloudflare, GitLab), varying in causal complexity and ambiguity; four metrics covering accuracy, hallucination rate, evidence grounding and reasoning quality; and a deterministic, multi-run evaluation pipeline comparing freeform and structured prompting.</p>
        <h4>What I found</h4>
        <p>Across 12 controlled trials (4 scenarios × 2 prompting conditions), structured reasoning cut hallucination from 33% to 0% under low ambiguity but raised it to 50% under high ambiguity. It improved reasoning quality (1.58 against 1.17 out of 2) at the cost of accuracy (16.7% against 25.0%). The failure modes I saw were premature hypothesis fixation and over-constrained reasoning.</p>
        <h4>Limits &amp; what I’d change</h4>
        <p>Twelve trials on a small synthetic dataset and one 3B model is pilot scale, so these results are hypotheses to test, not conclusions. The planned next phase adds retrieval (RAG) and a larger evaluation.</p>
      </div>
    </details>
  </article>
</section>

<!-- ===================== SYSTEMS ===================== -->
<section class="pj-section" id="systems">
  <h2>Systems &amp; engineering</h2>
  <p class="pj-sub">Taking models out of notebooks.</p>

  <article class="pj-card" id="project-tesseract">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/tesseract.gif' | relative_url }}" alt="Text-to-3D mesh generated by Tesseract" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta">2025 · Completed · Python, PyTorch, Shape-E, FastAPI</p>
        <h3 class="pj-title">Tesseract — Text-to-3D inference system</h3>
        <p class="pj-summary">A text-to-3D generation system built to learn what separates a notebook demo from a service. It wraps OpenAI’s Shape-E behind an async FastAPI service and a config-driven CLI, with device-aware GPU/CPU fallback, latent caching and mesh export. A benchmarking study of the system was published in Towards AI.</p>
        <p class="pj-links"><a href="https://github.com/AdityaSinghDevs/tesseract" target="_blank" rel="noopener noreferrer">GitHub ↗</a><a href="https://pub.towardsai.net/treating-ml-inference-as-a-system-not-a-function-call-0935e9781931" target="_blank" rel="noopener noreferrer">Towards AI article ↗</a></p>
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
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
    </details>
  </article>

  <article class="pj-card" id="project-reddit-persona">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/reddit.png' | relative_url }}" alt="Reddit-Persona output showing a structured persona" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta">2025 · Completed · Python, PRAW, Streamlit, LLaMA-3.3-70B via Groq</p>
        <h3 class="pj-title">Reddit-Persona — Structured personas from Reddit activity</h3>
        <p class="pj-summary">An LLM pipeline that turns a Reddit user’s scattered public activity into structured, evidence-grounded personas. It began as a pre-interview internship assignment, and I extended it to study how chunking and output structure affect persona quality. It runs from a CLI or a Streamlit interface.</p>
        <p class="pj-links"><a href="https://github.com/AdityaSinghDevs/Reddit-Persona" target="_blank" rel="noopener noreferrer">GitHub ↗</a></p>
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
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
    </details>
  </article>
</section>

<!-- ===================== OPEN SOURCE ===================== -->
<section class="pj-section" id="open-source">
  <h2>Open source</h2>
  <p class="pj-sub">Working inside someone else’s codebase, under review.</p>

  <article class="pj-card" id="project-openvino">
    <div class="pj-top pj-top--noimg">
      <div>
        <p class="pj-meta">December 2024 – February 2025 · Python</p>
        <h3 class="pj-title">OpenVINO &amp; Datumaro — Open-source contributions</h3>
        <p class="pj-summary">Contributions to Intel’s open-source OpenVINO ecosystem: restored broken experiment-logging integrations, and extended Datumaro’s video pipelines for memory-efficient frame selection.</p>
        <p class="pj-links"><a href="https://github.com/search?q=author%3AAdityaSinghDevs+org%3Aopenvinotoolkit&amp;type=pullrequests" target="_blank" rel="noopener noreferrer">Pull requests ↗</a></p>
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
      <div class="pj-body">
        <h4>Context</h4>
        <p>OpenVINO’s evaluation infrastructure had broken metric-logging pipelines, which made experiment tracking and reproducibility hard for distributed training workflows. Datumaro, Intel’s dataset-management framework, needed memory-efficient frame selection across multi-source video datasets.</p>
        <h4>What I did</h4>
        <p>I implemented external logger integrations (Weights &amp; Biases, MLflow, TensorBoard and Comet) that re-enabled experiment tracking, and extended Datumaro’s transformation pipelines to select frames across multi-source video datasets of more than 100k frames.</p>
        <h4>What I took from it</h4>
        <p>Navigating a large production codebase, and iterating through multiple rounds of maintainer review.</p>
      </div>
    </details>
  </article>
</section>

<!-- ===================== EARLY PROTOTYPES ===================== -->
<section class="pj-section" id="early-prototypes">
  <h2>Early prototypes</h2>
  <p class="pj-sub">Built earlier in my degree. Rougher, and kept on purpose: this is where the habits in my later work started.</p>

  <article class="pj-card" id="project-skysentinel">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/skysentinel 1.png' | relative_url }}" alt="Micro-Doppler spectrograms used in SkySentinel-X" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta">Smart India Hackathon · Research prototype · PyTorch, FastAI</p>
        <h3 class="pj-title">SkySentinel-X — Micro-Doppler bird-versus-drone classification</h3>
        <p class="pj-summary">A prototype that turns FMCW radar returns into micro-Doppler spectrograms (via STFT) and classifies aerial targets with a transfer-learned ResNet-50. It reached 94.71% accuracy on an 813-sample dataset, with the caveats below. It was built for a Smart India Hackathon problem statement and cleared the college-level selection round.</p>
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
      <div class="pj-body">
        <h4>Problem</h4>
        <p>Low-altitude radar monitoring struggles to tell birds from small drones, and handcrafted-feature pipelines fail under real-world variability. Can time–frequency spectrograms of radar returns serve as a robust input for CNN-based classification of aerial targets?</p>
        <h4>What I built</h4>
        <p>A signal-processing-to-vision pipeline: STFT spectrograms treated as images; ResNet-50 transfer learning with fine-tuning limited to later layers; class-weighted cross-entropy with early stopping; and hierarchical inference that aggregates five classes (bird, drone, RC plane, long-blade rotor, short-blade rotor) into bird versus drone with a confidence estimate.</p>
        <h4>What I found</h4>
        <p>Overall accuracy was 94.71% with a macro F1 of 0.9479 on 813 labelled spectrograms. Biological and mechanical targets separated almost perfectly, and most confusion was between similar rotor configurations.</p>
        <h4>Limits</h4>
        <p>Splits were stratified by class, but with only 813 samples I have not verified that samples from the same recording stay on one side of the split, so the headline figure may be optimistic. It is also a notebook prototype, not a modular system.</p>
        <p class="pj-look">Looking back: today I’d split by recording session instead of by sample, report per-class results on a properly held-out set, and move the notebook into a reproducible training script.</p>
      </div>
    </details>
  </article>

  <article class="pj-card" id="project-orca">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/orca 1.png' | relative_url }}" alt="ORCA wearable vision glasses prototype" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta">College research project · Prototype · Python, OpenCV, PyTorch, ESP32-CAM</p>
        <h3 class="pj-title">ORCA v0 — Low-cost wearable vision aid</h3>
        <p class="pj-summary">ORCA (Omni-purpose Real-time Computer-vision Assistant) explores whether open-source vision models can be composed into a low-cost, privacy-preserving wearable aid for visually impaired users. An ESP32-CAM (about ₹800) streams video to a local machine that runs object detection, face recognition and depth estimation in parallel and returns visual and audio feedback.</p>
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
      <div class="pj-body">
        <h4>Problem</h4>
        <p>Assistive smart glasses typically cost ₹1–3 lakh and depend on closed hardware and cloud inference. Could commodity hardware and open-source models deliver real-time, multi-purpose assistance locally?</p>
        <h4>What I built</h4>
        <p>A hybrid edge architecture: the ESP32-CAM streams frames over HTTP, and a local PC runs parallel pipelines for object detection (YOLOv10 or NanoDet), face detection and recognition (YuNet and S-Face), and monocular depth estimation (MiDaS or Depth Anything V2). It composes existing open-source models rather than training new ones. INT8 quantisation cut memory use by about 40–50% and allowed roughly 8 FPS end to end, with no cloud calls.</p>
        <h4>What I found</h4>
        <p>Approximate figures from my own testing: about 93% mAP for object detection on COCO classes, about 90% face-detection and 87% face-recognition accuracy on a local dataset, depth error of about ±10 cm between 0.5 and 3 m, and roughly 8 FPS end to end.</p>
        <h4>Limits</h4>
        <p>Performance degrades in low light, depth estimation adds significant latency, and configuration is partly hard-coded. It remains a prototype and would need more capable edge hardware to be truly wearable.</p>
        <p class="pj-look">Looking back: today I’d record how every number is measured as I go, centralise configuration and logging from the start (the gap that shaped Tesseract), and validate depth against known distances before quoting an error.</p>
        <div class="pj-gallery">
          <img src="{{ '/images/orca 2.png' | relative_url }}" alt="ORCA prototype, image 2" loading="lazy" decoding="async">
          <img src="{{ '/images/orca 3.png' | relative_url }}" alt="ORCA prototype, image 3" loading="lazy" decoding="async">
          <img src="{{ '/images/orca 4.png' | relative_url }}" alt="ORCA prototype, image 4" loading="lazy" decoding="async">
        </div>
      </div>
    </details>
  </article>

  <article class="pj-card" id="project-vulkyrie">
    <div class="pj-top">
      <figure class="pj-thumb"><img src="{{ '/images/vulkyrie 1.png' | relative_url }}" alt="Vulkyrie hardware setup with an ESP32 and colour sensor" loading="lazy" decoding="async"></figure>
      <div>
        <p class="pj-meta">College project &amp; hackathon · Prototype · ESP32, TCS3200, scikit-learn</p>
        <h3 class="pj-title">Vulkyrie v1 — Edge-deployed contamination screening</h3>
        <p class="pj-summary">A field-deployable early-warning system for diclofenac contamination, a chemical linked to the collapse of India’s vulture population. A TCS3200 colour sensor on an ESP32 reads the colour of a chemical test, a pruned random forest reduced to threshold logic maps it to a risk level, and readings feed a web dashboard that maps contamination hotspots.</p>
      </div>
    </div>
    <details class="pj-more">
      <summary><span class="pj-moretext">Read more</span><span class="pj-less">Read less</span></summary>
      <div class="pj-body">
        <h4>Problem</h4>
        <p>Laboratory tests cost roughly ₹600–₹1,200 per sample, which makes frequent field monitoring impractical. Can colour sensing plus lightweight machine learning work as a cheap early-warning screen on hardware under about ₹1,000?</p>
        <h4>What I built</h4>
        <p>I collected the data myself through physical chemical tests, trained a pruned random forest regressor (15 trees, depth 5) on RGB readings from the sensor, and translated it into threshold logic small enough for the ESP32. Predicted concentration maps to four risk levels: negative, low, moderate and high. A Node.js and Express API with PostgreSQL stores readings, and a React and Leaflet dashboard maps them geographically.</p>
        <h4>What I found</h4>
        <p>On 24 physically collected samples, expanded to 72 with controlled RGB-noise augmentation, predictions agreed qualitatively with known concentration levels and stayed stable under lighting variation. Hardware costs about ₹800–₹1,000 once, and each test about ₹100.</p>
        <h4>Limits</h4>
        <p>Evaluation was qualitative: I did not hold out a separate test set or report an error metric, so this is a proof of concept for screening and not a validated detector. It is not production-grade.</p>
        <p class="pj-look">Looking back: today I’d collect more than 24 samples, keep a held-out set that never touches augmentation, and report an actual error metric.</p>
        <div class="pj-gallery">
          <img src="{{ '/images/vulkyrie 2.png' | relative_url }}" alt="Vulkyrie prototype, image 2" loading="lazy" decoding="async">
        </div>
      </div>
    </details>
  </article>
</section>

<p class="pj-updated">Updated {{ page.last_updated | date: "%B %Y" }}</p>

</div>

<script>
(function () {
  var id = new URLSearchParams(window.location.search).get('project');
  if (!id) return;
  var card = document.getElementById('project-' + id);
  if (!card) return;
  var d = card.querySelector('details');
  if (d) d.open = true;
  setTimeout(function () { card.scrollIntoView({ behavior: 'smooth', block: 'start' }); }, 150);
})();
</script>
{:/nomarkdown}