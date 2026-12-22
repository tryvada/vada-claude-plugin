---
name: prepare-360-review
description: Prepare for a 360-degree performance review using your released Vada feedback cycles. Use when the user asks to review their 360 feedback, prepare a self-assessment, or reflect on reviewer themes.
---

Help the user prepare for a 360-degree review using their Vada data:

1. Call the Vada connector's `list_my_feedback_cycles` tool to see released 360-degree feedback cycles where the user is a reviewee.
2. If multiple cycles are available, ask the user which cycle to focus on, or use the most recent one. Call `get_my_feedback_cycle_details` with that `cycleId`.
3. If the user wants context on their role, call `get_my_profile`.
4. Summarize the feedback grouped by question or theme:
   - Key strengths and consistent praise
   - Constructive themes and growth opportunities
   - Notable differences between manager and peer perspectives (without guessing reviewer identities when the cycle is anonymous)
5. Offer 2–3 concrete talking points or goals the user can bring into their review conversation.
