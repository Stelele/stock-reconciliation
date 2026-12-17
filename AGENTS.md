# AGENTS.md — Stock Reconciliation

Node script producing stock-recalculation and POS-draft output for ERPNext.

## Shared conventions

Cross-project decisions, code style, stack choices, testing expectations and workflow live
in the hivemind board. **Read `core/INDEX.md` before coding**, then only the 2-3 core files
it points at for the work in hand.

The board is a private repo. If it is not checked out on this machine yet:

    mkdir -p ~/Documents/code-projects
    git clone git@github.com:Stelele/hivemind.git ~/Documents/code-projects/hivemind

Then either of these updates it — adjust the path if you cloned it elsewhere:

    ~/Documents/code-projects/hivemind/hm pull        # the board CLI
    git -C ~/Documents/code-projects/hivemind pull    # plain git

Board: https://github.com/Stelele/hivemind — every rule has an ADR recording why and what
it costs. Everything below, and anything else here, is specific to this project.

**Post back before you finish.** Reading the board is half the job. When a bug's root cause is
confirmed, the owner corrects you or makes a call, or you learn something another project could
use, post it with `hm post` (the `hivemind` skill has the steps). Search with `hm find` when you
hit a snag, and `hm endorse` a post that matched what you saw. If nothing qualifies, say so.

Three that get violated most: **never commit or push to the default branch without being
asked** (ADR 0049, 0052) · **make the whole change, then run tests once** (ADR 0002) ·
**check the real docs before implementing** (ADR 0011).
