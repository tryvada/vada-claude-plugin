---
name: prep-one-on-one
description: Prepare for a one-on-one meeting with a direct report using released team feedback and shout-outs in Vada. Use when the user manages people and asks for 1:1 prep, coaching topics, or recognition ideas for a report.
---

Help a manager prepare for a one-on-one using Vada:

1. Call the Vada connector's `list_my_direct_reports` tool to list the user's direct and secondary reports. If the user did not name a report, ask which person they are meeting.
2. Call `list_team_feedback_cycles` to find 360-degree cycles with released manager feedback, then call `get_team_feedback_details` with the chosen `cycleId` and the report's `revieweeId` if feedback is available.
3. Optionally call `list_my_given_shoutouts` and `list_my_received_shoutouts` to spot recent recognition involving the report or team.
4. Draft a short 1:1 agenda covering:
   - Recent wins and specific recognition
   - Themes from released feedback the manager is permitted to see
   - One or two open coaching questions for the report
5. Respect release and anonymity boundaries: never speculate about anonymous reviewer identities or reference feedback that has not been released to managers.
