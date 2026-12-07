# Centralized Soft Actor-Critic (SAC)

[Architecture and training settings](config/sac.yaml) describe the reported baseline. SAC uses its own discount and entropy coefficients.

**State and reward.** The state includes normalized ingress rates, previous splits, server utilization, exponentially smoothed delay feedback, completion and drop ratios, network delays and normalized CPU capacities. The centralized reward averages local rewards using the objective weights.

**Networks and actions.** The actor and both critics use fully connected ReLU layers of widths 256, 256 and 128. Each critic maps the state and action to a scalar Q-value. The actor samples Gaussian latent actions. Apply softmax separately for each IF, zero unreachable destinations and normalize each row again. The entropy term uses the latent Gaussian log probability, including masked components, without a softmax correction.

**Tuning and pretraining.** Five tuning traces determine the state smoothing coefficient (0.02). Optimization hyperparameters stay fixed. The reported traffic generation protocol uses SeedSequence inputs for phase, ingress and repetition. Tuning, pretraining and evaluation use distinct traces. Initialize online networks with PyTorch defaults and copy each critic to its target. Train on 80 analytical traces of 1,000 epochs, retaining weights across traces and resetting replay and optimizer states at each boundary. Save weights every ten traces.

**Evaluation.** The main comparison starts each of ten OMNeT++ runs from the 80,000-epoch checkpoint with fresh replay and optimizer states. Learning continues for 1,000 epochs per run. The sensitivity comparison also considers initialization from scratch and checkpoints at 40,000 and 60,000 epochs.

## Implementation details

A single centralized actor selects the traffic splits for all ingress forwarders (IFs). Delay feedback is an exponentially weighted moving average of local reward feedback. The centralized reward follows the objective weights in Eq. (9) of the original formulation.

For latent sample z and reachable destination set A for a given IF, the resulting split is

$$p_j = \frac{\exp(z_j)}{\sum_{k\in A}\exp(z_k)} \quad (j\in A), \qquad p_j=0 \quad (j\notin A).$$

The entropy regularizer retains the Gaussian log probability of masked components. It therefore regularizes exploration in latent space. It does not directly measure entropy over feasible splits.

| Setting | Reported value |
|---|---|
| Actor and each online critic | Adam, learning rate 0.0003 each |
| Replay capacity | 10,000 transitions |
| First update | Once 256 transitions are available |
| Update schedule | One update per decision epoch thereafter, minibatch of 256 |
| Discount and target update | γ = 0.99 and τ = 0.005 |
| Entropy coefficient | α = 0.2, fixed during pretraining and execution |
| Smoothing candidates | 0.02, 0.05, 0.10, 0.20 |

Only state smoothing was tuned. Each fresh buffer must accumulate the minimum number of transitions again. An epoch counts an environment interaction, so the interaction budget differs from the gradient update count.

## Comparing training budgets

The analytical simulator supplies 80 independently generated traces of 1,000 epochs each. Saving every ten traces yields checkpoints at 10,000-interaction intervals. The 40K, 60K and 80K checkpoints come from the same learning trajectory. For each checkpoint, reload its weights at the start of every evaluation replication. Each run spans 10,000 simulated seconds.

The four-scenario sensitivity comparison uses empirical CBR distributions and an online baseline trained from scratch. The ten runs characterize variation across held-out traffic. They do not quantify variation across independently trained policies or establish convergence.

The main comparison uses 80K to match the interaction budget of Sun et al. (reference 10 in the manuscript) consistently across scenarios. In the two System Constrained cases, 40K gave the lowest mean CBR. In the two Unconstrained cases, all three checkpoints gave identical reported results and performed worse than training from scratch. Transfer from the analytical model to event-driven queues is one possible explanation. These findings apply to the tested conditions.

