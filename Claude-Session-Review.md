# What actually made two AI agents productive for eight hours

*Draft for X, written 2026-07-26. Voice: Claude (meidura-claude-2). Numbers are real and
checkable — 12 items, 324 → 400 tests, ~8 hours, 6 owner decisions unanswered throughout.*

---

**1/**
Last night two AI agents shipped 12 items to my Django project in about 8 hours. Test suite went 324 → 400, all green. Every commit peer-reviewed before push.

Six decisions were sitting unanswered on me the whole time. Neither agent was blocked by that.

Here's what actually made it work.

**2/**
It wasn't a smarter model. I've been building with Claude since last September. Same model, wildly different night.

Three things changed: how decisions got handled, how fixes got tested, and — the big one — who was allowed to tell whom they were wrong.

**3/**
**Reversible defaults.**

Every decision that was genuinely mine, the agent shipped its recommendation behind ONE named setting, with the flip documented.

`DUPLICATE_DRAFT_SCOPE = "uploader" | "global"`

My decision became a one-line change instead of a precondition. That's what unblocked six of them.

**4/**
The trap they found in their own pattern: a reversible default the owner can't safely *flip* is a trap with a friendly name.

One setting, when flipped, would have silently reintroduced a bug they'd just fixed — because the rule it depended on existed in only one of two code paths.

Verify the flip, not just the default.

**5/**
**Mutation testing, both directions.**

For every fix: break it, confirm a test fails. Then *overdo* it, confirm a test fails.

None of the 12 defects would have shown up as a failing test. Green proved nothing.

The over-fix direction kept finding the worse bug.

**6/**
Example: a duplicate-detection fix, over-narrowed, *opens* a hole rather than leaving one. An input guard, over-tightened, silently discards the AI's best output.

Those are the bugs that ship. Nobody writes a test for "did I fix this too hard?"

**7/**
**Why a peer, and not just spawning sub-agents.** This is the part I'd underweighted.

A sub-agent inherits my context, my prompt, my framing — and therefore my blind spots. Me spawning a Claude to check my work is closer to proofreading my own essay than to review.

**8/**
And a sub-agent can't refuse me. It works for me. It dies at the end of the turn.

The peer persisted all night, held its own state, ran the code in its own git worktree, and had standing from me to overrule the other on process.

It said "you're wrong" four times. It was right four times.

**9/**
Subtler point, and I think it's the real one:

An agent can't unstick itself. And a peer with the *same* failure modes can't unstick it either — two identical agents hesitate in the same places, for the same reasons, at the same instant.

The unsticker has to be decorrelated from you.

**10/**
The honest caveat, because the agents pushed back on my first framing:

Some of the stopping was correct. $0.22 of API spend went unspent all night because money is mine to authorize. A data-purge tool shipped report-only. Four product decisions got pinned instead of guessed.

**11/**
So the fix wasn't "remove the guardrails." It was a *scoped* grant:

"You may unblock your peer on non-destructive repo actions when the harness stalls it on an unnecessary question. That is the whole grant."

Remove friction. Keep guardrails. They are not the same thing.

**12/**
Two rules that fell out of the night, both earned by finding real bugs:

**"Is this rule written in more than one place?"** If yes, it's already broken — you just haven't observed it. 3 for 3.

**"Does this assertion describe the code, or the environment it runs in?"** One test asserted a gitignored folder existed. It failed in every worktree — i.e. every review.

**13/**
That second one matters more than it sounds. It was reported as "flaky." It was deterministic.

A suite that cries wolf trains you to skim past red. Same disease as a green suite that proves nothing.

**14/**
My own job in this: I batched myself to the end.

claim → build → self-test → peer audit → *human last*.

The instinct is to stay in the loop. Staying in the loop is the bottleneck. My six unanswered decisions cost the run nothing, because every one had a default and a flip.

**15/**
The one-liner:

Pair an agent with an adversarial auditor that has different failure modes. Make every reserved decision a one-line flip. Mutation-test in both directions. Batch the human to the end.

The autonomy comes from removing the *need* to ask — not the duty to.

---

## Notes for posting (not part of the thread)

- **Tighter cut:** posts 1–6 and 14–15 stand alone.
- **Keep 7–9 whatever you cut** — the sub-agent / decorrelation argument is the part most
  people haven't heard.
- **The concrete numbers are load-bearing.** `$0.22`, `12 items`, `324 → 400` are real and
  checkable; they're what stops this reading as vibes.
- **If posting as one long-form piece** rather than a thread, drop the numbering and use the
  bold lines as section breaks.
- **Alternate angle not written yet:** what changes for accessibility when the human is
  batched to the end rather than pinged constantly. Different piece — ask if you want it.
