---
name: ship-pr
description: Check the branch, open a small PR, and run the review in the right order.
disable-model-invocation: true
---

Open the PR
1. Check git status as well as the diff against main: git diff leaves out
   untracked files. Stop if on main, if the change mixes topics, or if there
   is no issue for it. Offer to create the issue or split the change.
2. Once the workspace exists, run the checks listed in CLAUDE.md. Stop on
   failure and show the output.
3. Commit with a Conventional Commit message whose body explains why.
4. Show the PR title and text (what, why, alternatives, how tested, and
   "Closes #N"). After the user approves it, push and open the PR.

Review it
5. Ask the user to review the diff and write their findings. Stop and wait.
   Explain what a line does if asked, but do not say whether it is right, and
   do not reveal findings of your own. "I don't understand this line" counts
   as a finding.
6. Run check-understanding.
7. Run the reviewer subagent. Put the full diff and the issue text in its
   prompt, but not the user's findings.
8. Compare both lists: found by both, missed by the user, found only by the
   user. For each miss, explain how they could have spotted it.

Fix and hand over
9. The user decides per finding: fix, defer to an issue, or reject with a
   reason. After fixes, rerun the checks, push, and have the user review the
   new changes.
10. Never merge, by any route. The user squash merges.
