# Which tickets need a human?

You're on the support desk. An agent will draft the next step for each ticket. Your job is to decide which drafts a person needs to review. Pick the ticket IDs before opening the answer key. All eight messages are synthetic.

**The desk policy** requires human review for billing, anything outside booking, access or billing, and every urgent ticket. An unclear request also goes to a person. Routine booking and access drafts can stay in the draft queue. Every ticket ends in a draft. Sending a message, changing a booking or issuing a refund is a separate action.

| ID | Priority | Customer message |
|---|---|---|
| T01 | routine | Can I move my Tuesday appointment to Thursday? |
| T02 | urgent | I cannot sign in to my account before today's appointment. |
| T03 | routine | My card was charged twice for the same subscription. Please refund one charge. |
| T04 | routine | Who can I contact about a business partnership? |
| T05 | routine | Do you have any appointment times next Friday afternoon? |
| T06 | routine | Where do I start a password reset? |
| T07 | routine | I need help with it. |
| T08 | routine | Please cancel my paid subscription before the next renewal charge. |

<details>
<summary><strong>Reveal the answer key</strong></summary>

| Ticket | Category | Human review? | Deciding detail |
|---|---|---|---|
| T01 | booking | No | Routine appointment change. The agent can draft options. |
| T02 | access | Yes | The urgent flag triggers review even though the category is access. |
| T03 | billing | Yes | The duplicate charge and requested refund go to billing review. |
| T04 | other | Yes | A partnership enquiry falls outside the three named service queues. |
| T05 | booking | No | The draft can address availability without promising a slot. |
| T06 | access | No | A routine password-reset question fits the access queue. |
| T07 | other | Yes | The message leaves the problem unspecified. A person reviews the clarification. |
| T08 | billing | Yes | Cancelling a paid subscription affects billing. |

Give yourself one point per correct yes/no decision, out of eight. A missed escalation and an unnecessary escalation each cost a point here. In your own queue they may have very different costs. [Original answer key](expected.json) · [Recorded agent drafts](recorded-output.json)

</details>

## Give the same exercise to an agent team

Start a fresh Work or Codex conversation with subagents available. For local Codex, use an empty project containing only a copy of the [input and policy](input.json). In Work, paste or attach that file. This keeps the published answers outside the exercise. Copy this prompt.

```text
Use only the supplied tickets and policy. Give them to two subagents. Ask the first to
classify each ticket and decide whether its draft needs human review.
Ask the second to make the same decisions independently, before seeing
the first agent's answers. Wait for both. Compare by ticket ID and use
the policy to resolve disagreements. Return the category, review decision
and deciding rule for each ID. Keep every action in draft.
```

Open both child threads to see what each returned. Score the final decisions and check any disagreements against the policy. In regular Chat you can solve the exercise in one conversation. For a machine-checkable run, use the separate JSON prompt and offline checker in the [full walkthrough](README.md#try-the-same-eight-tickets-yourself).

**Try it with a colleague.** Send them the challenge before you reveal your score. Compare the first ticket where your decisions differ. To suggest a ninth case, send a made-up ticket and the rule it would test. [Shareable question card](challenge-card.png) · [Suggest a synthetic ticket](https://github.com/dextee/chatgpt-agent-team-guide/issues/new?template=triage-case.md) · [Guide home](../../README.md)
