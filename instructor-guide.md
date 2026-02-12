
# Instructor Guide: A/B Testing and Feature Optimization

## Module Overview

In this module, learners run experiments to measure and optimize AI-powered features for performance and engagement. The goal is to move students from "making it work" to "making it work *efficiently*." We introduce the concept of trade-offs: Speed vs. Quality vs. Cost.

## Learning Objectives

By the end of this session, students will be able to:

* **Implement A/B testing strategies** to evaluate and improve AI-enabled web features. 
* **Design** a split-test experiment using server-side logic (Feature Flags).
* **Evaluate** the results based on technical metrics (Latency) and business metrics (Cost/Quality).

## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| --- | --- | --- |
| **20 min** | **The Science of Experimentation** | Intro to A/B testing. Use the "Taste Test" analogy. Explain Control vs. Variant. |
| **25 min** | **AI Variables** | Brainstorm: What can we change? (Prompts, Temperature, Model). Discuss why we test these. |
| **20 min** | **Metrics (The Triangle)** | Draw the "Iron Triangle" of AI: Fast, Cheap, Good. Pick two. Explain how A/B testing helps find the balance. |
| **25 min** | **Feature Flags** | Live Code: Show a simple `if/else` block in Node.js that routes traffic. Explain "Sticky Sessions" (keeping a user in the same group), though we use random for the lab. |
| **30 min** | **Lab: Running an A/B Test** | Facilitate the lab. Use Postman to act as the "Client" generating traffic. |

---

## Delivery Notes & Teaching Tips

### 1. The "Taste Test" Analogy

* **Context:** Explaining why we split traffic.
* **Analogy:** Pepsi Challenge. You give 50 people Cup A and 50 people Cup B. You don't tell them which is which (Blind Test).
* **Application:** In our app, the user doesn't know they are testing "GPT-3.5". They just see the result. If they click "Like," that model wins.

### 2. The "Iron Triangle" (Metrics)

* **Visual Aid:** Draw a triangle with corners: **Latency**, **Cost**, **Quality**.
* **Concept:**
* **GPT-4:** High Quality, High Latency, High Cost.
* **GPT-3.5:** Med Quality, Low Latency, Low Cost.


* **Decision:** A/B testing gives us data to decide if the "High Quality" is actually noticed by users.

### 3. Postman as a Scientific Tool

* **Tip:** Show students the tiny green text in Postman that says "Time: 450ms". This is their stopwatch.
* **Activity:** Have the class shout out their latency numbers. "Who got under 200ms? Who got over 2 seconds?" This highlights the variability of API calls.

---

## Lab Guide: Running an A/B Test for AI Models

**Lab Objective:** Conduct an A/B test comparing two AI recommendation algorithms. 

### Setup

* **Tools:** Node.js, Postman.
* **Prerequisite:** A working OpenAI connection (from previous modules).

### Common Student Issues & Solutions

* **Issue:** "I keep getting the same model every time."
* *Solution:* `Math.random()` is random, but in small sample sizes (like 3 clicks), streaks happen. Have them click 20 times.


* **Issue:** "How do I measure cost?"
* *Solution:* They can't measure dollars directly in Postman easily. Have them measure **Output Tokens** (Length of the response text). Longer text = Higher cost.


* **Issue:** "Postman is timing out."
* *Solution:* If using GPT-4 with a long prompt, it might take >10 seconds. Increase Postman's timeout setting or switch to a faster model for the demo.



### Debrief Questions

At the end of the lab, ask:

1. "Did the 'Detailed' prompt actually give better movie recommendations, or just *longer* ones?" (Quality vs. Quantity).
2. "If you were paying for this API yourself, which model would you choose based on these results?"

---

## Resources for the Instructor

* **Reference:** [Postman Learning Center](https://learning.postman.com/docs/getting-started/introduction/)
* **Reference:** [LaunchDarkly (Feature Flag Tool)](https://launchdarkly.com/) (Mention as an industry tool, even if we code it manually).
* **AI Prompt Bank:**
* *"Generate a Javascript function that returns 'A' 70% of the time and 'B' 30% of the time."*
* *"What are the standard HTTP headers used to track A/B test variants?"*