# 🗓️ AI Copilot 30-Day Study & Career Planner

Practical lab from the **Artificial Intelligence & Productivity** module of the **AWS - Cybersecurity Bootcamp (DIO)**.

## 🎯 Objective
Design a structured, constraint-aware prompt for an AI Copilot to generate a personalized 30-day study plan balancing the **AWS Cybersecurity Bootcamp**, **English4Tech**, university live classes, physical training, and hands-on GitHub documentation.

## 🧠 Prompt Engineering Techniques Applied
- **Structured Markdown Hierarchy:** Used clear headings, bullet points, and priority tiers (`PRIORITY 1` to `PRIORITY 3`) to prevent the model from mixing goals.
- **Explicit Conflict Resolution:** Highlighted overlapping schedule constraints (evening workout window vs. Wednesday live Web Development class at 19:00) so the AI adjusted afternoon blocks automatically.
- **Anti-Hallucination Guardrails:** Instructed the model to rely strictly on verified DIO Global tracks, official AWS/Linux documentation, and authorized workspace context without inventing external courses.
- **Measurable KPIs:** Requested concrete 30-day evaluation metrics covering completed modules, GitHub repositories, and daily 1-minute English speaking logs.

## 📝 Copilot Prompt Template
```text
Create a realistic, progressive, and sustainable 30-day study plan respecting my actual routine, commitments, and career goals:

1. Context: Computer Science undergraduate (1st semester), daily Linux Mint user, transitioning from direct sales to Cloud & Cybersecurity, DIO Global subscriber.
2. Priorities:
   - PRIORITY 1: AWS - Cybersecurity Bootcamp (DIO) with hands-on Linux Mint labs and GitHub documentation.
   - PRIORITY 2: English4Tech (DIO) — mandatory 1-hour session + 1-minute spoken summary on every available study day.
   - PRIORITY 3: University live Web Development class every Wednesday at 19:00 (strictly protected time slot).
3. Availability & Constraints:
   - Free study days: Monday, Tuesday, Wednesday (light load), Thursday afternoon, and alternating Sundays.
   - Workout block: 16:00–19:00 (must be rescheduled earlier on Wednesdays to avoid conflicting with the 19:00 university class).
4. Rules: No parallel distractions, prioritize quality and practical documentation on GitHub, and include clear 30-day progress indicators.
```

## ✅ Outcome
Generated a conflict-free 4-week execution roadmap integrating technical labs, daily spoken English practice, and consistent GitHub commits without overlapping work, workout, or academic commitments.

## 💭 Personal Reflection
Since I was already used to other AI chats, testing Microsoft Copilot felt a bit confusing at first due to daily chat limits and workflow differences.

However, the experience was super valuable for organizing my weekly study routine and discovering practical Linux terminal optimizations.

It reinforced that choosing the right AI tool for each task—and keeping clear constraints in my prompts—makes a big difference in daily productivity.
