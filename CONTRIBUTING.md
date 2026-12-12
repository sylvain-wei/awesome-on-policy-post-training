# Contributing to Awesome On-Policy Post-Training

Contributions are very welcome! This repository tracks high-signal research papers, technical reports, verifiable environments/gyms, benchmarks, and open-source training stacks across:

1. **On-Policy Reinforcement Learning for Reasoning & Agents** (advantage estimation, multi-turn credit assignment, reward design & hacking defenses, clipping/trust-region geometry, exploration & continual support reshaping)
2. **Agentic Capabilities Trained Inside Interactive Loops** (tool/search TIR, self-correction, memory & context folding, harness co-optimization, multimodal/GUI/VLA agents, MARL)
3. **Curricula, Synthetic Gyms & Asynchronous Off-Policy RL Systems** (learnability scheduling, self-play task synthesis, train–inference mismatch, Score Centering, sequence trust regions, open-source RL frameworks)
4. **On-Policy Distillation & Online Self-Training** (divergence geometry, long-horizon multi-turn drift remedies, generalized information-gap teachers, negative controls, visual-evidence reflection, RL–OPD synergy)

## How to Submit a Paper or Resource

1. Fork this repository and create a branch (e.g., `add-your-paper`).
2. Add your entry under the closest matching section in `README.md` using the consistent format:

```markdown
- **ShortMethodName** — [Full Paper Title](https://arxiv.org/abs/XXXX.XXXXX). *First Author et al.* (`arXiv:XXXX.XXXXX, 2026`)
```

3. Optionally append the corresponding verified BibTeX entry to `bibtex/references.bib`.
4. Open a Pull Request with a 1–2 sentence note explaining the mechanism or problem your paper addresses so we can also consider it for the next update of the survey PDF and interactive blog series!
