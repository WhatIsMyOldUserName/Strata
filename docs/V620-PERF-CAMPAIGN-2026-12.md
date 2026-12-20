# V620 performance campaign — completed record (2026-12-17..20)

Outcome: production line for the 2x Radeon Pro V620 split (Qwen3.8-Flash-Next IQ3_S)
is now THIS branch, v620-0233 = upstream 0.2.33 main (4f07a6b18) + PR #7519's W8A8
dense prompt route + sdot4 multi-arch buildfix + one addendum commit carrying the
gfx1030 rocBLAS 5.5.0.cd957402 tuning table (tip 129048685). The old power-patch era
(branch v620) stays as rollback.

## Production env pins (terminal/strata-iq3_s.json on the box, deployed tree ~/Strata)
STRATA_RDNA2_PERF=0 (mandatory on a layer split), STRATA_QSA_PROMPT_RDNA2=0,
STRATA_DENSE_I8=1 + ROT/QV2/ROT64/F32O/UPMIX, STRATA_SH_STREAM=1,
STRATA_GDN_HEAD=1, STRATA_GDN_PP=2, STRATA_NO_MMVQ_ROWS2=1, STRATA_TSUM=1,
STRATA_ROCBLAS_TUNING=<in-tree 5.5.0 table>, "parallel": 2 + STRATA_PW_WITH_BATCH=1
(no --batch-mtp), args keep --pipeline-windows 2 + spec4/0.7 + ctx 393216.

## Anchor (tools/strata_bench.py --long medians; NOT comparable to old ladder anchors)
4K 1253.5-1258.5 | 16K 1735.7-1736.4 | 32K 1853.1-1855.9 | chat 86.6-89.2 | agent 91.6-92.3
vs old power-era daily: 1299.7 / 1709.8 / 1772.5 / 88.6 / 90.6  => +8% at 32K, 4K -3.4%.

## Decisions and dead ends (all measured on this box; receipts on-box strata-perf/reports/)
- Decode regression 0.2.31->0.2.33 root-caused by git bisect: first bad adc635c42
  (RDNA2_PERF #9688 preset default-on for gfx103x: +1% prefill, -6..7% decode on a
  SPLIT). Escape = STRATA_RDNA2_PERF=0. Filed upstream as #10383 with full data.
- #7519 route beat our own int8 route (#10118) head-to-head (+7.8% at 32K); adopted.
  #10118 shrinks to parity suite/register/portability per review agreement.
  A clean rebase of #7519 onto main is published (WhatIsMyOldUserName:dense-i8-rebased-0233);
  buildfix PR Vop3p/Strata#1 sent as requested.
- Do NOT merge the 0.1.80-era power patch onto 0.2.33: its prefill fast-path family
  is default-on IN CODE and silently fights the route (-6.4% at 32K with otherwise
  identical env; DEPc/DEP2/DEP3 arms). Era default-on code families beat env.
- Declined, with receipts: #10133 skip-widen under the route (neutral prefill, -2 chat;
  R16 half not bit-exact), QSA two-part variant =2 (flat vs =1 here), #10132 (flat),
  STRATA_DENSE_I8_MIN_N=257 (flat; helps only other model geometries), --batch-mtp
  (chat +3% / agent -3% disjoint pairs), EXP8 extra (+0 long), m1fix ssp lock (neutral).
- Parallel: cfg "parallel": N injects --batch N; raw parallel:2 costs -7.2% solo chat
  decode because --batch auto-disables pipeline-windows; STRATA_PW_WITH_BATCH=*** cancels
  it. Adopted parallel:2 + PW_WITH_BATCH: two concurrent 400-token gens +9-13% total,
  contested TTFT ~2x better, solo cost ~1% prefill. Conversation cache unaffected
  (hit% 71.5 flat); only session-file save/restore (--slot-save-path) and long logprobs
  are refused in parallel mode.

## Branch map of this repo
v620-0233 deploy | main-7519 (deploy minus table) | m1-widen (#10133 port, OFF —
upstream contribution) | m1fix (tested-dead) | port-7519, port-7519-x (0.1.80-era ports) |
v620 (0.2.31 power daily = rollback; its README carries the old-era recipe/anchors).

## Upstream threads carrying our data (all under WhatIsMyOldUserName)
#10383 (preset carve-out, ours), #7519 comment + rebase offer, Vop3p/Strata#1 (buildfix),
#10118 (scope-reduced PR + variant/MIN_N verdicts), #10132/#10133 bench verdicts,
#10117 close, plus the older #10087-#10093 filings. Goal: upstream lands route + carve-out;
then this fork retires to a config file.

Flip/rollback commands, full arm tables, and the new-chat bootstrap live in the hermes-side
record: repos/strata-info/campaign-2026-12/HANDOFF-2026-12-20-completed.md (kept separate from this repo).
