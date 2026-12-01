# Sprint 3 – Process Mining: Analysis Summaries

Short summaries of each analysis (one Jupyter notebook per analysis).

---

## Analysis 0 – Data understanding and data quality
*Notebook: `general_analysis.ipynb`*

**Goal:** Understand the structure of the provided data and check its completeness
before the process analysis.

**What we did**
- Loaded the event log (`retouren_eventlog.csv`) and the case metadata
  (`retouren_metadaten.csv`) with pandas.
- Checked size, columns, data types and missing values (`shape`, `info()`).
- Converted `timestamp` (event log) and `order_date` (metadata) from text to date-time,
  so that events can be ordered and durations calculated.
- Counted cases, activities, systems and roles (`nunique()`, `value_counts()`).
- Analysed the missing values in `resource` per system and per role, as absolute
  numbers and as share of each group.

**Findings**
- Event log: 16,189 events, 8 columns; metadata: 1,500 rows (one row per return case),
  19 columns. Both files contain the same 1,500 cases.
- The mandatory event-log columns (case_id, activity, timestamp) are complete;
  resource, role, system and detail are optional attributes.
- 38 different activities from 10 systems (WMS, ERP, EMAIL, VERSANDTOOL, EXCEL, PSP,
  WEBSHOP, MARKTPLATZ_PORTAL, CRM, TELEFON) and 6 roles.
- Missing values: `resource` (78 events), `detail` (3,063 events) in the event log;
  `carrier` (123) and `observed_condition` (172) in the metadata.
- Missing resources make up only 0.48 % of all events. Per role the share stays below
  1 % (Lager 0.64 %, Sachbearbeitung 0.51 %, Buchhaltung 0.38 %, Kunde 0.34 %;
  System and Fachkraft 0 %). The absolute numbers are highest for Lager and
  Sachbearbeitung mainly because these roles carry most of the events.

**Interpretation**
Missing resources are a small, evenly spread data-quality issue: for these steps it is
not traceable *who* performed them (relevant for audits and the organisational
perspective). A fix would be to record the user automatically from the system login
instead of manual entry. Missing `detail`, `carrier` and `observed_condition` values
still need to be checked: they may be logically empty (e.g. no condition recorded
because the parcel never arrived) rather than errors.

---

## Analysis KPI 5 – Share of returns via standardized channels
*Notebook: `kpi5_channels.ipynb`*

**Goal:** Measure how many returns reach ShopEasy through standardized channels
(target ≥ 95 %, KPI catalogue Sprint 1).

**What we did**
- Counted the registration channels in the metadata (`value_counts`, absolute and in %).
- Calculated the KPI with our definition: standardized = Webshop, Zalando, Amazon
  (`isin(...)` + share of True values).
- Cross-checked with the event log: counted the cases with the activity
  "Marktplatz-Retoure manuell übernommen".
- Recalculated the KPI under a strict as-is definition (only channels without manual
  transfer).

**Findings**

| View | Counted as standardized | KPI 5 | vs. target (95 %) |
|---|---|---|---|
| By registration channel (definition from Sprint 1) | Webshop, Zalando, Amazon | **89.3 %** | −5.7 pp |
| By actual handling (as-is) | Webshop only | **70.1 %** | −24.9 pp |

- Channel breakdown (1,500 returns): Webshop 70.1 %, Zalando 11.2 %, E-Mail 9.6 %,
  Amazon 8.0 %, without registration 1.1 %.
- All 288 marketplace returns (Zalando 168 + Amazon 120) were transferred manually
  ("Marktplatz-Retoure manuell übernommen").

**Conclusion:** The main weakness is not the customer's choice of channel but the
missing system integration of the marketplaces – a media break that the REST
integration of the to-be process (Sprint 2, component A) removes. E-mail registrations
and returns without registration make up the remaining gap.

---

## Analysis KPI 1 – Throughput time until refund
*Notebook: `kpi1_throughput.ipynb`*

**Goal:** Measure the time from return registration to refund confirmation
(target < 5 days, KPI catalogue Sprint 1; case description: currently 8–12 days).

**What we did**
- Looked at the final outcomes of all returns and decided which cases to measure: only
  returns refunded via the payment service provider (68.5 % of all returns).
- Checked that "Retoure angemeldet" is recorded by the customer (also for marketplace returns),
  so it is the real start from the customer's view.
- Determined per case the first registration and the first refund confirmation
  (`groupby("case_id")["timestamp"].min()`) and subtracted them; pandas matches both by case_id.
- Converted the durations into days and summarised them (`describe()`, share < 5 days).
- Compared the median throughput time per channel.

**Findings**
- 1,016 refunded returns measured; 13 refunded returns without registration
  (channel OHNE_ANMELDUNG) have no defined start and were excluded.
- Median **11.3 days**, mean 12.7 days (min. 3.7, max. 59.0); 50 % of cases between 9.1 and 14.5 days.
- Only **0.2 %** of the refunds (2 returns) meet the target of < 5 days.
- Median per channel: Webshop 10.6 · Amazon 12.7 · E-Mail 12.9 · Zalando 13.9 days.

**Conclusion:** The target is clearly missed; the data confirms the 8–12 days from the case
description. Webshop returns are fastest – marketplace and e-mail returns lose 2–3 days, consistent
with the manual transfer found in KPI 5. The next analysis identifies where in the process the time
is lost (waiting times between steps).

---

## Analysis KPI 2 – Manual data entries per return
*Notebook: `kpi2_manual_entries.ipynb`*

**Goal:** Measure how many manual system entries a return needs (target ≤ 1, KPI catalogue
Sprint 1; case description: currently 6–7).

**What we did**
- Listed which activity is performed by which role in which system
  (`groupby(["activity", "role", "system"]).size()`) to decide what counts as manual.
- Broad definition: counted all events recorded by employees per case
  (True/False per event, summed per case).
- Narrow definition: counted only re-entry and correction activities caused by media breaks or
  missing/wrong data.
- Counted the entries in the Excel tracking list per case.

**Findings**
- Broad: **8.9 manual entries per return** on average (median 9, range 2–15); no return meets the
  target of ≤ 1.
- Narrow: 0.37 re-entries/corrections per return; **32.7 % of all returns** need at least one
  (mainly 288 marketplace takeovers and 144 manually entered e-mail returns).
- Excel: 90 % of all returns are additionally closed in an Excel list (double maintenance).

**Conclusion:** The process is almost completely manual – even above the 6–7 entries assumed in the
case description. One third of all returns causes avoidable re-entry work because of missing
interfaces. The to-be process addresses this with automated intake (REST API, AI agent), a central
return record with status events instead of Excel, and automated decision and refund steps.

---

## Analysis KPI 4 – Handover time between departments
*Notebook: `kpi4_handover.ipynb`*

**Goal:** Measure the waiting time when a case passes from one department to another
(target < 1 hour, KPI catalogue Sprint 1). Also used to find where in the process time is lost.

**What we did**
- Sorted the events by case and time and added the previous event of each case to every row
  (`groupby("case_id").shift(1)`).
- Calculated the time between consecutive events in hours and kept only handovers (role changes).
- Calculated the KPI for all handovers (customer counts as a department) and for internal handovers only.
- Grouped the handovers by pairs of departments and by pairs of process steps (count, median) to find
  the bottlenecks.

**Findings**
- 7,537 handovers; mean **52.3 h**, median 36.2 h; only **7.3 %** below 1 hour.
- Internal handovers only (5,472): mean 58.5 h, median 46.5 h, 8.6 % below 1 hour – internal handovers are
  slower than those involving the customer.
- Biggest internal delays: refund confirmed → customer informed (median 62 h), manual intake of marketplace
  / e-mail returns (41 h / 34 h), escalated borderline case → decision (43 h), stock booked → refund
  triggered (29 h). Label sent → parcel arrives (70 h) mostly reflects customer and carrier shipping time.
- Caveat: early-morning (batch-like) WMS/ERP timestamps may include delayed recording.

**Conclusion:** The target is missed by a factor of about 50. The time is lost at manual handovers inside
ShopEasy, especially late customer information, manual intake and the missing automatic trigger from
warehouse to accounting – exactly the points automated in the to-be process (status events, REST/AI intake,
rule-based decisions, automatic refund).

---

## Analysis KPI 3 – Share of rule-based return decisions
*Notebook: `kpi3_rule_based_decisions.ipynb`*

**Goal:** Measure how many return decisions follow documented rules instead of individual judgement
(target ≥ 90 %, KPI catalogue Sprint 1).

**What we did**
- The event log has no "rule-based" flag, so the KPI was approximated from the two decision points.
- Registration decision: extracted the documented criteria `frist_ok` and `bestellung_gefunden` from the
  detail column (`str.extract`) and checked whether the decision (rejected or not) matches them.
- Condition decision: for every inspected return, determined the outcome (accepted / rejected) and whether
  the case was escalated, the condition record corrected or a rejection revised; compared outcomes per
  observed condition (`crosstab`, row percentages).
- Calculated KPI 3 in an optimistic and a strict variant.

**Findings**
- Registration: 1,419 of 1,470 decisions (96.5 %) match the documented criteria; 34 returns were accepted
  despite an exceeded return period, 17 could not be checked (period "unbekannt").
- Condition: no documented rules; the same condition leads to different outcomes (DAMAGED 49 % accepted /
  51 % rejected, AS_NEW 2.5 % rejected, VISIBLY_WORN 14 % accepted). 147 escalated borderline cases,
  14 corrected condition records, 12 revised rejections; 1,161 of 1,328 decisions (87.4 %) were routine.
- KPI 3: **92.2 %** optimistic (target met) vs. **50.7 %** strict (target missed by 39.3 pp).

**Conclusion:** Only the registration check is based on documented criteria – and even it has undocumented
exceptions. Condition decisions are subjective and inconsistent, which confirms the weakness from the case
description. The rule-based Article Condition Service of the to-be process (Sprint 2, gRPC) makes these
decisions documented, consistent and traceable.

---

## Analysis – Process variants, process map and comparison with the as-is BPMN
*Notebook: `variants_process_map.ipynb` (process maps: `process_map_top10_frequency.png`, `process_map_top10_performance.png`)*

**Goal:** Discover how the process really runs, count the variants and compare with the as-is BPMN (Sprint 1).

**What we did**
- Harmonised the synonym "Kunde informiert" / "Kund:in per E-Mail informiert" (data-integration step).
- Built the activity sequence of every case and counted identical sequences (variants).
- Drew directly-follows graphs (frequency and median time) of the 10 most frequent variants with pm4py.
- Mapped every activity of the event log to the tasks of the as-is BPMN.

**Findings**
- 248 variants for 1,500 cases (254 before harmonising); 153 variants occur only once.
- The happy path (11 steps, PSP refund) covers only 33.5 % of all cases; the top 10 variants 60.8 %.
- 21 activities (1,201 events, 672 cases = 44.8 %) are not part of the as-is BPMN: manual intake of marketplace
  and e-mail returns, escalations and reminders, refund failures and payment-data requests, label problems,
  duplicates, complaints and revised rejections, corrections, returns recorded afterwards.

**Conclusion:** The real process is far less standardised than the model from the case description; exceptions
and rework loops only become visible through process mining.

---

## Analysis – Weaknesses
*Notebook: `weaknesses.ipynb`*

**Goal:** Confirm the known weaknesses with data and find new ones.

**Findings**
- Waste metrics: 6.3 systems and 5 handovers per return, automation rate 6.8 %, first-time-right 50.2 %,
  rework rate 6.4 %.
- Impact on throughput time (median, refunded cases): refund failed 17.1 vs 11.0 days, status request
  15.1 vs 11.0, escalation 14.3 vs 11.0, manual marketplace takeover 13.6 vs 10.8.
- New weaknesses: refund failures (prepayment 10.5 % vs PayPal 2.6 %), batch-like WMS recording
  (36 % of WMS events between 04:00 and 06:00), unreliable Excel closing status (46 closed too early,
  153 never closed), undocumented exceptions (34 accepted despite exceeded period), late customer information
  (2.6 days after refund), no fraud check (403 customers with several returns, up to 12).
