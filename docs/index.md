---
title: GitHub Copilot App Enablement Session
description: Bring your existing agents, skills and instructions into the GitHub Copilot app.
home: true
---
<section class="hero" aria-labelledby="session-title">
  <div>
    <p class="eyebrow">Developer enablement / Reference library</p>
    <h1 id="session-title">GitHub Copilot<br>App Enablement</h1>
    <p class="hero-lead">Bring the agents, skills and instructions you already use in VS Code and CLI. See how they fit into the app, with your repository at the centre.</p>
    <div class="hero-actions">
      <a class="button button-primary" href="{{ '/before-the-session.html' | relative_url }}">Before the session <span aria-hidden="true">&#8594;</span></a>
      <a class="button" href="#modules-title">Explore the modules <span aria-hidden="true">&#8595;</span></a>
    </div>
    <p class="hero-meta">Pacific National kiosk hackathon &middot; 8 December 2026<br>App features, Integrated Canvas, Projects, harnesses and toolkits.</p>
  </div>
  <aside class="context-card" aria-label="The cross-client hand-off">
    <p class="eyebrow">Your existing context, carried forward</p>
    <h2>One repository. Three surfaces.</h2>
    <p>A change of surface, not a project restart.</p>
    <ol class="surface-flow">
      <li><span class="surface-number" aria-hidden="true">01</span><div><strong>VS Code</strong><small>Start with the code and rules you know.</small></div></li>
      <li><span class="surface-number" aria-hidden="true">02</span><div><strong>Copilot CLI</strong><small>Inspect the same repository context.</small></div></li>
      <li><span class="surface-number" aria-hidden="true">03</span><div><strong>GitHub Copilot app</strong><small>Check the checkout, then plan and review.</small></div></li>
    </ol>
    <div class="context-files" aria-label="Reusable repository files"><code>AGENTS.md</code><code>*.agent.md</code><code>SKILL.md</code></div>
  </aside>
</section>

<aside class="data-notice" aria-label="Public reference pack">
  <span class="notice-mark" aria-hidden="true">!</span>
  <p><strong>Synthetic data only.</strong> No employee data, secrets or production URLs.
    <span>This is a public reference pack, not the runnable kiosk. Use the seeded application repository for code, tests and Sandpit deployment.</span>
  </p>
</aside>

<section class="home-section" aria-labelledby="event-title">
  <div class="section-heading"><h2 id="event-title">Built for the kiosk hackathon</h2></div>
  <p class="section-intro">A developer reference for the 1.5-day Pacific National hackathon: Next.js and TypeScript, APIs through the gateway to TMS, a mock-backend fallback, and Azure Sandpit delivery through GitHub Actions.</p>
  <p>Use the modules around the enablement session and during the build sprints. Follow one small change from issue to reviewed code, integration evidence and non-production delivery. This is not a timed lab or a replacement for the event agenda.</p>
</section>

<section class="home-section" aria-labelledby="path-title">
  <div class="section-heading"><h2 id="path-title">Find your starting point</h2></div>
  <p class="section-intro">Setting up, moving your customisations, or looking something up? Start with the guide that fits.</p>
  <div class="path-grid">
    <article class="path-card">
      <span class="card-label">For getting started</span>
      <h3>Get the app ready</h3>
      <p>Check your account, local tooling, kiosk clone and safe test data.</p>
      <a href="{{ '/before-the-session.html' | relative_url }}">Read the readiness checklist <span aria-hidden="true">&#8594;</span></a>
    </article>
    <article class="path-card">
      <span class="card-label">For developers</span>
      <h3>Bring what already works</h3>
      <p>Reuse repository context without assuming that chats, tools or permissions transfer automatically.</p>
      <a href="{{ '/00-bring-your-customisations.html' | relative_url }}">See the hand-off <span aria-hidden="true">&#8594;</span></a>
    </article>
    <article class="path-card">
      <span class="card-label">For a quick answer</span>
      <h3>Keep a reference nearby</h3>
      <p>Find the right workflow, file or guardrail without reading the whole pack.</p>
      <a href="{{ '/cheat-sheet.html' | relative_url }}">Open the cheat sheet <span aria-hidden="true">&#8594;</span></a>
    </article>
  </div>
</section>

<section class="home-section" aria-labelledby="modules-title">
  <div class="section-heading"><h2 id="modules-title">Eight developer modules</h2></div>
  <p class="section-intro">Read in order or jump to the decision in front of you. These are reference modules, not hands-on exercises.</p>
  <div class="guide-grid">
{% for group in site.data.navigation %}
{% for item in group.items %}
{% if item.module %}
<article class="guide-card module-card">
  <span class="card-label">MODULE {{ item.module }}</span>
  <h3>{{ item.title | escape }}</h3>
  <p>{{ item.summary | escape }}</p>
  <a href="{{ item.url | relative_url }}">Read module {{ item.module }} <span aria-hidden="true">&#8594;</span></a>
</article>
{% endif %}
{% endfor %}
{% endfor %}
  </div>
</section>

<section class="home-section" aria-labelledby="guides-title">
  <div class="section-heading"><h2 id="guides-title">The reference library</h2></div>
  <p class="section-intro">Six short guides for the hackathon and the work that follows. Community toolkits and integrations stay optional.</p>
  <div class="guide-grid">
<!-- Generated HTML stays flush-left to avoid Markdown code-block indentation. -->
{% for group in site.data.navigation %}
{% for item in group.items %}
{% if item.number %}
<article class="guide-card">
  <span class="guide-number">GUIDE {{ item.number }}</span>
  <h3>{{ item.title | escape }}</h3>
  <p>{{ item.summary | escape }}</p>
  <a href="{{ item.url | relative_url }}">Read guide {{ item.number }} <span aria-hidden="true">&#8594;</span></a>
</article>
{% endif %}
{% endfor %}
{% endfor %}
  </div>
</section>

<aside class="home-bottom">
  <p><strong>Keep the rules in the repo.</strong> Merge examples rather than overwriting existing instructions, keep changes small, and review the evidence before merging. <a href="{{ '/05-guardrails-and-tokens.html' | relative_url }}">Read the guardrails.</a></p>
</aside>
