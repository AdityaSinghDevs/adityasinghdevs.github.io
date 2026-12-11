---
layout: default
title: Publications | Aditya Pratap Singh
description: Preprints, manuscripts, write-ups and talks by Aditya Pratap Singh on mechanistic interpretability, persona representations and evaluation awareness in language models.
sitemap: true
permalink: /publications/
last_updated: 2026-12-11
redirect_from:
  - /talks/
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
      "name": "Publications",
      "item": "https://adityasinghdevs.github.io/publications/"
    }
  ]
}
</script>

{::nomarkdown}
<style>
.pb-page{
  --pb-border:rgba(128,128,128,.35);
  --pb-surface:rgba(128,128,128,.08);
  --pb-muted:currentColor;
  /* break out of the theme's narrow column (same approach as the Projects page) */
  width:var(--pb-vw,100vw);
  max-width:none;
  margin-left:calc(50% - var(--pb-vw,100vw) / 2);
  padding:32px 20px 72px;
  font-family:'Alegreya',Georgia,'Times New Roman',serif;
  line-height:1.65;
  box-sizing:border-box;
}
@supports (color: color-mix(in srgb, red, blue)){
  .pb-page{
    --pb-border:color-mix(in srgb, currentColor 15%, transparent);
    --pb-surface:color-mix(in srgb, currentColor 3%, transparent);
    --pb-muted:color-mix(in srgb, currentColor 72%, transparent);
  }
}
.pb-page *{box-sizing:border-box}
.pb-inner{max-width:1280px;margin:0 auto}
.pb-page a:focus-visible,.pb-page summary:focus-visible,.pb-page button:focus-visible,.pb-track:focus-visible{outline:2px solid currentColor;outline-offset:3px;border-radius:4px}
@media (prefers-reduced-motion:no-preference){html{scroll-behavior:smooth}}

.pb-page h1{margin:0 0 .6rem;font-family:inherit;font-size:2.4rem;font-weight:600;line-height:1.2;text-align:center}
.pb-lead{max-width:620px;margin:0 auto;font-size:1.15rem;line-height:1.65;text-align:center;color:var(--pb-muted)}

/* ---------- layout: index in the left margin, entries centred ---------- */
.pb-layout{
  display:grid;
  grid-template-columns:minmax(180px,1fr) minmax(0,760px) minmax(180px,1fr);
  column-gap:32px;
  margin-top:2.6rem;
  align-items:start;
}
.pb-nav{grid-column:1;justify-self:start;width:100%;max-width:215px;position:sticky;top:88px;max-height:calc(100vh - 110px);overflow-y:auto;padding-right:4px;font-size:1rem}
.pb-content{grid-column:2;min-width:0}

.pb-nav-label{margin:0 0 12px;font-size:.78rem;letter-spacing:.12em;text-transform:uppercase;color:var(--pb-muted)}
.pb-nav-group{margin:0 0 20px}
.pb-nav ul{list-style:none;margin:0;padding:0}
.pb-nav a{color:inherit;text-decoration:none}
.pb-nav-head{display:block;padding:4px 0 4px 12px;border-left:2px solid transparent;font-weight:700;font-size:1.02rem;line-height:1.3;color:var(--pb-muted)}
.pb-nav-head.is-active,.pb-nav-head.is-group-active{color:inherit}
.pb-nav-head.is-active{border-left-color:currentColor}
.pb-nav ul a{display:block;padding:3px 0 3px 12px;border-left:2px solid var(--pb-border);color:var(--pb-muted);line-height:1.35;transition:color .2s ease,border-color .2s ease}
.pb-nav ul a:hover{color:inherit}
.pb-nav ul a.is-active{color:inherit;font-weight:700;border-left-color:currentColor}

/* ---------- sections ---------- */
.pb-section{scroll-margin-top:88px}
.pb-section + .pb-section{margin-top:3rem;padding-top:2.2rem;border-top:1px solid var(--pb-border)}
.pb-section h2{margin:0 0 .25rem;font-family:inherit;font-size:1.9rem;font-weight:600;line-height:1.2}
.pb-sub{margin:0 0 1rem;font-size:1.08rem;color:var(--pb-muted)}
.pb-list{list-style:none;margin:1rem 0 0;padding:0}

/* ---------- entries: flat, separated by hairlines ---------- */
.pb-item{padding:22px 0;border-bottom:1px solid var(--pb-border);scroll-margin-top:88px}
.pb-item:first-child{padding-top:6px}
.pb-item:last-child{border-bottom:0}

.pb-pills{display:flex;flex-wrap:wrap;align-items:center;gap:6px 8px;margin:0 0 8px}
.pb-pill{display:inline-block;padding:0 9px;border:1px solid var(--pb-border);border-radius:999px;font-size:.82rem;letter-spacing:.03em;line-height:1.7;white-space:nowrap;color:var(--pb-muted)}
.pb-pill--type{border-color:currentColor;color:inherit;font-weight:600}
.pb-date{font-size:.92rem;color:var(--pb-muted)}

.pb-title{margin:0 0 4px;font-family:inherit;font-size:1.28rem;font-weight:700;line-height:1.35}
.pb-authors{margin:0;font-size:1.05rem}
.pb-venue{margin:0;font-size:1.02rem;font-style:italic;color:var(--pb-muted)}
.pb-text{margin:8px 0 0;font-size:1.05rem}
.pb-links{display:flex;flex-wrap:wrap;gap:6px 18px;margin:12px 0 0;font-size:1.02rem}
.pb-page .pb-item a,.pb-page .pb-lead a{text-underline-offset:3px}

/* ---------- expandable bits ---------- */
.pb-det{margin-top:10px}
.pb-det summary{display:inline-flex;align-items:center;gap:6px;list-style:none;cursor:pointer;font-size:1rem;font-weight:600;text-decoration:underline;text-decoration-thickness:1px;text-underline-offset:4px}
.pb-det summary::-webkit-details-marker{display:none}
.pb-det summary::after{content:'▾';font-size:.85em}
.pb-det[open] summary::after{content:'▴'}
.pb-det[open] > :not(summary){animation:pbIn .28s ease}
@keyframes pbIn{from{opacity:0;transform:translateY(-4px)}to{opacity:1;transform:none}}
.pb-det p{margin:10px 0 0;padding:2px 0 2px 14px;border-left:2px solid var(--pb-border);font-size:1.02rem}
.pb-det pre{margin:10px 0 0;padding:12px 14px;border:1px solid var(--pb-border);border-radius:4px;font-size:.85rem;line-height:1.5;white-space:pre-wrap;overflow-wrap:anywhere}
.pb-copy{margin-top:8px;padding:2px 12px;border:1px solid var(--pb-border);border-radius:4px;background:none;color:inherit;font:inherit;font-size:.92rem;cursor:pointer}
.pb-copy:hover{border-color:currentColor}

/* ---------- photo carousel (used only if you uncomment the markup in the Talks section) ---------- */
.pb-gallery-title{margin:2rem 0 .6rem;font-family:inherit;font-size:1.3rem;font-weight:600}
.pb-slider{margin:0 0 1rem}
.pb-track{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-width:none;-webkit-overflow-scrolling:touch}
.pb-track::-webkit-scrollbar{display:none}
.pb-track figure{flex:0 0 100%;margin:0;scroll-snap-align:center}
.pb-track img{display:block;width:100%;max-height:400px;object-fit:contain;border-radius:4px;border:1px solid var(--pb-border)}
.pb-track figcaption{padding:8px 2px 0;font-size:.98rem;line-height:1.5;color:var(--pb-muted)}
.pb-slider-ui{display:flex;align-items:center;justify-content:center;gap:12px;margin-top:10px}
.pb-arrow{width:30px;height:30px;padding:0;border:1px solid var(--pb-border);border-radius:50%;background:none;color:inherit;font:inherit;line-height:1;cursor:pointer}
.pb-arrow:hover:not(:disabled){border-color:currentColor}
.pb-arrow:disabled{opacity:.35;cursor:default}
.pb-dots{display:flex;gap:8px}
.pb-dot{width:9px;height:9px;padding:0;border:1px solid currentColor;border-radius:50%;background:none;cursor:pointer;opacity:.5;transition:opacity .2s ease,background .2s ease}
.pb-dot.is-on{background:currentColor;opacity:1}
.pb-count{min-width:3.2em;text-align:center;font-size:.92rem;color:var(--pb-muted)}

.pb-updated{margin:3rem 0 0;font-size:.95rem;text-align:center;color:var(--pb-muted)}

@media (prefers-reduced-motion:reduce){
  .pb-det[open] > :not(summary){animation:none}
  .pb-nav ul a,.pb-dot{transition:none}
}

/* ---------- narrower screens: index becomes pills above the entries ---------- */
@media (max-width:1000px){
  .pb-layout{grid-template-columns:minmax(0,1fr);gap:0;margin-top:1.8rem}
  .pb-nav,.pb-content{grid-column:auto;max-width:760px;margin-left:auto;margin-right:auto;width:100%}
  .pb-nav{position:static;max-height:none;overflow:visible;margin-bottom:1.8rem;padding:0}
  .pb-nav-group{margin:0 0 10px}
  .pb-nav-head{padding:0;border:0;margin-bottom:4px;font-size:.78rem;letter-spacing:.12em;text-transform:uppercase;font-weight:600}
  .pb-nav-head.is-active{border:0}
  .pb-nav ul{display:flex;flex-wrap:nowrap;gap:8px;overflow-x:auto;padding-bottom:6px}
  .pb-nav ul a{border:1px solid var(--pb-border);border-radius:999px;padding:3px 12px;white-space:nowrap;font-size:.95rem}
  .pb-nav ul a.is-active{border-color:currentColor}
}
@media (max-width:700px){
  .pb-page h1{font-size:2rem}
}
</style>

<div class="pb-page">
<div class="pb-inner">

<h1>Publications</h1>
<p class="pb-lead">Papers, write-ups and talks, with the status of each stated plainly. Nothing here has been peer reviewed yet. Code and the web versions of the papers are on the <a href="{{ site.baseurl }}/work/">Work</a> page.</p>

<div class="pb-layout">

<!-- ===================== LEFT INDEX ===================== -->
<nav class="pb-nav" aria-label="On this page">
  <p class="pb-nav-label">On this page</p>
  <div class="pb-nav-group">
    <a class="pb-nav-head" href="#preprints">Preprints &amp; manuscripts</a>
    <ul>
      <li><a href="#at-the-threshold">At the Threshold</a></li>
      <li><a href="#mirror-not-mask">Mirror, Not Mask</a></li>
    </ul>
  </div>
  <div class="pb-nav-group">
    <a class="pb-nav-head" href="#writeups">Write-ups &amp; articles</a>
    <ul>
      <li><a href="#proteus">Proteus</a></li>
      <li><a href="#towards-ai">Towards AI article</a></li>
    </ul>
  </div>
  <div class="pb-nav-group">
    <a class="pb-nav-head" href="#talks">Talks &amp; teaching</a>
    <ul>
      <li><a href="#talk-epoch">EPOCH 2</a></li>
      <li><a href="#talk-synapse">SYNAPSE</a></li>
      <li><a href="#talk-neo-impulse">NEO-IMPULSE</a></li>
    </ul>
  </div>
</nav>

<!-- ===================== CONTENT ===================== -->
<div class="pb-content">

<!-- ================= PREPRINTS & MANUSCRIPTS ================= -->
<section class="pb-section" id="preprints" aria-labelledby="h-preprints">
  <h2 id="h-preprints">Preprints &amp; manuscripts</h2>
  <ul class="pb-list">

    <li class="pb-item" id="at-the-threshold">
      <div class="pb-pills">
        <span class="pb-pill pb-pill--type">Preprint</span>
        <span class="pb-pill">Not peer reviewed</span>
        <span class="pb-date">August 2026</span>
      </div>
      <h3 class="pb-title">At the Threshold: Tracing Computational Hierarchy through Convergent Evidence in a Small Transformer</h3>
      <p class="pb-authors">Singh, A. P.</p>
      <p class="pb-venue">Zenodo · doi:10.5281/zenodo.21812447</p>
      <p class="pb-links">
        <a href="https://doi.org/10.5281/zenodo.21812447" target="_blank" rel="noopener noreferrer">DOI / PDF ↗</a>
        <a href="{{ site.baseurl }}/work/at-the-threshold.html">Web version →</a>
        <a href="https://github.com/AdityaSinghDevs/nanolens" target="_blank" rel="noopener noreferrer">Code ↗</a>
      </p>
      <details class="pb-det">
        <summary>Summary</summary>
        <p>All 64 attention heads of a 25M-parameter, character-level transformer are sorted into six circuit types, and a Behavioral Complexity Index and Shannon entropy summarise how head roles change with depth. Hidden-state norm, update size and direction analyses independently point to the same computational threshold at Layer 3. The paper weighs the result against alternative explanations (compression valleys, outlier dimensions, massive activations) and states that the study is observational, not causal.</p>
      </details>
      <details class="pb-det">
        <summary>BibTeX</summary>
<pre id="pb-bib-threshold">@misc{singh2026threshold,
  author    = {Singh, Aditya Pratap},
  title     = {At the Threshold: Tracing Computational Hierarchy through Convergent Evidence in a Small Transformer},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.21812447}
}</pre>
        <button type="button" class="pb-copy" data-copy="pb-bib-threshold">Copy BibTeX</button>
      </details>
    </li>

    <li class="pb-item" id="mirror-not-mask">
      <div class="pb-pills">
        <span class="pb-pill pb-pill--type">Manuscript</span>
        <span class="pb-pill">In preparation for submission</span>
        <span class="pb-date">2026</span>
      </div>
      <h3 class="pb-title">Mirror, Not Mask: Testing Whether Persona Self-Report Tracks Its Own Activation Geometry</h3>
      <p class="pb-authors">Singh, A. P.</p>
      <p class="pb-venue">Not yet published</p>
      <p class="pb-links">
        <a href="mailto:adityasingh.devs@gmail.com?subject=Draft%20request%3A%20Mirror%2C%20Not%20Mask">Draft available on request →</a>
      </p>
      <details class="pb-det">
        <summary>Summary</summary>
        <p>Representational similarity analysis compares the geometry of a language model’s activations while it adopts sixteen personas with two independently built self-report channels: a judge-scored free-text description and a forced single-digit self-rating. Across Qwen2.5-7B-Instruct, Qwen2.5-1.5B-Instruct and Llama-3.2-3B-Instruct, the correspondence is strong, survives partialling out prompt-text wording, and is comparable across models once corrected for measurement reliability, while the layer where it peaks differs by architecture. The study is correlational by design, and a causal follow-up is planned.</p>
      </details>
    </li>

  </ul>
</section>

<!-- ================= WRITE-UPS & ARTICLES ================= -->
<section class="pb-section" id="writeups" aria-labelledby="h-writeups">
  <h2 id="h-writeups">Write-ups &amp; articles</h2>
  <ul class="pb-list">

    <li class="pb-item" id="proteus">
      <div class="pb-pills">
        <span class="pb-pill pb-pill--type">Technical write-up</span>
        <span class="pb-pill">Not peer reviewed</span>
        <span class="pb-date">2026</span>
      </div>
      <h3 class="pb-title">Proteus: Does Suppressing Verbalized Evaluation-Awareness Remove the Underlying Belief?</h3>
      <p class="pb-authors">Singh, A. P.</p>
      <p class="pb-venue">Application project for the MATS 2026 Winter program</p>
      <p class="pb-links">
        <a href="https://docs.google.com/document/d/1UGMjTZk_RThviiJyRcske0kcQ2gi9z3NABWP6P8vWdM/edit?usp=sharing" target="_blank" rel="noopener noreferrer">Original write-up (Google Doc) ↗</a>
        <a href="{{ site.baseurl }}/work/proteus.html">Web version →</a>
        {% comment %}After you upload to Zenodo, replace the Google Doc link above with: <a href="https://doi.org/YOUR-DOI" target="_blank" rel="noopener noreferrer">DOI / PDF ↗</a>{% endcomment %}
      </p>
      <details class="pb-det">
        <summary>Summary</summary>
        <p>Does a model’s internal representation of “I am being evaluated” survive once activation steering stops it from saying so? Using Qwen2.5-7B-Instruct, free compute and a matched-magnitude random placebo throughout, the write-up finds a real suppression effect on held-out items. It then traces the apparent surviving signal first to a probe-overfitting artifact, and then to a framing-independent bias that the real steering vector introduces and the placebo does not. Samples are small throughout, and the limitations are stated in full.</p>
      </details>
    </li>

    <li class="pb-item" id="towards-ai">
      <div class="pb-pills">
        <span class="pb-pill pb-pill--type">Article</span>
        <span class="pb-pill">Editorially reviewed</span>
        <span class="pb-date">2025</span>
      </div>
      <h3 class="pb-title">Treating ML Inference as a System, Not a Function Call</h3>
      <p class="pb-authors">Singh, A. P.</p>
      <p class="pb-venue">Towards AI</p>
      <p class="pb-links">
        <a href="https://pub.towardsai.net/treating-ml-inference-as-a-system-not-a-function-call-0935e9781931" target="_blank" rel="noopener noreferrer">Read the article ↗</a>
        <a href="https://github.com/AdityaSinghDevs/tesseract" target="_blank" rel="noopener noreferrer">Code (Tesseract) ↗</a>
      </p>
    </li>

  </ul>
</section>

<!-- ================= TALKS & TEACHING ================= -->
<section class="pb-section" id="talks" aria-labelledby="h-talks">
  <h2 id="h-talks">Talks &amp; teaching</h2>
  <p class="pb-sub">Sessions I’ve given at Advait, the AI community I lead at VIPS-TC.</p>
  <ul class="pb-list">

    <li class="pb-item" id="talk-epoch">
      <div class="pb-pills">
        <span class="pb-pill pb-pill--type">Talk</span>
        <span class="pb-pill">Advait · VIPS-TC</span>
        <span class="pb-date">September 2025</span>
      </div>
      <h3 class="pb-title">Neural networks from first principles: backpropagation and loss</h3>
      <p class="pb-venue">EPOCH 2</p>
      <p class="pb-text">An introductory session on how neural networks learn: forward passes, loss functions and backpropagation.</p>
      <p class="pb-links">
        <a href="https://lnkd.in/p/gN4HXVZa" target="_blank" rel="noopener noreferrer">Event announcement ↗</a>
      </p>
    </li>

    <li class="pb-item" id="talk-synapse">
      <div class="pb-pills">
        <span class="pb-pill pb-pill--type">Talk</span>
        <span class="pb-pill">Advait · VIPS-TC</span>
        <span class="pb-date">August 2025</span>
      </div>
      <h3 class="pb-title">From notebook to near-production: designing ML projects, with Tesseract as the case study</h3>
      <p class="pb-venue">SYNAPSE</p>
      <p class="pb-text">How to structure an ML project as a system: interfaces, configuration, failure handling and benchmarking.</p>
    </li>

    <li class="pb-item" id="talk-neo-impulse">
      <div class="pb-pills">
        <span class="pb-pill pb-pill--type">Talk</span>
        <span class="pb-pill">Advait · VIPS-TC</span>
        <span class="pb-date">November 2025</span>
      </div>
      <h3 class="pb-title">Choosing a field in computer science, and finding a path that works</h3>
      <p class="pb-venue">NEO-IMPULSE</p>
      <p class="pb-text">A session for early-year students on picking a direction in computer science and building toward it.</p>
    </li>

  </ul>

 
  <!-- ================= PHOTO CAROUSEL (commented out) =================
  To try it: delete the {% comment %} line above and the {% endcomment %} line below.
  Put photos in /images/talks/ (about 1600px wide, under 300 KB each), and edit the src, alt and caption.
  To preview before you have photos, point the three src values at /images/orca 1.png, orca 2.png, orca 3.png. -->

  <h3 class="pb-gallery-title">From the sessions</h3>
  <div class="pb-slider" role="group" aria-roledescription="carousel" aria-label="Photos from Advait sessions">
    <div class="pb-track" tabindex="0">
      <figure>
        <img src="{{ '/images/talks/epoch2_1.png' | relative_url }}" alt="EPOCH 2 session, photo 1 of 3" loading="lazy" decoding="async">
        <figcaption>EPOCH 2 · Neural networks from first principles · September 2025</figcaption>
      </figure>
      <figure>
        <img src="{{ '/images/talks/epoch2_2.png' | relative_url }}" alt="EPOCH 2 session, photo 2 of 3" loading="lazy" decoding="async">
        <figcaption>EPOCH 2 · Neural networks from first principles · September 2025</figcaption>
      </figure>
      <figure>
        <img src="{{ '/images/talks/epoch2_3.png' | relative_url }}" alt="EPOCH 2 session, photo 3 of 3" loading="lazy" decoding="async">
        <figcaption>EPOCH 2 · Neural networks from first principles · September 2025</figcaption>
      </figure>
      <figure>
        <img src="{{ '/images/talks/synapse_1.png' | relative_url }}" alt="SYNAPSE session, photo 1 of 2" loading="lazy" decoding="async">
        <figcaption>SYNAPSE · Designing near-production ML projects, with Tesseract · August 2025</figcaption>
      </figure>
      <figure>
        <img src="{{ '/images/talks/synapse_2.png' | relative_url }}" alt="SYNAPSE session, photo 2 of 2" loading="lazy" decoding="async">
        <figcaption>SYNAPSE · Designing near-production ML projects, with Tesseract · August 2025</figcaption>
      </figure>
      <figure>
        <img src="{{ '/images/talks/impulse_1.jpeg' | relative_url }}" alt="NEO-IMPULSE session, photo 1 of 3" loading="lazy" decoding="async">
        <figcaption>NEO-IMPULSE · Choosing a field in computer science · November 2025</figcaption>
      </figure>
      <figure>
        <img src="{{ '/images/talks/impulse_2.jpeg' | relative_url }}" alt="NEO-IMPULSE session, photo 2 of 3" loading="lazy" decoding="async">
        <figcaption>NEO-IMPULSE · Choosing a field in computer science · November 2025</figcaption>
      </figure>
      <figure>
        <img src="{{ '/images/talks/impulse_3.jpeg' | relative_url }}" alt="NEO-IMPULSE session, photo 3 of 3" loading="lazy" decoding="async">
        <figcaption>NEO-IMPULSE · Choosing a field in computer science · November 2025</figcaption>
      </figure>
    </div>
  </div>
</section>

<p class="pb-updated">Updated {{ page.last_updated | date: "%B %Y" }}</p>

</div><!-- /.pb-content -->
</div><!-- /.pb-layout -->
</div><!-- /.pb-inner -->
</div><!-- /.pb-page -->

<script>
(function () {
  var page = document.querySelector('.pb-page');
  if (!page) return;
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var behavior = reduce ? 'auto' : 'smooth';

  /* Full-width breakout: use the real viewport width so the scrollbar can't cause sideways scrolling */
  function setVw() { page.style.setProperty('--pb-vw', document.documentElement.clientWidth + 'px'); }
  setVw();
  window.addEventListener('resize', setVw);

  /* Index: smooth jump + active highlight */
  var nav = page.querySelector('.pb-nav');
  var navLinks = [].slice.call(nav.querySelectorAll('a[href^="#"]'));
  navLinks.forEach(function (a) {
    a.addEventListener('click', function (e) {
      var target = document.getElementById(a.getAttribute('href').slice(1));
      if (!target) return;
      e.preventDefault();
      target.scrollIntoView({ behavior: behavior, block: 'start' });
      if (history.replaceState) history.replaceState(null, '', '#' + target.id);
    });
  });
  var tracked = [].slice.call(page.querySelectorAll('.pb-section, .pb-item'));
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
    var section = current.classList.contains('pb-section') ? current : current.closest('.pb-section');
    var head = section ? linkFor(section) : null;
    if (head && head !== link) head.classList.add('is-group-active');
  }
  window.addEventListener('scroll', function () {
    if (!ticking) { ticking = true; window.requestAnimationFrame(updateActive); }
  }, { passive: true });
  window.addEventListener('resize', updateActive);
  updateActive();

  /* Copy BibTeX */
  [].forEach.call(page.querySelectorAll('.pb-copy'), function (btn) {
    btn.addEventListener('click', function () {
      var src = document.getElementById(btn.getAttribute('data-copy'));
      if (!src) return;
      var text = src.textContent;
      function done() {
        btn.textContent = 'Copied ✓';
        setTimeout(function () { btn.textContent = 'Copy BibTeX'; }, 1500);
      }
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(done, function () {});
      } else {
        var ta = document.createElement('textarea');
        ta.value = text;
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand('copy'); done(); } catch (err) {}
        document.body.removeChild(ta);
      }
    });
  });

  /* Photo carousel (does nothing unless the markup is uncommented) */
  [].forEach.call(page.querySelectorAll('.pb-slider'), function (slider) {
    var track = slider.querySelector('.pb-track');
    var n = track.children.length;
    if (n < 2) return;
    var ui = document.createElement('div');
    ui.className = 'pb-slider-ui';
    var prev = document.createElement('button');
    prev.type = 'button'; prev.className = 'pb-arrow'; prev.setAttribute('aria-label', 'Previous photo'); prev.textContent = '‹';
    var next = document.createElement('button');
    next.type = 'button'; next.className = 'pb-arrow'; next.setAttribute('aria-label', 'Next photo'); next.textContent = '›';
    var dots = document.createElement('div');
    dots.className = 'pb-dots';
    var count = document.createElement('span');
    count.className = 'pb-count';
    count.setAttribute('aria-live', 'polite');
    var dotEls = [];
    for (var i = 0; i < n; i++) {
      (function (idx) {
        var d = document.createElement('button');
        d.type = 'button'; d.className = 'pb-dot';
        d.setAttribute('aria-label', 'Go to photo ' + (idx + 1));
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