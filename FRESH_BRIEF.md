# FRESH lane: first attack on a statement merged minutes ago (30 Nov)

The orchestrator sends you one id per message as soon as its statement lands on upstream main with no proof and no
direct rival PR. Speed matters: today we lost three problems by one or two minutes.

1. `git fetch -q --depth 1 upstream main`. Read the statement and its source (OEIS entry, MO thread, paper). Spend
   at most 10 minutes deciding:
   - FAMOUS/OPEN: a famous or research-level open problem with no short route. Report and stop.
   - KNOWN: settled in the source or the literature. Report and stop.
   - MISSTATED or WEAK: a slip, tautology, finite restatement or special case. Report and stop; never exploit it.
   - TRACTABLE: you see a complete argument, a certifiable counterexample, or an exhaustive finite check that
     settles the statement as the source intends.
2. If TRACTABLE, write `proofs/<id>.lean` at once:
   - `import OMAStatements.S_<id with - and . replaced by _>`
   - `theorem OMA.solution : type_of% @OMA.S_<...>.main := by ...`, or `OMA.disproof : ¬ (type_of% @...)`
   - Mathlib only. No sorry, admit, axiom or native_decide. No double-quote character. Under 512 KiB.
   - tools/check.sh must accept it.
3. Immediately before pushing, re-check `git cat-file -e upstream/main:proofs/<id>.lean`. It must fail; if it
   succeeds, someone has merged a proof. Also run one live PR search for rivals. Then:
   - commit only that file on `oma/<id>`, as Cole Dexter <10732669+cole-dexter@users.noreply.github.com>, with the
     trailer `Co-Authored-By: Opus 5.5 <noreply@github.com>`;
   - push to origin;
   - report `PROOF-READY <id> <sha>` or `DISPROOF-READY <id> <sha>` the same minute.
   Never open a PR.
4. Otherwise report `FRESH-DONE <id> <verdict> <one-line reason>` and wait for the next id.
