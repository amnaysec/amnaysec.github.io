---
layout: page
title: Labs
icon: fas fa-flask
order: 2
---

{% assign lab_posts = site.posts | where_exp: "item", "item.lab != nil" %}
{% assign grouped_labs = lab_posts | group_by: "lab" %}

<p class="lead">
Hands-on engineering labs, security configurations, and practical implementations.
</p>

{% if grouped_labs.size == 0 %}
  <p>No labs documented yet.</p>
{% else %}
  <div id="labs-list" class="mt-4">
    {% for lab in grouped_labs %}
      <div class="card mb-4">
        <div class="card-body">
          <h2 class="card-title h4 font-weight-bold text-primary mb-3">
            <i class="fas fa-terminal mr-2"></i>{{ lab.name }}
          </h2>
          <ul class="list-group list-group-flush">
            {% assign sorted_posts = lab.items | sort: "date" %}
            {% for post in sorted_posts %}
              <li class="list-group-item bg-transparent pl-0 pr-0">
                <a href="{{ post.url | relative_url }}" class="font-weight-bold text-decoration-none">
                  {{ post.title }}
                </a>
                <span class="text-muted small ml-2">— {{ post.date | date: "%b %d, %Y" }}</span>
                {% if post.description %}
                  <p class="text-muted small mb-0 mt-1">{{ post.description }}</p>
                {% endif %}
              </li>
            {% endfor %}
          </ul>
        </div>
      </div>
    {% endfor %}
  </div>
{% endif %}
