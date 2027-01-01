<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/folio/void-still.svg"><img width="100%" src="assets/folio/void.svg" alt="Yogesh Singh · Optimization and machine learning"></picture>

I’m a second-year Computer Science and IT student at Netaji Subhash Engineering College in Kolkata. I study how optimization algorithms behave when computation is limited and measurements are noisy.

> **Contact me** · [Compose in Gmail ↗](https://mail.google.com/mail/?view=cm&fs=1&to=yogeshjhd%40gmail.com)  
> [yogeshjhd@gmail.com](mailto:yogeshjhd@gmail.com)

[Repositories](https://github.com/Stfuyogesh?tab=repositories) · [Research](#research) · [Toolkit](#technical-toolkit)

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

**Languages**  
<kbd><img src="assets/marks/python.svg" width="19" height="19" alt="">&nbsp;Python </kbd> <kbd><img src="assets/marks/cpp.svg" width="19" height="19" alt="">&nbsp;C++ </kbd> <kbd><img src="assets/marks/javascript.svg" width="19" height="19" alt="">&nbsp;JavaScript </kbd> <kbd><img src="assets/marks/typescript.svg" width="19" height="19" alt="">&nbsp;TypeScript </kbd> <kbd><img src="assets/marks/sql.svg" width="19" height="19" alt="">&nbsp;SQL </kbd> <kbd><img src="assets/marks/bash.svg" width="19" height="19" alt="">&nbsp;Bash </kbd>

**Machine learning**  
<kbd><img src="assets/marks/pytorch.svg" width="19" height="19" alt="">&nbsp;PyTorch </kbd> <kbd><img src="assets/marks/cuda.svg" width="19" height="19" alt="">&nbsp;CUDA&nbsp;via&nbsp;PyTorch </kbd> <kbd><img src="assets/marks/huggingface.svg" width="19" height="19" alt="">&nbsp;Hugging&nbsp;Face&nbsp;Transformers </kbd> <kbd><img src="assets/marks/ollama.svg" width="19" height="19" alt="">&nbsp;Ollama </kbd>

**Data analysis**  
<kbd><img src="assets/marks/numpy.svg" width="19" height="19" alt="">&nbsp;NumPy </kbd> <kbd><img src="assets/marks/pandas.svg" width="19" height="19" alt="">&nbsp;Pandas </kbd> <kbd><img src="assets/marks/matplotlib.svg" width="19" height="19" alt="">&nbsp;Matplotlib </kbd>

**Web development**  
<kbd><img src="assets/marks/nodejs.svg" width="19" height="19" alt="">&nbsp;Node.js </kbd> <kbd><img src="assets/marks/express.svg" width="19" height="19" alt="">&nbsp;Express </kbd> <kbd><img src="assets/marks/flask.svg" width="19" height="19" alt="">&nbsp;Flask </kbd> <kbd><img src="assets/marks/react.svg" width="19" height="19" alt="">&nbsp;React </kbd> <kbd><img src="assets/marks/html5.svg" width="19" height="19" alt="">&nbsp;HTML </kbd> <kbd><img src="assets/marks/css3.svg" width="19" height="19" alt="">&nbsp;CSS </kbd>

**Storage**  
<kbd><img src="assets/marks/firebase.svg" width="19" height="19" alt="">&nbsp;Firestore </kbd> <kbd><img src="assets/marks/storage.svg" width="19" height="19" alt="">&nbsp;Browser&nbsp;local&nbsp;storage </kbd>

**Development**  
<kbd><img src="assets/marks/linux.svg" width="19" height="19" alt="">&nbsp;Linux </kbd> <kbd><img src="assets/marks/git.svg" width="19" height="19" alt="">&nbsp;Git </kbd> <kbd><img src="assets/marks/docker.svg" width="19" height="19" alt="">&nbsp;Docker </kbd> <kbd><img src="assets/marks/githubactions.svg" width="19" height="19" alt="">&nbsp;GitHub&nbsp;Actions </kbd> <kbd><img src="assets/marks/chrome.svg" width="19" height="19" alt="">&nbsp;Chrome&nbsp;extensions </kbd>

**Databases I’m exploring**  
<kbd><img src="assets/marks/sqlite.svg" width="19" height="19" alt="">&nbsp;SQLite </kbd> <kbd><img src="assets/marks/postgresql.svg" width="19" height="19" alt="">&nbsp;PostgreSQL </kbd> <kbd><img src="assets/marks/mysql.svg" width="19" height="19" alt="">&nbsp;MySQL </kbd> <kbd><img src="assets/marks/mongodb.svg" width="19" height="19" alt="">&nbsp;MongoDB </kbd>

---

<!-- daily -->
> *“A galaxy is a lot of small decisions about where to fall.”*
<!-- /daily -->
