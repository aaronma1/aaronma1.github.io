---
title: Aaron Ma
layout: home
---

# Aaron Ma

I research how AI agents can learn by exploring on their own.

I'm a master's student at the University of Alberta and a research intern at Huawei Canada. I live in Toronto.

[Email](mailto:YOUR_EMAIL) · [Google Scholar](YOUR_SCHOLAR_LINK) · [GitHub](https://github.com/YOUR_GITHUB) · [Twitter / X](YOUR_TWITTER) · [CV (PDF)](/assets/cv.pdf)

---

## On this page

- [What I work on](#what-i-work-on)
- [Current projects](#current-projects)
- [Publications](#publications)
- [Code](#code)
- [Education and work](#education-and-work)
- [News](#news)
- [Contact me](#contact-me)

---

## What I work on

I study **reinforcement learning**, where an agent learns by trying actions and seeing what happens.

I focus on two questions:

1. **How can an agent explore well when nobody tells it what to do?**
2. **How can it later use what it learned to solve any new task, quickly?**

My main topics are:

- **Exploration.** Methods that help an agent cover its world efficiently. This includes *eigenoptions*, which are reusable skills built from the shape of the environment.
- **Zero-shot reinforcement learning.** Training an agent once so it can solve new tasks without more training. Models that do this are sometimes called *behavioural foundation models*.
- **Memory for AI agents.** How agents built on large language models store, combine, and recall past experience.

---

## Current projects

### 1. Exploring with a guarantee

*With my advisor, Marlos C. Machado*

**Goal:** Prove that an agent can explore without rewards and still collect enough data to learn any task later.

**Approach:** We measure how long the agent takes to reach each part of its world (its *hitting times*). We use this to show that an explorer built on eigenoptions collects data that is good enough.

### 2. Adding planning to TD-JEPA

**Goal:** Help a zero-shot agent choose better actions.

**Approach:** TD-JEPA is a method that learns a compact summary of what will happen next. I am adding a planning step during training. I test it on robot navigation tasks from the OGBench benchmark.

### 3. Agents that keep learning from experience

**Goal:** Let behavioural foundation models keep improving after their first round of training.

**What I found so far:** Current models get worse when I add exploration data to their training data. I am working on why, and how to fix it.

### 4. Memory for AI agents

**Goal:** Help agents remember what matters.

**Approach:** At Huawei's openJiuwen lab, I work on memory that handles text, images, and video. I also work on ways to merge and tidy old memories.

---

## Publications

*Coming soon.*

<!-- Template for each paper:
- **Paper title.**
  Aaron Ma, Coauthor, Marlos C. Machado.
  *Venue, Year.* [Paper](link) · [Code](link) · [BibTeX](link)
-->

---

## Code

- **[TD-JEPA in PyTorch](https://github.com/YOUR_GITHUB/YOUR_REPO).** My version of TD-JEPA for research on zero-shot reinforcement learning.
- **Paper reproducer.** A team of AI agents that tries to recreate the results of machine learning papers. I built it at Huawei.

---

## Education and work

| When | What | Where |
|---|---|---|
| Oct 2026 – now | Research intern, AI agents and reinforcement learning | Huawei Canada, openJiuwen lab |
| Sep 2025 – Jul 2027 (expected) | Master's in Computing Science. Advisor: Marlos C. Machado | University of Alberta, RLAI Lab |
| Before 2025 | Bachelor's in Computer Science | University of Toronto |

---

## News

- **October 2026:** I started my internship at Huawei Canada.
- **September 2025:** I started my master's at the University of Alberta.

---

## Contact me

**Email me at `YOUR_EMAIL`.**

I am happy to talk about exploration, zero-shot reinforcement learning, or memory for AI agents.
