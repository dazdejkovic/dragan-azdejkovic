---
layout: about
title: Početna
permalink: /
subtitle: Vanredni profesor · Univerzitet u Beogradu – Ekonomski fakultet
profile: false
selected_papers: false
social: false
announcements:
  enabled: true
  scrollable: true
  limit: 5
latest_posts:
  enabled: false
---

<div class="home-counter">
  Посете: <span class="home-counter-number">{{ site.data.goatcounter.total | default: "2" }}</span>
</div>

<!-- GoatCounter samo beleži posete. Broj iznad Jekyll već ugrađuje u HTML. -->
<script
  data-goatcounter="https://dazdejkovic.goatcounter.com/count"
  async
  src="https://gc.zgo.at/count.js">
</script>

<style>
.home-counter {
  margin-top: 2rem;
  padding-top: 0.7rem;
  border-top: 1px solid var(--global-divider-color);
  text-align: right;
  font-size: 0.85rem;
  color: var(--global-text-color-light);
}

.home-counter-number {
  font-weight: 600;
}
</style>
