---
name: check-understanding
description: Quiz the user on a change after they have written their own review findings. Use in the review phase of a PR, never before the findings are written.
---

If the user has not written findings for this change yet, ask for them first.

1. Read the full diff against main. Check git status too: git diff leaves out
   untracked files.
2. Ask 3 questions about this diff, one at a time, pointing at file and line:
   - why it is written this way and not another
   - what happens with a specific bad or edge-case input
   - what would break if a specific line were removed or changed
3. Wait for each answer. Do not hint at it in the question.
4. Correct honestly. Vague answers get a follow-up question.
5. End with what is solid, what is shaky, and what to revisit.
