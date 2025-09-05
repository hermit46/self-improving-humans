---
# You can also start simply with 'default'
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: self-improving-humans
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply unocss classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# open graph
seoMeta:
  # By default, Slidev will use ./og-image.png if it exists,
  # or generate one from the first slide if not found.
  # ogImage: auto
  ogImage: https://cover.sli.dev
fonts:
  # the text
  sans: inter
  serif: inter
  # For code blocks, inline code, etc.
  mono: Fira Code
---

# Self-Improving Humans

## how to get good with amp: my two-cents

<br>
<div style="display: flex; justify-content: center; align-items: center;">

<img
  v-motion
  :initial="{ x: 500, y: -100, scale: 1.5, rotate: -50 }"
  :enter="final"
  class="absolute inset-0"
  src="./assets/amp-logo.png"
  style="width: 100px; height: auto;"
  alt=""
/>

</div>

<div class="abs-br m-6 text-xl">
  <a href="https://yongquantan.com/" target="_blank" class="slidev-icon-btn">
    <carbon:apple-dash />
  </a>
  <a href="https://github.com/hermit46" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
  <a href="https://www.linkedin.com/in/yong-quan-tan/" target="_blank" class="slidev-icon-btn">
    <carbon:logo-linkedin />
  </a>
  <a href="https://x.com/yongquanYQ" target="_blank" class="slidev-icon-btn">
    <carbon:logo-x />
  </a>
</div>

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

<script setup lang="ts">
const final = {
  x: 450,
  y: 350,
  rotate: 0,
  scale: 1,
  transition: {
    type: 'spring',
    damping: 10,
    stiffness: 20,
    mass: 2
  }
}
</script>

---

# About Me

<div style="display: flex; align-items: center; gap: 32px; margin-top: 32px;">
  <img src="./assets/profile_pic.jpg" alt="Profile Picture" style="width: 180px; height: 180px; border-radius: 50%; box-shadow: 0 4px 16px #0002; object-fit: cover;">
  <div>
    <div style="font-size: 2em; font-weight: 700; color: #2c3e50; margin-bottom: 8px;">
      Yong Quan Tan
    </div>
    <div style="font-size: 1.2em; color: #34495e; margin-bottom: 12px;">
      <span v-click>Co-Host, <b>AI Tinkerers</b></span>
    </div>
    <div style="font-size: 1.05em; color: #555;">
      <span v-click>- Data & AI Engineer</span>
      <br>
      <span v-click>- tinkering with Fullstack by playing with other people's code (Open-Source)</span>
      <br>
      <span v-click>- getting good at Amp</span>
    </div>
    <div>
    <div style="margin-top: 18px; margin-bottom: 12px;">
      <img v-click src="./assets/leaderboard.png" alt="Leaderboard" style="width: 500px; height: auto; border-radius: 12px; box-shadow: 0 2px 8px #0002;">
    </div>
    </div>
    <div style="margin-top: 18px;">
      <a href="https://yongquantan.com/" target="_blank" class="slidev-icon-btn" title="Website">
        <carbon:apple />
      </a>
      <a href="https://github.com/hermit46" target="_blank" class="slidev-icon-btn" title="GitHub">
        <carbon:logo-github />
      </a>
      <a href="https://www.linkedin.com/in/yong-quan-tan/" target="_blank" class="slidev-icon-btn" title="LinkedIn">
        <carbon:logo-linkedin />
      </a>
      <a href="https://x.com/yongquanYQ" target="_blank" class="slidev-icon-btn" title="X (Twitter)">
        <carbon:logo-x />
      </a>
    </div>

  </div>
</div>

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# Everything is Changing(?)

Coding Agents are here, what's next?

- <span v-click>🏎️ <b>Innovation</b> - the $450bn promise of workflow productivity & creativity agents will bring</span>
- <span v-click>🧠 <b>Productivity</b> - migrate your codebase from React to Vue in days, not months</span>
- <span v-click>🧐 <b>Efficiency</b> - cost of software rewrites are getting exponentially cheaper</span>
- <span v-click>😌 <b>Less Mental Fatigue</b> - improving the quality & quantity of human decision-making</span>
- <span v-click>👨‍🏫 <b>World Class Learning</b> - a Staff SWE in everyone's desktop</span>
  <br>
  <br>

### <span v-click>It has never been easier,</span> <span v-click> more permissionless</span> <span v-click> & more rewarding to just build things :)</span>

<!--
You can have `style` tag in markdown to override the style for the current page.
Learn more: https://sli.dev/features/slide-scope-style
-->

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

<!--
Here is another comment.
-->

---

# The Problem: My Agent Kinda Sucks..?

Hallucinations, way-too-many LOCs for one feature, code bloat

<div style="display: flex; justify-content: flex-end;">
  <img border="rounded" src="./assets/vibe-coding-hate.png" alt="" style="width: 300px; height: auto; transform: rotate(5deg);">
  <img border="rounded" src="./assets/vibe-coding-hate-2.png" alt="" style="width: 300px; height: auto; transform: rotate(-5deg);">
  <img border="rounded" src="./assets/ai-slop.png" alt="" style="width: 300px; height: auto; transform: rotate(5deg);">
</div>
<br>
<br>
<br>

## 🐢 **Unreliable**, 😵‍💫 **Tiring to Work With**, 🫠 **Always Confused**

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# The Reality: LLMs are Mirrors of Operator Skill

Practice, practice, practice~ 💃

- <span v-click>**Context Matters, A Lot**: Few shot examples > "Go learn this documentation at `docs.anthropic.com`"</span>
- <span v-click>**Have Clear Success Criteria && Ways to Verify**: Benchmarks, expected behavior, tests, linters, etc</span>
- <span v-click>**Spend More Time Defining Tasks**: Gather examples & snippets from documentation before starting</span>
- <span v-click>**Invest in great infrastructure**: CI/CD, Tests, Benchmarks and Profiling enable agents to run, test, verify and recursively call themselves. Agentic autonomy 💥</span>

<!-- Gather examples and code snippets from documentation before starting. I often find that asking it to simply scrape a website’s documentation is a poor use of context & hardly helps. -->

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# Levels of Mastery

<div style="display: flex; justify-content: center; align-items: flex-end; gap: 48px; margin-bottom: 32px;">
  <div style="text-align: center;">
    <div style="font-weight: bold; margin-top: 8px;">1. Vibe Coding an Agent</div>
    <div style="font-size: 14px; color: #888;">Just build and tinker!<br>Low structure, high experimentation</div>
  </div>
  <div style="text-align: center;">
    <div style="font-weight: bold; margin-top: 8px;">2. Building in a Janky Environment</div>
    <div style="font-size: 14px; color: #888;">Wrangling tools, debugging, <br>dealing with chaos</div>
  </div>
  <div style="text-align: center;">
    <div style="font-weight: bold; margin-top: 8px;">3. Production-level Engineering</div>
    <div style="font-size: 14px; color: #888;">Clear goals, robust infra,<br>verifiable outcomes</div>
  </div>
</div>

| Level | Story                               | Key Focus                                    |
| ----- | ----------------------------------- | -------------------------------------------- |
| 1     | **Vibe Coding an Agent**            | Tinkering, fast iteration, learning by doing |
| 2     | **Building in a Janky Environment** | Handling messy setups, debugging, adapting   |
| 3     | **Production-level Engineering**    | Defining success, testing, reliability       |

<br>

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# How to Build An Agent

<div style="display: flex; align-items: center; justify-content: space-between;">

- Inspired by [Thorsten Ball's article](https://ampcode.com/how-to-build-an-agent), tried building my own agent (225 LOC)
- Actually works ✅
- Wanted to add streaming
    <!-- TODO: for all slides, add in transitions for items -->

</div>
<img border="rounded" src="./assets/streaming-fail.png" alt="" style="width: 750px; height: auto;">

- Estimated about <span v-mark.circle.orange="1"> ~50-70% </span> increase in LOC ⚠️
- Went ahead with it anyway --> tool use functions completely failed ❌

<div style="position: absolute; bottom: 24px; right: 24px; font-size: 14px; color: #95a5a6; font-weight: 500; letter-spacing: 0.5px;">
  1/2
</div>

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# How to Build An Agent

<div style="display: flex; align-items: center; justify-content: space-between;">

- **Provided a clear goal & scope**: `incrementally stream its completions` and `start with chat first`
- **Inserted few-shot examples**: Classes & attributes to expect, e.g. `message_start`, `content_block_delta`
- **Scope out the simplest change**: to perform the goal
- **Confirm its Thinking**: `Don't change code, show your recommendations first`

- **Result**: <span v-mark.underline.red="1"> +20 LOC </span> (245 Total), works like a charm ✅✅✅

<img border="rounded" src="./assets/link-htbaa.png" alt="" style="width: 150px; height: auto; margin-left: 16px;">
</div>

<a href="https://ampcode.com/threads/T-3c30a0ad-8436-46cc-9ddd-bbaa4151b5a7" target="_blank" rel="noopener">
  <img border="rounded" src="./assets/streaming.png" alt="" style="width: 400px; height: auto;">
</a>

<div style="position: absolute; bottom: 24px; right: 24px; font-size: 14px; color: #95a5a6; font-weight: 500; letter-spacing: 0.5px;">
  2/2
</div>

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# Lambda Deployment

- **Goal**: _end-to-end_: deploy a ingestion engine that reads from S3 & updates RDS, throughput 1000+ RPS
  - **Limitations**:
    - I could only use Lambda, RDS, and S3
    - No Glue, RDS Proxy, Airflow. Only Python
    - Back-n-forth between using NoSQL and SQL #migrationhell
    - End-users don't know how to query in SQL/JS, no clue what a 'usable' product should look like `:cry:`
  - **What I did**:
    - Spend more time handcrafting & optimizing your ERD (schema) first
    - Scope out all the important components, create simple mockups that work well individually and integrate -- let isolated errors naturally emerge
      - S3EN, Bastion Host, `serverless` deployment
    - After every feature, do a sitrep/review (hint: use <span v-mark.underline.red="1"> macros </span> to streamline this)

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

<div style="display: flex; justify-content: center; align-items: center; height: 60vh;">
  <h1 style="
    font-size: 5rem;
    font-weight: 500;
    letter-spacing: -0.01em;
    line-height: 1.1;
    margin: 0;
    padding: 0;
    color: #2c3e50;
    border-bottom: 3px solid #ecf0f1;
    padding-bottom: 0.2em;
    display: inline-block;
  ">
    <span style="display: block;">Demo:</span>
    <span style="display: block;">Workflow Macros</span>
  </h1>
</div>

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# Production Engineering

<div style="display: flex; align-items: center; justify-content: space-between;">

- **Goal**: _existing codebase_: enable Jan to queue multiple messages in every conversation thread
  - **Context**:
    - Played around with both Jan & Cursor around the same time
    - Thought UX could benefit from a more robust message queue

<a href="https://jan.ai" target="_blank">
  <img border="rounded" src="./assets/jan.png" alt="" style="width: 150px; height: auto; margin-left: 10px;">
</a>
</div>

<img src="./assets/jan-1.png" alt="jan-1" style="width: 400px; height: auto; display: block; margin: 24px auto;">

<div style="position: absolute; bottom: 24px; right: 24px; font-size: 14px; color: #95a5a6; font-weight: 500; letter-spacing: 0.5px;">
  1/2
</div>

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# Production Engineering

- Use Amp liberally to really understand the repo & incoming feature(s)

```md
Work with the Oracle to understand this codebase, to onboard a new engineer who will contribute to it.
What are the patterns/ good practices that are useful to start contributing? What potential anti-patterns are there?
```

- Scope out feature, get the simplest thing working
- **Key here**: give a way for Amp to verify its own work (tests, linting, screenshot (if browser))
- Really the goal here is to get something working that _delights_

<div style="display: flex; justify-content: center; gap: 32px; margin: 12px 0;">
  <img src="./assets/jan-2.png" alt="jan-2" style="width: 350px; height: auto; display: block;">
  <img src="./assets/jan-3.png" alt="jan-3" style="width: 350px; height: auto; display: block;">
</div>

<div style="position: absolute; bottom: 24px; right: 24px; font-size: 14px; color: #95a5a6; font-weight: 500; letter-spacing: 0.5px;">
  2/2
</div>

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

# Takeaways

- <span v-click>🤹‍♂️ <strong>LLMs are only as good as their operators</strong>: Your skill, clarity, and process directly impact results.</span>
- <span v-click>🧩 <strong>Context and examples matter</strong>: Provide concrete, relevant examples and clear success criteria.</span>
- <span v-click>🔁 <strong>Iterate and verify</strong>: Use tests, benchmarks, and feedback loops to guide and check agent output.</span>
- <span v-click>🏗️ <strong>Invest in infrastructure</strong>: Good CI/CD, testing, and profiling empower both humans and agents.</span>
- <span v-click>🛠️ <strong>Start simple, then improve</strong>: Ship the smallest working thing, then refine and delight.</span>
- <span v-click>🏋️‍♂️ <strong>Practice makes progress</strong>: The more you work with agents, the better you get at leveraging them.</span>

<br>

<div style="font-size: 1.2em; font-weight: 600; margin-top: 24px;">
  🚀 The future belongs to those who can build and improve themselves :)
</div>

<style>
h1 {
  color: #2c3e50;
  font-weight: 500;
  letter-spacing: -0.01em;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 0.2em;
}
</style>

---

<div style="display: flex; justify-content: center; align-items: center; height: 60vh;">
  <h1 style="
    font-size: 5rem;
    font-weight: 500;
    letter-spacing: -0.01em;
    line-height: 1.1;
    margin: 0;
    padding: 0;
    color: #2c3e50;
    border-bottom: 3px solid #ecf0f1;
    padding-bottom: 0.2em;
    display: inline-block;
  ">
    <span style="display: block;">Tinker with me :)</span>
  </h1>
</div>

<div style="position: absolute; top: 24px; left: 24px; text-align: center;">
  <div style="font-size: 14px; font-weight: 600; margin-bottom: 4px;">GitHub</div>
  <img src="./assets/qr-github.jpg" alt="GitHub QR" style="width: 120px; height: 120px; box-shadow: 0 2px 8px #0002;">
</div>
<div style="position: absolute; top: 24px; right: 24px; text-align: center;">
  <div style="font-size: 14px; font-weight: 600; margin-bottom: 4px;">LinkedIn</div>
  <img src="./assets/qr-linkedin.jpg" alt="LinkedIn QR" style="width: 120px; height: 120px; box-shadow: 0 2px 8px #0002;">
</div>
<div style="position: absolute; bottom: 24px; left: 24px; text-align: center;">
  <div style="font-size: 14px; font-weight: 600; margin-bottom: 4px;">X (Twitter)</div>
  <img src="./assets/qr-x.jpg" alt="X QR" style="width: 120px; height: 120px; box-shadow: 0 2px 8px #0002;">
</div>
<div style="position: absolute; bottom: 24px; right: 24px; text-align: center;">
  <div style="font-size: 14px; font-weight: 600; margin-bottom: 4px;">Personal Blog</div>
  <img src="./assets/qr-blog.jpg" alt="Website QR" style="width: 120px; height: 120px; box-shadow: 0 2px 8px #0002;">
</div>

<div style="position: absolute; left: 0; right: 0; bottom: 32px; display: flex; justify-content: center; gap: 24px; z-index: 10;" class="text-xl">
  <a href="https://yongquantan.com/" target="_blank" class="slidev-icon-btn">
    <carbon:apple />
  </a>
  <a href="https://github.com/hermit46" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
  <a href="https://www.linkedin.com/in/yong-quan-tan/" target="_blank" class="slidev-icon-btn">
    <carbon:logo-linkedin />
  </a>
  <a href="https://x.com/yongquanYQ" target="_blank" class="slidev-icon-btn">
    <carbon:logo-x />
  </a>
</div>
