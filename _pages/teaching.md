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

<div class="teaching-list">
{% assign courses = site.data.teaching | sort: "code" %}
{% for course in courses %}{% if course.current %}
  {% include course_card.html course=course %}
{% endif %}{% endfor %}
{% for course in courses %}{% unless course.current %}
  {% include course_card.html course=course %}
{% endunless %}{% endfor %}
</div>
