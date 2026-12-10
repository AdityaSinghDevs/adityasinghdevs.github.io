---
layout: default
title: Aditya Pratap Singh | Mechanistic Interpretability & AI Engineering
description: Final-year AI & Data Science student working on mechanistic interpretability of persona, identity and evaluation awareness in language models. Papers, experiments and projects.
sitemap: true
permalink: /
last_updated: 2026-12-10
---

{::nomarkdown}
<style>
.home-page{
  --hp-border:rgba(128,128,128,.35);
  --hp-surface:rgba(128,128,128,.08);
  --hp-muted:currentColor;
  font-family:'Alegreya',Georgia,'Times New Roman',serif;
}
@supports (color: color-mix(in srgb, red, blue)){
  .home-page{
    --hp-border:color-mix(in srgb, currentColor 15%, transparent);
    --hp-surface:color-mix(in srgb, currentColor 3%, transparent);
    --hp-muted:color-mix(in srgb, currentColor 72%, transparent);
  }
}
.home-page *{box-sizing:border-box}
.home-page a:focus-visible{outline:2px solid currentColor;outline-offset:3px;border-radius:4px}

/* Profile card: plain text, no boxes */
.hp-focus{margin-top:16px;padding:0 10px}
.hp-focus-title{display:block;font-size:1.25rem;font-weight:700}
.hp-focus-list{margin:6px 0 0;font-size:.95rem;line-height:1.8;color:var(--hp-muted)}
.hp-rule{width:60px;height:1px;background:currentColor;opacity:.4;margin:16px auto 14px}
.hp-status{margin:0;padding:0 10px;font-size:1rem;font-weight:700;line-height:1.4}
.hp-dot{display:inline-block;width:8px;height:8px;margin-right:8px;border-radius:50%;background:#2f9e5b;vertical-align:middle;position:relative;top:-1px}
.hp-status-sub{margin:4px 0 0;padding:0 10px;font-size:.92rem;line-height:1.6;color:var(--hp-muted)}

/* Sections */
.hp-section{margin-top:3rem;padding-top:2.5rem;border-top:1px solid var(--hp-border)}
.hp-section h2{margin:0 0 .3rem;font-family:inherit;font-size:2rem;font-weight:600;line-height:1.2}
.hp-sub{margin:0 0 1.3rem;font-size:1.1rem;color:var(--hp-muted)}
.hp-more{display:inline-block;margin-top:.6rem;font-size:1.05rem}

/* Research cards */
.hp-card{display:grid;grid-template-columns:150px minmax(0,1fr);gap:20px;margin-bottom:16px;padding:18px 20px;border:1px solid var(--hp-border);border-radius:10px;background:var(--hp-surface);transition:border-color .15s ease}
.hp-card:hover{border-color:currentColor}
.hp-thumb{display:block;width:100%;height:112px;object-fit:contain;border-radius:6px;background:var(--hp-surface)}
.hp-meta{margin:0;font-size:.95rem;color:var(--hp-muted)}
.hp-title{margin:2px 0 8px;font-size:1.3rem;font-weight:700;line-height:1.3}
.hp-title a{color:inherit;text-decoration:none}
.hp-title a:hover{text-decoration:underline;text-underline-offset:3px}
.hp-card ul{margin:0 0 10px;padding-left:1.15rem;font-size:1.08rem;line-height:1.55}
.hp-links{display:flex;flex-wrap:wrap;gap:18px;font-size:1.02rem}

/* Project cards (the original look) */
.hp-proj{margin:24px 0;padding:20px;border:1px solid var(--hp-border);border-radius:8px;background:var(--hp-surface);box-shadow:0 2px 4px rgba(0,0,0,.05);cursor:pointer;transition:transform .3s ease,box-shadow .3s ease}
.hp-proj:hover{transform:translateY(-2px);box-shadow:0 4px 8px rgba(0,0,0,.1)}
.hp-proj-img{width:100%;height:150px;object-fit:cover;border-radius:6px;margin-bottom:15px}
.hp-proj h5{margin:0 0 8px;font-size:1.25rem;font-weight:bold}
.hp-proj-date{margin:0 0 12px;font-size:.95rem;color:var(--hp-muted)}
.hp-proj ul{margin:0;padding-left:20px;font-size:.98rem;line-height:1.6}
.hp-proj-links{margin:10px 0 0;font-size:.98rem}

/* Now */
.hp-now{margin:0;padding-left:1.15rem;font-size:1.1rem;line-height:1.65}
.hp-now li{margin-bottom:.5rem}
.hp-updated{margin:.9rem 0 0;font-size:.95rem;color:var(--hp-muted)}

/* Community + closing */
.hp-text{margin:0;font-size:1.1rem;line-height:1.65}
.hp-close{margin-top:3rem;padding-top:2rem;border-top:1px solid var(--hp-border);text-align:center}
.hp-close p{margin:0 0 6px;font-size:1.15rem}
.hp-close .hp-links{justify-content:center;margin-top:6px}

@media (max-width:700px){
  .hp-card{grid-template-columns:1fr;gap:14px}
  .hp-thumb{height:150px}
}
@media (prefers-reduced-motion:reduce){
  .hp-card,.hp-proj{transition:none}
  .hp-proj:hover{transform:none}
}

/* Community card */
.hp-comm{margin:8px 0 0;padding:22px 24px;border:1px solid var(--hp-border);border-radius:8px;background:var(--hp-surface);box-shadow:0 2px 4px rgba(0,0,0,.05)}
.hp-comm h5{margin:0 0 2px;font-size:1.1rem;font-weight:bold}
.hp-comm h4{margin:0 0 8px;font-size:1.6rem;font-weight:700}
.hp-comm-meta{margin:0 0 4px;font-size:.95rem;color:var(--hp-muted)}
.hp-comm p{margin:0 0 12px;font-size:1.05rem;line-height:1.65}
.hp-comm ul{margin:0 0 12px;padding-left:20px;font-size:1.02rem;line-height:1.65}
.hp-comm li{margin-bottom:.35rem}
.hp-comm .hp-comm-end{margin:0;font-size:1.02rem}
</style>

<div class="home-page">

<div class="row">
<div class="col-md-6 col-sm-12">
<h1 class="home-intro-title">Hi there, I’m Aditya.</h1>

<p>I study how LLMs and transformers work, not the ones from the movies, unfortunately. The other kind!</p>

<p>What’s actually wired together under there, how information moves through it, how it can be nudged into behaving differently, and the math underneath all of it that the marketing conveniently skips.</p>

<p>My interest sits squarely in the field of mechanistic interpretability, simply said: less “does the model perform well,” more “what is it actually doing in there, and can I catch it in the act.” Right now that means persona, identity and evaluation awareness in language models, run on small open models with honest controls.</p>

<p>Away from a terminal, it’s usually music on loop, an ongoing and only mildly one-sided appreciation for art, and philosophical rabbit holes I have no business going down. <a href="{{ site.baseurl }}/about/">The longer version is on the About page.</a></p>

<p>This site is the paper trail. The parts that worked, the parts that spectacularly didn’t, and the slow, unglamorous middle where most of the actual learning happens. Projects, write-ups, papers, half-formed ideas that eventually became something. Read in order or don’t; either way, it’s all still here.</p>

<h5 style="font-family: 'Alegreya', Georgia, 'Times New Roman', serif; font-weight: 700; font-size: 1.5em;">
  <i>Machines converge. But humans? They transcend.</i>
</h5>

</div>

<div class="col-md-6 col-sm-12">
{% for member in site.data.pi %}
<div class="jumbotron">
   <center>
   <a href="{{site.url}}{{site.baseurl}}/about"><img class="profile-photo" src="{{ '/images/' | append: member.photo | relative_url }}" style="width: {{ member.width | default: 60 }}%; max-width: 250px; object-fit: {{ member.fit | default: 'cover' }}; object-position: {{ member.position_x | default: 50 }}% {{ member.position_y | default: 50 }}%; display: block; margin: 0 auto;" alt="Aditya Pratap Singh"/></a>
   <h4 style="font-weight: bold; margin-top: 15px;">{{ member.name }}</h4>
   <div style="width: 60px; height: 1px; background-color: currentColor; margin: 12px auto;"></div>
   <div class="social-icons" style="margin-top: 12px; display: flex; justify-content: center; align-items: center; gap: 15px;">
     {% if member.linkedin %}<a href="{{ member.linkedin }}" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn" style="color: inherit; text-decoration: none; display: inline-flex; align-items: center; line-height: 1;"><i class="fa fa-linkedin fa-2x"></i></a>{% endif %}
     {% if member.x %}<a href="{{ member.x }}" target="_blank" rel="noopener noreferrer" aria-label="X" style="color: inherit; text-decoration: none; display: inline-flex; align-items: center; line-height: 1;"><svg width="32" height="32" viewBox="0 0 24 24" fill="currentColor" xmlns="http://www.w3.org/2000/svg" style="vertical-align: middle;"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg></a>{% endif %}
     {% if member.github %}<a href="{{ member.github }}" target="_blank" rel="noopener noreferrer" aria-label="GitHub" style="color: inherit; text-decoration: none; display: inline-flex; align-items: center; line-height: 1;"><i class="fa fa-github fa-2x"></i></a>{% endif %}
     <a href="mailto:adityasingh.devs@gmail.com" aria-label="Email" style="color: inherit; text-decoration: none; display: inline-flex; align-items: center; line-height: 1;"><i class="fa fa-envelope-o fa-2x"></i></a>
   </div>
  <div class="hp-focus">
  <strong class="hp-focus-title">Current focus</strong>
  <p class="hp-focus-list">• Mechanistic interpretability<br>• Persona &amp; evaluation awareness<br>• Reproducible experimentation</p>
</div>
<div class="hp-rule"></div>
<p class="hp-status"><span class="hp-dot" aria-hidden="true"></span>Open to internships</p>
<p class="hp-status-sub">Remote or India · Available from January 2027</p>
   </center>
</div>
{% endfor %}
</div>
</div>

<section class="hp-section" id="research">
  <h2>Research</h2>
  <p class="hp-sub">Papers and experiments, with the failures left in.</p>

  <div class="hp-card">
    <img class="hp-thumb" src="{{ '/images/work/at-the-threshold.svg' | relative_url }}" alt="Attention circuit distribution across the layers of a 25M-parameter transformer">
    <div>
      <p class="hp-meta">Preprint · August 2026</p>
      <h3 class="hp-title"><a href="{{ site.baseurl }}/work/at-the-threshold.html">At the Threshold</a></h3>
      <ul>
        <li>Mapped all 64 attention heads of a 25M-parameter transformer (NanoLens) into six circuit types.</li>
        <li>Attention analysis and hidden-state analysis independently point to a computational threshold at Layer 3, with competing explanations and limits stated openly.</li>
      </ul>
      <div class="hp-links">
        <a href="{{ site.baseurl }}/work/at-the-threshold.html">Read the write-up →</a>
        <a href="https://doi.org/10.5281/zenodo.21812447" target="_blank" rel="noopener noreferrer">Preprint (Zenodo) ↗</a>
      </div>
    </div>
  </div>

  <div class="hp-card">
    <img class="hp-thumb" src="{{ '/images/work/proteus.png' | relative_url }}" alt="Proteus: can a model hide that it knows it is being tested?">
    <div>
      <p class="hp-meta">Independent research · September 2026</p>
      <h3 class="hp-title"><a href="{{ site.baseurl }}/work/proteus.html">Proteus</a></h3>
      <ul>
        <li>Asked whether a model steered out of saying it’s being tested still believes it, using placebo-controlled steering and mass-mean probing on Qwen2.5-7B.</li>
        <li>The apparent surviving belief was most likely a bias introduced by the steering itself. Limitations and next experiments are written up in full.</li>
      </ul>
      <div class="hp-links">
        <a href="{{ site.baseurl }}/work/proteus.html">Read the write-up →</a>
      </div>
    </div>
  </div>

  <!-- Uncomment once Mirror, Not Mask is public, and replace the href:
  <div class="hp-card">
    <div style="grid-column:1/-1">
      <p class="hp-meta">Under submission · 2026</p>
      <h3 class="hp-title"><a href="PASTE_MIRROR_URL_HERE" target="_blank" rel="noopener noreferrer">Mirror, Not Mask</a></h3>
      <ul>
        <li>Does what a model says about its persona track its activation geometry? Representational similarity analysis across three models from two families.</li>
      </ul>
    </div>
  </div>
  -->

  <a class="hp-more" href="{{ site.baseurl }}/work/">All work →</a>
</section>

<section class="hp-section" id="building">
  <h2>Building</h2>
  <p class="hp-sub">Tools and systems, built to understand how things actually work.</p>

  <div class="hp-proj" data-project="tapeloom">
    <div class="row">
      <div class="col-md-12">
        <h5>Tapeloom</h5>
        <p class="hp-proj-date">In progress</p>
        <ul>
          <li>A NumPy-only reverse-mode autograd engine with exactly the ops a GPT needs, built as a teaching and verification tool.</li>
          <li>Every backward pass is derived by hand and checked against PyTorch. No GPU, no speed claims.</li>
        </ul>
      </div>
    </div>
  </div>

  <div class="hp-proj" data-project="nanolens">
    <div class="row">
      <div class="col-md-12">
        <h5>NanoLens</h5>
        <p class="hp-proj-date">2026 · weights released</p>
        <ul>
          <li>A 25M-parameter decoder-only transformer in PyTorch, inspired by nanoGPT and trained at the character level on Dostoevsky.</li>
          <li>Inspection tooling that captures all 64 attention heads and every hidden state in one forward pass, with one-command reproduction of the full analysis.</li>
        </ul>
        <p class="hp-proj-links"><a href="https://github.com/AdityaSinghDevs/nanolens" target="_blank" rel="noopener noreferrer">GitHub →</a></p>
      </div>
    </div>
  </div>

  <div class="hp-proj" data-project="tesseract">
    <div class="row">
      <div class="col-md-3 col-sm-12">
        <img class="hp-proj-img" src="{{ '/images/tesseract.gif' | relative_url }}" alt="Text-to-3D mesh generation using diffusion models, Tesseract" loop>
      </div>
      <div class="col-md-9 col-sm-12">
        <h5>Tesseract — Text-to-3D Mesh Generation Engine</h5>
        <p class="hp-proj-date">August 2025</p>
        <ul>
          <li>Built a diffusion-based system for text-to-3D mesh generation with a reproducible, production-oriented inference pipeline.</li>
          <li>Focused on system design: stateless execution, device-aware fallback, modular components, and config-driven experimentation.</li>
          <li>Its benchmarking study, published in <a href="https://pub.towardsai.net/treating-ml-inference-as-a-system-not-a-function-call-0935e9781931" target="_blank" rel="noopener noreferrer">Towards AI</a>, found a 330× CPU-to-GPU gap.</li>
        </ul>
        <p class="hp-proj-links"><a href="https://github.com/AdityaSinghDevs/tesseract" target="_blank" rel="noopener noreferrer">GitHub →</a></p>
      </div>
    </div>
  </div>

  

  <a class="hp-more" href="{{ site.baseurl }}/projects/">All projects →</a>
</section>

<section class="hp-section" id="now">
  <h2>Currently</h2>
  <ul class="hp-now">
    <li>Building Tapeloom, a glass-box autodiff library for transformers.</li>
    <li><em>Mirror, Not Mask</em>, on persona self-report and activation geometry, is under submission.</li>
    <!-- <li>Planning the next Proteus experiment: a layer-by-layer profile of where the steering-induced bias first appears.</li> -->
  </ul>
  <p class="hp-updated">Updated {{ page.last_updated | date: "%B %Y" }}</p>
</section>

<section class="hp-section" id="community">
  <h2>Community</h2>
  <div class="hp-comm">
    <div class="row">
      <div class="col-md-4 col-sm-12">
        <h5>President,</h5>
        <h4>Advait</h4>
        <p class="hp-comm-meta">AI community, VIPS-TC (GGSIPU)</p>
        <p class="hp-comm-meta">500+ members</p>
         <p class="hp-comm-meta">Feb 2025 – Nov 2026</p>
      </div>
      <div class="col-md-8 col-sm-12">
        <p>Advait is the student-run AI community I led at my college: a place to learn machine learning properly, from neural network fundamentals to production systems, and to build things together. It has grown from about 50 members to over 500.</p>
        <ul>
          <li><strong>Direction.</strong> Project cells, fortnightly research breakdowns and technical blogs, and 32+ projects shipped so far.</li>
          <li><strong>Teaching.</strong> Study groups, workshops and talks, including my own on LLM internals and production ML.</li>
          <li><strong>Structure.</strong> Teams, work divisions, speaker outreach and events, so the community runs on systems and not on any one person.</li>
        </ul>
        <p class="hp-comm-end">The aim was a culture built on rigour and long-term skill rather than short-term hype, and a place where I learnt how to lead people. <a href="{{ site.baseurl }}/about/#journey">More on the About page →</a></p>
      </div>
    </div>
  </div>
</section>

<div class="hp-close">
  <p>Open to research and AI engineering internships, remote or in India.</p>
  <!-- <div class="hp-links">
    <a href="mailto:adityasingh.devs@gmail.com">Email</a>
    <a href="https://www.linkedin.com/in/aditya-pratap-singh25/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
    <a href="{{ site.baseurl }}/files/resume.pdf" target="_blank" rel="noopener noreferrer">Resume</a> -->
  </div>
</div>

</div>

<script>
document.addEventListener('DOMContentLoaded', function () {
  var cards = document.querySelectorAll('.hp-proj[data-project]');
  var base = '{{ site.url }}{{ site.baseurl }}/projects/';
  cards.forEach(function (card) {
    card.addEventListener('click', function (e) {
      if (e.target.closest('a')) return;
      window.location.href = base + '?project=' + this.getAttribute('data-project');
    });
  });
});
</script>
{:/nomarkdown}