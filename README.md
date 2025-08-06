# 🧠 Evaluating the Simulation of Human Personality-Driven Susceptibility to Misinformation with LLMs

This repository contains the code and data to reproduce the results of the paper:

> **Evaluating the Simulation of Human Personality-Driven Susceptibility to Misinformation with LLMs**  
> *Manuel Pratelli and Marinella Petrocchi*  
> *ECAI 2025 – 28th European Conference on Artificial Intelligence*  
> 📄 [Accepted Papers List](https://ecai2025.org/accepted-papers/)  
> 🔗 [arXiv:2506.23610](https://arxiv.org/abs/2506.23610)

---

## 🧾 Summary

Large Language Models (LLMs) offer a scalable and low-cost alternative to behavioral studies involving human participants. This project investigates whether LLMs, when explicitly conditioned on **Big Five personality profiles**, can simulate **human susceptibility to misinformation**, focusing on **news discernment**—the ability to identify true headlines as true and false ones as false.

Using published datasets in which human participants with known personality traits evaluated the accuracy of news headlines, we instantiate matching LLM-based agents and compare their responses to human benchmarks. The study addresses three key research questions:

- **RQ1**: Do LLMs produce different judgments when given a personality profile versus none?  
- **RQ2**: Can LLMs replicate the correlations between Big Five traits and news discernment observed in humans?  
- **RQ3**: Do LLMs also reflect human-like trait effects when considering only belief in false headlines (i.e., misinformation)?

---

## 🧪 Key Findings

- **Trait conditioning influences LLM outputs**: Explicit personality profiles significantly affect headline accuracy ratings.
- **Partial replication of human patterns**: Traits like *Agreeableness*, *Conscientiousness*, and *Open-Mindedness* correlate positively with news discernment in both humans and LLMs. Other traits, such as *Extraversion* and *Negative Emotionality*, show divergent patterns.
- **Robustness across configurations**: Results were tested across LLM versions (e.g., GPT-4o), personality inventories (BFI-2, BFI-2-S), response scales (Likert, Expanded), and sampling temperatures.

---

## 💻 Repository Contents

This repository provides:
- The **prompts** used to condition LLMs on Big Five personality profiles.
- The **statistical analysis code** to replicate the results in the main paper and supplementary materials.

### 📂 Main Notebooks

- `1_llm_with_and_without_personality_comparison.ipynb`  
  Performs statistical comparisons between LLM responses **with and without personality conditioning** across models and datasets.  
  Includes significance tests (Kolmogorov–Smirnov, Mann–Whitney) and effect size analysis (Cohen’s *d*) to assess the impact of personality profiles on headline accuracy ratings.

- `2_data_analysis_and_supplementary.ipynb`  
  Generates the **tables and figures** from the main paper and supplementary materials using the collected LLM responses.

---

## 🧩 Contributions

1. **First empirical test** of LLMs simulating known trait–misinformation associations.
2. **Robust evaluation** across Big-Five inventories, LLM settings, and response formats.
3. **Open-source release** of code, prompts, and comparison data to ensure transparency and reproducibility.
