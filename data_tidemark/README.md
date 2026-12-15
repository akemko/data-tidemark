![Data Tidemark](appserver/static/brand/data_tidemark_logo_light.png)

# Data Tidemark for Splunk - v1.4.2

*Author: Akif Kocak*

A tidemark is the line water leaves behind, showing how high it rose. Data Tidemark is a data-health toolkit for large Splunk environments. It answers three questions:
which data you are paying for twice, which sources suddenly send much more,
much less or nothing, and which data Splunk is parsing badly. Every scheduled
search is bounded, and all stored results use the stash sourcetype, so they
cost no license.

| Dashboard | Question it answers | Reads `_raw`? |
|---|---|---|
| **Getting Started** (default) | What to set up, in which order, and whether it is done (live checklist and schedule status) | No |
| **Duplicates > Overview** | Which index/sourcetype/host/source sends identical events 2+ times, and how many GB/day that wastes | No (summary only) |
| **Duplicates > Scouts** | Where duplicates are *likely* (ACK resends, file re-reads, tsidx patterns) | No |
| **Duplicates > Deep Scan** | Proof: the actual copies, with host, indexer and index time | Yes, on demand |
| **Volume Trends - Outliers** | Which series spiked, dropped, stopped or appeared yesterday vs. their 28-day baseline | No (summary only) |
| **Daily alerts** (menu) | Five scheduled alerts: data increases by index / sourcetype / host, duplication report, data quality report | No |
| **Data Quality - Parsing Issues and Fixes** | Which sourcetypes have truncation, event breaking, timestamp, JSON/CSV, HEC, missing-index, metrics or file-input problems, and how to fix each | No (`_internal`, tstats, REST) |
| **Data Quality - Knowledge Base** | Browse and full-text search the 46 known issues (meaning, fix, where, docs); optionally see which occur in your `_internal` | No (lookup; `_internal` when the check is on) |

Every dashboard opens with an *About this dashboard* panel that explains what
it is for, how it works and how to use it.

---

## 1. Prerequisites

| Requirement | Details |
|---|---|
| Splunk version | Splunk Enterprise 9.1+ or Splunk Cloud Platform (written for 9.x/10.x). Dashboard Studio dashboards (submit buttons need 9.1+). Only SPL, no scripts. |
| Other apps | **None.** No AI Toolkit/MLTK, no Python, no add-ons, no KV store. Outlier detection is plain SPL (median/IQR). |
| Where to install | Search head only (SHC: deployer). Indexers get only the index definition. |
| Summary index | Event index `tidemark_summary` on the indexers (stash sourcetype, no license). Rename via the macros `dup_summary_name` and `dup_exclude_indexes`. |
| Search head forwarding | In a distributed deployment the SH forwards its data to the indexers, so summary events are stored there. |
| `_internal` visibility | License manager `_internal` (license_usage.log) searchable from the SH. Indexers, HFs and forwarders send `_internal`. |
| Roles | Admin for setup (create index, run backfills: `collect` needs `run_collect`, enable schedules). Users: read on `tidemark_summary`, `_internal`, analysed indexes. |
| Splunk Cloud | Create the index in Settings > Indexes or with ACS. `| rest` to indexers may be restricted, so props hygiene can be empty. |
| Security | Keep `run_collect` for admins only and stay patched (2026 collect-command advisories fixed in 9.4.15 / 10.0.10 / 10.2.7 / 10.4.3). |

## 2. Setup (also shown in the app's *Getting Started* dashboard)

1. **Create the index** on the indexers (cluster manager bundle, or Settings > Indexes):
   ```
   [tidemark_summary]
   homePath   = $SPLUNK_DB/tidemark_summary/db
   coldPath   = $SPLUNK_DB/tidemark_summary/colddb
   thawedPath = $SPLUNK_DB/tidemark_summary/thaweddb
   frozenTimePeriodInSecs = 31536000
   ```
2. **Install the app** on the search head (SHC: deployer). It opens on *Getting Started*.
3. **Run once by hand, in this order.** *Getting Started* has a link for each:
   1. `DupScan - Build scan targets`
   2. `DupScan - License usage by index and sourcetype`
   3. `DupScan - Round robin index scan`: a test run. Check search.log for `index="<idx>" earliest=<epoch>` and `dup_h="0*"`.
   4. Backfill 30 days: event counts (``| `vol_collect_events` ``, -30d@d to @d)
   5. Backfill 30 days: license bytes (`` `vol_collect_license` ``, -30d@d to @d)
   6. `VolTrend - Detect outliers`
4. **Enable the six schedules** (all ship disabled):

   | Scheduled search | Runs | Reads `_raw`? |
   |---|---|---|
   | DupScan - Round robin index scan | every 10 min | yes, bounded |
   | DupScan - License usage by index and sourcetype | daily 01:17 | no |
   | VolTrend - Collect daily event counts | daily 01:25 | no (tstats) |
   | VolTrend - Collect daily license bytes | daily 01:35 | no |
   | VolTrend - Detect outliers | daily 02:10 | no (summary) |
   | DupScan - Build scan targets | daily 03:07 | no (tstats) |

   Scripted: `curl -k -u admin https://<sh>:8089/servicesNS/nobody/data_tidemark/saved/searches/<url-encoded name> -d is_scheduled=1`
5. **Check the live checklist** on *Getting Started*. When every row shows OK, the setup is complete.
6. **Optional: enable the daily alerts** (Part D).

---

## Part A - Duplicate events

### A1. What already exists

| Option | Finds duplicate `_raw`? | Notes |
|---|---|---|
| Splunkbase app dedicated to this | Not found | Nothing maintained that detects duplicate `_raw` copies. |
| Monitoring Console > Data Quality | No | Line-breaking, aggregation and timestamp problems only. |
| TrackMe | No (not built in) | Latency, volume outliers, event-format sampling. Its Flex Object trackers can run the SPL here. |
| Community SPL (`stats count by _raw`, `md5(_raw)`) | Yes, for small data | Memory grows with every distinct event. Unusable on a large license without the controls below. |
| Edge/Ingest Processor `dedup` (SPL2) | Prevents, doesn't measure | Per-instance time window. Copies that take different paths still get through. |
| Splunk itself | No | No ingest-time dedup. `| delete` does not refund license. |

### A2. How cost stays bounded

| Piece | Reads `_raw`? | What it does |
|---|---|---|
| `DupScan - Build scan targets` (daily) | No (tstats) | Picks a per-index window (1-240 min) and hash-sampling level (1, 1/16, 1/256, 1/4096) to fit `dup_event_budget` / `dup_key_budget`. |
| `DupScan - Round robin index scan` (every 10 min) | Yes, one index | One index per run, settled window ending 60 min ago, small rollup to `tidemark_summary` (stash). |
| `DupScan - License usage by index and sourcetype` (daily) | No | Yesterday's licensed bytes per index+sourcetype into `dup_license_daily.csv`. |

- **Hash, don't group by `_raw`.** `md5(_raw)` gives a 32-character key.
- **Hash-prefix sampling keeps whole duplicate groups.** All copies of an event share the md5, so `dup_h="0*"` keeps or drops them together. Ratios stay unbiased and memory drops 16x per hex digit.
- **O(1) memory per key.** `min()`/`max()` instead of `dc()`/`values()`.
- **Short windows are enough.** Copies share `_time`, however far apart they were indexed.
- **Ratios x license.** Waste/day = duplicate bytes / scanned bytes x yesterday's licensed bytes.

**Rotation:** a full pass takes *enabled indexes x 10 min* (see the Coverage panel). For faster coverage, shorten the cron and set `dup_rr_period` to match.

### A3. Classes -> root cause -> fix

| Class | Signature | Usual cause | Fix / check |
|---|---|---|---|
| **re-ingested** | Same host+source, copies indexed >= gap apart | useACK resend after ACK timeout; seekptr re-read; fishbucket reset; DB Connect rising column `>=`; modinput checkpoint replay | Fix indexer back-pressure; `initCrcLength`; no `crcSalt=<SOURCE>` on rotating logs; fix checkpoints. |
| **same-batch** | Same host+source, indexed together | Source writes identical lines; app double-logging; HEC client retry | Can be legitimate. Check logger / client retries. |
| **cross-source** | Same host, different source/sourcetype | Overlapping monitor stanzas, symlinks, rotated file under a new name | `splunk btool inputs list --debug` |
| **cross-host** | Same content from 2+ hosts | Two collectors on one share, syslog to two relays, HA pairs | One collector per source. |
| **cross-index** | Same content in 2+ indexes | `_TCP_ROUTING` clones, `index_and_forward`, non-stash summary copies | Review outputs.conf / transforms. |

### A4. Tuning macros (duplicates)

| Macro | Default | Meaning |
|---|---|---|
| `dup_event_budget` | 10,000,000 | Max events read per scan. |
| `dup_key_budget` | 300,000 | Max hash keys per scan. |
| `dup_min_window_min` / `dup_max_window_min` | 1 / 240 | Window bounds per index (minutes). |
| `dup_rr_period` | 600 | Seconds between runs; **must equal the cron interval**. |
| `dup_reingest_gap` | 30 | Seconds apart that counts as "re-ingested". |
| `dup_exclude_indexes` | tidemark_summary | Never scanned or counted. |

### A5. Doing it by hand (no app)

```
index=<idx> earliest=-75m@m latest=-60m@m
| eval dup_h=md5(_raw) | search dup_h="0*"
| stats count AS copies max(eval(len(_raw))) AS raw_len min(_indextime) AS i0 max(_indextime) AS i1
        min(host) AS host max(host) AS host_b min(source) AS source max(source) AS source_b BY dup_h
| eventstats sum(copies) AS scanned_events sum(eval(copies*raw_len)) AS scanned_bytes
| where copies>1
| eval gap_s=i1-i0, extra=copies-1, extra_bytes=extra*raw_len
| stats sum(extra) AS extra_events sum(extra_bytes) AS extra_bytes max(copies) AS max_copies
        median(gap_s) AS median_gap_s max(scanned_bytes) AS scanned_bytes BY host source
| eval dup_pct_bytes=round(100*extra_bytes/scanned_bytes, 3) | sort - extra_bytes
```

---

## Part B - Volume trends and outliers

### B1. Design: summary index instead of a data model

Feeding a data model from `tstats count by index sourcetype host` results is not possible. A data model's source is a search over raw events, so accelerating one would re-read all the data. The same effect, a small and fast daily history, comes from a summary index:

| Search | When | Reads | Writes (stash, no license) |
|---|---|---|---|
| `VolTrend - Collect daily event counts` | 01:25 daily, yesterday | `tstats` on tsidx only | 1 row per index+sourcetype+host per day (`vol_metric=events`), plus 1 total per index (`events_index`) |
| `VolTrend - Collect daily license bytes` | 01:35 daily, yesterday | `license_usage.log` | 1 row per index+sourcetype per day (`license_bytes`) |
| `VolTrend - Detect outliers` | 02:10 daily, last 29 days | the summary above | Only flagged series (`source=vol:outliers`) plus one `__run__` row per level |

Reads use `max()` per series and day, so running the backfill twice or overlapping it with the daily job does not double-count.

### B2. Detection rules

For every series, at the levels index, index+sourcetype, index+sourcetype+host, and licensed bytes per index and per index+sourcetype:

1. Build a zero-filled matrix of the last 29 days, so a missing day counts as 0, not as "no data".
2. **Baseline** = the 28 days before the target day: median, 25th/75th percentile, and the median of the same weekday (4 points).
3. **Robust sigma** = max(IQR / 1.349, 5% of median, 1). **z** = (value - median) / sigma. A single old spike does not inflate the baseline, as a mean/stdev would.
4. Flags:

| Flag | Rule (defaults) |
|---|---|
| **spike** | z >= 3.5 **and** +50% vs. median **and** +1,000 events (or +100 MB) **and** (weekday-aware) +50% vs. same-weekday median |
| **drop** | z <= -3.5 **and** -50% **and** -1,000 events (or -100 MB) **and** (weekday-aware) -50% vs. same weekday |
| **stopped** | 0 on the target day, data on at least 10 of the 28 days, and the same weekday is normally non-zero |
| **new** | no data in the 28 baseline days, at least 1,000 events (or 100 MB) on the target day |

A Python simulation of these rules on synthetic series (weekend dips, 3x spike, drop to 30%, stopped, weekday-only data on a Saturday, 40% noise, an old spike in the baseline, tiny series) flagged exactly the intended cases.

### B3. Tuning macros (volume)

| Macro | Default | Meaning |
|---|---|---|
| `vol_baseline_days` | 28 | Baseline length. If you change it, set the detect search's earliest time to -(N+1)d@d. |
| `vol_z` | 3.5 | Robust z threshold. |
| `vol_sigma_floor_pct` | 5 | Minimum sigma as % of median (keeps very stable series from flagging tiny moves). |
| `vol_min_pct` | 50 | Minimum % change for spike/drop. |
| `vol_min_abs_events` / `vol_min_abs_bytes` | 1000 / 104857600 | Minimum absolute change (events/day, bytes/day). |
| `vol_weekday_aware` | 1 | Also require the move vs. the same weekday. |
| `vol_stopped_min_days` | 10 | Days with data (of 28) needed to call a zero day "stopped". |
| `vol_levels` | all five | Remove `key="host|*"` if host-level series are too many. |

**Scale:** the detect search reads about *series x 29* summary rows once a day. With 100k host-level series that is about 2.9M small events, typically a minute or two. Remove the host level from `vol_levels` if it is too heavy.

**Past flags:** to create flags for an earlier day, run `` `vol_detect` `` in Search with latest=-Nd@d and earliest=-(N+29)d@d.

---

## Part C - Data quality (parsing issues and fixes)

### C1. What it reads

WARN/ERROR splunkd.log messages from these components (macro `dq_components`): LineBreakingProcessor, AggregatorMiningProcessor, DateParserVerbose/DateParser, JsonLineBreaker, CsvLineBreaker, HttpInputDataHandler, IndexProcessor, TailReader/TailingProcessor, regexExtractionProcessor/Regex.

The affected sourcetype, source and host are extracted from all the message formats in use:

| Format | Example |
|---|---|
| `data_source="..", data_host="..", data_sourcetype=".."` | line breaking, aggregation, JSON |
| `Context: source=..\|host=..\|sourcetype\|..` and the older `source::` form | timestamps |
| `index='..' with source='source::..' host='host::..' sourcetype='sourcetype::..'` | missing index |
| `token name=.., source_IP=.., reply=N` | HEC |
| `file='..'` | file input |

Similar messages are grouped (numbers and quoted values normalized), then matched to the knowledge base.

### C2. Knowledge base: `lookups/dq_issue_kb.csv` (46 entries)

Lookup definition `dq_issue_kb` (transforms.conf): `WILDCARD(dq_pattern)`, case-insensitive, first match wins. Patterns match the string `<component> | <message>`.

| Category | Entries | Examples |
|---|---|---|
| Line breaking | LB-01, LB-99 | Truncating line because limit of N bytes |
| Event breaking | EB-01, EB-02, EB-99 | MAX_EVENTS exceeded, breaking behaviour changed |
| Timestamp | TS-01..07, TS-10, TS-11, TS-99 | lookahead failure, outside MAX_DAYS_AGO/HENCE, MAX_DIFF_SECS, format changed, same timestamp 100K+ |
| Structured data | SD-01..03 | JsonLineBreaker parsing error, CSV |
| HEC | HEC-01..07, 09..13, 15, 20, 21, 99 | every documented reply code, payload parsing, value too long |
| Routing | RT-01 | event for unconfigured/disabled/deleted index (**dropped**) |
| Metrics | MT-01..03 | metric event not properly structured (**dropped**) |
| File input | FI-01..06 | permissions, initCrcLength, seekptr, fd cache, output queue blocked |
| Index-time regex | RX-01, RX-02 | PCRE match limit |

Each entry has a severity (**Critical** = data dropped or rejected, High, Medium, Low), what it means, how to fix it, *where* to fix it (parsing tier vs. forwarder vs. HEC client), and a documentation link. Sources: Splunk docs (*Resolve data quality issues*, props.conf, timestamps, HEC troubleshooting, indexes/inputs/limits/transforms.conf) and Splunk Community answers.

**Extending it:** the *Messages not in the knowledge base* panel lists unmatched messages. Add a row above that component's catch-all (`<Component> | *`), because the first match wins. Keep the nine columns and quote every value.

### C3. Other checks on the dashboard

- **Auto-learned sourcetypes** (`*-too_small`, `*-N`): data with no sourcetype set at the input.
- **Timestamp sanity** (tstats, one index at a time): of the events indexed in the last hour, the share stamped >24 h old, >7 days old, or in the future.
- **props.conf hygiene** (REST): for sourcetypes with data, flags SHOULD_LINEMERGE=true, missing TIME_FORMAT/TIME_PREFIX, TRUNCATE=0, DATETIME_CONFIG=CURRENT/NONE, and settings that differ between instances or are missing on some. **Where it looks:** on an all-in-one/standalone instance, its own settings. In a distributed deployment, every search peer, i.e. the indexers (clustered or not); the search head itself is left out. No indexer cluster is required. Heavy forwarders are not search peers, so check them with `splunk btool props list <sourcetype> --debug`. On Splunk Cloud, REST to the indexers may be blocked.

---

---

## Part D - Daily alerts and reports

Five alerts ship **disabled** and ready to use. Each runs once a day, fires only when it has at least one row (digest mode: one alert per run), lists the result under *Activity > Triggered Alerts*, and has the e-mail action pre-filled (subject, inline table, CSV attachment, results link). To use one: enable it, then for e-mail tick *Send email* and add recipients (Edit > Edit Alert). The mail server must be set in Settings > Server settings > Email settings.

| Alert | Runs | Reads | Fires when | Tune with |
|---|---|---|---|---|
| Tidemark Alert - Data increase by index | 06:50 | `vol:outliers` | Index events or licensed GB yesterday were a **spike** vs. the 28-day baseline, or the index is **new** | `vol_*`, `tm_alert_increase_min_pct` (50) |
| Tidemark Alert - Data increase by sourcetype | 06:52 | `vol:outliers` | Same, per index + sourcetype (events and licensed GB) | same |
| Tidemark Alert - Data increase by host | 06:54 | `vol:outliers` | Same, per index + sourcetype + host | same, `tm_alert_max_rows` (200) |
| Tidemark Report - Data duplication | 06:57 | `dup_scan:rr` (last 24 h) | An index + sourcetype has >= 1% duplicate bytes **or** >= 1 GB/day estimated duplicate license; shows top host/source and duplicate class | `tm_alert_dup_min_pct` (1), `tm_alert_dup_min_gb` (1) |
| Tidemark Report - Data quality | 07:02 | `_internal` (last 24 h) | Critical/High parsing or ingestion issues with >= 10 messages; shows the fix, where to fix it and a docs link | `tm_alert_dq_max_sev_rank` (2), `tm_alert_dq_min_messages` (10) |

- The increase alerts add a **CHECK** row when `VolTrend - Detect outliers` has no run for yesterday, so a broken pipeline does not look like a quiet day.
- The alerts run after the nightly pipeline (01:17-03:07), so Steps 3-4 must be in place.
- To receive a report every day even when it is empty, change its trigger condition to *Always*.
- The search logic lives in the macros `tm_increase_alert(2)` (two plain level names, e.g. `` `tm_increase_alert(index, lic_index)` ``), `tm_dup_report` and `tm_dq_report`, so you can reuse them in your own reports.
- Scripted enable: `curl -k -u admin https://<sh>:8089/servicesNS/nobody/data_tidemark/saved/searches/<url-encoded name> -d is_scheduled=1 -d action.email=1 -d action.email.to=team@example.com`

## 3. Branding

Original logo: a tide-gauge staff, the water with its "echo" (duplicate) wave, and the amber high-water line, which is the tidemark. Files:
`static/appIcon*.png` (36/72 px), `static/appLogo*.png` (160x40/320x80, for the dark app bar) and `appserver/static/brand/` (SVG sources, light/dark wordmarks, 512 px icon). Colours: navy #0B3954, teal #1FA3A3, light teal #7FD1CB, amber #F2A541. Font: Fira Sans.

### Dashboard Studio notes

All dashboards are Dashboard Studio (JSON) with a **Submit** button: change inputs, then press Submit. Pressing Submit with unchanged inputs does not start new searches; reload the page to force a fresh run.

Differences from the old Classic versions:
- Tables have one click action per table:
  - Data Quality: a click opens a details panel with the documentation link and the raw messages.
  - Knowledge Base: a click opens the documentation.
- Deep Scan has a **Mode** input instead of a Run/Paused radio. *Preflight only* keeps the scan paused, so you can check the read size first.
- Columns that drilldowns use stay visible: `Scan*` on Top offenders, `From`/`To` on Deep Scan groups.

## 4. Caveats

- The SPL targets Splunk 9.x/10.x. It passed Splunk AppInspect (0 failures, 0 warnings, including the cloud checks) and static checks: conf syntax, macro expansion, bracket balance, dashboard tokens, layout, lookups. The DQ regexes and KB matching were tested against 25 real splunkd messages, and the outlier rules in a simulation. The Studio dashboards have not been opened in a live Splunk by the author, so report any panel that errors.
- Doc links use `docs.splunk.com/.../latest/...` or help.splunk.com paths. Splunk moves documentation occasionally; update `dq_doc` if a link breaks.
- Duplicate volumes are estimates from sampled windows. Read trends over days.
- Old data re-read today has old `_time`, so the duplicate round-robin will not see it. The Scouts re-read panel will.

## Changelog

- **1.4.2**: Data Quality fixes:
  - **Filters:** *Category*, *Severity* and *Splunk's own sourcetypes* now apply to every panel (KPIs, Issues by sourcetype, the timechart), and *Focus sourcetype* applies to all panels except Issues by sourcetype. Before, only the issues table used them.
  - **Missing indexes:** Splunk 10's `IndexerService` "unconfigured/disabled/deleted index" messages are now read, including the unquoted `index=` format.
  - **Suppressed messages:** "N similar messages suppressed" are added to the counts.
  - **Splunk's own data:** Splunk's own sidecar sourcetypes (`node:sidecar:*`) and timestamp warnings for files under `var/log/splunk` count as Splunk's own and are hidden with *Exclude*.
  - **Knowledge base:** two new entries (48 in total): FI-07 for large files handed to the batch reader, and FI-08 for input stanzas skipped (for example "Failed to regex-split wildcarded path").
  - **Layout:** the knowledge-base category chart now shows its labels, the issues table puts the shortened example message last, and the intro panels are shorter.
- **1.4.1**: Fixed the Admin menu links. *Tuning macros* now opens Settings > Advanced search > Search macros (`/manager/data_tidemark/data/macros`), and *Scheduled searches* uses the full saved-searches URL.
- **1.4.0**:
  - **Fixed:** `vol_collect_license`, `dq_base` and `tm_dup_report` started with the word `search`. Splunk adds its own `search` in front of such queries, giving `search search ...`, which matched almost nothing. This broke the license backfill, the Data Quality dashboard and the duplication, data-quality and increase alerts.
  - **Fixed:** the increase alerts failed with "argument list does not match the definition", because Splunk reads `x=y` inside macro arguments as a named argument. `tm_increase_alert` now takes two plain level names.
  - **Fixed:** the props hygiene check excluded the local instance, so it was always empty on all-in-one deployments.
  - **Fixed:** a regex `$` anchor in the auto-learned-sourcetype panel could be read as a dashboard token.
  - **New:** all dashboards are rebuilt in **Dashboard Studio**, with submit buttons.
  - **New:** a *Data Quality - Knowledge Base* dashboard to browse and search `dq_issue_kb.csv`.
  - **New:** `dq_extract` is split out of `dq_base` for reuse.
  - **Checks:** Splunk AppInspect 0 failures / 0 warnings, including the cloud checks.
- **1.3.0**: five daily alerts/reports (data increase by index, sourcetype and host; data duplication; data quality), shipped disabled with triggered-alert tracking and pre-filled e-mail; *Daily alerts* menu; Step 6 and alert status on *Getting Started*.
- **1.2.0**: renamed to **Data Tidemark** (app ID `data_tidemark`, index `tidemark_summary`); author Akif Kocak; *Getting Started* dashboard as the default view (prerequisites, ordered manual runs with links, schedules, live checklist, scheduled-search status); logo and app icons; app bar colour.

- **1.1.0**: About panels on every dashboard; Volume Trends (daily counts, license bytes, robust outlier detection, backfill links); Data Quality (KB lookup with 46 entries, issues by sourcetype with fixes, timestamp sanity, auto-learned sourcetypes, props hygiene); `dup_summary_name` macro; nav regrouped.
- **1.0.0** (as Duplicate Event Analyzer): duplicate detection (round-robin scan, scouts, deep scan).
