# Campaign performance report — 2026-11-30

# CB Email Campaign Start 9/9 (6aa060e17af83e00143f470d)

_Brief used: briefs/call-boss.md_

**Changes applied to Apollo automatically: 0**

## Recommended changes

The data shows eleven consecutive identical pulls with 0 opens on 101 delivered, a spam-block rate ~6x the alarm threshold, and frozen per-step deliveries, which is the signature of broken open tracking, inbox non-placement, or a stalled sequence rather than a copy problem. Per the evaluation, nothing in the engagement funnel is interpretable until that gate clears, so copy changes are withheld and effort is directed at deliverability and tracking diagnostics. The existing copy is already well-aligned to the brief and should be left untouched until real engagement data exists.

## Evaluation

# Campaign Evaluation — CB Email Campaign Start 9/9 — 2026-11-30

## Verdict
This is now the **eleventh consecutive pull with byte-for-byte identical numbers**: 0 opens and 0 replies across 101 delivered, the same 2 bounces, 2 spam-blocks, and the same frozen per-step deliveries (100 / 87 / 91). A flat 0/101 that has survived a subject swap and eleven weeks is not a copy result — it is the signature of broken open tracking, systematic inbox non-placement, or a sequence that stopped dispatching long ago. Nothing in the engagement funnel is judgeable until this gate clears, and clearing it is worth the entire campaign: every send logged since September remains unmeasurable, and the campaign has produced zero new data for weeks.

## Prioritized issues
1. **Zero opens on 101 delivered — eleven reports running, not a single counter has moved** — evidence: `unique_opened: 0`, `open_rate_pct: 0` across all three steps (278 total step-level deliveries: 100 + 87 + 91). A functioning cold campaign to a US SMB list leaks double-digit opens from Apple Mail privacy pre-fetch and security-scanner bots alone, independent of copy quality. A flat zero that outlived a subject change and eleven weeks is not human behavior — it points to a disabled/broken open pixel or mail not landing in inboxes. This gates every engagement judgment below. Estimated impact: **high**.
2. **Numbers are completely frozen — the campaign is accumulating zero new data** — evidence: every field (delivered 101, bounced 2, spam 2, step deliveries 100 / 87 / 91) is identical to the 11-23, 11-16, 11-09, 11-02, and 10-26 pulls. Either sending has stalled, the pull is stale, or the sequence is no longer dispatching. Not one new send has been added across at least four straight pulls. The campaign is burning calendar time without burning list. Estimated impact: **high**.
3. **Spam-block rate ~6× alarm, count frozen at 2** — evidence: 2 spam-blocked ÷ 105 attempted = **1.90%** (alarm >0.3%). Directional at this n; the count has never moved across eleven reports, so it decays as a rate rather than grows. Paired with issue #1, a placement/reputation problem remains the leading shared hypothesis. Estimated impact: **high** if zero-opens and spam placement share a root cause.
4. **Bounce rate just under the alarm line, decaying for the wrong reason** — evidence: 2 bounced ÷ 105 attempted = **1.90%** (alarm >2%). Same 2 bounces as every prior report. As a rate it only trends down because the denominator stopped growing, not because deliverability improved. Estimated impact: **medium**.

## Scorecard
| Metric | Value | Benchmark | Target (brief) | Status |
|---|---|---|---|---|
| Bounce rate | 1.90% (2/105 attempted) | <2% | (95%+ delivery) | 🟡 just under line, count flat |
| Spam-block rate | 1.90% (2/105 attempted) | <0.3% | — | 🔴 ~6× threshold; count unchanged — directional at this n |
| Open rate | 0% (0/101 delivered) | 30–50% | 30% | 🔴 anomalous — almost certainly tracking/placement, not copy |
| Reply rate | 0% (0/101 delivered) | 1–3% | 2% | ⚪ gated by opens |
| Unsubscribe rate | 0% (0/101) | <1% | — | ⚪ n too small / gated |
| Meetings booked / 100 delivered | 0 (0/101) | ~1 | 1 | ⚪ gated |

No "delivery rate" row by design: sending is intentionally throttled (~60/day), so only part of the list has been attempted. A delivered-over-scheduled figure would misrepresent pacing as a failure. `unique_scheduled` reads `0` this pull and the per-step `scheduled` counters again contradict `delivered` (step 1 `scheduled: 0` vs `delivered: 100`) — these are unreliable live-queue counters, not cumulative totals, and they change no conclusion. Bounce and spam-block against attempted sends (105) remain the only reliable deliverability signals.

## Funnel
Delivered **101** → Opened **0 (0%)** → Replied **0 (0%)**.

The nominal biggest leak is the open stage, but the *shape* is the real signal. Zero opens on 101 delivered — sustained through a subject-line change and eleven weeks — is not consistent with "weak subject lines." Even a bad cold campaign leaks opens from privacy pre-fetch and bots. A flat zero at this n points to the open pixel not being recorded or mail not reaching inboxes. **The funnel remains un-interpretable until open tracking and inbox placement are confirmed.** You cannot read subject quality — or anything downstream — off a tracking artifact.

## Step-by-step
| Step | Subject | Delivered | Opened | Replied | Verdict |
|---|---|---|---|---|---|
| 1 | "missed calls?" | 100 | 0 | 0 | Only step at near-callable volume. Absorbed all 4 deliverability events (2 bounce, 2 spam). 0 opens — chase tracking/placement, not copy. |
| 2 | (empty / threads as reply) | 87 | 0 | 0 | Flat again (87 → 87). Zero opens make it unreadable; still short of ~150–200 for any conclusion. |
| 3 | (empty / threads as reply) | 91 | 0 | 0 | Flat again (91 → 91). Growth has stopped entirely. Still below callable volume. |

Single variant per step — no A/B comparison exists, and n is nowhere near callable. No step can be labeled dead weight; steps 2–3 never reached callable volume and have now been frozen for weeks. With opens flat at zero everywhere, step-level reads are impossible by construction.

## Copy-to-audience fit
Copy is unchanged since all prior reports and remains one of the stronger parts of this campaign; the zero-engagement problem is almost certainly not a copy problem. Re-confirming alignment (nothing new on the data, because opens are still zero):

- **Subject leads on pain, tersely.** "missed calls?" maps to brief pain points #1 and #4 (missed calls in the field → lost revenue); short, lowercase, defensible cold register. Actual performance unknowable from this data.
- **Body opens on the stated pain in the audience's words.** "When your crew is out on a job, what happens to a new customer call?" — pain point #1 stated plainly. Good fit.
- **Objection handling matches the brief.** Step 2 tackles "hiring an in-house receptionist feels like the safer move" with the scale/cost answer — nearly verbatim the brief's stated objection and prescribed response.
- **Tone matches.** Warm, plain, non-corporate — the relatable small-business-owner register the brief calls for.
- **Constraints respected.** No em dashes; scope stays inside stated services ("answers as your office and books jobs right in your CRM"); no implication of full-time employment.
- **CTA is deliberately softer than the brief's goal.** Brief's core CTA is "Schedule a call" (Calendly); the sequence uses reply micro-commitments ("reply 'Plan'" / "reply 'yes'"). Step 1 surfaces the ask via reply; steps 2–3 lean entirely on reply prompts, so most paths would need manual follow-up to become a booked meeting.
- **Trust ammunition still idle.** Named testimonials, CRM integrations (Jobber/Service Autopilot/YardBook), woman/minority-owned — none appears in the sequence. Not a defect, but unused.

## Open questions
- **Is open tracking actually enabled on this sequence?** A true 0/101 sustained across a subject change and eleven reports is far more consistent with a disabled/broken pixel than real behavior. Verify in Apollo before drawing any subject-line conclusion. **Still the top thing to confirm — unchanged for eleven reports.**
- **Has sending actually stalled?** Every counter is identical to the last several pulls, and no new sends have been added for at least four straight pulls. Confirm in Apollo whether the sequence is still dispatching (~60/day) or has silently stopped — if it has, the "flat" numbers reflect a paused campaign, not steady-state, and you are no longer accumulating data. This remains the most likely explanation for the frozen numbers.
- **Where are messages landing?** Run an inbox-placement / seed test on the sending domain. Zero opens plus a spam-block rate ~6× alarm together hint at a placement/reputation problem the API cannot confirm.
- **Why do the `scheduled` counters contradict `delivered`?** (step 1 `scheduled: 0` vs `delivered: 100`). Reconcile in Apollo; treat as a live-queue artifact, not a total.
- **Reply sentiment is moot now (0 replies), but note for later:** Apollo's reply count includes angry/negative replies. Once replies exist, spot-check them by hand before treating reply rate as positive interest.
- **Re-evaluate once open tracking is confirmed working AND ≥150–200 are delivered per step.** Until the gate clears, more volume only produces more un-interpretable zeros — now demonstrated eleven reports in a row, with the campaign apparently no longer adding sends at all.

## A/B test plan

**Hypothesis:** No copy A/B test should run yet. Once open tracking is confirmed working and inbox placement is verified, we hypothesize that adding a literal sender identity and a lighter, more human first line will lift open and reply rates, because trust and relevance drive opens once mail actually lands in the inbox.
**Variant A:** Current step 1: subject 'missed calls?' with existing body opening 'When your crew is out on a job, what happens to a new customer call?'
**Variant B:** Subject 'quick question {{contact.first_name}}' with the same body but a signed-off sender line 'Call Boss' spelled literally and a single testimonial-backed trust line added.
**Success metric:** Open rate as primary, reply rate as secondary. Call a winner at >=150 delivered per variant; if relative difference <20%, keep variant A (simpler).
**Decision rule:** Do NOT launch this test until open tracking is confirmed functional and a seed/placement test passes. Running it on broken tracking produces only more uninterpretable zeros.

## Manual changes (targeting / timing / list)

- FIRST: Confirm in Apollo whether the sequence is still actively dispatching. Every counter has been byte-for-byte identical for eleven pulls (delivered 101, steps 100/87/91) — verify the sequence is not silently paused or stalled before anything else.
- Verify open tracking is actually enabled on this sequence in Apollo settings. A true 0/101 sustained across a subject change and eleven weeks is far more consistent with a disabled or broken open pixel than real human behavior — even bot/privacy pre-fetch leaks double-digit opens.
- Run an inbox-placement / seed test (e.g., GlockApps or a manual seed list across Gmail, Outlook, Yahoo) on the sending domain to confirm whether mail lands in inbox vs spam. The 1.90% spam-block rate (~6x alarm) plus zero opens together point to a placement/reputation problem the API cannot confirm.
- Check sending domain authentication (SPF, DKIM, DMARC) and domain reputation (Google Postmaster Tools) to rule out reputation damage as the cause of non-placement.
- Reconcile the contradictory counters (step 1 scheduled: 0 vs delivered: 100) with Apollo support — treat as a live-queue artifact for now, but confirm cumulative send totals are accurate.
- Once sending is confirmed active and tracking confirmed working, resume at a conservative ~40-50/day on a warmed domain and re-accumulate data; do not increase volume until opens register above zero.
- Consider disabling open-pixel tracking entirely and measuring on replies/link clicks if the pixel proves to be the blocker, since open pixels can themselves trigger spam filtering and suppress deliverability.
- Keep all current copy frozen during diagnostics so that when numbers finally move, the change is attributable to the deliverability fix and not a confounded copy edit.

## Next review

Re-run the evaluation only after (1) the sequence is confirmed actively dispatching, (2) open tracking is confirmed functional, and (3) a seed/placement test passes AND >=150-200 messages are delivered per step with the fixes in place. Until the tracking/placement gate clears, additional volume only produces more uninterpretable zeros. Watch specifically for the open counter moving off zero as the single signal that the campaign is finally measurable.

---

# 9/3/26 Test Sequence (6a99ac201d11ff001447f137)

_Brief used: none_

**Changes applied to Apollo automatically: 0**

## Recommended changes

This is not a live campaign — it is an Apollo send-test that has been frozen for thirteen consecutive pulls (3 delivered, 1 bounced, 0 opened, 0 replied, unique_scheduled: 0) with placeholder content ('Test Email' / send-confirmation body). No copy optimization is warranted because there is no real offer, no audience, no campaign brief, and a sample size of effectively zero. The only valuable actions are operational: determine why nothing has sent in ~13 weeks, load real contacts with verified copy, and pause this no-op evaluation cadence until incremental sends resume.

## Evaluation

# Campaign Evaluation — 9/3/26 Test Sequence — 2026-11-30

## Verdict
This is still not a live campaign, and the numbers have now been frozen for a **thirteenth consecutive pull**. Subject is "Test Email," the body is an Apollo send-test confirmation, and every figure is byte-for-byte identical to the prior twelve evaluations (3 delivered, 1 bounced, 0 opened, 0 replied, `unique_scheduled: 0`). There is nothing to diagnose that has not been diagnosed a dozen times — the only worthwhile action is operational: find out why nothing has sent in ~13 weeks and halt this recurring evaluation.

## Prioritized issues
1. **Sequence frozen for thirteen consecutive pulls** — evidence: figures unchanged across 09-07 → 11-23 and now 11-30 (delivered 3, bounced 1, opened 0, replied 0, `unique_scheduled: 0`). `active: true` but zero incremental sends in ~13 weeks. — estimated impact: high (blocks all analysis)
2. **Sample size is effectively zero** — evidence: 4 total attempted sends across the sequence's entire lifetime. No engagement rate is statistically interpretable at this n. — estimated impact: high
3. **Still placeholder/test content, not campaign copy** — evidence: subject "Test Email"; body is a receipt-confirmation ("Please reply to this email to confirm it was received") with no offer, no pain point, and a sender-serving CTA. Nothing to optimize. — estimated impact: high
4. **One bounce out of four attempts** — evidence: `unique_bounced: 1` against 4 attempted = nominal 25%, but a single bad address produces that at n=4. Not a reliable signal. — estimated impact: low
5. **No campaign brief supplied (thirteenth time)** — evidence: brief section blank again. Copy-to-audience fit and target-vs-actual comparisons cannot be performed. — estimated impact: medium

## Scorecard
| Metric | Value | Benchmark | Target (brief) | Status |
|---|---|---|---|---|
| Bounce rate | 1/4 attempted (nominal 25%) | <2% | n/a — no brief | 🔴 nominal / ⚠️ n=4, not reliable |
| Spam-block rate | 0/4 (0%) | <0.3% | n/a | 🟢 (but n=4) |
| Open rate | 0% (0/3 delivered) | 30–50% typical | n/a | ⚠️ n=3, uninterpretable |
| Reply rate | 0% (0/3 delivered) | 1–3% typical | n/a | ⚠️ n=3, uninterpretable |
| Click rate | 0% (no links in copy) | n/a | n/a | ⚪ n/a |
| Unsubscribe rate | 0% (0/3) | <1% | n/a | ⚪ n=3, uninterpretable |

*Bounce and spam-block are measured against attempted sends (delivered + bounced + spam-blocked = 4). No "delivery rate" is reported, per methodology — `unique_scheduled: 0` and the test/throttled nature of sending make any list-size denominator meaningless.*

## Funnel
- **Attempted: 4** → **Delivered: 3** → **Opened: 0** → **Replied: 0**
- Undiagnosable. With 3 delivered emails, 0 opens is equally consistent with a broken tracking pixel, a stalled pipeline, or plain small-number variance — the data cannot distinguish these. No "biggest leak" can be called out because no stage carries enough volume for drop-off to mean anything.

## Step-by-step
| Step | Variant | Scheduled | Delivered | Bounced | Opened | Replied | Verdict |
|---|---|---|---|---|---|---|---|
| 1 (auto_email) | "Test Email" | 0 | 3 | 1 | 0 | 0 | Test send only. Not evaluable. |

- Single step, single variant — no A/B comparison possible, and none should be attempted at this volume (rule of thumb: ~150–200 delivered per variant before reading anything).
- Stats are fully resolved (not still computing) and `scheduled` remains 0. The queue is drained and no new sends have been added since 9/3 — confirming the sequence is not actively delivering.

## Copy-to-audience fit
- **Cannot be scored** — the copy is a test artifact and no brief exists. Subject "Test Email" and body ("This email has been sent as a test for Apollo sending. Please reply to this email to confirm it was received.") are functional check messages, not outreach.
- Against generic cold-email principles only: no value proposition, no personalization, no audience pain point, and a CTA that serves the sender rather than the recipient. All expected for a test — flagged so it is not mistaken for live copy.

## Trend
- **No movement for a thirteenth straight pull.** Every figure is identical to 09-07 through 11-23. The prior reports' conclusion — that the sequence is misconfigured or abandoned — is now beyond dispute: ~13 weeks with `unique_scheduled: 0` and zero incremental sends. The last round predicted no change (because nothing is sending); that held exactly, again. This is a confirmed dormant state, not an anomaly worth continued watching.

## Open questions
- **Why has nothing sent in ~13 weeks?** The sequence is `active: true` but `unique_scheduled: 0` and volume is unchanged since 9/7. Someone should verify in Apollo whether real contacts have been loaded and whether sending is paused, throttled, complete, or silently misconfigured.
- **Should this evaluation cadence be paused?** Thirteen identical automated reports have now been generated. Strongly recommend halting recurring evaluation until the sequence shows incremental sends (≥150–200 delivered per variant before reading any engagement metric), to avoid generating further no-op reports.
- **Was the single bounce hard or soft, and was that address a known typo/bad?** Noise at n=4, but confirm list verification is in place before scaling.
- **Is a campaign brief available elsewhere?** Without product/offer/audience/target metrics, copy-to-audience fit and target comparisons are impossible — supply one before the next evaluation.
- **Reply sentiment** is not exposed by the Apollo API; once real replies arrive, spot-check them manually (angry replies count toward reply rate too).

## A/B test plan

**Hypothesis:** No A/B test should be run. At 3 delivered emails across the sequence's lifetime, any measured difference between variants would be pure small-number noise — the standard threshold of ~150–200 delivered per variant is nowhere close to being met.
**Variant A:** N/A — do not launch a test until real copy and a real audience exist and the sequence is actively delivering.
**Variant B:** N/A — do not launch a test until real copy and a real audience exist and the sequence is actively delivering.
**Success metric:** Reply rate, measured only once each variant has ≥150 delivered.
**Decision rule:** Do not read or act on any engagement metric until at least 150 delivered per variant; if relative difference is <20% at that point, keep the simpler variant.

## Manual changes (targeting / timing / list)

- Open the sequence in Apollo and determine why unique_scheduled has been 0 for ~13 weeks: confirm whether sending is paused, throttled, completed, or silently misconfigured despite active: true.
- Verify that real, intended contacts have actually been loaded into the sequence — the current state suggests only test addresses were ever added.
- Run list verification (e.g., Apollo's built-in or a tool like NeverBounce/ZeroBounce) before scaling, and confirm whether the single bounce was a hard bounce from a known-bad/typo address.
- Replace the placeholder test content with real campaign copy once a campaign brief (product, offer, target audience, pain points, tone, and must-not-say constraints) is supplied — do not optimize the test artifact.
- Pause this recurring automated evaluation until the sequence shows incremental sends; thirteen identical reports have added no information.
- Supply a campaign brief so copy-to-audience fit and target-vs-actual comparisons become possible on the next evaluation.

## Next review

Do not re-run this evaluation on the current cadence. Trigger the next review only after the sequence resumes sending and accumulates a readable sample — ideally ≥150–200 delivered per variant — or immediately if a campaign brief and real copy are loaded. Until then, watch one signal only: whether unique_scheduled and unique_delivered begin increasing above their frozen values (0 and 3).

---
