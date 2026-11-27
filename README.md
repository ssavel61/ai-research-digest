# AI research digest

A small n8n workflow that runs every morning, reads a list of RSS feeds, asks a Claude model to pick and summarize the day's stories under explicit editorial rules, and emails the result as an HTML digest through Resend.

I built it to feed the research for Neural Gains Weekly. It has run on a schedule since July 2026. The workflow is one file you can import and change.

## How it works

```
Schedule Trigger (daily, hour 7)
  -> Fetch RSS         (code: 22 feeds, adaptive time window, per-source cap)
  -> Select and summarize  (Anthropic node: editorial rules in the prompt)
  -> Format HTML       (code: parse the model's text into an email)
  -> Send digest       (Resend)
```

The workflow is a single sequential path. There is no branching and no merge node.

## What you need

- An n8n instance (I run a self-hosted one with a Postgres database)
- An Anthropic API key
- A Resend account and a verified sending domain

## Setup

1. Import `workflow/ai_research_digest.json` into n8n. Import into an empty canvas. Importing onto a canvas that already has nodes appends a second copy and can give you two schedule triggers.
2. Create an Anthropic credential and a Resend credential in n8n, then attach them to the `Select and summarize` and `Send digest` nodes. The export contains placeholders only.
3. In `Send digest`, set the from and to addresses. The from address must use your verified sending domain.
4. In `Fetch RSS`, edit the `feeds` array. Adding a source is one line. In `Select and summarize`, edit the editorial rules in the prompt.
5. Run the workflow manually and read the email it sends.
6. Check that there is exactly one Schedule Trigger, then activate the workflow.

## What to change to make it your own

- The feed list, at the top of `Fetch RSS`.
- The audience description, angles and quotas in the prompt.
- `MAX_PER_SOURCE`, `MIN_ARTICLES` and `WINDOWS` in `Fetch RSS`.
- The `RELEVANT` pattern in `Fetch RSS`, which decides which articles rank first. It is tuned for AI and healthcare. Replace it with your own topic.
- The second prompt section, three podcast talking-point stories. Delete it, and the matching block in `Format HTML`, if you do not need it.
- The send time and the model, both set in the node settings.

## What I learned running it

- A health check can report healthy while the service is down. A four day outage in August is written up in [the postmortem](docs/outage-postmortem.md).
- A monitor that counts failures cannot see an outage that stops the failures from being recorded. Alert on the absence of a success.
- Feeds rot silently. Four of my original 13 sources were dead, and two of them returned HTTP 200 with items that my parser discarded. The footer now reports both kinds. See [the design notes](docs/design-notes.md).
- A limit enforced in a prompt is a request. A limit enforced in code is a property of the input. The per-source cap is in code, and it uses the same number as the rule.
- Sorting is an editorial choice even when it looks neutral. Sorting by recency before the cap was discarding the AI stories in mixed feeds. Details in [the design notes](docs/design-notes.md).

## Limits

- It is a single path. If a step fails, that day's digest does not arrive. I have not built retries, and n8n does not backfill missed schedule triggers.
- A feed that fails to load is skipped so it cannot break the digest. The email footer names skipped feeds, but a skipped feed still means less coverage.
- It depends on feed availability. One healthcare feed has been unreachable from my hosting platform on the scheduled runs I checked in July, while it loads fine from my own machine. I have not resolved that.
- The model's output is not checked by a second pass. The formatter strips stray markdown and parses the text into sections, nothing more. The healthcare ceiling in the prompt is a request to the model, and I have only seen it hold over a handful of runs.
- The relevance ranking is a keyword pattern. It reorders articles and never drops them, so it can miss an AI story that does not use those words.

## How this was built

I build with AI coding agents. I design the system, write the specifications and the evaluations, and review what ships; the agents write the code.

## License

MIT. See [LICENSE](LICENSE).
