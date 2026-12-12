<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/e2agi_lockup_white.svg">
  <img src="assets/e2agi_lockup.svg" width="190" alt="E²AGI · dspraneeth07’s lab">
</picture>

<h3>Intelligence per joule</h3>

<p>An open research programme on energy-efficient artificial general intelligence.</p>

<p><a href="https://www.linkedin.com/in/dspraneeth07">LinkedIn</a> · <a href="https://x.com/dspraneeth07">X</a> · <a href="https://dspraneeth07.substack.com">The Price of Thought</a></p>

</div>

---

### The problem

AI progress is measured in capability. Its cost is counted, if at all, in dollars and GPU-hours. But intelligence runs on energy, and the energy that AI uses is now a question for power grids, for climate targets, and for who in the world can afford to do research at all. A human brain runs on roughly 20 watts. Nobody yet knows how close an artificial learning system can come.

### The question

**For a given capability, what is the least computation, information and energy a learning system has to spend, and how do we build systems that get there?**

### How E²AGI works

- **Energy is a first-class result.** It is reported next to accuracy, measured rather than assumed, under one protocol (EP-1 to EP-4) so results from different machines and labs can be compared.
- **Claims are tested, not asserted.** Strong baselines, ablations, paired seeds and confidence intervals.
- **Hypotheses come first.** They are written down before an experiment runs, and negative results are published with the same care as positive ones.
- **Anyone can take part.** Everything runs on an ordinary CPU, so a student anywhere can reproduce, challenge or extend it.

### Open problems

| Problem | Study | Status |
|:--|:--|:--|
| How much information does gradient training destroy, and does destroying it cost measurable energy? | [LandauerGap](https://github.com/dspraneeth07/Logical-Irreversibility-Training) | Public |
| Do workloads with the same FLOP count cost the same energy? | JouleLedger | Releasing soon |
| Does recomputing activations save energy as well as memory? | ReverseCross | Releasing soon |
| What does one bit of task information cost, in joules? | BitPrice | Releasing soon |
| Does the geometry of an SGD trajectory predict efficiency or generalisation? | FisherGlide, EntroTrace | Releasing soon |

Studies are released one a week with preregistration, code, raw energy logs and tests. Results are reported here only once the code is public.
<!-- Add on the day e2agi-lab goes public:
The full programme, with new studies every week, lives in **[E²AGI Lab](https://github.com/dspraneeth07/e2agi-lab)**.
-->

### Take part

Critique a hypothesis before it is tested, rerun a result on your own machine, or propose an experiment: open an issue on any study repository. The earlier a flaw is found, the better.

### About

E²AGI is led by **Dhadi Sai Praneeth Reddy**, a final-year B.E. Computer Science student at Vasavi College of Engineering and an AI engineer in Hyderabad, India. The aim is for E²AGI to become a doctoral research programme and a shared way of measuring intelligence per joule. I am looking for a PhD in energy-efficient machine learning.

### Selected work before E²AGI

**Axiom SQL-Reflex: execution-grounded Text-to-SQL with semantic verification**<br>
<sub>2026 · [code](https://github.com/dspraneeth07/Axiom-SQL-Reflex-v4) · multi-agent systems, NLP</sub><br>
Agents that plan a query, execute it against the live database and verify the answer before returning it. 34% execution accuracy on 100 mixed Spider dev questions, using only local open models.

**KiranaChain: a benchmark for multi-agent negotiation in informal retail**<br>
<sub>2026 · [data and code](https://github.com/dspraneeth07/KiranaChain) · datasets, multi-agent systems</sub><br>
1,000,000 negotiation turns across 125,000 synthetic trajectories, modelling informal credit (udhar), supply-chain effects and Hinglish dialogue, with fixed 80/10/10 splits.

**Harmony: risk-aware maintenance scheduling under safety constraints**<br>
<sub>2026 · [code](https://github.com/dspraneeth07/HARMONY) · optimisation, operations research</sub><br>
A scheduler that never trades a safety-critical asset for savings. Median optimality gap of 1.04% against an exact CP-SAT solver, and 40% lower cost than risk-only ranking at equal risk, on synthetic fleets.

**Cognitive Attack Topology: the geometry of human-targeted cyber attacks**<br>
<sub>2026 · [code](https://github.com/dspraneeth07/CognitiveAttackTopology-CAT) · security, graph learning</sub><br>
Models social-engineering attacks as distortions of a user's trust graph. ROC-AUC of 0.955 against 0.885 for the best text-only baseline on a 100,000-sample benchmark.

---

<sub>Independent research, done in my own time. Some tooling is AI-assisted; every reported number comes from executed code.</sub>
