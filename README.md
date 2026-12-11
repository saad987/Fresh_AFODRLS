```markdown
# FreshAFODRLS v7 — AoI-Aware Autonomic DRL Fog Scheduling

Official implementation and revision workspace (`FreshFog v7`) for our manuscript on freshness-gain reward structures, update supersession, and autonomic provisioning in resource-constrained IoT-Fog networks.

This repository provides the core simulation environment, deep reinforcement learning agents, real-world trace loaders (Intel Berkeley Research Lab, CityPulse Aarhus, and University of Sharjah 2024 smart buildings), parallelized training/evaluation workers, and visualization scripts.

## 🚀 Quick Start

### 1. Requirements & Dependencies
Ensure Python 3.8+ is installed with the following packages:
```bash
pip install torch numpy pandas scipy scikit-learn matplotlib requests kagglehub
```

### 2. Run Workspace
The main experiments are highly parallelized for multi-core CPU architectures:
1. Set up your Kaggle API key in your environment variables (`KAGGLE_API_TOKEN`) or Colab secrets to auto-download the Intel Berkeley Lab dataset.
2. Configure `RUN_ID = 'freshfog_v7'` and run the setup blocks.
3. Execute the Parallel Launcher (`R6`) to run parallel training workers spanning **10 seeds** across all evaluation pipelines:
   - **Phase 1**: Nominal (RQ1), Degraded (RQ2), Ablation, and Supersession Ratio Sweeps (RQ3).
   - **Phase 2**: Cross-deployment Transferability (RQ5) on the University of Sharjah IoT dataset.

---

## 📂 Repository Structure & Artifacts

All results, configuration parameters, and plots are written to the target run folder (`/content/drive/MyDrive/FreshFog/freshfog_v7`):

*   `results/results.csv`: Unified database containing evaluation metrics across all 910 experimental units (methods, workloads, seeds, and test windows).
*   `plots/`: Automatically generated publication-quality vector plots (`.pdf` format):
    *   `fig_rq1_frontier.pdf`: Energy-Freshness trade-off frontier (Calibrated vs. Matched workloads).
    *   `fig_load_gap.pdf`: Performance gains of `Fresh_AFODRLS` plotted against offered utilization.
    *   `fig_rq2_pcle.pdf`: Essential success rates under severe capacity degradation comparing PCLE vs. reactive methods.
    *   `fig_boundary.pdf`: Performance delta and gate behavior across the redundancy spectrum.
    *   `fig_s1_voltage.pdf`: Gateway capacity degradation profiles from the empirical trace.
*   `diag/`: System diagnostic logs including `calibration.json`, `data.json`, and `voltage_profiles.csv`.
*   `pi/`: Exported model weight traces (`policy_q.pt`) and state matrices (`states.npy`) optimized for deployment and evaluation on physical edge targets (e.g., Raspberry Pi 4).

---

## 📊 Recreating Manuscript Tables & Figures

Once the parallel run concludes, you can generate all tables and statistics using the integrated analyzers:

```bash
# Generate LaTeX code blocks, p-values, bootstrap CIs, and statistical diagnostics
python make_tables.py results.csv

# Generate Section 4 figures, Spearman rank correlations, and bootstrap statistics
python analyze_v7.py results/results.csv plots/

# Generate Supplementary Figure S1 (Empirical capacity multiplier profiles)
python plot_fig_s1.py diag/voltage_profiles.csv plots/fig_s1_voltage.pdf
```

---

## 📝 Citation
If you find this work useful in your research, please cite our corresponding manuscript.
```
