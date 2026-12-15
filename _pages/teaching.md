---
layout: archive
title: "Teaching"
permalink: /teaching/
author_profile: true
---

<div class="section-head" id="lecture-notes"><h2>Lecture notes</h2></div>

<div class="notes-grid">
{% for subject in site.data.lecture_notes %}
  {% include notes_card.html subject=subject %}
{% endfor %}
</div>

<div class="section-head"><h2>Courses</h2></div>

{% assign courses = site.data.teaching | sort: "code" %}
{% assign known = site.data.institutions | map: "id" %}

{% for inst in site.data.institutions %}
  {% assign group = courses | where: "taught", inst.id %}
  {% assign group_title = "Taught at " | append: inst.name %}
  {% include course_group.html list=group title=group_title %}
{% endfor %}

{% assign other = "" | split: "" %}
{% for course in courses %}
  {% unless known contains course.taught %}{% assign other = other | push: course %}{% endunless %}
{% endfor %}
{% include course_group.html list=other title="Other courses" %}
