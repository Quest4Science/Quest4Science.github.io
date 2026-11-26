---
layout: research
permalink: /
excerpt: "Haitian Li studies computer vision, 3D reconstruction and embodied AI at MMLab, Nanyang Technological University."
header:
  image: paper/monoart-cover.jpg
redirect_from:
  - /about/
  - /about.html
---
<section class="intro" aria-labelledby="about-me">
  <div class="bio-heading">
    <p class="kicker"><span class="dot"></span>MMLab · Nanyang Technological University</p>
    <h1 id="about-me">Haitian Li</h1>
    <p class="research-focus">Computer vision &amp; 3D<br><strong>Embodied AI</strong></p>
  </div>
  <a class="feature" href="{{ '/MonoArt/' | relative_url }}" aria-label="View the MonoArt project, ECCV 2026">
    <video width="960" height="720" poster="{{ '/images/paper/monoart-cover.jpg' | relative_url }}" autoplay loop muted playsinline aria-label="Articulated object reconstructions from MonoArt and three baseline methods">
      <source src="{{ '/images/paper/Monoart.mp4' | relative_url }}" type="video/mp4" media="(prefers-reduced-motion: no-preference)">
    </video>
    <span class="feature-caption">
      <span class="feature-title">MonoArt <small>ECCV 2026</small></span>
      <span class="feature-link">View project <span aria-hidden="true">↗</span></span>
      <span class="feature-description">Articulated 3D reconstruction from a single image</span>
    </span>
  </a>
  <div class="bio-body">
    <p class="bio-detail">I am Haitian Li, a Master's student in Artificial Intelligence (MSAI) at Nanyang Technological University (NTU), at MMLab@NTU, under the supervision of Research Fellow <a href="https://www.infinitescript.com/about/">Haozhe Xie</a> and Prof. <a href="https://liuziwei7.github.io/">Ziwei Liu</a>. Previously, I obtained my Bachelor's degree from Wuhan University.</p>
    <p class="bio-detail">My research focuses on computer vision, especially 3D vision, and more recently on embodied AI. I am motivated by the potential of AI to enhance productivity and make a positive impact on the world.</p>
    <div class="contact-links"><a class="primary" href="{{ site.author.googlescholar | escape }}">Google Scholar <span aria-hidden="true">↗</span></a><a class="email-link" href="mailto:{{ site.author.email }}">{{ site.author.email }}</a></div>
  </div>
</section>
<section id="publications" aria-labelledby="pub-heading">
  <div class="section-head"><h2 id="pub-heading">Publications</h2><a href="{{ '/publications/' | relative_url }}">Publication index <span aria-hidden="true">→</span></a></div>
  {% include research-papers.html %}
</section>
