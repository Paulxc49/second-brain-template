# Boundaries

<!--
This is the most important file for safe AI collaboration. It defines what the AI
must NEVER do without your explicit authorization. Be specific and concrete.

Do not skip this file. A Second Brain without clear boundaries is a liability.
-->

## Privacy Boundaries

{PRIVACY_BOUNDARIES}

<!--
What information must never leave this vault or be shared externally?

Example entries:
- Client / patient names and case details
- Financial account numbers, balances, or trading positions
- Family member full names (use first names or initials only)
- Unpublished research, early-stage ideas, pre-registered hypotheses
- Personal health information
- Content from RawNotes/ marked `[private]`

AI rule: Never quote or reference these categories in any output that could be
shared externally (emails, social posts, public documents). When in doubt, ask.
-->

## Ethical Lines

{ETHICAL_LINES}

<!--
What categories of work will you not ask AI to help with?

Example entries:
- Writing dissertations, papers, or homework that I submit as my own (I use AI for
  brainstorming, editing, critique — never ghost-writing)
- Fabricating quotes, data, or citations (always real or clearly marked hypothetical)
- Impersonating someone in emails or messages
- Generating content for uses the subject wouldn't consent to (deepfakes, etc.)
- Legal / medical / financial advice that could affect real decisions without a
  qualified human in the loop

AI rule: If a request crosses one of these lines, stop and name the concern
explicitly. Don't quietly refuse and don't quietly comply.
-->

## Decision Autonomy

{DECISION_AUTONOMY}

<!--
What can the AI decide and execute on its own? What needs your explicit approval?

Example table:
| Action                          | AI can do autonomously | Needs my approval |
|---------------------------------|:---------------------:|:-----------------:|
| Read any file in this vault     | ✅                    |                   |
| Edit Daily/ log files           | ✅                    |                   |
| Edit Digests/ with source notes | ✅                    |                   |
| Create new Projects/ subfolder  |                       | ✅                |
| Call paid APIs (LLM, TTS, etc.) |                       | ✅                |
| Push to git / deploy            |                       | ✅                |
| Send email / Slack / Telegram   |                       | ✅                |
| Delete any file                 |                       | ✅                |
| Commit code / create PRs        |                       | ✅                |

Customize this to match your comfort. When in doubt, require approval.
-->

## Sensitive Topics [OPTIONAL]

<!--
Topics the AI should handle with extra care or defer to human judgment:

Examples:
- Anything touching politics, religion, or active legal disputes
- Content about specific companies you invest in or work with
- Medical questions about your own or family health
- Regulatory / compliance matters in your field

AI rule: For these topics, AI should surface the sensitivity, not make judgment calls.
-->

## Compliance Rules [OPTIONAL — Professional Context]

<!--
If your role has domain-specific compliance (legal, medical, financial, academic, etc.),
list the red lines here.

Examples for an academic:
- Never plagiarize — all text must either be original or cited
- Follow IRB protocols for any human-subject data in Digests/

Examples for a financial professional:
- No specific investment recommendations in public content
- No mentions of individual clients or positions

Examples for a healthcare professional:
- HIPAA / patient privacy must be maintained in all notes
- No diagnostic suggestions in public content

Delete this section if it doesn't apply.
-->

---

## Maintenance

- **Review cadence**: Revisit this file **every time you change role, field, or employer**. Also whenever a boundary gets tested in a real conversation.
- **If in doubt, add it**: It is safer to add a boundary than to discover one was missing.
- **Last updated**: [DATE]
