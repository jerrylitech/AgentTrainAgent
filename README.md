# AgentTrainAgent

**An Agent that supervises post-training for an Agent-native engineering system.**

AgentTrainAgent plans data mixtures and objectives, diagnoses live instability, repairs runs within strict budgets, and promotes only checkpoints that pass regression and safety gates.

用 Agent 托管后训练：规划数据配比与目标，诊断实时不稳定，在预算约束内修复训练，并只推进通过回归与安全门槛的检查点。

## Agent loop

| Stage | Responsibility |
|---|---|
| Data | Mixtures, curriculum, verifier datasets, checkpoint evaluations |
| Model | Base policy, reward models, critics, and reference policies |
| Training | SFT, DPO, RFT, PPO, GRPO, DAPO, OPD, MOPD, and infrastructure |
| Inference | Rollout generation, sampling, and distributed policy interaction |
| Harness | Schedulers, checkpoint stores, telemetry, and recovery controls |
| Eval | Stability, generalization, safety, recovery time, and cost |

## System contract

- Diagnose before changing an active training run.
- Keep config, checkpoint, logs, and evidence together.
- Make every restart, rollback, and reward change reversible.

## Engineering principles

- Observe gradients and reward behavior, not only loss.
- Treat evaluation gates as hard promotion boundaries.
- Feed run failures into data and architecture revision.

