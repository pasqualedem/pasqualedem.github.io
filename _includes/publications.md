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

{% if site.google_scholar %}
<p class="pub-more">
  <a href="{{ site.google_scholar }}">
    <i class="ai ai-google-scholar" aria-hidden="true"></i>
    More on Google Scholar
  </a>
</p>
{% endif %}
