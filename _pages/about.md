---
title: "About Aditya Pratap Singh | Mechanistic Interpretability Researcher"
description: "About Aditya Pratap Singh: from physics and philosophy to mechanistic interpretability research on LLMs, AI personas and evaluation awareness. Open to internships."
layout: gridlay
sitemap: true
permalink: /about/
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
      "name": "About",
      "item": "https://adityasinghdevs.github.io/about/"
    }
  ]
}
</script>

{::nomarkdown}
<style>
.ap-page{
  --ap-border:rgba(128,128,128,.35);
  --ap-surface:rgba(128,128,128,.08);
  --ap-muted:currentColor;
  max-width:1040px;
  margin:0 auto;
  padding:56px 24px 96px;
  display:grid;
  grid-template-columns:280px minmax(0,68ch);
  column-gap:56px;
  justify-content:center;
  align-items:start;
  line-height:1.7;
}
@supports (color: color-mix(in srgb, red, blue)){
  .ap-page{
    --ap-border:color-mix(in srgb, currentColor 22%, transparent);
    --ap-surface:color-mix(in srgb, currentColor 6%, transparent);
    --ap-muted:color-mix(in srgb, currentColor 72%, transparent);
  }
}
.ap-page *{box-sizing:border-box}
.ap-page a:focus-visible,.ap-page button:focus-visible{outline:2px solid currentColor;outline-offset:3px}

/* Sidebar */
.ap-side{position:sticky;top:88px;max-height:calc(100vh - 104px);overflow-y:auto;padding-bottom:4px}
.ap-photo{display:block;width:100%;aspect-ratio:5/6;object-fit:cover;object-position:50% 30%;border-radius:16px;box-shadow:0 8px 24px rgba(0,0,0,.14)}
.ap-open{margin-top:16px;padding:14px 16px;background:var(--ap-surface);border:1px solid var(--ap-border);border-radius:12px}
.ap-open-title{display:flex;align-items:center;gap:8px;margin:0;font-size:15px;font-weight:600;line-height:1.4}
.ap-dot{width:8px;height:8px;border-radius:50%;background:#2f9e5b;flex:none}
.ap-open-sub{margin:4px 0 0;font-size:14px;line-height:1.45;color:var(--ap-muted)}
.ap-toc{margin-top:20px}
.ap-toc-label{margin:0 0 6px;font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--ap-muted)}
.ap-toc a{display:block;padding:6px 0 6px 12px;font-size:15px;line-height:1.4;border-left:2px solid transparent;text-decoration:none;color:inherit}
.ap-toc a:hover{border-left-color:var(--ap-border)}
.ap-toc a.is-active{border-left-color:currentColor;font-weight:600}
.ap-icons{display:flex;gap:6px;margin-top:16px}
.ap-icons a{display:inline-flex;align-items:center;justify-content:center;width:40px;height:40px;border-radius:10px;color:inherit}
.ap-icons a:hover{background:var(--ap-surface)}
.ap-icons svg{width:22px;height:22px}
.ap-btn{display:inline-flex;align-items:center;justify-content:center;height:44px;padding:0 20px;border:2px solid currentColor;border-radius:10px;font-size:15px;font-weight:700;text-decoration:none;color:inherit}
.ap-btn:hover{background:var(--ap-surface)}
.ap-btn-block{display:flex;width:100%;height:40px;margin-top:12px;border-width:1px;font-weight:600}

/* Main column */
.ap-main{min-width:0}
.ap-main p{margin:0 0 1.1em;font-size:1.125rem;line-height:1.7;text-wrap:pretty;text-align:left}
.ap-main h1{margin:0 0 1rem;font-size:2.2rem;line-height:1.2}
.ap-main h2{margin:0 0 1rem;font-size:2rem;line-height:1.2}
.ap-main h3.ap-sub{margin:2rem 0 1rem;font-size:1.25rem;line-height:1.3}
.ap-main section{scroll-margin-top:88px}
.ap-main section + section{margin-top:2.5rem;padding-top:2.5rem;border-top:1px solid var(--ap-border)}
.ap-main a{text-decoration-thickness:1px;text-underline-offset:3px}
.ap-main a:hover{text-decoration-thickness:2px}

/* Selected work cards */
.ap-cards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.ap-card{display:flex;flex-direction:column;gap:8px;padding:18px 20px;background:var(--ap-surface);border:1px solid var(--ap-border);border-radius:12px;text-decoration:none;color:inherit;transition:transform .15s ease,border-color .15s ease}
.ap-card:hover,.ap-card:focus-visible{transform:translateY(-2px);border-color:currentColor}
.ap-chip{align-self:flex-start;padding:2px 8px;border:1px solid var(--ap-border);border-radius:999px;font-size:12px;line-height:1.5;color:var(--ap-muted)}
.ap-card-title{font-size:17px;font-weight:600;line-height:1.3}
.ap-card-text{font-size:15px;line-height:1.55;color:var(--ap-muted)}
.ap-card-cta{font-size:14px;font-weight:600}
.ap-main .ap-more{display:flex;gap:20px;margin:14px 0 0;font-size:15px}

/* Contact card */
.ap-contact{display:grid;grid-template-columns:1fr auto;gap:20px;align-items:center;margin-top:1.5rem;padding:22px 24px;background:var(--ap-surface);border:1px solid var(--ap-border);border-radius:14px}
.ap-main .ap-eyebrow{margin:0 0 6px;font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--ap-muted)}
.ap-main .ap-email{display:flex;flex-wrap:wrap;align-items:center;gap:10px;margin:0 0 6px;font-size:20px;font-weight:600;line-height:1.3;overflow-wrap:anywhere}
.ap-copy{height:30px;padding:0 12px;border:1px solid var(--ap-border);border-radius:8px;background:transparent;color:inherit;font:inherit;font-size:14px;font-weight:400;cursor:pointer}
.ap-copy:hover{background:var(--ap-surface)}
.ap-main .ap-contact-links{margin:0;font-size:15px}
.ap-sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
.ap-main .ap-updated{margin:3rem 0 0;font-size:14px;color:var(--ap-muted)}

/* Back to top */
.ap-top{position:fixed;right:24px;bottom:24px;z-index:50;display:flex;align-items:center;justify-content:center;width:44px;height:44px;border:1px solid var(--ap-border);border-radius:50%;background:var(--ap-bg,#fff);color:inherit;box-shadow:0 4px 14px rgba(0,0,0,.15);cursor:pointer;opacity:0;pointer-events:none;transition:opacity .15s ease}
.ap-top.is-visible{opacity:1;pointer-events:auto}
.ap-top svg{width:20px;height:20px}

@media (prefers-reduced-motion:no-preference){
  html{scroll-behavior:smooth}
}
@media (prefers-reduced-motion:reduce){
  .ap-card,.ap-top{transition:none}
  .ap-card:hover,.ap-card:focus-visible{transform:none}
}
@media (max-height:820px) and (min-width:960px){
  .ap-toc{display:none}
}
@media (max-width:959px){
  .ap-page{grid-template-columns:minmax(0,1fr);max-width:760px;padding:32px 20px 72px;row-gap:32px}
  .ap-side{position:static;max-height:none;overflow:visible}
  .ap-photo{max-width:220px}
  .ap-toc{display:flex;gap:8px;margin-top:16px;padding-bottom:4px;overflow-x:auto}
  .ap-toc-label{display:none}
  .ap-toc a{flex:none;padding:6px 12px;border:1px solid var(--ap-border);border-radius:999px;font-size:14px;white-space:nowrap}
  .ap-toc a.is-active{border-color:currentColor}
  .ap-main p{font-size:1.0625rem}
  .ap-main h1{font-size:1.9rem}
  .ap-main h2{font-size:1.65rem}
  .ap-contact{grid-template-columns:1fr}
}
@media (max-width:599px){
  .ap-cards{grid-template-columns:1fr}
}
@media print{
  .ap-top{display:none}
}

/* ---- Vibe patch: match the site's serif look, softer surfaces ---- */
.ap-page{font-family:'Alegreya',Georgia,'Times New Roman',serif}
.ap-page button{font-family:inherit}

@supports (color: color-mix(in srgb, red, blue)){
  .ap-page{
    --ap-surface:color-mix(in srgb,currentColor 3%,transparent);
    --ap-border:color-mix(in srgb,currentColor 15%,transparent);
  }
}

.ap-main p{font-size:1.2rem;line-height:1.65}
.ap-main h1{font-size:2.4rem;font-weight:600}
.ap-main h2{font-size:2.1rem;font-weight:600}
.ap-main h3.ap-sub{font-size:1.4rem;font-weight:600}

.ap-open-title{font-size:1.05rem}
.ap-open-sub{font-size:.98rem}
.ap-toc-label{font-size:.78rem}
.ap-toc a{font-size:1.02rem}
.ap-chip{font-size:.8rem}
.ap-card-title{font-size:1.2rem}
.ap-card-text{font-size:1rem}
.ap-card-cta{font-size:.95rem}
.ap-main .ap-more{font-size:1.05rem}
.ap-main .ap-eyebrow{font-size:.8rem}
.ap-main .ap-email{font-size:1.3rem}
.ap-main .ap-contact-links{font-size:1.05rem}
.ap-copy{font-size:.95rem}
.ap-main .ap-updated{font-size:.95rem}

.ap-btn{border-width:1px;border-radius:8px;font-weight:600;font-size:1rem}
.ap-btn-block{height:42px}

/* with an odd number of cards, let the last one span the row (no empty slot) */
.ap-card:last-child:nth-child(odd){grid-column:1/-1}

/* contact card: single column now that the resume button is going */
.ap-contact{grid-template-columns:1fr}

@media (max-width:959px){
  .ap-main p{font-size:1.125rem}
  .ap-main h1{font-size:2rem}
  .ap-main h2{font-size:1.75rem}
  .ap-toc a{font-size:.95rem}
}

.ap-open-sub{text-wrap:balance}

.ap-photo{box-shadow:0 6px 18px rgba(0,0,0,.10);margin-bottom:4px}
</style>

<div class="ap-page">

  <aside class="ap-side">
    <img class="ap-photo" src="{{ site.baseurl }}/images/about_image.jpeg" alt="Aditya Pratap Singh" loading="eager" fetchpriority="high" decoding="async">

    <div class="ap-open">
      <p class="ap-open-title"><span class="ap-dot" aria-hidden="true"></span>Open to internships</p>
      <p class="ap-open-sub">Research &amp; AI engineering · Remote or India</p> <p class="ap-open-sub"><i>Available from January 2027</i></p>
    </div>

    <nav class="ap-toc" aria-label="On this page">
      <p class="ap-toc-label">On this page</p>
      <a href="#work">Work</a>
      <a href="#journey">Journey</a>
      <a href="#beyond">Beyond the terminal</a>
      <a href="#contact">Looking for</a>
    </nav>

    <div class="ap-icons">
      <a href="https://www.linkedin.com/in/aditya-pratap-singh25/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">
        <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
      </a>
      <a href="https://github.com/AdityaSinghDevs" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
        <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
      </a>
      <a href="mailto:adityasingh.devs@gmail.com" aria-label="Email">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>
      </a>
      <a href="https://x.com/emberveils" target="_blank" rel="noopener noreferrer" aria-label="X">
        <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M18.901 1.153h3.68l-8.04 9.19L24 22.846h-7.406l-5.8-7.584-6.638 7.584H.474l8.6-9.83L0 1.154h7.594l5.243 6.932ZM17.61 20.644h2.039L6.486 3.24H4.298Z"/></svg>
      </a>
      <a href="https://orcid.org/0009-0007-5200-1215" target="_blank" rel="noopener noreferrer" aria-label="ORCID">
        <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="11" fill="#1b2401"/><text x="12" y="16" text-anchor="middle" font-family="Arial,sans-serif" font-size="10" font-weight="700" fill="#fff">iD</text></svg>
      </a>
    </div>

    <a class="ap-btn ap-btn-block" href="{{ site.baseurl }}/files/resume.pdf" target="_blank" rel="noopener noreferrer">Resume (PDF)</a>
  </aside>

  <div class="ap-main">

    <section id="about">
      <h1>About me</h1>
      <p>Hey, I’m Aditya, a final-year undergraduate in AI and Data Science, aspiring to become an AI researcher who works out what happens inside these models and builds the tools to investigate it.</p>
      <p>The pace at which the frontier labs are pushing model capabilities is extraordinary, and I’m all here for it. But much of modern AI is still treated as a black box: we can observe what a model does and measure how well it performs without understanding what gives rise to its behaviour, and capability without understanding is a bet. That’s where <strong>mechanistic interpretability</strong> comes in, and it’s where my heart and interest lie. My bet is that it isn’t an academic curiosity parked beside “real” AI progress, but one of the more direct routes to AI that is trustworthy as well as capable: systems whose internal processes we can inspect, whose unintended behaviours we can identify, and whose failure modes we can understand before they become consequential.</p>
      <p>Drawn to psychology, philosophy and neuroscience from a young age, I’m especially curious about identity and behaviour. Could a model develop internal representations resembling a self, a persona, or a consistent sense of “I” across contexts, and what might that share with biological neural systems? I’m exploring this through evaluation awareness, activation steering and probing, and persona representations, following work like Anthropic’s <a href="https://www.anthropic.com/research/assistant-axis" target="_blank" rel="noopener noreferrer">Assistant Axis</a>, <a href="https://www.anthropic.com/research/global-workspace" target="_blank" rel="noopener noreferrer">global workspace</a> and <a href="https://www.anthropic.com/research/introspection" target="_blank" rel="noopener noreferrer">introspection</a> research, and <a href="https://arxiv.org/abs/2308.08708" target="_blank" rel="noopener noreferrer">Butlin et al.</a> on indicators of consciousness in AI. AGI, after all, seems to accompany the unveiling of almost every new model, which I find funnier than I should. I don’t presume current models are conscious, only that the questions deserve rigorous investigation rather than dismissal. This might lead to humanity’s next step, or it might be a Wall Street scam. Who knows. I’d defend taking these questions seriously even against a senior researcher, though I’d rather do so with evidence than conviction alone. Something worth citing, once I’ve actually earned it.</p>
    </section>

    <section id="work">
      <h2>My work, and how I work</h2>
      <p>My research sits where mechanistic interpretability meets identity and behaviour, run on small open models and free compute, which keeps me honest about what I can claim. In <a href="https://adityasinghdevs.github.io/work/at-the-threshold.html"><strong>At the Threshold</strong></a>, I trained a 25-million-parameter character-level transformer (<a href="https://github.com/AdityaSinghDevs/nanolens" target="_blank" rel="noopener noreferrer"><strong>NanoLens</strong></a>, inspired by Karpathy’s nanoGPT), mapped all 64 of its attention heads into six circuit types, and cross-checked the result against hidden-state geometry to locate a computational threshold at Layer 3. In <a href="https://adityasinghdevs.github.io/work/proteus.html"><strong>Proteus</strong></a>, I asked whether a model steered out of saying “I’m being tested” still believes it, and found the apparent surviving belief was most likely a bias introduced by the steering itself. In <em>Mirror, Not Mask</em>, currently under submission to a venue, I tested whether what a model says about its persona tracks the geometry of its activations, across three models from two families.</p>
      <p>I’m an engineer at heart, too. <a href="https://github.com/AdityaSinghDevs/tesseract" target="_blank" rel="noopener noreferrer"><strong>Tesseract</strong></a> is a text-to-3D inference system with async FastAPI serving and a benchmarking study (published in <a href="https://pub.towardsai.net/treating-ml-inference-as-a-system-not-a-function-call-0935e9781931" target="_blank" rel="noopener noreferrer">Towards AI</a>) that found a 330× CPU-to-GPU gap. I’ve also worked on Intel’s <strong>OpenVINO</strong> ecosystem, and I’m now building <strong>Tapeloom</strong>, a NumPy-only autograd engine for transformers where every backward pass is derived by hand and checked against PyTorch. It makes no speed claims, which is the most honest benchmark I could think of.</p>
      <p>I’m equal parts <strong>perfectionist</strong> and <strong>stubborn</strong>, with curiosity doing most of the driving. I read the literature properly and trace every citation to its source, then assume my clean result is probably wrong: I build the placebo before the claim, sanity-check my own tooling, and list every alternative explanation I can think of before anyone else does. The failures go on the page next to the findings. I’d rather make a smaller claim that survives questioning than a bigger one that doesn’t, and I’m happy to be argued out of anything the evidence doesn’t support, though it does take evidence. It’s a slow way to do research. It’s also the only one I trust.</p>

      <h3 class="ap-sub">Selected work</h3>
      <div class="ap-cards">
        <a class="ap-card" href="{{ site.baseurl }}/work/at-the-threshold.html">
          <span class="ap-chip">Preprint</span>
          <span class="ap-card-title">At the Threshold</span>
          <span class="ap-card-text">Attention analysis and hidden-state analysis independently point to a computational threshold at Layer 3 of a 25M-parameter transformer.</span>
          <span class="ap-card-cta">Read →</span>
        </a>
        <a class="ap-card" href="{{ site.baseurl }}/work/proteus.html">
          <span class="ap-chip">Independent research</span>
          <span class="ap-card-title">Proteus</span>
          <span class="ap-card-text">A model steered out of saying it’s being tested seemed to still believe it. Under placebo-controlled probing, the evidence points to a steering-induced bias instead.</span>
          <span class="ap-card-cta">Read →</span>
        </a>
        <a class="ap-card" href="https://github.com/AdityaSinghDevs/nanolens" target="_blank" rel="noopener noreferrer">
          <span class="ap-chip">Open source</span>
          <span class="ap-card-title">NanoLens</span>
          <span class="ap-card-text">A 25M-parameter transformer with one-command inspection of every attention head and hidden state. Weights released.</span>
          <span class="ap-card-cta">View on GitHub →</span>
        </a>
        <!-- Uncomment once Mirror, Not Mask is public, and replace the href:
        <a class="ap-card" href="PASTE_MIRROR_URL_HERE" target="_blank" rel="noopener noreferrer">
          <span class="ap-chip">Under submission</span>
          <span class="ap-card-title">Mirror, Not Mask</span>
          <span class="ap-card-text">Does what a model says about its persona track its activation geometry? Three models, two families, representational similarity analysis.</span>
          <span class="ap-card-cta">Read →</span>
        </a>
        -->
      </div>
      <p class="ap-more"><a href="{{ site.baseurl }}/work/">All work →</a> <a href="{{ site.baseurl }}/projects/">More projects →</a> <a href="https://doi.org/10.5281/zenodo.21812447" target="_blank" rel="noopener noreferrer">Preprint on Zenodo ↗</a></p>
    </section>

    <section id="journey">
      <h2>My journey</h2>
      <p>I’ve probably been a curious nerd for as long as I can remember. Growing up, I was fascinated by the sciences, particularly physics and biology, and eventually developed a love for reading after stumbling upon novels like Harry Potter. As personal struggles unfolded and I grew older, that curiosity took a more introspective turn, drawing me towards human psychology, philosophy and metaphysics, and questions surrounding consciousness, identity, human nature and our place in the larger scheme of things. Engineering eventually brought me into AI, right as the field was taking off. I initially explored different domains, from web development and blockchain to building applications and machine learning systems, but it was the mathematical foundations of deep learning, the intricacies of neural networks and the process of unpacking research papers that truly captivated me. Discovering transformers and eventually mechanistic interpretability, it was almost as if the interests I had carried for years found their perfect convergence, opening up an entirely new avenue to explore questions of identity and cognition in artificial systems. It hasn’t been without its uncertainties. Identity and persona sound profound until you try to measure them, and then they turn slippery fast.</p>
      <p>Alongside this, I’ve found an equally strong inclination towards bringing people together and building things beyond myself, which led me to help establish and lead Advait, the AI community at my college, growing it to 500+ members and building a culture of learning, research, collaboration and technical development. Building teams, establishing work divisions and creating an environment where people could take ownership and grow together taught me a great deal about leadership and collective endeavour.</p>
      
       <p>Today, I approach this whole AI landscape with a considerably more grounded perspective, with a deeper appreciation for mathematical foundations, engineering complexity and experimental rigour, while remaining just as fascinated by the questions that first drew me towards it. I’m still learning, and still working out where the most meaningful opportunities lie. The next chapters are about mastering the fundamentals, doing serious research, finding like-minded people and eventually building something that contributes meaningfully to the field and, hopefully one day, to humanity at large. I want to be someone who didn’t merely follow the evolution of technology, but helped shape it, through research, leadership and the willingness to pursue difficult questions even when the answers aren’t immediately apparent.</p>
    </section>

    <section id="beyond">
      <h2>Beyond the terminal</h2>
      <p>My taste in music changes with whatever I’m doing. Deep work and reading get <strong>classical</strong>, mostly violin (Paganini, Vivaldi, Mozart, Mahler), or <em>grungy old-school Radiohead</em> when I want the walls to feel closer. Coding sessions run on old-school hip hop and Bollywood mush. The gym gets Black Sabbath and Metallica, and anything involving travel or aimless wandering belongs to Kanye, Travis Scott, Eminem and Tyler. Yes, it’s a lot of range. No, I won’t be taking questions.</p>
      <p>I’ve been <strong>sketching and painting for almost twenty years</strong>, entirely self-taught, and I’m drawn to abstract art that has a personality: pieces that keep unfolding the longer you stare, and that make the effort look effortless. My other great leisure obsession is <strong>horror cinema</strong>. I’ve watched 80-plus films from the US, Indonesia, Russia, the Netherlands, Thailand, Japan, Korea, Argentina and, of course, India. You name it, I’ve probably watched it, and I’m still not tired of being unsettled.</p>
      <p>The philosophical rabbit holes are the deepest ones. I’ve swung from the nihilism of <strong>Schopenhauer</strong> and <strong>Mainländer</strong> to <strong>Nietzsche’s</strong> will to power and his view of suffering, found a different kind of peace in <strong>Dostoevsky</strong> and <strong>Machiavelli</strong>, and leaned on <strong>Camus’s</strong> absurdism when things got hard. Nietzsche is the one who stuck. It’s also not an accident that my first transformer was trained on Dostoevsky: some of us really do take our hobbies to work.</p>
    </section>

    <section id="contact">
      <h2>What I’m looking for</h2>
      <p>Right now, I’m looking for a <strong>research internship</strong>, ideally one close to the questions I write about on this site: a <em>fellowship that pays properly</em>, a research lab building something real, or a startup working close to the metal. I’m open to other corners of AI research too, and an <strong>AI engineering internship</strong> works just as well if the problems are good. I graduate in 2027, so over the next 8 to 12 months I’m aiming for a <strong>well-paid full-time role</strong> of the same kind. I’m happy to work remotely if the work and the pay justify it, though I’d love the experience of an actual office in India or abroad.</p>
      <p>What I bring is relentless dedication, a questioning streak and a sharp eye for what’s quietly broken, which is most of what this site documents. I’d love to hear from <strong>researchers</strong> who want to critique my work or talk through the areas I’ve spent time in, from <strong>students</strong> who want a perspective that isn’t one Google search away, and from <strong>recruiters, founders</strong> and anyone who can open the next door. <em>Generic outreach and anything scam-shaped will, regrettably, go unread.</em></p>
      <p>The best way to reach me is <a href="https://www.linkedin.com/in/aditya-pratap-singh25/" target="_blank" rel="noopener noreferrer">LinkedIn</a> or <a href="mailto:adityasingh.devs@gmail.com">email</a>, and <a href="https://github.com/AdityaSinghDevs" target="_blank" rel="noopener noreferrer">GitHub</a> works for anything code-shaped.</p>

      <div class="ap-contact">
        <div>
          <p class="ap-eyebrow">Email</p>
          <p class="ap-email"><span id="ap-email-text">adityasingh.devs@gmail.com</span> <button type="button" class="ap-copy" id="ap-copy">Copy</button></p>
          <span class="ap-sr" id="ap-copy-status" aria-live="polite"></span>
          <p class="ap-contact-links"><a href="https://www.linkedin.com/in/aditya-pratap-singh25/" target="_blank" rel="noopener noreferrer">LinkedIn</a> · <a href="https://github.com/AdityaSinghDevs" target="_blank" rel="noopener noreferrer">GitHub</a> · <a href="{{ site.baseurl }}/files/resume.pdf" target="_blank" rel="noopener noreferrer">Resume (PDF)</a></p>
        </div>
        <!-- <a class="ap-btn" href="{{ site.baseurl }}/files/resume.pdf" target="_blank" rel="noopener noreferrer">Download resume</a> -->
      </div>

      <p class="ap-updated">Last updated {{ page.last_updated | date: "%B %Y" }}</p>
    </section>

  </div>

  <button type="button" class="ap-top" id="ap-top" aria-label="Back to top">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 19V5M5 12l7-7 7 7"/></svg>
  </button>

</div>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Aditya Pratap Singh",
  "url": "https://adityasinghdevs.github.io/",
  "jobTitle": "AI researcher in training",
  "affiliation": "VIPS-TC, GGSIPU",
  "sameAs": [
    "https://www.linkedin.com/in/aditya-pratap-singh25/",
    "https://github.com/AdityaSinghDevs",
    "https://x.com/emberveils"
  ]
}
</script>

<script>
(function () {
  var page = document.querySelector('.ap-page');

  /* Scrollspy for the "On this page" links */
  var sections = [].slice.call(document.querySelectorAll('.ap-main section[id]'));
  var links = [].slice.call(document.querySelectorAll('.ap-toc a'));
  if ('IntersectionObserver' in window && sections.length) {
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        if (!e.isIntersecting) return;
        links.forEach(function (a) {
          var on = a.getAttribute('href') === '#' + e.target.id;
          a.classList.toggle('is-active', on);
          if (on) { a.setAttribute('aria-current', 'true'); } else { a.removeAttribute('aria-current'); }
        });
      });
    }, { rootMargin: '-30% 0px -60% 0px' });
    sections.forEach(function (s) { io.observe(s); });
  }

  /* Copy email */
  var copyBtn = document.getElementById('ap-copy');
  var status = document.getElementById('ap-copy-status');
  if (copyBtn) {
    copyBtn.addEventListener('click', function () {
      var text = document.getElementById('ap-email-text').textContent.trim();
      function done() {
        copyBtn.textContent = 'Copied ✓';
        if (status) status.textContent = 'Email address copied';
        setTimeout(function () { copyBtn.textContent = 'Copy'; if (status) status.textContent = ''; }, 1500);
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
  }

  /* Back to top */
  var top = document.getElementById('ap-top');
  if (top) {
    window.addEventListener('scroll', function () {
      top.classList.toggle('is-visible', window.scrollY > 600);
    }, { passive: true });
    top.addEventListener('click', function () {
      window.scrollTo({ top: 0, behavior: 'smooth' });
    });
  }

  /* Match the back-to-top button to the current theme background */
  function pageBg() {
    var el = page;
    while (el) {
      var c = getComputedStyle(el).backgroundColor;
      if (c && c !== 'rgba(0, 0, 0, 0)' && c !== 'transparent') return c;
      el = el.parentElement;
    }
    return '#fff';
  }
  function syncBg() { if (page) page.style.setProperty('--ap-bg', pageBg()); }
  syncBg();
  var mo = new MutationObserver(function () { setTimeout(syncBg, 50); });
  mo.observe(document.documentElement, { attributes: true });
  mo.observe(document.body, { attributes: true });
  document.addEventListener('click', function () { setTimeout(syncBg, 100); });
})();
</script>
{:/nomarkdown}