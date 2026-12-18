---
title: "Home"
layout: signature
permalink: /
---
{% assign pi = site.data.pi[0] %}
<section class="sig-hero" markdown="0">
<div class="sig-hero-card">
<div class="profile-card">
<a href="{{ '/about/' | relative_url }}" aria-label="About">
<img src="{{ site.photo | prepend: '/images/' | relative_url }}?v={{ site.time | date: '%s' }}" class="profile-photo" alt="{{ site.name }}" width="140" height="140" fetchpriority="high">
</a>
<h1 class="profile-name">{{ site.name }}</h1>
<p class="profile-title">{{ site.title }}</p>
<p class="profile-institution profile-team">{{ pi.lab_line | default: site.institution }}</p>
<div class="profile-links">
{% if site.email %}<a href="mailto:{{ site.email }}" class="icon-link brand-email" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>{% endif %}
{% if site.links.cv and site.links.cv != "" %}<a href="{{ site.links.cv | prepend: '/' | relative_url }}" class="icon-link brand-cv" title="CV" aria-label="CV">{% include icon.html name="cv" %}</a>{% endif %}
{% if site.links.google_scholar and site.links.google_scholar != "" %}<a href="{{ site.links.google_scholar }}" class="icon-link brand-scholar" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
{% if site.links.github and site.links.github != "" %}<a href="{{ site.links.github }}" class="icon-link brand-github" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
{% if site.links.researchgate and site.links.researchgate != "" %}<a href="{{ site.links.researchgate }}" class="icon-link brand-scholar" title="ResearchGate" aria-label="ResearchGate">{% include icon.html name="researchgate" %}</a>{% endif %}
{% if site.links.orcid and site.links.orcid != "" %}<a href="{{ site.links.orcid }}" class="icon-link brand-orcid" title="ORCID" aria-label="ORCID">{% include icon.html name="orcid" %}</a>{% endif %}
{% if site.links.twitter and site.links.twitter != "" %}<a href="{{ site.links.twitter }}" class="icon-link brand-x" title="Twitter" aria-label="Twitter">{% include icon.html name="x-twitter" %}</a>{% endif %}
{% if site.links.linkedin and site.links.linkedin != "" %}<a href="{{ site.links.linkedin }}" class="icon-link brand-linkedin" title="LinkedIn" aria-label="LinkedIn">{% include icon.html name="linkedin" %}</a>{% endif %}
</div>
{% if site.data.pi[0].educationshort %}
<ul class="profile-education">
{% for education in site.data.pi[0].educationshort %}
<li>{{ education | replace: "-","&#8211;" }}</li>
{% endfor %}
</ul>
{% endif %}
<a class="view-more" href="{{ '/about/' | relative_url }}">More about me &rarr;</a>
</div>
</div>
<div class="sig-hero-text">
<h2 class="sig-intro-title">Introduction</h2>
<ul class="sig-chips" aria-label="Research interests">
{% for area in site.data.research_areas %}{% for label in area.chips %}<li><a class="tone-{{ area.tone | default: 'teal' }}" href="#area-{{ area.id }}" title="{{ area.name }}">{% include icon.html name=area.icon %}{{ label }}</a></li>{% endfor %}
{% endfor %}</ul>
<div class="sig-intro">
<p>My research is on <strong>trustworthy networked systems</strong>: networks whose timing can be proven, and data infrastructures whose privacy can be proven.
On the networking side, I use deterministic network calculus to certify worst-case latency in Time-Sensitive Networks.
On the data side, I build blockchain platforms with zero-knowledge proofs and decentralised storage so that health data records of different specifications, from clinical EHRs to genomic data, can be shared, audited and analysed without exposing patients.</p>
<p>I am a PhD candidate at <a href="https://www.cnam.fr/">Cnam</a> and <a href="https://www.ece.fr/">ECE Engineering School</a> in Paris (2026–2029), in the <a href="https://www.ece.fr/en/research-focuses-and-structuring">LyRIDS</a> and <a href="https://cedric.cnam.fr/">CEDRIC</a> laboratories.
My thesis uses deterministic <a href="https://en.wikipedia.org/wiki/Network_calculus">network calculus</a> to keep worst-case latency guarantees certified while <a href="https://1.ieee802.org/tsn/">Time-Sensitive Networks</a> are reconfigured at runtime.</p>
<p>Before my PhD, I completed an M2 in Computer Networks at <a href="https://www.univ-evry.fr/">Université d'Évry Paris-Saclay</a> and an engineering degree in Computer Science at <a href="https://hust.edu.vn/">HUST</a>, Hanoi.
I have worked on blockchain and zero-knowledge proofs for health and genomic data at <a href="https://www.ibisc.univ-evry.fr/">IBISC</a>, differential privacy for location data at the <a href="https://www.up.pt/feup/en/">Universidade do Porto</a> (master's internship), and deep reinforcement learning for edge-cloud systems at the <a href="https://bkcs.hust.edu.vn/">BKCS lab</a>.</p>
</div>
<div class="sig-actions">
<a class="sig-btn sig-btn-solid" href="{{ '/research/' | relative_url }}">{% include icon.html name="flask" %} Research</a>
<a class="sig-btn" href="{{ '/about/' | relative_url }}">{% include icon.html name="user" %} About me</a>
<a class="sig-btn" href="{{ '/contact/' | relative_url }}">{% include icon.html name="envelope" %} Contact</a>
</div>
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
{% if selected contains "pub-compact" %}
<section class="sig-section" id="publications" markdown="0">
<div class="sig-head"><div><p class="sig-label">Publications</p>
<h2 class="sig-title">Selected publications</h2></div>
<a class="sig-more" href="{{ '/research/#publications' | relative_url }}">View more {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
<div class="section-card home-card sig-panel">
<div class="pub-compact-list">
{{ selected }}
</div></div>
</section>{% endif %}

<section class="sig-section" id="news" markdown="0">
<div class="sig-head"><div><p class="sig-label">Updates</p>
<h2 class="sig-title">News</h2></div>
<a class="sig-more" href="{{ '/allnews.html' | relative_url }}">All news {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
<div class="section-card home-card sig-panel">
<div class="news-timeline">
{% for article in site.data.news limit:3 %}
<div class="news-item">
<div class="news-date">{{ article.date }}</div>
<div class="news-headline">{{ article.headline }}</div>
</div>
{% endfor %}
</div></div>
</section>
{% if site.data.research_topics %}
<section class="sig-section" id="topics" markdown="0">
<div class="sig-head"><div><p class="sig-label">Research</p>
<h2 class="sig-title">Research topics</h2></div>
<a class="sig-more" href="{{ '/research/' | relative_url }}">View more {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
<div class="section-card home-card sig-panel">
<ul class="home-list">
{% for topic in site.data.research_topics limit:3 %}
<li><a href="{{ '/research/' | relative_url }}" class="home-list-title">{{ topic.title }}</a><span class="home-list-meta">{{ topic.summary }}</span></li>
{% endfor %}
</ul></div>
</section>{% endif %}

{% if site.data.awards %}
<section class="sig-section" id="recognition" markdown="0">
<div class="sig-head"><div><p class="sig-label">Recognition</p>
<h2 class="sig-title">Awards and recognition</h2></div>
<a class="sig-more" href="{{ '/about/' | relative_url }}">View more {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
<div class="section-card home-card sig-panel">
<ul class="award-list">
{% for award in site.data.awards limit:4 %}
<li>{% if award.url %}<a href="{{ award.url }}" target="_blank" rel="noopener">{{ award.name }}</a>{% include link-icon.html url=award.url %}{% else %}{{ award.name }}{% endif %}</li>
{% endfor %}
</ul></div>
</section>{% endif %}

<section class="sig-section" id="teaching" markdown="0">
<div class="sig-head"><div><p class="sig-label">Courses</p>
<h2 class="sig-title">Teaching</h2></div>
<a class="sig-more" href="{{ '/teaching/' | relative_url }}">View more {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
<div class="section-card home-card sig-panel">
{% if site.data.teaching and site.data.teaching.size > 0 %}
<ul class="home-list compact">
{% for c in site.data.teaching limit:3 %}
<li><span class="home-list-title">{{ c.course }}</span><span class="home-list-meta">{{ c.institution }}{% if c.term %}, {{ c.term }}{% endif %}</span></li>
{% endfor %}
</ul>
{% else %}
<p class="home-card-note">Network courses coming soon.</p>
{% endif %}</div>
</section>
{% if site.data.learning %}
<section class="sig-section" id="learning" markdown="0">
<div class="sig-head"><div><p class="sig-label">Resources</p>
<h2 class="sig-title">Learning materials</h2></div>
<a class="sig-more" href="{{ '/learning/' | relative_url }}">View more {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
<div class="section-card home-card sig-panel">
<ul class="home-list compact">
{% for cat in site.data.learning %}
{% assign n = 0 %}{% for g in cat.groups %}{% assign n = n | plus: g.items.size %}{% endfor %}
<li class="tone-{{ cat.tone }}"><a href="{{ '/learning/#' | append: cat.id | relative_url }}" class="home-list-title">{% include icon.html name=cat.icon class="home-list-icon" %}{{ cat.title }}</a><span class="home-list-meta">{{ n }} items in {{ cat.groups.size }} group{% if cat.groups.size != 1 %}s{% endif %}</span></li>
{% endfor %}
</ul></div>
</section>{% endif %}

{% if site.data.locations %}
<section class="sig-section" id="contact" markdown="0">
<div class="sig-head"><div><p class="sig-label">Get in touch</p>
<h2 class="sig-title">Contact</h2></div>
<a class="sig-more" href="{{ '/contact/' | relative_url }}">Maps {% include icon.html name="arrow-up" class="sig-arrow" %}</a></div>
<div class="section-card home-card sig-panel">
<ul class="home-list compact sig-contact">
{% if site.email %}<li class="sig-contact-mail"><a href="mailto:{{ site.email }}" class="home-list-title">{{ site.email }}</a></li>{% endif %}
{% for loc in site.data.locations %}
<li><span class="home-list-title">{{ loc.lab | default: loc.name }}</span><span class="home-list-meta">{{ loc.address | remove: ", France" }}</span>{% if loc.minimap %}{% include {{ loc.minimap }} lat=loc.lat lon=loc.lon %}{% endif %}</li>
{% endfor %}
</ul></div>
</section>{% endif %}

