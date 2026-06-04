# 0605-AM Scalpel Review

**Review date:** 2026-06-04 21:10 UTC
**Reviewed papers:** From 0604-AM scan (GOOD candidates)

---

## STRIDE (2606.05165) — Training Data Attribution via Sparse Recovery

**Verdict: ⭐⭐⭐ STANDOUT (升级)**

### Research Question
How to attribute a model's predictions back to its training data without expensive retraining — a core problem for data debugging, safety auditing, and understanding LLMs.

### Innovation
- Paradigm shift: from parameter space to **activation space** for training data influence
- Formulates TDA as **sparse recovery** (compressive sensing framing)
- Learns lightweight **steering operators** that approximate behavioral shift from training on data subsets
- No retraining needed — directly shifts internal representations

### Method
- "Steering-based Training Data Influence Decomposition" (STRIDE)
- Model functional effect of training data in activation space
- Compressive sensing sparse recovery to identify which training examples drive predictions
- 13x faster than causal TDA

### Experiments
- Identifies influential training examples
- Detects data leakage
- Outperforms prior methods in accuracy and speed
- Scalable to LLMs (the key advantage over gradient-based TDA)

### Risks
- Steering operator quality depends on training procedure
- Fresh submission (June 3 2026) — limited community validation
- Conference version TBD (has OpenReview entry → likely ICLR submission)

### Applications
- Data selection for improved training
- Contamination detection
- Model debugging and failure analysis
- Safety auditing of deployed LLMs

### GitHub Status
- Project page exists (listed on arXiv)
- GitHub repo name unclear — searched dagli-ir/STRIDE → 404
- New repo, 0⭐ currently

**Scalpel Score: 8.5/10** — Genuine paradigm shift, strong problem, practical impact.扣分：太新，community未验证，GitHub未确认。

---

## AgentMob (2606.05130) — LLM-Driven Agent for Mobility Prediction

**Verdict: ⭐⭐ (维持GOOD)**

### Research Question
Mobility prediction with LLMs — using an agent to adaptively gather evidence from trajectories.

### Innovation
- Training-free approach (leverages LLM pre-trained knowledge)
- Adaptive evidence gathering over trajectory data
- Geographic context integration
- +18% Acc@1 over baseline

### GitHub
- Unknown-zoo/AgentMob — 0⭐, brand new repo

### Risks
- Mobility prediction is a **niche vertical** — limited relevance to core AI PhD research
- No strong benchmark comparison
- Agent框架应用到轨迹预测是合理的，但不够独特

### Verdict
⭐⭐ GOOD — solid application but not a standout. 适合做trajectory learning的case study，但不足以成为主研究方向。

---

## Scalpel Summary

**0604-AM窗口结论：**
- ⭐⭐⭐ STANDOUT: 0 (no new standouts)
- ⭐⭐ GOOD: 2 (STRIDE upgraded to STANDOUT candidate)
- ⭐ OK: 6

**STRIDE (2606.05165) 值得特别关注** — activation space TDA paradigm是一个real paradigm shift，与Gated DeltaNet、PiD等可解释性方向契合。

**Model used:** MiniMax-M2.7 (main session Scalpel review, model_blocked: Copilot not available in subagent runtime)
