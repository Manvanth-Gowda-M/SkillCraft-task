# Task 03 — Prompting for Task Automation

**Intern:** Manvanth Gowda M
**Track:** Prompt Engineering
**Organization:** SkillCraft Technology
**Date:** June 20, 2026

---

## 🎯 Objective
Apply prompting to semi-automate a real-world task. Design 
a consistent prompt that handles multiple inputs and produces 
reliable structured output. Provide 3 input-output examples 
and a reflection on prompt iteration.

---

## 🤖 Automation Task — Convert Meeting Notes to JSON

### Master Prompt
You are a meeting notes parser. I will give you raw,
unstructured meeting notes. Your job is to extract and
return ONLY a JSON object with these fields:

"meeting_title": string
"date": string
"attendees": array of strings
"action_items": array of objects with "task" and "owner"
"decisions": array of strings

Return only valid JSON. No explanation. No extra text.

---

### ✅ Input 1

**Raw Notes:**
Team standup on June 5. Present: Manvanth, Priya, Arjun.
We decided to launch the beta version next week.
Manvanth will fix the login bug by Friday.
Priya needs to prepare the demo slides.
Arjun will email the client about the delay.

**Output:**
```json
{
  "meeting_title": "Team Standup",
  "date": "June 5, 2026",
  "attendees": ["Manvanth", "Priya", "Arjun"],
  "action_items": [
    {"task": "Fix the login bug", "owner": "Manvanth"},
    {"task": "Prepare demo slides", "owner": "Priya"},
    {"task": "Email client about delay", "owner": "Arjun"}
  ],
  "decisions": ["Launch beta version next week"]
}
```

---

### ✅ Input 2

**Raw Notes:**
Product review meeting, June 12. Attendees: Sarah, Dev, Kiran.
Decided to remove the dark mode feature from v1.
Dev will update the roadmap document.
Sarah to conduct user interviews by June 18.
Kiran will fix the payment gateway bug.
No fixed release date yet.

**Output:**
```json
{
  "meeting_title": "Product Review Meeting",
  "date": "June 12, 2026",
  "attendees": ["Sarah", "Dev", "Kiran"],
  "action_items": [
    {"task": "Update roadmap document", "owner": "Dev"},
    {"task": "Conduct user interviews by June 18", "owner": "Sarah"},
    {"task": "Fix payment gateway bug", "owner": "Kiran"}
  ],
  "decisions": [
    "Remove dark mode feature from v1",
    "No fixed release date set"
  ]
}
```

---

### ✅ Input 3

**Raw Notes:**
Design sync on June 19. Team: Riya, Tom, Neha.
We agreed to use blue and white as the brand colors.
Riya will redesign the homepage banner.
Tom needs to create icons for the mobile app.
Neha will share the final style guide by Monday.

**Output:**
```json
{
  "meeting_title": "Design Sync",
  "date": "June 19, 2026",
  "attendees": ["Riya", "Tom", "Neha"],
  "action_items": [
    {"task": "Redesign homepage banner", "owner": "Riya"},
    {"task": "Create icons for mobile app", "owner": "Tom"},
    {"task": "Share final style guide by Monday", "owner": "Neha"}
  ],
  "decisions": ["Use blue and white as brand colors"]
}
```

---

## 🔄 Prompt Iteration & Debugging Reflection

### Iteration 1 — First Attempt
Initial prompt was just:
Convert these meeting notes to JSON
**Problem:** AI returned inconsistent keys, added extra 
explanation text, and sometimes wrapped output in markdown 
code blocks breaking JSON parsing.

### Iteration 2 — Added Structure
Added specific field names and "return only JSON":
Extract meeting_title, date, attendees, action_items,
decisions as JSON. Return only JSON.
**Problem:** action_items were returned as flat strings, 
not objects with task and owner fields.

### Iteration 3 — Final Master Prompt ✅
Added explicit schema definition and "No explanation. 
No extra text." — this eliminated all formatting issues 
and produced perfectly consistent JSON across all 3 inputs.

**Lesson:** Automation prompts need strict output format 
definitions. The more explicit the schema, the more 
reliable and parseable the output.

---

## 💡 Key Learnings

1. **Strict output format instructions** are essential 
   for automation — "return only JSON, no extra text" 
   eliminates parsing errors
2. **Define the exact schema** with field names and types 
   to get consistent structure every time
3. **Prompt iteration is normal** — expect 2-3 rounds 
   of refinement before automation-ready quality
4. **Role assignment** ("You are a meeting notes parser") 
   helps the AI stay focused on the task
5. **Automation prompts should be tested on 3+ inputs** 
   to verify consistency before deploying

---

## 🛠️ Tools Used
- AI Model: Claude (claude.ai)
- Output Format: JSON
- Use Case: Meeting Notes Automation
- Documentation: GitHub Markdown
---
