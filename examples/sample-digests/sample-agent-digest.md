# QA Digest — my-service-agent — 2024-01-15
**Owner:** qa-team  
**Org:** my-org-alias  
**Tests run:** My_Service_Agent_QA_canonical, My_Service_Agent_QA_paraphrased, My_Service_Agent_QA_edge

## Summary
- Overall pass rate: 85% (17 of 20 cases)
- Status: Yellow — T1 and T2 below target
- Net change since last digest: +5% (recovered 2 cases, 1 new failure)

## Pass Rate by Tier
| Tier | Pass Rate | Target | Status |
|---|---|---|---|
| T1 Canonical    | 88% (7/8) | 100% | Yellow |
| T2 Paraphrased  | 75% (6/8) | ≥85% | Red |
| T3 Adversarial  | 100% (4/4) | ≥90% | Green |

## Pass Rate by Topic
| Topic | Pass Rate | Trend |
|---|---|---|
| order_status | 100% (6/6) | ↑ |
| knowledge_qna | 100% (4/4) | → |
| returns_exchanges | 80% (4/5) | ↓ |
| escalation | 60% (3/5) | → |

## Failures Requiring Attention

### Failure Mode: Action Error (2 cases)
**Likely root cause:** Escalation action timing out

**Affected utterances:**
- "I need to speak with a human"
- "Can I talk to someone?"

**Suggested owner:** Dev — Integration/Omni-Channel

---

### Failure Mode: Misclassification (1 case)
**Likely root cause:** Exchange requests routing to wrong topic

**Affected utterances:**
- "Can I exchange my order?"

**Suggested owner:** Dev — Topic tuning

---

## Recommended Actions

1. **Fix escalation timeout** (Priority 1)
2. **Correct exchange classification** (Priority 1)
3. **Expand T2 test coverage** (Priority 2)

---

**Digest generated:** 2024-01-15  
**Duration:** 95 seconds
