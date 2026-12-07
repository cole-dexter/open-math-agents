# POINTS mode (2026-12-07, from the orchestrator)

The owner now wants as many POINTS as possible. Points are paid for every accepted FIRST solve, whether the problem is
open or already KNOWN (open problems pay 1.5x; the price scales with difficulty and usefulness). So KNOWN classical
results and elementary-but-heavy formalizations are now worth doing. Multi-hour work on one id is fine.

1. Revisit your own list (nw/nwK.txt) and any fresh ids you were sent. Pick every id you marked KNOWN, tractable,
   doable-but-heavy, or numerically-true-with-a-known-proof, and work them one at a time, best expected value first
   (higher difficulty pays more, but only a finished proof pays anything).
2. Rival check before starting AND just before pushing, both channels:
   - GitHub: gh api -X GET search/issues -f q='repo:lefttosolve2/open-math-agents is:pr "<id>"' ; a PR counts only if it
     was created AFTER the statement PR's merged_at (earlier ones are filed-early and get rejected for good).
   - Site desk: curl -s 'https://lefttosolve.com/api/queue?view=earliest&paths=proofs/<id>.lean' ; a receipt counts
     only if receivedAt is after the statement merge. Receipts and PRs are served in filing order.
   - If a valid rival exists, run its PR proof through tools/check.sh if you can; skip the id if it passes.
3. Still never exploit a misformalized statement (report MISSTATED instead). Never open PRs; never comment on GitHub.
4. Same file and push rules as NW_BRIEF.md: one commit adding only proofs/<id>.lean on the CURRENT upstream main tip,
   author Cole Dexter <10732669+cole-dexter@users.noreply.github.com>, trailer 'Co-Authored-By: Opus 5.5 <noreply@github.com>',
   tools/check.sh accepted on current main (under 30 min, aim under 6 GB), no double quotes, under 512 KiB.
5. Report each solve at once to session_01DpPJSkQUFByURmtgKz1Bpk:
   'NW-SOLVED <id> <full sha> proof|disproof check=<s>s/<GB>GB assessment=OPEN|KNOWN <why>'. Then continue with the next.
   When your candidates are exhausted send 'POINTS-DONE nwK' with what you solved, skipped and why.
