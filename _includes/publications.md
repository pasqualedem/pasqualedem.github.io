<h2 id="publications" style="margin: 2px 0px -15px;">Featured publications</h2>

<div class="publications">
<ol class="bibliography">

{% for link in site.data.publications.main %}

<li>
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 15px;padding-left: 15px;">
    {% if link.image %} 
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1">
    {% if link.conference_short %} 
    <abbr class="badge">{{ link.conference_short }}</abbr>
    {% endif %}
    {% endif %}
  </div>
  <div class="col-sm-9" style="position: relative;padding-right: 15px;padding-left: 20px;">
      <div class="title"><a href="{{ link.page }}">{{ link.title }}</a></div>
      <div class="author">{{ link.authors }}</div>
      <div class="periodical"><em>{{ link.conference }}</em>
      </div>
    <div class="links">
      {% if link.pdf %}
      <a href="{{ link.pdf }}" class="btn btn--pdf" target="_blank"><i class="fas fa-file-pdf" aria-hidden="true"></i>PDF</a>
      {% endif %}

      {% if link.code %}
      <a href="{{ link.code }}" class="btn btn--code" target="_blank"><i class="fab fa-github" aria-hidden="true"></i>Code</a>
      {% endif %}

      {% if link.page %}
      <a href="{{ link.page }}" class="btn btn--project" target="_blank"><i class="fas fa-globe" aria-hidden="true"></i>Project Page</a>
      {% endif %}

      {% if link.bibtex %}
      <a href="{{ link.bibtex }}" class="btn btn--bibtex" target="_blank"><i class="fas fa-quote-right" aria-hidden="true"></i>BibTeX</a>
      {% endif %}

      {% if link.notes %} 
      <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
      {% endif %}
      
      {% if link.others %} 
      {{ link.others }}
      {% endif %}
    </div>
    {% if link.abstract %}
    <div class="abstract-short">
      {{ link.abstract }}
    </div>
    {% endif %}
  </div>
</div>
</li>
<br>

{% endfor %}

</ol>
</div>

{% if site.data.publications.more %}
<div class="pub-extra">
  <h3 class="pub-extra-heading">More publications</h3>
  <div class="pub-carousel-wrap">
    <button type="button" class="pub-carousel-nav pub-carousel-nav--prev" aria-label="Scroll publications left" hidden>&#8249;</button>
    <ul class="pub-carousel" aria-label="More publications">
      {% for pub in site.data.publications.more %}
      <li class="pub-card">
        {% if pub.image %}
        <img class="pub-card-img" src="{{ pub.image }}" alt="" loading="lazy">
        {% endif %}
        {% if pub.badge %}
        <span class="pub-card-badge">{{ pub.badge }}</span>
        {% endif %}
        <div class="pub-card-title">
          {% assign pub_link = pub.page | default: pub.doi | default: pub.arxiv | default: pub.pdf %}
          {% if pub_link %}
          <a href="{{ pub_link }}" target="_blank">{{ pub.title }}</a>
          {% else %}
          {{ pub.title }}
          {% endif %}
        </div>
        <div class="pub-card-authors">{{ pub.authors }}</div>
        <div class="pub-card-venue"><em>{{ pub.venue }}</em></div>
        {% if pub.blurb %}
        <div class="pub-card-blurb">{{ pub.blurb }}</div>
        {% endif %}
        {% if pub.notes %}
        <div class="pub-card-notes">{{ pub.notes }}</div>
        {% endif %}
        <div class="pub-card-links">
          {% if pub.pdf %}<a class="chip chip--pdf" href="{{ pub.pdf }}" target="_blank"><i class="fas fa-file-pdf" aria-hidden="true"></i>PDF</a>{% endif %}
          {% if pub.arxiv %}<a class="chip chip--arxiv" href="{{ pub.arxiv }}" target="_blank"><i class="ai ai-arxiv" aria-hidden="true"></i>arXiv</a>{% endif %}
          {% if pub.doi %}<a class="chip chip--doi" href="{{ pub.doi }}" target="_blank"><i class="ai ai-doi" aria-hidden="true"></i>DOI</a>{% endif %}
          {% if pub.code %}<a class="chip chip--code" href="{{ pub.code }}" target="_blank"><i class="fab fa-github" aria-hidden="true"></i>Code</a>{% endif %}
          {% if pub.page %}<a class="chip chip--web" href="{{ pub.page }}" target="_blank"><i class="fas fa-globe" aria-hidden="true"></i>Webpage</a>{% endif %}
        </div>
      </li>
      {% endfor %}
    </ul>
    <button type="button" class="pub-carousel-nav pub-carousel-nav--next" aria-label="Scroll publications right" hidden>&#8250;</button>
  </div>
</div>
{% endif %}
