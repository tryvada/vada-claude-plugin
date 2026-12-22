---
name: summarize-received-feedback
description: Summarize recent instant feedback and 360-degree feedback received in Vada. Use when the user asks what feedback they have received lately, wants a recap of peer input, or wants themes across their Vada feedback.
---

Give the user a clear recap of the feedback they have received in Vada:

1. Call the Vada connector's `list_my_received_instant_feedback` tool to list received instant feedback. For any item the user wants detail on, call `get_my_instant_feedback_details` with its `feedbackId`.
2. If the user asks about 360-degree cycles, call `list_my_feedback_cycles` and then `get_my_feedback_cycle_details` for the relevant cycle.
3. Group the feedback into concise themes:
   - Recent highlights and recognition
   - Recurring strengths across givers
   - Suggestions or areas to improve
4. Keep giver names anonymous whenever Vada returns them as anonymous, and do not infer who wrote a response.
5. End with a short list of suggested follow-ups or thank-you messages the user could send.
