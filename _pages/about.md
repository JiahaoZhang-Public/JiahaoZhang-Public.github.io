---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am **Jiahao Zhang (张家豪)**, a PhD student in the Machine Learning Department at MBZUAI.

**Research Interests.** Machine Learning, Large Language Models & Foundation Models, Interpretable AI & Alignment, Mechanistic Interpretability, Foundation Models for Life Sciences.

**Platform.** [ISD (Interpretability for Scientific Discovery)](https://pa-interp.github.io/isd/), our lab's open research platform for finding out what AI models learn from scientific data.

PhD Supervisor: [Prof. Lijie Hu](https://lijie-hu.github.io/)  
Secondary Supervisor: [Prof. Kun Zhang](https://www.andrew.cmu.edu/user/kunz1/)

<!-- [Google Scholar](https://scholar.google.hk/citations?user=7CGK5UkAAAAJ) <img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"> -->


# 🔥 News
- *2026.12*: &nbsp;📝 Our new preprint **RiboLoop: A parameter-efficient and interpretable RNA foundation Model** is now available, with the code, models, datasets and a demo. [[arXiv]](https://arxiv.org/abs/2612.12434) [[project]](https://pa-interp.github.io/riboloop/) [[demo]](https://riboloop-demo.hf.space) [[code]](https://github.com/mbzuai-pai/RiboLoop)
- *2026.11*: &nbsp;🎉 Our paper **Solar-driven evapofiltration enables co-production of lithium and freshwater from extreme brines** is now published in **Water Research**. [[paper]](https://www.sciencedirect.com/science/article/abs/pii/S0043135426020105)
- *2026.10*: &nbsp;📝 Our new preprint **Decomposing and Steering Diffusion Transformers with Sparse Autoencoders** (D-Scope) is now available. Try the interactive demo to explore and steer diffusion transformer features. [[arXiv]](https://arxiv.org/abs/2609.39625) [[demo]](https://jiahaozhang-public.github.io/d-scope/)
- *2026.10*: &nbsp;🎉 Our paper **How Do Agentic LLMs Decide to Call Tools? A Scaffold Default Controlled by Suppression** was accepted to **NeurIPS 2026**. [[arXiv]](https://arxiv.org/abs/2610.09624) [[code]](https://github.com/XijieGo/MI4ToolCalling)
- *2026.08*: &nbsp;🎉 Our paper **From Instance Selection to Fixed-Pool Data Recipe Search for Supervised Fine-Tuning** (AutoSelection) was accepted to the **EMNLP 2026 Main Conference**. [[arXiv]](https://arxiv.org/abs/2605.12944) [[code]](https://github.com/w253/AutoSelection)
- *2026.05*: &nbsp;🎉 Our paper **Bayesian Gated Non-Negative Contrastive Learning** was accepted to **ICML 2026** (co-first with Peng Cui).
- *2026.02*: &nbsp;🎉 Our paper **Controlling Repetition in Protein Language Models** was accepted as an **ICLR 2026 Poster**.
- *2025.08*: &nbsp;🎉 I joined MBZUAI as a phd student in Machine Learning Department, new start point here!

<span class="anchor" id="-publications"></span>

# 📝 Publications

<p><button id="toggleAllBtn" type="button" class="pub-toggle-all">Click to Close All</button></p>

{% assign papers_selected = site.data.publications | where_exp: "paper", "paper.selected_order != nil" | sort: "selected_order" %}
{% assign papers_rest = site.data.publications | reverse | where_exp: "paper", "paper.selected_order == nil" %}
{% assign papers_ordered = papers_selected | concat: papers_rest %}
{% assign group_keys = site.data.publication_topics | map: "key" | join: "|" | prepend: "|" | append: "|" %}
{% for group in site.data.publication_topics %}
{% capture group_html %}{% for paper in papers_ordered %}{% if paper.topics %}{% assign primary = paper.topics | first %}{% else %}{% assign primary = paper.topic %}{% endif %}{% assign primary_key = primary | default: "other" | downcase | strip | replace: "-", " " %}{% capture needle %}|{{ primary_key }}|{% endcapture %}{% unless group_keys contains needle %}{% assign primary_key = "other" %}{% endunless %}{% if primary_key == group.key %}{% include paper_box.html paper=paper %}{% endif %}{% endfor %}{% endcapture %}
{% assign group_text = group_html | strip %}
{% if group_text != "" %}
<details open data-publications>
<summary><span class="pub-group-title">{{ group.title }}</span></summary>
{{ group_html }}
</details>
{% endif %}
{% endfor %}

<p class="publications-note">† Equal contribution. * Corresponding author.</p>

<script>
(function () {
  var btn = document.getElementById('toggleAllBtn');
  if (!btn) return;
  var groups = function () { return Array.prototype.slice.call(document.querySelectorAll('details[data-publications]')); };
  var label = function () { btn.textContent = groups().every(function (d) { return d.open; }) ? 'Click to Close All' : 'Click to Open All'; };
  btn.addEventListener('click', function () {
    var allOpen = groups().every(function (d) { return d.open; });
    groups().forEach(function (d) { d.open = !allOpen; });
    label();
  });
  groups().forEach(function (d) { d.addEventListener('toggle', label); });
})();
</script>

{% assign visible_projects = site.data.projects | where_exp: "project", "project.published != false" %}
{% if visible_projects.size > 0 %}

# 🚀 Projects

<div class="project-carousel" data-project-carousel>
  <div class="project-carousel__viewport">
    {% for project in visible_projects %}
    <div class="project-carousel__slide{% if forloop.first %} is-active{% endif %}" data-index="{{ forloop.index0 }}">
      {% include project_item.html project=project %}
    </div>
    {% endfor %}
  </div>
  <div class="project-carousel__nav">
    <button type="button" class="project-carousel__btn" data-direction="prev" aria-label="Previous project">← Prev</button>
    <span class="project-carousel__counter" data-counter>1 / {{ visible_projects.size }}</span>
    <button type="button" class="project-carousel__btn" data-direction="next" aria-label="Next project">Next →</button>
  </div>
  <div class="project-carousel__dots" data-dots>
    {% for project in visible_projects %}
    <button type="button" class="project-carousel__dot{% if forloop.first %} is-active{% endif %}" data-dot-index="{{ forloop.index0 }}" aria-label="Go to project {{ forloop.index }}"></button>
    {% endfor %}
  </div>
</div>

<script>
(function () {
  document.querySelectorAll('[data-project-carousel]').forEach(function (root) {
    var slides = Array.prototype.slice.call(root.querySelectorAll('.project-carousel__slide'));
    var dots = Array.prototype.slice.call(root.querySelectorAll('[data-dot-index]'));
    var counter = root.querySelector('[data-counter]');
    var prevBtn = root.querySelector('[data-direction="prev"]');
    var nextBtn = root.querySelector('[data-direction="next"]');
    var total = slides.length;
    if (total === 0) return;
    var idx = 0;

    function render() {
      slides.forEach(function (s, i) { s.classList.toggle('is-active', i === idx); });
      dots.forEach(function (d, i) { d.classList.toggle('is-active', i === idx); });
      if (counter) counter.textContent = (idx + 1) + ' / ' + total;
      if (prevBtn) prevBtn.disabled = (idx === 0);
      if (nextBtn) nextBtn.disabled = (idx === total - 1);
    }

    if (prevBtn) prevBtn.addEventListener('click', function () { if (idx > 0) { idx--; render(); } });
    if (nextBtn) nextBtn.addEventListener('click', function () { if (idx < total - 1) { idx++; render(); } });
    dots.forEach(function (d, i) {
      d.addEventListener('click', function () { idx = i; render(); });
    });

    // Keyboard support when carousel is focused / hovered
    root.addEventListener('keydown', function (e) {
      if (e.key === 'ArrowLeft' && idx > 0) { idx--; render(); }
      else if (e.key === 'ArrowRight' && idx < total - 1) { idx++; render(); }
    });

    render();
  });
})();
</script>
{% endif %}

{% comment %}
# 🛠 Open Source Tools
- **MEAP** (**Lead**)  
  [GitHub](https://github.com/JiahaoZhang-Public/MEAP) | [TestPyPI](https://test.pypi.org/project/meap/)
{% endcomment %}

# 🎖 Honors and Awards
- *2026.02*, MBZUAI Conference Travel Grant.
- *2024.05*, Cloud Computing Application Award, UCB Data Science Discovery Program.
- *2023 - 2024*, Undergraduate Academic Excellence Scholarship.
- *2023.03*, Second Prize, College Student Mathematics Competition (Hubei Division).
- *2023.01*, Second Prize, Chinese Mathematics Competition.
- *2022.09*, Third Prize, China Undergraduate Mathematical Contest in Modeling.

# 📖 Educations
- *2025.08 - Present*, **Ph.D. in Machine Learning**, MBZUAI, Abu Dhabi, UAE. Supervisor: Prof. Lijie Hu.
- *2021.09 - 2025.06*, **B.Eng. in Electronic Information**, Huazhong University of Science and Technology (HUST), Wuhan, China. 
- *2024.01 - 2024.05*, **Visiting Student**, UC Berkeley, Berkeley, CA, USA. 

# 💻 Internships
- *2025.01 - 2025.07*, Research Assistant, Laboratory of Cell Ethology (CIS), Westlake University, Hangzhou, China.
- *2024.06 - 2024.12*, Research Assistant, Representation Learning Lab, Westlake University, Hangzhou, China.
- *2024.01 - 2024.05*, Data Science Research Intern, Grapedata (UC Berkeley), Berkeley, CA, USA.
- *2023.10 - 2023.12*, Research Assistant (Remote), AI Lab (Chaowei Xiao), University of Wisconsin-Madison.

# 👨‍🏫 Teaching
- *Fall 2026*, Teaching Assistant, **Generative AI Memorization**, MBZUAI.

# 🧾 Services
- **Conference Reviewer:** ICML 2026; NeurIPS 2026; AAAI 2027; ICLR 2027.
- **Journal Reviewer:** IEEE Computational Intelligence Magazine (IEEE CIM); Neurocomputing; ACM Transactions on Probabilistic Machine Learning; TMLR.
