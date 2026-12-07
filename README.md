# CG-MA-MAB

Traffic traces and experimental settings for clustering-guided decentralized traffic steering. The files document arm construction, D-UCB tuning, online evaluation and the centralized Soft Actor-Critic (SAC) baseline.


## Independent workloads

| Files | Purpose | Runs |
|---|---|---:|
| [arms_sim_0.csv](traces/arms_sim_0.csv) | Offline arm construction | 1 |
| [tuning_sim_0.csv](traces/tuning_sim_0.csv) | D-UCB parameter selection | 1 |
| [execution_sim_0.csv](traces/execution_sim_0.csv) through [execution_sim_9.csv](traces/execution_sim_9.csv) | OMNeT++ evaluation | 10 |

Each file contains epochs 0–999. Columns IF0 through IF7 give ingress request rates. Skip the final MEAN row in the independent files. Each evaluation epoch spans ten simulated seconds. All algorithms share the traffic and OMNeT++ seed-set within a replication.

[seed.csv](traces/seed.csv) lists the phase (Phase), replication (Sim index), IF and generation seed. Preserve seeds as integers or strings when importing them. Floating-point conversion can lose digits. For IF i, arm construction uses seed i. Tuning uses the recorded SeedSequence outputs. Evaluation run r uses traffic seed 1000i + r + 1 and OMNeT++ seed-set r. Offline K-means uses seed 42.

### Traffic model

The [Beta-ARMA settings](config/traffic.yaml) apply to normalized traffic. Each independent IF has its own recursion. Initialize two samples independently from Uniform(0.01, 0.99) and both residuals to zero. Keep the initialization transient.

For subsequent epochs, compute the conditional mean and draw the normalized load.

$$
\operatorname{logit}(\mu_t)=0.9\operatorname{logit}(y_{t-1})+0.9\eta_{t-1},
\qquad y_t\sim\mathrm{Beta}(100\mu_t,100(1-\mu_t)).
$$

Clip the mean before sampling and the draw before computing the residual to the interval $[10^{-5},1-10^{-5}]$. The residual is $\eta_t=\operatorname{logit}(y_t)-\operatorname{logit}(\mu_t)$. Linearly map normalized load to the IF-specific range $[r_{i,\min},4r_{i,\min}]$. The supplied CSVs already contain scaled rates.

### Files in correlated/

[correlated/](correlated/) contains `execution_sim0.csv` through `execution_sim9.csv`. Each file contains 1,000 epochs and eight IF rate columns. The seed table documents the files in `traces/`.

For matching runs, epochs and IFs, the largest absolute difference from the evaluation rates in `traces/` is below 1.4 × 10⁻¹¹. Both sets have the same average cross-IF Pearson correlation (0.0059 across ten runs).

The correlated model described in [traffic.yaml](config/traffic.yaml) mixes a shared component with an IF-specific component before scaling.

$$u_{i,t}=0.4c_t+0.6e_{i,t}.$$

The files currently in this directory do not demonstrate the additional cross-IF correlation reported for that experiment. Their filenames alone cannot establish the mixing weight.

## D-UCB under deterministic demand

The [grid](config/ducb_grid.yaml) defines 28 candidate pairs. Each candidate runs for 1,000 epochs in the analytical model on the tuning trace. Selection minimizes the median Centralized Benchmark Ratio (CBR) over time. Paths in configuration files are relative to the repository root.

The [selected parameters](config/ducb_deterministic_demand.csv) are listed below as (α, γ).

| Provisioning | Exponential | Weibull k = 0.5 | Weibull k = 0.75 |
|---|---|---|---|
| Unconstrained | (0.01, 0.75) | (0.01, 0.9) | (0.01, 0.9) |
| Far-Edge Constrained | (1.0, 0.75) | (1.0, 0.75) | (1.0, 0.75) |
| System Constrained | (0.01, 0.1) | (0.01, 0.1) | (0.01, 0.1) |

## Centralized SAC baseline

Read the [SAC protocol](SAC.md) for the state, action mapping, reward, entropy convention, optimization and checkpoint evaluation. The main comparison uses 80,000 analytical interactions followed by 1,000 online epochs per OMNeT++ run.

[Reported settings](config/sac.yaml) summarize the study protocol.
