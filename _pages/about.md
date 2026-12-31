---
permalink: /
layout: single
author_profile: true
description: "Zunayeed Bin Zahir is a PhD student in Cyber Security Engineering at George Mason University, working on the security and resilience of safety-critical systems."
redirect_from:
  - /about/
  - /about.html
---

<style>
@import url("https://fonts.googleapis.com/css2?family=Gelasio:wght@400;700&display=swap");
/* COLORS: --accent is the maroon, same as the other tabs */
.home { --accent: #5c1010; --ink: #111; --soft: #55595f; --line: #dfe2e5; --serif: Gelasio, Georgia, "Times New Roman", serif; color: var(--ink); }
html[data-theme="dark"] .home { --accent: #f0a8a0; --ink: #f4f4f5; --soft: #c3c7cd; --line: #4a4f57; }
.home .home-bio { font-size: 1.05em; line-height: 1.7; margin: 0 0 1em; }
.home .home-bio a { color: var(--ink); text-decoration: underline; text-underline-offset: 3px; }
.home h2 { font-family: var(--serif); font-weight: 400; font-size: 1.5em; color: var(--ink); margin: 1.5em 0 0; padding: 0 0 .35em; border-bottom: 2px solid var(--ink); }
.home-item { display: grid; grid-template-columns: 6.2em 1fr; gap: 1em; padding: .85em 0; border-bottom: 1px solid var(--line); }
.home .home-item p { margin: 0; line-height: 1.5; }
.home .home-year { font-size: .85em; line-height: 1.75; color: var(--soft); }
.home .home-what { font-size: 1em; }
.home .home-where { font-size: .87em; color: var(--soft); margin-top: .15em; display: flex; flex-wrap: wrap; column-gap: .8em; }
.home-where a { color: var(--accent); text-decoration: underline; text-underline-offset: 3px; }
/* same width as the other tabs */
@media (min-width: 925px) { .page { padding-right: 0; } }
/* PHONES */
@media (max-width: 600px) { .home-item { grid-template-columns: 1fr; gap: .1em; } }
</style>

<div class="home">
  <p class="home-bio">I am a 3rd-year PhD student in the Department of Cyber Security Engineering at George Mason University, advised by Dr. Alexandre Barreto. My research focuses on the security and resilience of safety-critical systems, especially how attacks on satellite navigation affect aviation and how aircraft can keep operating safely when their information can't be trusted.</p>
  <p class="home-bio">I work with machine learning, reinforcement learning, and simulation, and have 10 peer-reviewed <a href="/publications/">publications</a> spanning cybersecurity, healthcare AI, IoT, and optical communication. Before my PhD, I worked on anti-jamming wireless communication at Mason's Wireless Innovation and Cybersecurity Lab and taught electrical and computer engineering as a full-time lecturer.</p>
  <h2>Highlights</h2>
  <!-- TO ADD A HIGHLIGHT: copy one home-item block, paste it where it belongs, and change the text and link. -->
  <div class="home-item">
    <p class="home-year">2026</p>
    <div><p class="home-what">AeroShield, a testbed that measures how GNSS jamming and spoofing affect aircraft operations</p>
    <p class="home-where">Conference paper, DASC 2026 (IEEE) <a href="/publications/#2026-gnss-cybersecurity-testbed">Read more</a></p></div>
  </div>
  <div class="home-item">
    <p class="home-year">2026</p>
    <div><p class="home-what">Mission-impact-aware GNSS cybersecurity for aviation</p>
    <p class="home-where">Poster, 5th SNAS Interdisciplinary Research Conference <a href="/publications/#2026-snas-poster">Read more</a></p></div>
  </div>
  <div class="home-item">
    <p class="home-year">2025</p>
    <div><p class="home-what">Data science to help predict and prevent serious workplace injuries</p>
    <p class="home-where">Volunteer researcher, Community Informatics Lab, George Mason University <a href="/research/#:~:text=Data%20for%20safer%20workplaces">Read more</a></p></div>
  </div>
  <div class="home-item">
    <p class="home-year">2024</p>
    <div><p class="home-what">Reinforcement learning that helps battery-free wireless devices communicate under jamming</p>
    <p class="home-where">Poster, Commonwealth Cyber Initiative Symposium <a href="/publications/#2024-cci-poster">Read more</a></p></div>
  </div>
  <div class="home-item">
    <p class="home-year">2022</p>
    <div><p class="home-what">Machine learning for detecting network intrusions</p>
    <p class="home-where">Journal paper, Journal of Advances in Information Technology <a href="/publications/#2022-ml-network-intrusion-detection">Read more</a></p></div>
  </div>
  <div class="home-item">
    <p class="home-year">2020</p>
    <div><p class="home-what">Deep learning for liver and kidney segmentation in medical images</p>
    <p class="home-where">Two conference papers, MICAD 2020 (Springer) <a href="/publications/#2020-liver-segmentation-cnn-review">Liver</a> <a href="/publications/#2020-multi-organ-segmentation-kidney">Kidney</a></p></div>
  </div>
  <div class="home-item">
    <p class="home-year">2019</p>
    <div><p class="home-what">A recommender system that helps monitor ICU patients</p>
    <p class="home-where">Conference paper, MIWAI 2019 (Springer) <a href="/publications/#2019-icu-health-recommender">Read more</a></p></div>
  </div>
  <div class="home-item">
    <p class="home-year">2017 to 2021</p>
    <div><p class="home-what">Full-time Lecturer for more than four years, Electrical and Computer Engineering</p>
    <p class="home-where">North South University, Dhaka, Bangladesh <a href="/teaching/">Read more</a></p></div>
  </div>
</div>
