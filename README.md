# Vada for Claude

The official Vada plugin connects Claude to your Vada workspace so you can reflect on feedback, prepare for 360-degree performance reviews, and get ready for one-on-one meetings with your direct reports. It pairs Vada's read-only Model Context Protocol (MCP) connector with ready-to-use AI Skills.

## Setup

1. Install the Vada plugin from Anthropic's directory, or add `https://api.tryvada.io/mcp` as a custom MCP connector in Claude.
2. When prompted, sign in to your Vada account and approve read-only access for your active Vada organization. MCP access requires an active Vada premium subscription.
3. Ask Claude to help you prepare for a review, summarize feedback you have received, or plan a one-on-one with a team member.

## What it does

- **Prepare for 360 reviews**: Reads your released 360-degree feedback cycles and groups themes, strengths, and growth areas by question.
- **Summarize received feedback**: Recaps instant feedback and peer input you have received, keeping anonymous responses anonymous.
- **Prep one-on-ones**: Helps managers review direct reports and prepare coaching or recognition topics using feedback that has already been released to managers.

## Data accessed

All Vada tools are strictly read-only. Claude can view only the data your Vada account is already permitted to see: your released 360-degree feedback, received and given instant feedback, shout-outs you have given or received, your profile, and manager-visible team feedback for your direct and secondary reports. Vada enforces organization scoping, feedback release dates, anonymity rules, active membership, and premium access on every request. Claude cannot modify, delete, or submit feedback in Vada.

## Links

- Website: https://tryvada.io
- AI Skills guide: https://tryvada.io/resources/vada-ai-skills/
- Privacy Policy: https://tryvada.io/privacy/
- Support: https://tryvada.io or your Vada workspace support contact
