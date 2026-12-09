---
title: "About"
layout: gridlay
sitemap: true
permalink: /about/
---

{::nomarkdown}
<div class="about-hero">
  <div class="about-image">
    <img src="{{ site.baseurl }}/images/about_image.jpeg" alt="Aditya Pratap Singh">
  </div>
  <div class="about-content">
    <h2>About me</h2>
    <p>Hey, I'm Aditya, a final-year undergraduate in AI and Data Science, aspiring to become an AI researcher who works out what happens inside these models and builds the tools to investigate it.</p>
    <p>The pace at which the frontier labs are pushing model capabilities is extraordinary, and I'm all here for it. But much of modern AI is still treated as a black box: we can observe what a model does and measure how well it performs without understanding what gives rise to its behaviour, and capability without understanding is a bet. That's where <strong>mechanistic interpretability</strong> comes in, and it's where my heart and interest lie. My bet is that it isn't an academic curiosity parked beside "real" AI progress, but one of the more direct routes to AI that is trustworthy as well as capable: systems whose internal processes we can inspect, whose unintended behaviours we can identify, and whose failure modes we can understand before they become consequential.</p>
    <p>Drawn to psychology, philosophy and neuroscience from a young age, I'm especially curious about identity and behaviour. Could a model develop internal representations resembling a self, a persona, or a consistent sense of "I" across contexts, and what might that share with biological neural systems? I'm exploring this through evaluation awareness, steering and causal interventions, and persona representations, following work like Anthropic's <a href="https://www.anthropic.com/research/assistant-axis">Assistant Axis</a>, <a href="https://www.anthropic.com/research/global-workspace">global workspace</a> and <a href="https://www.anthropic.com/research/introspection">introspection</a> research, and <a href="https://arxiv.org/abs/2308.08708">Butlin et al.</a> on indicators of consciousness in AI. AGI, after all, seems to accompany the unveiling of almost every new model, which I find funnier than I should. I don't presume current models are conscious, only that the questions deserve rigorous investigation rather than dismissal. This might lead to humanity's next step, or it might be a Wall Street scam. Who knows. I'd defend it even against a senior researcher, though I'd rather do so with evidence than conviction alone. Something worth citing, once I've actually earned it.</p>
  </div>
</div>
{:/nomarkdown}

## My journey

<p>I've probably been a curious nerd for as long as I can remember. Growing up, I was fascinated by the sciences, particularly physics and biology, and eventually developed a love for reading after stumbling upon novels like Harry Potter. As personal struggles unfolded and I grew older, that curiosity took a more introspective turn, drawing me towards human psychology, philosophy and metaphysics, and questions surrounding consciousness, identity, human nature and our place in the larger scheme of things. Engineering eventually brought me into AI, right as the field was taking off. I initially explored different domains, from web development and blockchain to building applications and machine learning systems, but it was the mathematical foundations of deep learning, the intricacies of neural networks and the process of unpacking research papers that truly captivated me. Discovering transformers and eventually mechanistic interpretability, it was almost as if the interests I had carried for years found their perfect convergence, opening up an entirely new avenue to explore questions of identity and cognition in artificial systems. It hasn't been without its uncertainties. Identity and persona sound profound until you try to measure them, and then they turn slippery fast.</p>

<p>Alongside this, I've found an equally strong inclination towards bringing people together and building things beyond myself, which led me to help establish and lead Advait, the AI community at my college, growing it past over hundreds of members and building a culture of learning, research, collaboration and technical development. Building teams, establishing work divisions and creating an environment where people could take ownership and grow together taught me a great deal about leadership and collective endeavour. Today, I approach this whole AI landscape with a considerably more grounded perspective, with a deeper appreciation for mathematical foundations, engineering complexity and experimental rigour, while remaining just as fascinated by the questions that first drew me towards it. I'm still learning, and still working out where the most meaningful opportunities lie. The next chapters are about mastering the fundamentals, doing serious research, finding like-minded people and eventually building something that contributes meaningfully to the field and, hopefully one day, to humanity at large. I want to be someone who didn't merely follow the evolution of technology, but helped shape it, through research, leadership and the willingness to pursue difficult questions even when the answers aren't immediately apparent.</p>

## What I'm looking for

Right now, I'm looking for a <strong>research internship</strong>, ideally one close to the questions I write about on this site: a <em>fellowship that pays properly</em>, a research lab building something real, or a startup working close to the metal. I'm open to other corners of AI research too, and an <strong>AI engineering internship</strong> works just as well if the problems are good. I graduate in 2027, so over the next 8 to 12 months I'm aiming for a <strong>well-paid full-time role</strong> of the same kind. I'm happy to work remotely if the work and the pay justify it, though I'd love the experience of an actual office in India or abroad.

What I bring is stubborn dedication, a questioning streak and a sharp eye for what's quietly broken, which is most of what this site documents. I'd love to hear from <strong>researchers</strong> who want to critique my work or talk through the areas I've spent time in, from <strong>students</strong> who want a perspective that isn't one Google search away, and from <strong>recruiters, founders</strong> and anyone who can open the next door. <em>Generic outreach and anything scam-shaped will, regrettably, go unread.</em>

The best way to reach me is <a href="https://www.linkedin.com/in/aditya-pratap-singh25/">LinkedIn</a> or <a href="mailto:adityasingh.devs@gmail.com">email</a>, and <a href="https://github.com/AdityaSinghDevs">GitHub</a> works for anything code-shaped.

## My work, and how I work

My research sits where mechanistic interpretability meets identity and behaviour, run on small open models and free compute, which keeps me honest about what I can claim. In <a href="https://adityasinghdevs.github.io/work/at-the-threshold.html"><strong>At the Threshold</strong></a>, I trained a 25-million-parameter character-level transformer (<a href="https://github.com/AdityaSinghDevs/nanolens"><strong>NanoLens</strong></a>, inspired by Karpathy's nanoGPT), mapped all 64 of its attention heads into six circuit types, and cross-checked the result against hidden-state geometry to locate a computational threshold at Layer 3. In <a href="https://adityasinghdevs.github.io/work/proteus.html"><strong>Proteus</strong></a>, I asked whether a model steered out of saying "I'm being tested" still believes it, and found the apparent surviving belief was most likely a bias introduced by the steering itself. In <em>Mirror, Not Mask</em>, currently under submission to a venue, I tested whether what a model says about its persona tracks the geometry of its activations, across three models from two families.

I'm an engineer at heart, too. <a href="https://github.com/AdityaSinghDevs/tesseract"><strong>Tesseract</strong></a> is a text-to-3D inference system with async FastAPI serving and a benchmarking study (published in <a href="https://pub.towardsai.net/treating-ml-inference-as-a-system-not-a-function-call-0935e9781931">Towards AI</a>) that found a 330× CPU-to-GPU gap. I've also worked on Intel's <strong>OpenVINO</strong> ecosystem, and I'm now building <strong>Tapeloom</strong>, a NumPy-only autograd engine for transformers where every backward pass is derived by hand and checked against PyTorch. It makes no speed claims, which is the most honest benchmark I could think of.

I'm equal parts <strong>perfectionist</strong> and <strong>stubborn</strong>, with curiosity doing most of the driving. I read the literature properly and trace every citation to its source, then assume my clean result is probably wrong: I build the placebo before the claim, sanity-check my own tooling, and list every alternative explanation I can think of before anyone else does. The failures go on the page next to the findings. I'd rather make a smaller claim that survives questioning than a bigger one that doesn't, and I'm happy to be argued out of anything the evidence doesn't support, though it does take evidence. It's a slow way to do research. It's also the only one I trust.


## Beyond the terminal

My taste in music changes with whatever I'm doing. Deep work and reading get <strong>classical</strong>, mostly violin (Paganini, Vivaldi, Mozart, Mahler), or <em>grungy old-school Radiohead</em> when I want the walls to feel closer. Coding sessions run on old-school hip hop and Bollywood mush. The gym gets Black Sabbath and Metallica, and anything involving travel or aimless wandering belongs to Kanye, Travis Scott, Eminem and Tyler. Yes, it's a lot of range. No, I won't be taking questions.

I've been <strong>sketching and painting for almost twenty years</strong>, entirely self-taught, and I'm drawn to abstract art that has a personality: pieces that keep unfolding the longer you stare, and that make the effort look effortless. My other great leisure obsession is <strong>horror cinema</strong>. I've watched 80-plus films from the US, Indonesia, Russia, the Netherlands, Thailand, Japan, Korea, Argentina and ofc India, you name it! and I'm still not tired of being unsettled.

The philosophical rabbit holes are the deepest ones. I've swung from the nihilism of <strong>Schopenhauer</strong> and <strong>Mainländer</strong> to <strong>Nietzsche's</strong> will to power and his view of suffering, found a different kind of peace in <strong>Dostoevsky</strong> and <strong>Machiavelli</strong>, and leaned on <strong>Camus's</strong> absurdism when things got hard. Nietzsche is the one who stuck. It's also not an accident that my first transformer was trained on Dostoevsky: some of us really do take our hobbies to work.

<style>
.about-hero {
  display: grid;
  grid-template-columns: 400px 1fr;
  gap: 50px;
  align-items: start;
  margin-top: 40px;
  margin-bottom: 40px;
}
.about-image {
  margin-top: 60px;
}
.about-image img {
  width: 100%;
  height: auto;
  min-height: 600px;
  border-radius: 16px;
  object-fit: cover;
  max-width: 400px;
}
.about-content h2 {
  margin-top: 0;
  margin-bottom: 20px;
  font-family: 'Alegreya', Georgia, 'Times New Roman', serif;
}
.about-content p {
  margin: 0 0 20px 0;
  line-height: 1.7;
  font-family: 'Alegreya', Georgia, 'Times New Roman', serif;
}
#gridid p {
  font-family: 'Alegreya', Georgia, 'Times New Roman', serif;
  line-height: 1.7;
}
#gridid h2 {
  font-family: 'Alegreya', Georgia, 'Times New Roman', serif;
}
#gridid a {
  color: #3498db;
}
[data-theme="dark"] #gridid a {
  color: #5dade2;
}
@media (max-width: 1100px) {
  .about-hero {
    grid-template-columns: 1fr;
  }
  .about-image {
    max-width: 400px;
    margin: 0 auto;
  }
}
@media (max-width: 600px) {
  .about-image {
    max-width: 300px;
  }
}
</style>




----------------


<!-- # About me

Hey, I'm Aditya, an undergraduate in my final year of Computer Science Engineering, majoring in AI and Data Science, and aspiring to become an AI researcher working to understand what happens inside these models and develop the tools to investigate it. The current AI landscape is fascinating to watch. From OpenAI and Anthropic to Google DeepMind, the pace at which these labs are pushing the boundaries of model capabilities is extraordinary. Much of modern AI, however, is still treated as a black box: we can observe what a model does, measure how well it performs, and build increasingly sophisticated systems around it, without necessarily understanding what gives rise to its behaviour. And trust me, I'm all here for it. But capability without understanding is a bet. As these systems become more capable and increasingly consequential, we need ways to inspect their internal processes, identify unintended behaviours and hidden failure modes, and build stronger foundations for AI safety and model improvement. That's where **mechanistic interpretability** comes in, and it's where my heart and interest lie. I find the prospect of moving beyond evaluating models solely through their outputs, towards understanding the computations and representations that produce them, both intellectually compelling and increasingly important.

The field has already delivered some fascinating results. Researchers have [traced computation step by step through models](https://www.anthropic.com/research/tracing-thoughts-language-model), [audited models for hidden objectives](https://www.anthropic.com/research/auditing-hidden-objectives), identified [persona vectors](https://www.anthropic.com/research/persona-vectors) that can monitor and steer character traits, and demonstrated with [Golden Gate Claude](https://www.anthropic.com/news/golden-gate-claude) what amplifying a single internal concept can do. Beyond these, work on computational circuits and features, evaluation awareness, activation steering and causal interventions, interpretability benchmarks, and internal representations associated with personas and model behaviour continues to expand what we can investigate. My bet is that mechanistic interpretability isn't just an academic curiosity parked beside "real" AI progress. It's one of the more direct routes towards AI that is trustworthy as well as capable: systems whose internal processes we can inspect, whose unintended behaviours we can identify, and whose failure modes we can understand before they become consequential. More fundamentally, understanding how capabilities and limitations emerge could give us better ways to improve these systems, rather than endlessly stacking capabilities on top of a black box and hoping for the best.

Where I see myself taking this interest, at least as of now, is somewhere a little less conventional. Having been drawn to human psychology, philosophy and neuroscience from a comparatively young age, I've always been fascinated by questions surrounding identity, cognition and behaviour. What might these concepts look like inside a model? Could a model develop internal representations resembling a self, a persona, or a consistent sense of "I" across contexts? And might studying these representations reveal meaningful parallels with how identity and cognition emerge in biological neural systems? These are questions I'd like to explore at the intersection of mechanistic interpretability and model self-representation, through directions such as **evaluation awareness, representational similarity analysis (RSA), assistant and persona representations, activation geometry, introspection, and computational theories of consciousness**. Work such as Anthropic's [Assistant Axis](https://www.anthropic.com/research/assistant-axis), [Persona Vectors](https://www.anthropic.com/research/persona-vectors), [Global Workspace and J-lens](https://www.anthropic.com/research/global-workspace), [research on model introspection](https://www.anthropic.com/research/introspection), and [Butlin et al.'s work on indicators of consciousness in AI systems](https://arxiv.org/abs/2308.08708) makes this an especially fascinating direction to follow. I realise that taking these questions towards consciousness, and perhaps even AGI one day, might seem wildly ambitious or impractical by conventional academic standards. AGI, after all, is a word that seems to accompany the unveiling of almost every new model these days, which I find funnier than I should. But I don't presume that current models are conscious, or that these lines of investigation necessarily lead there. I simply think the questions deserve rigorous investigation rather than dismissal. Perhaps this field leads towards something fundamental to humanity's next step, or perhaps the entire enterprise turns out to be a rather elaborate Wall Street exercise. Who knows. It's a direction I'd defend even against considerable scepticism from a senior researcher, though I'd much rather do so with evidence than conviction alone. It's the kind of research I want to dedicate my time to, and the kind of finding I'd eventually like to leave behind: something worth citing, once I've actually earned it. -->

<!-- # About me

Hey, I'm Aditya, an undergrad currently in his final year of Computer Science Engineering majoring in AI and Data Science, and aiming to become an AI researcher who works out what happens inside these models and builds the tools to prove it.

The usual picture of modern AI is that of a black box somehow capable of exhibiting human-like behaviour, or a model that, given enough parameters and training data, becomes capable enough to clear increasingly demanding benchmarks. Which isn't entirely false. And with the advent of Applied AI and the growing ecosystem of AI systems and products, it's no surprise that performance has become such a major focus, especially with the big players developing models with increasingly astonishing capabilities. And trust me, I'm all here for it. But capability without understanding is a bet. As with capabilities advancing this quickly, understanding these models becomes important for reasons that go well beyond intellectual curiosity. It matters for AI safety, for identifying unintended behaviours and hidden failure modes before they become consequential, and for developing systems whose decisions and internal processes we can actually inspect and trust. It could also help us improve models more fundamentally, by understanding what gives rise to their capabilities, where their limitations originate, and how changes to their architecture, representations or training shape the way they behave. Rather than treating these systems as black boxes and relying solely on their outputs, the goal is to develop ways of looking inside them, understanding how they work, and gradually turning those black boxes into something closer to white boxes.

The field has already delivered some fascinating results. Researchers have [traced computation step by step through models](https://www.anthropic.com/research/tracing-thoughts-language-model), [audited models for hidden objectives](https://www.anthropic.com/research/auditing-hidden-objectives), identified [persona vectors](https://www.anthropic.com/research/persona-vectors) that can monitor and steer character traits, and demonstrated with [Golden Gate Claude](https://www.anthropic.com/news/golden-gate-claude) what amplifying a single internal concept can do. Beyond these, work on computational circuits and features, evaluation awareness, activation steering and causal interventions, benchmarking interpretability methods, and the internal representations associated with personas and model behaviour continues to expand what we can investigate. My bet is that mechanistic interpretability isn't just an academic curiosity parked beside "real" AI progress. It's one of the more direct routes towards AI that is trustworthy as well as capable: systems whose internal processes we can inspect, whose hidden objectives and unintended behaviours we can identify, and whose failure modes we can understand before they become consequential. It could also give us a more fundamental way to improve models, by understanding what gives rise to their capabilities and limitations, rather than relying solely on trial and error. We should be able to build on an understanding of these systems, instead of endlessly stacking capabilities on top of a black box and hoping for the best.

Where I see myself taking this interest, at least as of now, is somewhere a little less conventional. Having been inclined towards human psychology, philosophy and neuroscience from a comparatively young age, I've always been drawn to questions surrounding identity, cognition and behaviour. Where might these concepts manifest inside a model? What would it mean for a model to represent something resembling a self, a persona, or a consistent sense of "I" across contexts? And could any of this have meaningful parallels with how identity and cognition emerge in biological neural systems?

These are questions I'm increasingly interested in exploring as my understanding of the field develops, particularly at the intersection of mechanistic interpretability and model self-representation. Some of the directions I've been drawn towards so far include **evaluation awareness, representational similarity analysis (RSA), assistant and persona representations, activation geometry, introspection, and computational theories of consciousness**. Research such as Anthropic's [Assistant Axis](https://www.anthropic.com/research/assistant-axis), [Persona Vectors](https://www.anthropic.com/research/persona-vectors), and [Global Workspace and J-lens work](https://www.anthropic.com/research/global-workspace), alongside studies such as [Looking Inward: Language Models Can Learn About Themselves by Introspection](https://arxiv.org/abs/2410.13787) and Anthropic's [Emergent Introspective Awareness in Large Language Models](https://www.anthropic.com/research/introspection), has made this space all the more fascinating to follow. I'd eventually like to investigate these questions more deeply, perhaps even develop my own research around them, and see where the evidence leads.

And although perhaps wildly ambitious and impractical by conventional academic standards, I feel these questions could eventually lead us towards something as fundamental as consciousness, and maybe even towards stumbling upon AGI one day. Not to mention, AGI, which is a claim every lab seems to make about every new model, and I find that funnier than I should. But the serious work is careful. With emerging work such as Anthropic's [Global Workspace](https://www.anthropic.com/research/global-workspace) and [introspection](https://www.anthropic.com/research/introspection) research, the [J-lens](https://www.anthropic.com/research/global-workspace), and [Butlin et al.'s work on indicators of consciousness in AI systems](https://arxiv.org/abs/2308.08708), these questions are becoming increasingly possible to investigate, even if we're nowhere near definitive answers. Perhaps this field is leading somewhere fundamental to humanity's next step, or perhaps the entire enterprise turns out to be a rather elaborate Wall Street Scam. Who knows. Either way, it's an opinion I'd defend even against considerable scepticism from a senior researcher. These questions deserve rigorous investigation, not dismissal simply because they're difficult or ambitious. That's the version of this field I want to spend my time in, and the kind of finding I'd eventually like to leave behind: something worth citing, once I've actually earned it. -->





<!-- > I build machines that learn, explain what I learn to machines (and humans), and sometimes convince both that I know what I’m doing.

I'm a second-year B.Tech student majoring in Artificial Intelligence and Data Science at GGSIPU (VIPS-TC), and I spend most of my time messing around with machine learning models, embedded sensors, radar signatures, and large language models.

My projects range from drone-vs-bird classifiers using micro-Doppler radar signatures, to low-cost conservation kits with ESP32s, to building LLM-based Reddit persona generators (yes, really). When I’m not coding, I lead Advait (our AI society), contribute to open source (OpenVINO), and occasionally breathe.

### Interests
- Efficient AI: QLoRA, LLM fine-tuning, edge-device optimization
- Vision & Sensing: Micro-Doppler, CV on ESP32, depth + segmentation
- Open Source: Dev infra, ML logging, inference pipelines
- Federated Learning (the next thing I want to write a paper on)

### Leadership
Currently Deputy Vice President of Advait (AI Society, VIPS-TC) where I host events, hackathons, and contribute to building an AI culture that goes beyond buzzwords. -->

<!-- ### Contact
- 📧 [Email](mailto:adityasingh.devs@gmail.com)
- 💻 [GitHub](https://github.com/AdityaSinghDevs)
- 🔗 [LinkedIn](https://www.linkedin.com/in/aditya-pratap-singh25/)
- 📄 [Download Resume](/files/resume.pdf)

---

Let’s build something meaningful — or at least get the accuracy above 94%. -->
