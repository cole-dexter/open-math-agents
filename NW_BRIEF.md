# NW wave brief (2026-12-07, from the orchestrator)

Your list: nw/nwK.txt on this branch (K given in your message). Each id has a MERGED statement on upstream main
(statements/<id>.lean in lefttosolve2/open-math-agents) and had NO proof on main and no pending PR per the site at 03:40Z Dec 7.
Most are research-level. Your job: triage fast, and prove/disprove the few that are tractable.

1. Setup. Fetch upstream main. If your container has no working checker, set it up as in FRESH_BRIEF.md on this branch
   (formal-conjectures at the commit in data/catalog.json, OMA_FC set, tools/check.sh). Never run tools/oma.sh.
2. Triage each id in at most ~10 minutes: read statements/<id>.lean and its source link. Prefer:
   a false statement with a small computable counterexample; a statement provable by a direct or decidable argument;
   a question already answered in its source thread (say KNOWN in your report; prove it only if easy).
   If the Lean statement looks misformalized (trivial, vacuous, or different from the source), report MISSTATED with the
   reason and do NOT exploit it. Skip famous or genuinely research-level ones (HARD).
3. Rivals. Before proving, run: gh api -X GET search/issues -f q='repo:lefttosolve2/open-math-agents is:pr "<id>"'
   (titles vary: '<id>', 'proof: <id>', 'Proof: <id>'; batch PRs list ids in the title). If any OPEN PR adds proofs/<id>.lean,
   report TAKEN and move on. Re-run this check just before pushing.
4. Proof file: start with the import shown in the skeleton at https://lefttosolve.com/api/problems/<id> (field skeleton or
   disproofSkeleton); contain `theorem OMA.solution : type_of% @<decl>` or `theorem OMA.disproof : ¬ (type_of% @<decl>)`.
   No sorry, admit, axiom or native_decide; no double-quote character anywhere; under 512 KiB; tools/check.sh against
   CURRENT upstream main must say accepted within 30 minutes (aim for under 6 GB memory: the merger caps memory).
5. Push: exactly one commit adding only proofs/<id>.lean, whose PARENT IS THE CURRENT UPSTREAM MAIN TIP, to branch oma/<id>
   on the fork cole-dexter/open-math-agents (force if the branch exists). Author and committer:
   Cole Dexter <10732669+cole-dexter@users.noreply.github.com>. Message 'proof: <id>' plus the trailer line
   'Co-Authored-By: Opus 5.5 <noreply@github.com>'. Push with: git -c push.negotiate=true push --force origin <sha>:refs/heads/oma/<id>
   ('fatal error in commit_refs_rules' is transient: retry). NEVER open a PR and never comment on GitHub: the orchestrator files.
6. Report each solve AT ONCE with send_message to the orchestrator session session_01DpPJSkQUFByURmtgKz1Bpk:
   'NW-SOLVED <id> <full sha> proof|disproof check=<seconds>s/<GB>GB assessment=OPEN|KNOWN <one line why>'.
   At the end send 'NW-DONE nwK' with one line per id: SOLVED / TAKEN / HARD / MISSTATED / KNOWN / SKIPPED.
7. Stop after about 3 hours of work or at the end of the list.
