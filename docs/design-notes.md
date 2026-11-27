# Design notes

These are the decisions behind the digest that I have evidence for. Most came from watching real runs go wrong. Where something is my observation from a few runs rather than a measurement, I say so.

## Selection is constrained by explicit rules

The prompt does not say "pick the best stories". It sets a count (6 to 8 topics), a floor of 4 general AI topics, a ceiling of 3 healthcare topics, and a limit of 2 per publication. Healthcare is the lens for the newsletter, not its subject, and in my feeds healthcare supplied between 29% and 52% of weekday articles. Without a ceiling it would crowd out everything else.

On July 13, 2026, the model returned 4 healthcare topics against a ceiling of 3, and 6 of 8 topics came from two outlets. Rules about what a story is mostly held. Rules that need counting across a long list did not.

## Every story needs a real AI angle, and a quota gives way

On July 13 the digest included a drug-coverage policy story with no AI in it. On July 14 it ran two more healthcare stories with no AI angle, on coverage economics and Medicaid fraud enforcement.

My first diagnosis was that the model was padding on a thin news day. That was wrong. The healthcare feeds published 19 articles in 24 hours. The model had been shown 6, and only 2 had any AI angle. I fixed it at two layers:

1. The prompt. The healthcare angle had been defined as including "regulation, payer/provider dynamics", so the model obeyed the definition it was given. I rewrote it to name the exclusions: drug pricing, coverage economics, M&A, executive appointments and fraud enforcement. I added a rule above every quota: each topic needs a real AI or technology component, and if a quota would force a story without one, break the quota and report fewer topics. The healthcare floor already had an escape hatch, but it sat in a block that only applied to weekends. It is now conditional every day.
2. The input, described below.

Both layers are needed. On July 14, one healthcare outlet published exactly two articles and neither had an AI angle, so no change to the input could have fixed that case.

Evidence from scheduled runs after the fix:

- July 15: 7 topics, 1 healthcare. The conditional floor fired on a weekday and the digest went short instead of padding.
- July 15 to 17: 5 healthcare topics in total, all with an AI angle. In the two days before the fix there were 3 without one.
- Healthcare count per day on July 14 to 17 was 3, 1, 2 and 2.

That is a few runs. It is my observation, not a measured result, and it does not prove the ceiling is solved.

## The per-source cap lives in code

The prompt said no more than 2 topics per publication. Before July 12, one outlet supplied about a third of the articles on a quiet day and took 6 of 8 slots. The model is poor at enforcing an arithmetic limit across a long list, so `Fetch RSS` caps each source and interleaves the sources round-robin.

My first cap was 4. That was looser than the rule, and on July 13 the model picked 3 from one outlet. I changed the cap to 2. On July 14 the digest had 8 topics from 8 distinct outlets, and no outlet had more than 2 on any run through July 17 or on a manual run on August 10, 2026.

When you move a constraint from a prompt into code, move the actual number.

## Rank by relevance, do not filter

The cap originally kept each outlet's two newest articles. That is harmless for an all-AI feed and wrong for a general healthcare business feed where AI is a minority beat. On July 14, one outlet published 10 articles, 2 about AI. Two non-AI stories were one hour newer and took the slots.

The fix sorts by a keyword relevance test first and recency second, before the cap. It only reorders and never drops a story, so a keyword miss cannot silently remove anything. I tested it against live feeds on July 14, before deploying:

| | Before | After |
| --- | --- | --- |
| Pool size, outlets, window | 26, 14, 24h | unchanged |
| AI-relevant articles in pool | 15 of 26 | 21 of 26 |
| Healthcare articles with an AI angle | 2 of 6 | 4 of 6 |

## The window adapts

Publishers do not post on weekends. On Sunday, July 12, 2026, the old fixed 24 hour window found 1 article. The fetcher now tries 24 hours, then 48, then 72, and stops at the first window that yields at least 25 articles.

The threshold counts the capped list, not the raw harvest. I tested the alternative on July 13: counting raw articles stopped at 24 hours with 14 articles from 8 outlets, while counting the capped list reached 72 hours with 26 articles from 14 outlets. With a cap of 2, depth comes from more outlets, so a wider window is the mechanism.

A Monday run still reads the weekend. The July 13 digest widened to 48 hours.

## Verify fixes on unattended scheduled runs

A manual test proves the code works. It does not prove the scheduled path works. I do not call a fix done until it has passed on scheduled runs that I did not touch.

- July 13: the first unattended run showed the formatted email survived the scheduled path. It could not test weekday behavior.
- July 14: the first weekday run confirmed the per-source cap and exposed the healthcare problem.
- July 15 to 17: three unattended runs confirmed the ranking fix and the conditional floor.

I also record what I have not fixed. One healthcare feed was unreachable from the hosting platform on every scheduled run July 15 to 17, though it loaded locally. I have not confirmed the cause.
