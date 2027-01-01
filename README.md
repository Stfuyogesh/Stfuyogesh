![Yogesh Singh](assets/folio/header.svg)

I’m a second-year Computer Science and IT student at Netaji Subhash Engineering College in Kolkata. I study how optimization algorithms behave when computation is limited and measurements are noisy.

[Email](mailto:yogeshjhd@gmail.com) · [Repositories](https://github.com/Stfuyogesh?tab=repositories) · [Research](#research) · [Toolkit](#technical-toolkit)

## Selected work

<p>
<a href="https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/folio/collision.jpg"><img src="assets/folio/collision.webp" width="49%" alt="Two simulated galaxies making their first pass. Open the simulation."></picture></a>
<a href="https://github.com/Stfuyogesh/Tiny-Shakshphere-Gpt/blob/main/model.py"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/folio/mask-still.svg"><img src="assets/folio/mask.svg" width="49%" alt="How a causal mask restricts attention to the current prefix. Open the implementation."></picture></a>
</p>

**Galaxy Collision**　·　JavaScript  
I simulated 4,000 stars using Barnes–Hut. Switch to brute force in the browser to see how grouping distant stars changes the frame rate.

[Open simulation ↗](https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/)　·　[Video · 6s](https://github.com/Stfuyogesh/Stfuyogesh/raw/refs/heads/main/assets/folio/collision.mp4)　·　[Source](https://github.com/Stfuyogesh/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation)

**Tiny Shakespeare GPT**　·　PyTorch  
I built a character-level transformer from scratch. The animation illustrates causal attention. To predict the next character, the model can only see the current character and the ones before it.

[Attention video · 8s](https://github.com/Stfuyogesh/Stfuyogesh/raw/refs/heads/main/assets/folio/attention.mp4)　·　[Model](https://github.com/Stfuyogesh/Tiny-Shakshphere-Gpt/blob/main/model.py)　·　[Tests](https://github.com/Stfuyogesh/Tiny-Shakshphere-Gpt/blob/main/test_model.py)

## Research

**How reliably can an optimizer find a good solution within a fixed budget?**

I compare swarm algorithms on 23 benchmark functions. Each method gets 15,000 evaluations per run. I repeat the comparisons across 30 random seeds to see how sensitive each method is to its starting conditions.

**Weighted MaxCut**　·　Quantum simulation

![The optimizer proposes four angles, an eight-qubit circuit runs for 256 shots, and the mean cut weight becomes the score.](assets/folio/evaluation.svg)

The goal is to split a graph into two groups so the edges between them carry as much weight as possible. Even with the same four angles, the estimated score varies. I’m studying how optimizers handle that uncertainty.

## Other projects

**[AeroSentinel](https://github.com/Stfuyogesh/Aerosentinel)**  
A prototype that uses space weather data to estimate the risk of GPS interference before drone flights in India.

**[Let Jesus Decide](https://github.com/Stfuyogesh/LETJESUSDECIDE)**  
A Flask app for timed speaking practice. Users research a topic, submit a recording or a written pitch, and receive feedback on clarity and accuracy.

## Technical toolkit

<img src="assets/folio/languages.svg" width="17" height="17" alt=""> **Languages**  
Python, C++, JavaScript, TypeScript, SQL, Bash

<img src="assets/folio/compute.svg" width="17" height="17" alt=""> **Machine learning**  
PyTorch with CUDA, Hugging Face Transformers, Ollama

<img src="assets/folio/data.svg" width="17" height="17" alt=""> **Data analysis**  
NumPy, Pandas, Matplotlib

<img src="assets/folio/web.svg" width="17" height="17" alt=""> **Web development**  
Node.js, Express, Flask, React, HTML, CSS

<img src="assets/folio/storage.svg" width="17" height="17" alt=""> **Storage**  
Cloud Firestore, browser local storage

<img src="assets/folio/dev.svg" width="17" height="17" alt=""> **Development**  
Linux, Git, Docker, GitHub Actions, Chrome extensions

**Databases I’m exploring** · SQLite, PostgreSQL, MySQL and MongoDB

---

<!-- daily -->
> *“A galaxy is a lot of small decisions about where to fall.”*
<!-- /daily -->
