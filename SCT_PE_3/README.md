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
