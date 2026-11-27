# Postmortem: four days of missed digests, August 6 to 10, 2026

This is a blameless account of an outage in my daily digest workflow. The workflow was fine. The database under it was dead, and every status indicator said otherwise.

## Summary

On the night of August 6, 2026, the hosting platform force-patched the Postgres image under my self-hosted n8n instance to address CVE-2026-6473. Postgres started, accepted connections, and then shut itself down 60 seconds later because its lock file had been deleted. The container never exited, so the platform kept showing a successful deployment and n8n kept showing as online. No alert fired. I noticed the missing digests on August 10 and fixed it with one restart of the Postgres service.

## Impact

- The digests for August 7, 8, 9 and 10 were never sent.
- n8n does not backfill missed schedule triggers, so those digests are gone. I did not try to recreate them.
- Nothing else was lost. The workflow definition was untouched and the data was intact.

## Timeline

All times are UTC.

- August 6, 11:01: the last digest arrives. The execution log shows an unbroken run of successes back to July 28.
- August 6, 21:37:13: the platform starts the patched Postgres image and sends a notification email saying the database restarts briefly and no action is needed. I found it later, unread, in my trash.
- August 6, 21:37:14: the startup log shows a wrapper script removing a stale `postmaster.pid`, then Postgres recovering from an unclean shutdown and reporting that it is ready to accept connections.
- August 6, 21:38:14: Postgres logs that it could not open `postmaster.pid`, performs an immediate shutdown "because data directory lock file is invalid", and stops. This is 60 seconds after it reported ready.
- August 7 to 9: no digests. Nothing alerts.
- August 10: I notice four missing digests and start diagnosing.
- August 10, 15:59: a request to the n8n root URL returns 503 with "Database is not ready!". The health endpoint returns 200.
- August 10, 16:50: I approve a restart of the Postgres service. It boots cleanly, and the root URL returns 200 from 16:50:28.
- August 10, 16:51 to 16:55: the service passes the 60-second mark where it died on August 6 and keeps answering. I polled for five minutes and saw 28 successful responses and 2 failures, both during startup.
- August 10, 17:38: I run the workflow manually. All five nodes succeed and the digest arrives.

## What made it hard to see

Three signals were green or silent at once.

**The health check lied.** n8n's `/healthz` endpoint is a liveness probe. It deliberately does not touch the database, so it only proves the Node process is running. It returned `200 {"status":"ok"}` for the entire outage. The root URL, which needs the database, returned `503 {"code":503,"message":"Database is not ready!"}`.

**The platform reported success.** Postgres died inside a container whose main process kept running. The platform saw a healthy start and never checked again. The deployment stayed "successful", the n8n service stayed "online", and nothing crash-looped, so there was no restart and no failure state to alert on.

**The failure log could not record the failure.** n8n stores execution history in Postgres. For August 7 to 10 there were no failed rows. There were no rows at all, and the dashboard read 0 failed executions and a 0% failure rate. That number was correct and meaningless.

## Root cause

Postgres writes a `postmaster.pid` lock file into its data directory so that only one server process ever writes there. It re-checks the file periodically, and if the file is missing it shuts down immediately rather than risk two writers. That is a safety feature working as designed.

Something deleted the live lock file about a minute after startup. The only thing in that container known to delete it is the platform's wrapper script, which logged itself removing a stale `postmaster.pid` at container start. Removing a stale file at boot is correct. Removing the live one a minute later is not.

The 60-second gap is what the log shows: ready at 21:37:14.579, shutdown at 21:38:14.647. I do not know the exact check interval in Postgres 18, so I treat "about a minute" as measured in this incident, not as documented behavior. I also cannot see inside the platform's image, so the exact deletion is an inference from the log.

I ruled out the other candidates with evidence:

- The sending provider and DNS: a separate scheduled job, running on a different system but sending through the same provider and domain, kept delivering during the outage.
- A bad workflow deploy: nothing had been imported or edited for 20 days.
- An API key problem: that would fail an execution, not return 503 before the login page renders.
- A full disk: the volume was nearly empty against a 5 GB capacity, and the database measured 243 MB.
- Workflow toggled inactive: that fails silently, but the UI still loads. Here it did not.

## The fix

One restart of the Postgres service. No redeploy, no image change, no data operation. I set a decision rule before acting: if Postgres survived past about two minutes, treat the deletion as a one-off. If it died again at 60 seconds with the same log lines, stop restarting and escalate with the log excerpt.

It survived. n8n reconnected on its own without a restart. I then checked that the workflow was published, that there was exactly one schedule trigger, and that the node graph matched my versioned copy.

Evidence that the fix should hold, though not proof: the wrapper's stale-file cleanup line appeared in the August 6 boot log and did not appear in the August 10 boot log. That code path ran only on the patch boot.

## What changed afterwards

- I wrote down the one check that matters: request the root URL, never the health endpoint, when the digest goes missing. Then search the Postgres logs for `postmaster.pid`.
- The notes recommend two follow-ups: an external uptime monitor on the root URL that alerts on any non-200, and an alert on the absence of the daily digest. I record these as recommendations. I have not recorded either as in place.
- Reporting two platform defects is also on the list: a patched image deleting a live lock file, and a dashboard calling a deployment successful while its database is down.

## Lessons that generalize

- "Deployment successful" is a claim about the first minute, not about now.
- Monitor with a question only a working system can answer. A probe that avoids the database cannot detect a database failure.
- A monitor that counts failures cannot see an outage that prevents failures from being recorded. Alert on a missing success, such as the absence of a daily email.
- Read the notices from your platform. The warning was sitting unread in my trash.
- Write the decision rule before you act. Knowing what a second failure would mean kept the restart from turning into guesswork.
