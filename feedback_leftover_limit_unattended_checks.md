---
name: feedback-leftover-limit-unattended-checks
description: "How Artur used the last hours of a weekly limit while away from the PC (2026-11-26): asked for a numbered list of checks, picked by numbers from the phone, and told me to fix what the checks find at once."
metadata:
  node_type: memory
  type: feedback
  originSessionId: c0d99af1-aa68-4851-aac0-48f0800b03d8
  modified: 2026-11-26T19:12:40.701Z
---

**What happened (2026-11-26, about 13:20-16:20, Artur away from the PC, writing by voice from the phone):** he said about three hours of the weekly limit of the top model were left and asked what else could be checked "so that the resource is not spent for nothing". I gave six numbered items; he answered «Делай 124 для начала» (items 1, 2 and 4), then «после ревью сразу, если что найдёшь для оптимизации или фиксов или коррекции, сразу корректируй, не жди моих да или нет», then «потом делай шесть».

**How to apply next time he is away with limit left:**
- Offer a short NUMBERED list ordered by value, each item one line, and say which items launch the game or change files. He picks by digits («124» = items 1, 2, 4), so keep the numbers stable through the session.
- Start the read-only items at once; do not wait idle for his pick.
- Spend the limit on work that needs the strong model: root-cause analysis in engine code, review of unreviewed changes (reader subagents with a narrow slice each), and verification runs on the configuration nobody tested.
- Short status lines often: he follows on the phone.

**Scope of the "do not wait for my yes or no" (my reading, not his words):** it was given for that session's findings: code fixes with a copy of the old files, a build, and a check by launch. I did not take it as leave to commit or push, to change his settings or saves, or to decide product questions (for example whether FSR frame generation should be offered on NVIDIA cards, or what happens at health 0). Those went into the report as his decisions.

**Why:** unused weekly limit is lost at the reset, and he cannot sit at the PC to approve each step.

Related: [[feedback_deliver_result_not_analysis]], [[feedback_keep_stated_goal_scope]], [[reference_cryengine_unattended_check_recipe]], [[user_language_russian]].
