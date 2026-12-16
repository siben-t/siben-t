# Siben Temesgen

**AI Data Quality Engineer — Washington, D.C. metro**

I work on the measurement layer of AI systems: whether the training data is trustworthy,
whether an evaluation measures what it claims to, and whether the grader behind a score
would have caught a bad answer.

At xAI (Sept 2024 – Dec 2025) I built and curated training datasets, ran RLHF workflows,
and wrote evaluation prompts and reference responses across STEM, reasoning, and policy
domains.

### Work

| Repo | What it does |
|---|---|
| **llm-eval-harness** | Offline evaluation of LLMs and tool-using agents. Rubric scoring with the judge validated against hand labels. A judge audit for position bias, self-preference, leniency and drift. Agent trajectory evaluation: tool-call correctness, dependency order, pass@k and pass^k. And an audit of the grader itself, including null-agent probes that test it before any agent runs. |
| **rl-env-qa** | Audits an RL-environment task set before training. It finds tasks that give no learning signal, graders that pay for degenerate output, near-duplicate tasks, and graders that disagree with themselves. |
| **annotation-qa-toolkit** | Chance-corrected agreement (Cohen's κ, Fleiss' κ, Krippendorff's α), plus diagnostics that locate *where* disagreement lives: which items, categories, and annotator pairs. That decides whether you retrain an annotator or rewrite a guideline. Every metric carries a bootstrap interval, because a kappa of 0.71 on 60 items is not the same result as a kappa of 0.71 on 6,000. |
| **physics-sims** | Six classical and quantum simulations in NumPy/SciPy. Every one verifies itself against an analytic result, a conservation law, or a convergence test, and the checks run in pytest. |
| **[soc-detection-lab](https://github.com/siben-t/soc-detection-lab)** | Five small SOC analyst labs: an SSH brute-force detector for Linux auth logs, a phishing email analyzer, a PCAP analyzer for port scans, beaconing and DNS tunneling, eight Sigma rules for Windows with a rule tester, and incident response playbooks. Each detector is tested against planted attacks and the harmless look-alikes next to them, and every alert maps to MITRE ATT&CK. |

Each repo runs on synthetic data with known answers, and its tests assert that the tool
recovers them.

Background in Physics and Information Science at the University of Maryland. The habit that
carries over: a number you haven't checked against a known result isn't a result.

### Working together

Available for contract work on evaluation harnesses, agent and grader audits, annotation
quality audits, and RL-environment QA. Every deliverable ships with a note on what was
verified and what wasn't.

📫 temesgensiben@gmail.com
