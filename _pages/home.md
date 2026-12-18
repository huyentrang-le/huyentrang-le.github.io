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
<div class="sig-head"><div><p class="sig-label">About</p>
<h2 class="sig-title">Two kinds of proof, one research line</h2></div>
<a class="sig-more" href="{{ '/about/' | relative_url }}">More about me {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
<div class="sig-bento">
<article class="sig-tile sig-tile-intro">
<p>My research is on <strong>trustworthy networked systems</strong>: networks whose timing can be proven, and data infrastructures whose privacy can be proven.</p>
<p>On the networking side, I use deterministic <a href="https://en.wikipedia.org/wiki/Network_calculus" target="_blank" rel="noopener">network calculus</a> to certify worst-case latency in <a href="https://1.ieee802.org/tsn/" target="_blank" rel="noopener">Time-Sensitive Networks</a>. On the data side, I build blockchain platforms with zero-knowledge proofs and decentralised storage, so that health data records, from clinical EHRs to genomic data, can be shared, audited and analysed without exposing patients.</p>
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
</div>
</section>

<section class="sig-section" id="research" markdown="0">
<div class="sig-head"><div><p class="sig-label">Research</p>
<h2 class="sig-title">What I work on</h2></div>
<a class="sig-more" href="{{ '/research/' | relative_url }}">View more {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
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

</section>

{% assign featured = site.data.projects | where: "featured", true %}
{% if featured.size > 0 %}
<section class="sig-section" id="work" markdown="0">
<div class="sig-head"><div><p class="sig-label">Featured work</p>
<h2 class="sig-title">Things I have built with my teams</h2></div>
<a class="sig-more" href="{{ '/projects/' | relative_url }}">All projects {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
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
</section>
{% endif %}

{% capture selected %}{% bibliography --query @*[selected=true] --template bibcompact %}{% endcapture %}
<section class="sig-section" id="highlights" markdown="0">
<div class="sig-head"><div><p class="sig-label">Highlights</p>
<h2 class="sig-title">Papers, news and the rest</h2></div></div>
<div class="sig-boxes">

{% if selected contains "pub-compact" %}
<div class="section-card home-card sig-box-wide">
{% include card-head.html title="Selected publications" icon="book-open" tone="blue" url="/research/#publications" %}
<div class="pub-compact-list">
{{ selected }}
</div>
</div>
{% endif %}

<div class="section-card home-card">
{% include card-head.html title="News" icon="newspaper" tone="rose" url="/allnews.html" more="All news" %}
<div class="news-timeline">
{% for article in site.data.news limit:3 %}
<div class="news-item">
<div class="news-date">{{ article.date }}</div>
<div class="news-headline">{{ article.headline }}</div>
</div>
{% endfor %}
</div>
</div>

{% if site.data.awards %}
<div class="section-card home-card">
{% include card-head.html title="Awards and recognition" icon="trophy" tone="amber" url="/about/" %}
<ul class="award-list">
{% for award in site.data.awards limit:4 %}
<li>{% if award.url %}<a href="{{ award.url }}" target="_blank" rel="noopener">{{ award.name }}</a>{% include link-icon.html url=award.url %}{% else %}{{ award.name }}{% endif %}</li>
{% endfor %}
</ul>
</div>
{% endif %}

<div class="section-card home-card">
{% include card-head.html title="Teaching" icon="graduation-cap" tone="green" url="/teaching/" %}
{% if site.data.teaching and site.data.teaching.size > 0 %}
<ul class="home-list compact">
{% for c in site.data.teaching limit:3 %}
<li><span class="home-list-title">{{ c.course }}</span><span class="home-list-meta">{{ c.institution }}{% if c.term %}, {{ c.term }}{% endif %}</span></li>
{% endfor %}
</ul>
{% else %}
<p class="home-card-note">Network courses coming soon.</p>
{% endif %}
</div>

{% if site.data.learning %}
<div class="section-card home-card">
{% include card-head.html title="Learning materials" icon="notebook" tone="teal" url="/learning/" %}
<ul class="home-list compact">
{% for cat in site.data.learning %}
{% assign n = 0 %}{% for g in cat.groups %}{% assign n = n | plus: g.items.size %}{% endfor %}
<li class="tone-{{ cat.tone }}"><a href="{{ '/learning/#' | append: cat.id | relative_url }}" class="home-list-title">{% include icon.html name=cat.icon class="home-list-icon" %}{{ cat.title }}</a><span class="home-list-meta">{{ n }} items in {{ cat.groups.size }} group{% if cat.groups.size != 1 %}s{% endif %}</span></li>
{% endfor %}
</ul>
</div>
{% endif %}

{% if site.data.locations %}
<div class="section-card home-card sig-box-wide">
{% include card-head.html title="Contact" icon="map-pin" tone="violet" url="/contact/" more="Maps" %}
<ul class="home-list compact sig-contact">
{% if site.email %}<li class="sig-contact-mail"><a href="mailto:{{ site.email }}" class="home-list-title">{{ site.email }}</a></li>{% endif %}
{% for loc in site.data.locations %}
<li><span class="home-list-title">{{ loc.lab | default: loc.name }}</span><span class="home-list-meta">{{ loc.address | remove: ", France" }}</span>{% if loc.minimap %}{% include {{ loc.minimap }} lat=loc.lat lon=loc.lon %}{% endif %}</li>
{% endfor %}
</ul>
</div>
{% endif %}

</div>
</section>
