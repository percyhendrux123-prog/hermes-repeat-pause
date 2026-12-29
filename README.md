# repeat-pause for Hermes Agent

> **Part of the seat**, a collection of Hermes plugins that work together: watch, decide, act, prove, hand off. This one covers **decide**: it stops a report from repeating itself. [See the whole collection](https://github.com/percyhendrux123-prog#the-seat-a-collection-of-hermes-plugins).

## What it does

When an agent-backed cron job produces the same result three runs in a row, repeat-pause appends one notice to the third result. Later matches request Hermes's `[SILENT]` delivery behavior. When the result changes, it goes through normally and a new streak starts. **The job keeps running.** The plugin never pauses, edits, or removes it. The default notice shows the `hermes cron pause <job_id>` command for an operator who wants to stop the schedule.

Comparison lowercases text and collapses whitespace. An `http(s)` link is compared exactly as written, capitals included. By default it also ignores ISO calendar dates and timestamps, clock times, and standalone numbers. That groups reports such as `12 new items at 09:00` and `14 new items at 10:00`. Numbers inside an `http(s)` link and numbers right after `#` are kept, so `pull/12` and `pull/13` differ. **A report where only a count changed is treated as a repeat**: `Disk 45% full` and `Disk 99% full` match. Set `ignore_numbers: false` if the numbers or timestamps are the point of the report.

A reply is delivered, and the streak starts over, when:

- the job's previous run failed, or Hermes recorded that its reply was not delivered or is still queued;
- the run was started by hand (`hermes cron run`, Run now) instead of by the schedule;
- the reply sends a file (it contains `MEDIA:`), since the file can change under the same text.

- `/repeats` shows job IDs with streaks of at least two, the streak length, the cumulative held count, and the last-seen time (UTC).
- `/repeats reset <job_id>` clears that job's repeat state without changing its schedule. No model-facing tools are registered. Use the command on sessions whose users should be able to view job IDs and clear counters; the plugin adds no authorization beyond Hermes's command routing.

It implements item 5 of the Hermes proactivity roadmap ([NousResearch/hermes-agent#158538](https://github.com/NousResearch/hermes-agent/issues/158538)): same output N runs in a row, one message, then stop repeating.

## Disclosures

- **Changes delivery:** a `transform_llm_output` hook appends the notice once per streak and rewrites later identical cron replies to `[SILENT]`, which Hermes does not deliver. Interactive and gateway chat replies are never changed.
- **Writes:** `<HERMES_HOME>/repeat-pause/streaks.json` and its `.lock` (or `state_dir`), fingerprints and counts only, as described below.
- **Reads:** the job's own cron record (last status and last delivery error).
- **Background work:** short-lived in-process threads that run one storage operation at a time. No other processes.
- **None of:** network calls, subprocesses, model calls, credentials, telemetry, self-update, changes to cron jobs.

## How it was made

I designed it and set the behavior. AI agents wrote the code and tests to my spec, under my review, with independent code review rounds and a live smoke test against Hermes's real cron runtime (`cron.scheduler.run_job`, mock model, throwaway Hermes home) before release.

## What it stores

`<state_dir>/streaks.json` records the job ID, the SHA-256 fingerprint of the normalized reply, streak length, whether a notice was requested, the held count, the last-seen timestamp, and whether the end hook confirmed the run. It stores no reply text, prompts, or tool data. A fingerprint is a comparison key, not a guarantee of anonymity for easy-to-guess text. The plugin does not control what Hermes itself stores in transcripts or run output.

The state directory is private (`0700`), state writes are atomic with a unique temporary file (`0600`), and a separate `.lock` file serializes writers, waiting at most 20 ms before a reply and 2 s for bookkeeping after it. Use a dedicated directory, not a symlink or shared directory. The plugin refuses symlinked state files, corrupt state, and a lock that stays busy, and leaves the response unchanged. If it cannot write that a streak ended or changed (a full disk, for example), it removes the state file, so every job starts counting again. Expired rows are ignored and pruned on state updates; at most 2,000 jobs are kept, evicting the oldest when needed. Held counts track this plugin's rewrite decisions, not delivery acknowledgments.

Cron callbacks run storage work on a separate thread. If storage is busy or the result isn't ready in 40 ms, the transform leaves the reply alone. Bookkeeping after a run waits up to 5 s for its turn and can finish after the callback returns. If an observation or reset can't be saved, the affected job and profile stop using the old streak for notices and holds. The next successful report starts a fresh streak unless a reset has already cleared the old one. This safeguard is in memory; a restart or a different worker process cannot see an update that never reached disk.

Ordinary replies advance the streak only after the end hook confirms a successful turn. Only a match to that confirmed reply body can be held; a held match does not change the reference. Older, unconfirmed records do not establish a streak.

## Settings

All settings are optional under `plugins.entries.repeat-pause.settings` in `config.yaml`. The corresponding `REPEAT_PAUSE_<KEY>` environment variable takes precedence (for example, `REPEAT_PAUSE_THRESHOLD`).

| Setting | Default | Effect |
| --- | --- | --- |
| `threshold` | `3` | Matching runs before the notice; values below 2 are treated as 2. |
| `hold_repeats` | `true` | If `false`, keep delivering after the notice. The default notice then leaves out the sentence about holding; a custom `notice` is used as written. |
| `ignore_numbers` | `true` | Ignore standalone numbers and dates/times when comparing, except numbers in links and after `#`. If `false`, only case (outside links) and whitespace are normalized. |
| `notice` | See below | Text appended once per streak. `{n}` is the streak length; `{job_id}` is the job ID. |
| `state_dir` | `<HERMES_HOME>/repeat-pause` | State location for the active profile. Relative paths are relative to its Hermes home; the parent must already exist. Give each profile a separate path if overriding the default. |
| `forget_days` | `30` | Ignore rows last seen more than this many days ago. Nonnegative integer. |

Default notice:

> This job has sent the same result {n} runs in a row. Further matching results will be held until one differs. To end it, pause the job: hermes cron pause {job_id}

If you change the comparison rules or threshold, use `/repeats reset <job_id>` to apply the new settings from the start of that job's next streak.

## Install and test

The manifest declares Hermes Agent `>=0.22.5` on macOS and Linux. On a Hermes host, copy `plugin.yaml`, `__init__.py`, and `core.py` to `<HERMES_HOME>/plugins/repeat-pause/`, then enable it in the intended profile with `hermes plugins enable repeat-pause`. For rollback, disable it with `hermes plugins disable repeat-pause`; there is no job change to undo. No third-party Python dependencies are needed.

From a source checkout:

```sh
python3 -m unittest discover -s tests
```

The tests exercise the registered callbacks with a fixture Hermes context and real files and locks; no Hermes installation or network is needed. CI runs them on Linux and macOS with Python 3.11, 3.12 and 3.13.

## Known limits

This is a noise filter for cron replies, not a security control. It does not watch tool calls and never stops or pauses a job.

- **Only numbers changed.** With `ignore_numbers` on (the default), a change in a count, amount, percentage, sign or an ID written without `#` (`order 1043`, `order 1044`) is held. The text of a reply cannot say which numbers matter; `ignore_numbers: false` compares them all.
- **A standing alert is held too.** The same warning repeated is still a repeat; after the one notice you hear nothing until it changes.
- **A held reply is not kept.** Hermes stores what the hook returns, so the run output and the transcript of a held run say `[SILENT]`. A job that reads this one through `context_from` gets the last reply that was not held, numbers included.
- **Delivery is only as known as Hermes records it.** The plugin reads the job's last status and delivery error before holding. A message the platform accepted and the person never saw looks delivered. If no schedule time is reported for a run (some external cron providers), it is treated as started by hand and nothing is held.
- **The outcome of the current run is not known yet.** An observed tool error leaves the reply unchanged and ends the streak. An interruption or iteration limit with no tool error can still have its matching reply held; the next run is then delivered if Hermes recorded a failure.
- **Rewording defeats it.** Text is compared after lowercasing, collapsing whitespace and removing numbers and times. A report the model phrases differently each time is delivered each time.
- **Runs it never sees.** Script-only `no_agent` jobs, pre-agent skips (including monitor-gate unchanged ticks), interactive sessions, gateway chat, subagents (their tool errors included) and runs with no derivable job ID are ignored.
- **Silent and failed replies.** Already-silent responses neither reset nor advance the streak. The plugin uses Hermes's cron silence matcher when available and a local fallback otherwise. An empty response or a standalone `[CRON_FAILURE]` line ends the streak without replacing the response.
- **A busy moment delivers.** If storage is not ready in time (another job being recorded, a slow disk, the first call in a fresh plugin host), the reply goes out unchanged and that job's streak starts over.
- **Damaged or unsafe state turns holding off.** A corrupt `streaks.json`, a state directory that is not yours with mode `0700`, or an invalid setting means every reply is delivered and the agent log says why. `/repeats` then reports that state is unavailable; delete `streaks.json` or fix the directory or setting.
- **No memory across a lost write.** If an update can't be saved, this process stops trusting the old streak. A restart forgets that, and relies on the job record.
- **Other plugins and other writers.** Hermes uses the first nonempty rewrite, so another output transform may win, and the streak still counts the notice or hold as done. Anything that can write the profile's files can change the streaks. Profiles that share one `state_dir` share streaks by job ID. There is no "resumed" notice.

## License

[MIT](LICENSE).
