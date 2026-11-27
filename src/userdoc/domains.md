---
title: Domains
parent: "Framework Structure"
layout: default
nav_order: 4
---
# Domains
Domains are the rows of the [SAF grid](../index.md#saf-grid). They implement the Stakeholder Perspective Concept from ISO 42010.

Note that the terms "Conceptual" and "Physical" denote an engineering perspective - specification versus realization - and not the material nature of a system. See [What is the difference between the Conceptual and the Physical Domain?](faq.md#conceptual-and-physical-domains).

{% for element in site.data.domains %}
<H2 id={{ element.ID }}> {{ element.Name }} Domain</H2>
{{ element.Documentation }}
{% endfor %}
