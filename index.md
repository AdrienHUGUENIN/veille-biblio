---
layout: default
title: Accueil
---
<section class="home">
  <p class="intro">La veille professionnelle des bibliothèques et médiathèques de l'Eurométropole de Strasbourg :
  à chaque édition, l'essentiel du secteur (politiques publiques, publics et médiation, numérique et IA, outils évalués,
  droit, agenda), sourcé, daté et traduit en français quand nécessaire.</p>

  <h2 class="home-title">📚 Dernières éditions</h2>
  <ul class="editions">
    {% for post in site.posts reversed %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <span class="chip date">{{ post.date | date: "%d %B %Y" }}</span>
    </li>
    {% endfor %}
  </ul>
</section>
