---
layout: page
title: Team
permalink: /team/
description: Postdoctoral researchers, graduate students and collaborators.
---
<!-- The people below are listed in _data/team.yml. Edit that file to add someone or a photo. -->

## Postdoctoral researchers
<div class="team-grid">
{% for member in site.data.team.postdocs %}{% include team-member.html member=member %}{% endfor %}
</div>

## Graduate students
<div class="team-grid">
{% for member in site.data.team.students %}{% include team-member.html member=member %}{% endfor %}
</div>

{% if site.data.team.alumni.size > 0 %}
## Alumni
<div class="team-grid">
{% for member in site.data.team.alumni %}{% include team-member.html member=member %}{% endfor %}
</div>
{% endif %}

<!--## Collaborators
Walid Maalej (University of Hamburg), Shaukat Ali (Simula / OsloMet), Ghizlane El Boussaidi (ÉTS), Amel Bennaceur (The Open University), Hafedh Mili (UQAM), Sihem Ben Sassi (ENSI).-->

Interested in joining? See [Join us](/join/).
