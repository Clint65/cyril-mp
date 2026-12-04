# User Gates Reference

User gates prevent Claude from charging ahead at critical decision points.

## Question Types

### AskUserQuestion Tool
Use for **structured choices** (2-4 options):
- Selecting from distinct approaches
- Domain/type selection
- When user needs to see options to decide

Examples:
- "What type of project?" (macos-app / iphone-app / web-app / other)
- "Research confidence is low. How to proceed?" (dig deeper / proceed anyway / pause)
- "Multiple valid approaches exist:" (Option A / Option B / Option C)

### Inline Questions
Use for **simple confirmations**:
- Yes/no decisions
- "Does this look right?"
- "Ready to proceed?"

Examples:
- "Here's the task breakdown: [list]. Does this look right?"
- "Proceed with this approach?"
- "I'll initialize a git repo. OK?"

## Decision Gate Loop

After gathering context, offer this loop rather than charging ahead, so the user can add what you did not think to ask:

```
Ready to [action], or would you like me to ask more questions?

1. Proceed - I have enough context
2. Ask more questions - There are details to clarify
3. Let me add context - I want to provide additional information
```

Loop continues until user selects "Proceed".

## Mandatory Gate Points

| Location | Gate Type | Trigger |
|----------|-----------|---------|
| plan-us | Inline numbered questions, each with a recommendation | Open decisions in the architecture proposal, before writing the plan |
| plan-us | Inline | Row or revision written to the architecture document |
| create-user-story | AskUserQuestion | Story point estimation confirmation |
| run-us | Inline | Verification failure |
| create-epic | Inline | Confirm feature breakdown |
| create-roadmap-agile | Inline | Confirm epic structure |
| create-roadmap-agile | AskUserQuestion | Decision gate before writing |
| handoff | Inline | Handoff acknowledgment |

## Good vs Bad Gating

### Good
- Gate before writing artifacts (not after)
- Gate when genuinely ambiguous
- Gate when issues affect next steps
- Quick inline for simple confirmations

### Bad
- Asking obvious choices ("Should I save the file?")
- Multiple gates for same decision
- AskUserQuestion for yes/no
- Gates after the fact
