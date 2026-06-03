# Local Task Playbooks

## Amendment Gap Drafting

Use when the user identifies a loophole or missing protection in the amendment.

1. Read `README.md` and summarize the current protection and the gap.
2. Decide whether the gap belongs in definitions, duties, mandatory docketing, influence limits, transparency, enforcement, limitations, or a new section.
3. Draft the smallest constitutional-text change that closes the gap.
4. Renumber later sections if a new section is added.
5. Run `git diff --check`.
6. Commit on a focused branch.

## Separate Issue and Branch Workflow

Use when the user asks to treat gaps separately.

1. Create one GitHub issue per gap with problem, proposed direction, and drafting goals.
2. Create one branch per gap from the agreed baseline.
3. Make only that gap's changes on the branch.
4. Commit with a message naming the gap.
5. Push the branch.
6. Comment on the issue with the branch and commit.
7. Return the working copy to the user's prior branch when practical.

## Branch Status and README Diff

Use when the user asks what changed or asks for branch status.

1. Run `git status --short --branch`.
2. Run `git fetch origin`.
3. Compare branch tracking state with `git rev-list --left-right --count`.
4. If the user asks what changed in `README.md`, use `git diff main..HEAD -- README.md` unless they specifically ask for uncommitted changes.
5. Summarize the substance of the amendment changes, not only the line count.

## Legislative Authorship and Special-Interest Text

Use when addressing PAC, lobbyist, party, corporation, or special-interest drafting influence.

- Require public provenance for bills, amendments, substitutes, and procedural text.
- Distinguish protected petitioning from concealed authorship or preferential drafting control.
- Do not attribute outside text to Binding Constituent Instruction unless constituents deliberated on and adopted it through the amendment's mechanism.
- Provide constituent access to propose, compare, rank, amend, and comment on legislative text.

## Senate Procedural Obstruction

Use when addressing Senate-specific ways to frustrate constituent instruction.

- Apply duties explicitly to Senators, not only Representatives.
- Name Senate mechanisms where helpful: holds, filibusters, unanimous consent, motions to proceed, cloture, amendment-tree control, indefinite postponement, committee inaction, refusal to schedule debate, and supermajority barriers.
- Preserve deliberation and amendment while prohibiting procedural vetoes over Binding Constituent Instruction.
- Include debate and final recorded vote requirements.

## Executive Overreach and Self-Dealing

Use only after discussion with the user.

This topic may broaden the amendment from constituent-directed representation into checks-and-balances repair. Before drafting, clarify whether the target is:

- personal enrichment and conflicts of interest;
- use of agencies for private, partisan, or retaliatory ends;
- emergency-power abuse;
- refusal to faithfully execute law;
- pardon abuse;
- congressional failure to check the executive;
- expedited judicial review or independent enforcement.
