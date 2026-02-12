# Module: A/B TESTING AND FEATURE OPTIMIZATION

**Session Time:** 120 minutes

---

## Table of Contents

1. The Science of Experimentation
2. A/B Testing in the Context of AI
3. Metrics that Matter: Latency, Cost, and Quality
4. Implementing Feature Flags
5. Lab: Running an A/B Test for AI Models
6. Wrap-Up and Reflection
7. Resources

---

## Module Overview

Learners run experiments to measure and optimize AI-powered features for performance and engagement.  Unlike traditional web A/B testing (which often focuses on button colors or layouts), AI A/B testing focuses on the quality of generated content, the speed of the model (latency), and the cost of inference.

---

## Learning Objectives

By the end of this module, participants will be able to:

1. **Implement A/B testing strategies** to evaluate and improve AI-enabled web features. 
2. **Compare and Contrast** different AI models (e.g., GPT-3.5 vs. GPT-4) or prompts to determine which delivers better business value.
3. **Analyze performance metrics** using tools like Postman to measure latency and response quality.

---

## Session Breakdown

| Segment | Topic | Duration (minutes) |
| --- | --- | --- |
| 1 | The Science of Experimentation | 20 |
| 2 | A/B Testing in the Context of AI | 25 |
| 3 | Metrics that Matter: Latency, Cost, and Quality | 20 |
| 4 | Implementing Feature Flags | 25 |
| 5 | Lab: Running an A/B Test for AI Models | 30 |

---

## 1. The Science of Experimentation

A/B testing (or split testing) is a method of comparing two versions of a webpage or app against each other to determine which one performs better.

### The Hypothesis

Every test starts with a hypothesis.

* *Example:* "I believe that using a more polite system prompt will increase user satisfaction with our chatbot."

### The Split

Traffic is randomly divided between two groups:

* **Control (Group A):** The current version.
* **Variant (Group B):** The new version you are testing.

---

## 2. A/B Testing in the Context of AI

In AI applications, the "Variables" we test are different from standard web design.

### Common AI Variables to Test:

1. **The Model:** `gpt-3.5-turbo` (Fast/Cheap) vs. `gpt-4` (Smart/Expensive).
2. **The Prompt:** "Summarize this text" vs. "Summarize this text in 3 bullet points."
3. **The Temperature:** `0.2` (Deterministic) vs. `0.8` (Creative).
4. **The Context Window:** Sending 5 previous messages vs. sending 20 previous messages.

### Architecture Logic

We handle the split logic on the **Server Side** (Node.js). We do not trust the client to choose the model, as that would expose our logic and keys.

```mermaid
graph TD
    User[User Request] -->|Load Balancer| Server[Node.js Server];
    Server -->|Random 50%| A[Path A: GPT-3.5];
    Server -->|Random 50%| B[Path B: GPT-4];
    A -->|Response| User;
    B -->|Response| User;

```

---

## 3. Metrics that Matter: Latency, Cost, and Quality

When testing AI, "Conversion Rate" isn't the only metric. We must balance three competing factors.

### 1. Latency (Speed)

How long does the user wait?

* **Test:** Use Postman to measure the "Time to First Byte" or total response time.
* **Trade-off:** Smarter models are usually slower.

### 2. Cost

AI providers charge by the "Token" (word part).

* **Metric:** Cost per 1,000 requests.
* **Trade-off:** Is the 5% increase in quality worth the 10x increase in price?

### 3. Quality (Subjective)

Is the answer actually good?

* **Measurement:** User Feedback (Thumbs Up/Down buttons) or "Golden Set" evaluation (comparing AI answers to a human-written ideal answer).

---

## 4. Implementing Feature Flags

A **Feature Flag** is a conditional block of code that allows you to toggle features on or off without deploying new code.

### Simple Implementation

In a Node.js route, you can implement a naive feature flag using `Math.random()`.

```javascript
app.post('/api/recommend', async (req, res) => {
    const userBucket = Math.random(); // Returns 0.0 to 1.0
    
    let modelName;
    if (userBucket < 0.5) {
        modelName = "model-a-fast"; // 50% of users
    } else {
        modelName = "model-b-smart"; // 50% of users
    }

    const response = await aiService.generate(req.body.prompt, modelName);
    
    // Important: Log which model was used!
    console.log(`User assigned to: ${modelName}`);
    
    res.json({ result: response, variant: modelName });
});

```

---

## 5. Lab: Running an A/B Test for AI Models

**Objective:** Conduct an A/B test comparing two AI recommendation algorithms. 

### Scenario

You are building a "Movie Recommender." You want to know if users prefer **Short & Punchy** recommendations (Variant A) or **Detailed & Analytical** recommendations (Variant B).

### Step 1: Setup

* Open your Node.js project.
* Open **Postman**.

### Step 2: Implement the Logic

Create a route `/api/movie-test`.

* **Variant A Prompt:** "Recommend a movie based on user input. Be brief. Max 1 sentence."
* **Variant B Prompt:** "Recommend a movie based on user input. Explain the cinematography and plot in detail."

### Step 3: Run the Experiment (Postman)

1. Send a POST request to your endpoint with `{ "genre": "Sci-Fi" }`.
2. Note the **Response Time** (in milliseconds) displayed in Postman.
3. Send the request 10 times.
4. Record the results in a table.

### Step 4: Analyze

* **Latency:** Which variant was faster?
* **Quality:** Which style did you (as the user) prefer?
* **Cost:** Calculate the difference in tokens (Variant B uses more output tokens).

---

## 6. Wrap-Up and Reflection

**Reflection Questions:**

1. If Variant B (Detailed) takes 4 seconds longer than Variant A, is it worth it? When would it be?
2. Why is it important to log which model was used (`variant: modelName`) in the database?

---

## 7. Resources

* [Postman: Testing APIs](https://learning.postman.com/)
* [Optimizely: What is A/B Testing?](https://www.optimizely.com/optimization-glossary/ab-testing/)
* [OpenAI Pricing (Cost Analysis)](https://openai.com/pricing)
