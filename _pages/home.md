---
title: "Home"
layout: signature
permalink: /
---
{% assign pi = site.data.pi[0] %}
<section class="sig-hero" markdown="0">
<div class="sig-hero-text">
<p class="sig-status"><span class="sig-dot" aria-hidden="true"></span>PhD candidate, Cnam and ECE Paris, 2026–2029</p>
<p class="sig-hello">Hello, I'm</p>
<h1 class="sig-name">Huyen-Trang Le</h1>
<p class="sig-role">I build networked systems whose <em class="sig-mark tone-teal">timing</em> and <em class="sig-mark tone-violet">privacy</em> can be proven.</p>
<p class="sig-lab">{{ pi.lab_line | default: site.institution }}</p>
<div class="sig-actions">
<a class="sig-btn sig-btn-solid" href="{{ '/research/' | relative_url }}">{% include icon.html name="flask" %} Research</a>
<a class="sig-btn" href="{{ '/about/' | relative_url }}">{% include icon.html name="user" %} About me</a>
<a class="sig-btn" href="{{ '/contact/' | relative_url }}">{% include icon.html name="envelope" %} Contact</a>
</div>
<ul class="sig-chips" aria-label="Research interests">
{% for area in site.data.research_areas %}{% for label in area.chips %}<li><a class="tone-{{ area.tone | default: 'teal' }}" href="#area-{{ area.id }}" title="{{ area.name }}">{{ label }}</a></li>{% endfor %}
{% endfor %}</ul>
<div class="sig-social">
{% if site.links.google_scholar and site.links.google_scholar != "" %}<a href="{{ site.links.google_scholar }}" class="icon-link brand-scholar" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
{% if site.links.orcid and site.links.orcid != "" %}<a href="{{ site.links.orcid }}" class="icon-link brand-orcid" title="ORCID" aria-label="ORCID">{% include icon.html name="orcid" %}</a>{% endif %}
{% if site.links.github and site.links.github != "" %}<a href="{{ site.links.github }}" class="icon-link brand-github" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
{% if site.links.linkedin and site.links.linkedin != "" %}<a href="{{ site.links.linkedin }}" class="icon-link brand-linkedin" title="LinkedIn" aria-label="LinkedIn">{% include icon.html name="linkedin" %}</a>{% endif %}
{% if site.email %}<a href="mailto:{{ site.email }}" class="icon-link brand-email" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>{% endif %}
</div>
</div>
<div class="sig-portrait">
<img src="{{ site.photo | prepend: '/images/' | relative_url }}?v={{ site.time | date: '%s' }}" alt="{{ site.name }}" width="330" height="330" fetchpriority="high">
<p class="sig-proof sig-proof-a tone-teal"><span class="sig-proof-k">Network calculus</span>Provable worst-case bound</p>
<p class="sig-proof sig-proof-b tone-violet"><span class="sig-proof-k">Zero-knowledge</span>Verified, nothing revealed</p>
</div>
</section>

<section class="sig-section" id="about" markdown="0">
<p class="sig-label">About</p>
<h2 class="sig-title">Two kinds of proof, one research line</h2>
<div class="sig-bento">
<article class="sig-tile sig-tile-intro">
<p>My research is on <strong>trustworthy networked systems</strong>: networks whose timing can be proven, and data infrastructures whose privacy can be proven.</p>
<p>On the networking side, I use deterministic <a href="https://en.wikipedia.org/wiki/Network_calculus" target="_blank" rel="noopener">network calculus</a> to certify worst-case latency in <a href="https://1.ieee802.org/tsn/" target="_blank" rel="noopener">Time-Sensitive Networks</a>. On the data side, I build blockchain platforms with zero-knowledge proofs and decentralised storage, so that health data records, from clinical EHRs to genomic data, can be shared, audited and analysed without exposing patients.</p>
<a class="sig-more" href="{{ '/about/' | relative_url }}">More about me {% include icon.html name="arrow-up" class="sig-arrow" %}</a>
</article>
<article class="sig-tile sig-tile-now tone-teal">
<p class="sig-tile-k">{% include icon.html name="graduation-cap" %} Now</p>
<h3>{{ pi.phd.title }}</h3>
<p class="sig-tile-meta">{{ pi.phd.institutions }}</p>
<p class="sig-tile-meta">Since {{ pi.phd.start }}</p>
</article>
<article class="sig-tile sig-tile-path tone-amber">
<p class="sig-tile-k">{% include icon.html name="map-pin" %} Path</p>
<ol class="sig-path">
{% for e in pi.educationshort %}{% assign parts = e | split: ") " %}<li><span class="sig-year">{{ parts[0] | remove: "(" }}</span><span>{{ parts[1] }}</span></li>
{% endfor %}</ol>
</article>
<article class="sig-tile sig-tile-award tone-rose">
<p class="sig-tile-k">{% include icon.html name="trophy" %} Recognition</p>
<ul class="sig-awards">
{% for award in site.data.awards limit:3 %}<li>{% if award.url %}<a href="{{ award.url }}" target="_blank" rel="noopener">{{ award.name }}</a>{% else %}{{ award.name }}{% endif %}</li>
{% endfor %}</ul>
</article>
{% assign ece = site.data.locations | first %}
<article class="sig-tile sig-tile-map tone-violet">
<p class="sig-tile-k">{% include icon.html name="building" %} Based in Paris</p>
{% if ece.minimap %}{% include {{ ece.minimap }} lat=ece.lat lon=ece.lon %}{% endif %}
</article>
</div>
</section>

<section class="sig-section" id="research" markdown="0">
<p class="sig-label">Research</p>
<h2 class="sig-title">What I work on</h2>
<div class="sig-areas">
{% for area in site.data.research_areas %}
<article class="sig-area tone-{{ area.tone | default: 'teal' }}" id="area-{{ area.id }}">
<div class="sig-area-head"><span class="icon-badge tone-{{ area.tone | default: 'teal' }}">{% include icon.html name=area.icon %}</span><h3>{{ area.name }}</h3></div>
{% if area.keywords %}<span class="sig-kw">{% for k in area.keywords %}<span>{{ k }}</span>{% endfor %}</span>{% endif %}
<p class="sig-area-text">{{ area.method }}</p>
{% if area.tech %}<p class="sig-tech"><strong>Technologies</strong> {{ area.tech | join: ", " }}</p>{% endif %}
</article>
{% endfor %}
</div>
<a class="sig-more" href="{{ '/research/' | relative_url }}">Publications and talks {% include icon.html name="arrow-up" class="sig-arrow" %}</a>
</section>

{% assign featured = site.data.projects | where: "featured", true %}
{% if featured.size > 0 %}
<section class="sig-section" id="work" markdown="0">
<p class="sig-label">Featured work</p>
<h2 class="sig-title">Things I have built with my teams</h2>
<div class="sig-work">
{% for project in featured %}
{% assign cat = site.data.project_categories | where: "id", project.category | first %}
{% assign img_src = project.image %}{% if img_src %}{% unless img_src contains "://" %}{% assign img_src = img_src | prepend: "/" | relative_url %}{% endunless %}{% endif %}
<a class="sig-card tone-{{ cat.tone | default: 'teal' }}" href="{{ '/projects/#' | append: project.category | relative_url }}">
<span class="sig-card-img{% if project.image_style == 'diagram' %} is-diagram{% endif %}">{% if img_src %}<img src="{{ img_src }}" alt="" loading="lazy">{% else %}{% include icon.html name=cat.icon %}{% endif %}</span>
<span class="sig-card-body">
<span class="sig-card-meta">{{ project.kicker | default: cat.title }}{% if project.year %}, {{ project.year }}{% endif %}</span>
<h3>{{ project.short | default: project.name }}</h3>
<span class="sig-card-text">{{ project.summary }}</span>
</span>
</a>
{% endfor %}
</div>
<a class="sig-more" href="{{ '/projects/' | relative_url }}">All projects {% include icon.html name="arrow-up" class="sig-arrow" %}</a>
</section>
{% endif %}

{% capture selected %}{% bibliography --query @*[selected=true] --template bibcompact %}{% endcapture %}
<section class="sig-section sig-split" markdown="0">
{% if selected contains "pub-compact" %}
<div>
<p class="sig-label">Publications</p>
<h2 class="sig-title">Selected papers</h2>
<div class="sig-panel pub-compact-list">
{{ selected }}
</div>
<a class="sig-more" href="{{ '/research/#publications' | relative_url }}">All publications {% include icon.html name="arrow-up" class="sig-arrow" %}</a>
</div>
{% endif %}
<div>
<p class="sig-label">News</p>
<h2 class="sig-title">Lately</h2>
<ol class="sig-panel sig-news">
{% for article in site.data.news limit:4 %}<li><span class="sig-year">{{ article.date }}</span><span>{{ article.headline }}</span></li>
{% endfor %}</ol>
<a class="sig-more" href="{{ '/allnews.html' | relative_url }}">All news {% include icon.html name="arrow-up" class="sig-arrow" %}</a>
</div>
</section>

<section class="sig-section" markdown="0">
<p class="sig-label">Elsewhere</p>
<div class="sig-links">
<a class="sig-link tone-green" href="{{ '/teaching/' | relative_url }}">{% include icon.html name="graduation-cap" %}<span><strong>Teaching</strong>Network courses</span></a>
<a class="sig-link tone-teal" href="{{ '/learning/' | relative_url }}">{% include icon.html name="notebook" %}<span><strong>Learning materials</strong>Lab notes, courses, certificates</span></a>
<a class="sig-link tone-amber" href="{{ '/about/' | relative_url }}">{% include icon.html name="trophy" %}<span><strong>Awards and press</strong>Recognition and interviews</span></a>
<a class="sig-link tone-violet" href="{{ '/contact/' | relative_url }}">{% include icon.html name="map-pin" %}<span><strong>Contact</strong>ECE and Cnam, Paris</span></a>
</div>
</section>
