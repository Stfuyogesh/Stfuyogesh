<a href="https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/orbital-still.svg"><img width="100%" src="assets/orbital-weave.svg" alt="Yogesh Singh · Launch Galaxy Collision"></picture></a>

<p align="center">
<a href="#projects"><img src="assets/ui/projects.svg" height="34" alt="Projects"></a>
<a href="#research"><img src="assets/ui/research.svg" height="34" alt="Research"></a>
<a href="#arcade"><img src="assets/ui/arcade.svg" height="34" alt="Arcade"></a>
<a href="#toolkit"><img src="assets/ui/tools.svg" height="34" alt="Toolkit"></a>
<a href="#contact"><img src="assets/ui/contact.svg" height="34" alt="Contact"></a>
</p>

![Yogesh Singh · CS and IT at NSEC, Kolkata · Swarm intelligence, chess, Formula 1 and cards](assets/ui/player.svg)

I'm a second-year student at Netaji Subhash Engineering College. I like building things I can take apart. So far that includes a galaxy, a tiny language model, and most of my weekend plans.

## Projects

### Galaxy Collision

**How much gravity can a browser handle?** I used Barnes–Hut to group distant stars together. Load 4,000 stars, turn on **Show tree boxes**, then switch to **Brute force** and watch the frame rate.

<a href="https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/"><img src="assets/ui/launch.svg" height="34" alt="Launch 3D"></a>
<a href="https://github.com/Stfuyogesh/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/blob/main/script.js"><img src="assets/ui/source.svg" height="34" alt="Source"></a>

### Tiny Shakespeare GPT

I wrote the attention heads and transformer blocks in PyTorch to understand how a model predicts the next character in a play. Start with `class Head` to see how each character decides which earlier ones matter.

<a href="https://github.com/Stfuyogesh/Tiny-Shakshphere-Gpt/blob/main/model.py"><img src="assets/ui/model.svg" height="34" alt="Read model.py"></a>

### AeroSentinel

Drone pilots check wind and rain before takeoff. What about solar activity? This prototype turns space weather data into a GPS risk estimate for drone flights in India.

<a href="https://github.com/Stfuyogesh/Aerosentinel"><img src="assets/ui/gps.svg" height="34" alt="Explore GPS"></a>

### Let Jesus Decide

I built a website to tell me what to do when I'm bored. Apparently the first answer was “build a website.”

<a href="https://github.com/Stfuyogesh/LETJESUSDECIDE"><img src="assets/ui/dice.svg" height="34" alt="Surprise me"></a>

## Research

**If every optimizer gets the same number of guesses, which one finds the best answer?**

I'm comparing swarm algorithms with my professor. A lucky run can make a weak algorithm look brilliant, so I repeat each experiment with different random seeds.

| Experiment | What I measure |
| --- | --- |
| 23 benchmark functions | How close each method gets in 15,000 evaluations |
| 30 runs per method and function | How much the result changes with the starting conditions |
| 8-qubit MaxCut simulation | How well an optimizer tunes four circuit angles with noisy measurements |

<details>
<summary><b>Why does the quantum experiment need 256 shots?</b></summary>

One measurement gives me one possible split of the graph. I sample the circuit 256 times to estimate the average score for a set of angles. Even if the angles stay the same, the estimate can change.

The interesting part is figuring out whether a new set of angles actually improved the score or just got lucky. The third arcade round lets you try the graph problem by hand.

</details>

## Toolkit

**Languages**  
I use Python for research and JavaScript for browser simulations like [Galaxy Collision](https://github.com/Stfuyogesh/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation).

<img src="assets/ui/python.svg" width="86" alt="Python" title="Python · Benchmark optimization algorithms"> <img src="assets/ui/cpp.svg" width="86" alt="C++" title="C++ · Implement algorithms and data structures"> <img src="assets/ui/javascript.svg" width="86" alt="JavaScript" title="JavaScript · Animate browser simulations"> <img src="assets/ui/typescript.svg" width="86" alt="TypeScript" title="TypeScript · Type checking for JavaScript projects"> <img src="assets/ui/sql.svg" width="86" alt="SQL" title="SQL · Query and aggregate data"> <img src="assets/ui/bash.svg" width="86" alt="Bash" title="Bash · Run experiments from the shell">

**Web and APIs**  
[Let Jesus Decide](https://github.com/Stfuyogesh/LETJESUSDECIDE) uses Flask for topic selection and speech feedback. [Bridge](https://github.com/Stfuyogesh/messy-to-action/blob/main/api/gemini.js) calls Gemini through a Node.js endpoint.

<img src="assets/ui/html5.svg" width="86" alt="HTML5" title="HTML5 · Structure interactive pages"> <img src="assets/ui/css3.svg" width="86" alt="CSS3" title="CSS3 · Responsive layouts and animation"> <img src="assets/ui/react.svg" width="86" alt="React" title="React · Build reusable UI components"> <img src="assets/ui/nodejs.svg" width="86" alt="Node.js" title="Node.js · Run JavaScript on the server"> <img src="assets/ui/express.svg" width="86" alt="Express" title="Express · Route HTTP requests"> <img src="assets/ui/flask.svg" width="86" alt="Flask" title="Flask · Serve topics and pitch evaluations">

**AI and GPU computing**  
I wrote the attention layers in [Tiny GPT](https://github.com/Stfuyogesh/Tiny-Shakshphere-Gpt/blob/main/model.py) by hand. The training script uses CUDA through PyTorch when a compatible GPU is available. In [UNDERTONE](https://github.com/Stfuyogesh/UNDERTONE/blob/main/step1_extract_confidence.py), I use Transformers to inspect model confidence.

<img src="assets/ui/pytorch.svg" width="86" alt="PyTorch" title="PyTorch · Build transformer models"> <img src="assets/ui/cuda.svg" width="86" alt="CUDA" title="CUDA · GPU acceleration through PyTorch"> <img src="assets/ui/huggingface.svg" width="86" alt="Hugging Face" title="Hugging Face · Load models and tokenizers with Transformers"> <img src="assets/ui/ollama.svg" width="86" alt="Ollama" title="Ollama · Run local language models">

**Data and visualization**  
I use NumPy for numerical experiments, Pandas to compare runs, and Matplotlib to plot how quickly optimizers converge.

<img src="assets/ui/numpy.svg" width="86" alt="NumPy" title="NumPy · Compute with arrays"> <img src="assets/ui/pandas.svg" width="86" alt="Pandas" title="Pandas · Compare benchmark runs"> <img src="assets/ui/matplotlib.svg" width="86" alt="Matplotlib" title="Matplotlib · Plot convergence curves">

**Databases and storage**  
[CIvIC-SENSE](https://github.com/Stfuyogesh/CIvIC-SENSE/blob/main/app.js) uses Firestore for live updates and browser storage for local data.

<img src="assets/ui/firebase.svg" width="86" alt="Firestore" title="Firestore · Store submissions and listen for updates">

**On my learning list** · SQLite for local apps, PostgreSQL and MySQL for relational data, and MongoDB for documents.

<img src="assets/ui/sqlite.svg" width="86" alt="SQLite" title="SQLite · Learning target · Embedded SQL databases"> <img src="assets/ui/postgresql.svg" width="86" alt="PostgreSQL" title="PostgreSQL · Learning target · Relational queries and indexes"> <img src="assets/ui/mysql.svg" width="86" alt="MySQL" title="MySQL · Learning target · Relational schemas and joins"> <img src="assets/ui/mongodb.svg" width="86" alt="MongoDB" title="MongoDB · Learning target · Document databases">

**Development and automation**  
GitHub Actions rotates this profile’s daily quote. [UNMASK](https://github.com/Stfuyogesh/UNMASK) is a Chrome extension built with Manifest V3.

<img src="assets/ui/linux.svg" width="86" alt="Linux" title="Linux · Run development environments"> <img src="assets/ui/git.svg" width="86" alt="Git" title="Git · Track code and experiments"> <img src="assets/ui/docker.svg" width="86" alt="Docker" title="Docker · Package reproducible environments"> <img src="assets/ui/githubactions.svg" width="86" alt="Actions" title="Actions · GitHub Actions · Schedule the daily profile quote"> <img src="assets/ui/chrome.svg" width="86" alt="Chrome" title="Chrome · Develop browser extensions with Manifest V3">

## Arcade

Open a cover to play. One point per correct first guess.

<details>
<summary><img src="assets/orbit-cover.svg" width="92%" alt="Play Orbit Shuffle"></summary>

Follow the star with the **orange ring**. It starts over B. Once the ring disappears, keep your eye on that star until all three stop. Where did it land? The round restarts every 14 seconds.

![Three stars trade places above landing pads A, B and C](assets/orbit-shuffle.svg)

<details><summary>Play without motion</summary>

Start at B. Swap the stars on these pairs of pads in order, reading left to right.

`AB → BC → AB → BC → AB → BC → AC → AB`

</details>

<details><summary><b>A</b>　Left pad</summary>

**+1.** You caught it. Your star took the route B → A → A → B → C → C → B → B → A.

</details>
<details><summary><b>B</b>　Middle pad</summary>

That's where it started. Watch the last swap again.

</details>
<details><summary><b>C</b>　Right pad</summary>

Close. Your star leaves C on the sixth swap.

</details>

</details>

<details>
<summary><img src="assets/phase-cover.svg" width="92%" alt="Play Beat the Qubit"></summary>

One qubit starts in **|0⟩**. It passes through three gates, then you measure it. What happens?

![A qubit passing through Hadamard, Z and Hadamard gates](assets/qubit.svg)

<details><summary>Hint · What do H and Z do?</summary>

H turns |0⟩ into a superposition with two equal amplitudes. Z flips the sign of the |1⟩ amplitude. The last H combines the amplitudes again. Think about which parts cancel.

</details>

<details><summary><b>Always 0</b></summary>

Two H gates alone would take you back to 0. The Z in the middle changes the relative phase.

</details>
<details><summary><b>Always 1</b></summary>

**+1.** H takes |0⟩ to |+⟩, Z takes |+⟩ to |−⟩, and H takes |−⟩ to |1⟩. Together the three gates act like a bit flip.

</details>
<details><summary><b>50 / 50</b></summary>

You'd get those odds if you measured immediately after Z. The final H makes the amplitudes for 0 cancel out.

</details>

</details>

<details>
<summary><img src="assets/maxcut-cover.svg" width="92%" alt="Play Split the Galaxy"></summary>

Four planets share five routes. Split the planets into two teams. You score the weight of every route that crosses between teams. **Can you get 14 points?**

| Route | A–B | B–C | C–D | D–A | A–C |
|:---|:---:|:---:|:---:|:---:|:---:|
| Weight | 4 | 2 | 5 | 1 | 5 |

<details><summary><b>A + C</b> versus <b>B + D</b></summary>

12 points. You cut all four outside routes, but the A–C route stays inside one team.

</details>
<details><summary><b>A + B</b> versus <b>C + D</b></summary>

8 points. You left A–B and C–D on the table. Those two routes alone are worth 9.

</details>
<details><summary><b>A + D</b> versus <b>B + C</b></summary>

**+1.** A–B, C–D and A–C give you 4 + 5 + 5 = **14**. That's the best possible split. You just solved a small weighted MaxCut problem, the kind I use to test quantum optimization.

</details>

</details>

<details>
<summary>Check your rank</summary>

**0** · Space debris　 **1** · Cadet　 **2** · Pilot　 **3** · Mission commander

</details>

<p align="center">
<a href="#chess"><img src="assets/ui/chess.svg" height="34" alt="Chess"></a>
<a href="#formula-1"><img src="assets/ui/race.svg" height="34" alt="Formula 1"></a>
</p>

### Chess

**White to move. Find mate in one.**

<p align="center"><img src="assets/chess.svg" width="344" alt="White queen on h5 and bishop on c4 face Black's king on e8 after 1 e4 e5 2 Bc4 Nc6 3 Qh5 Nf6"></p>

<details>
<summary>Reveal the winning move</summary>

**Qxf7#**. The bishop on c4 protects the queen on f7. The black king can't capture her, block the check, or escape. That's Scholar's Mate.

</details>

### Formula 1

![Formula Yogesh · Ten laps left, eighteen seconds ahead](assets/ui/pit.svg)

You're leading by **18 seconds** with 10 laps left. A pit stop costs 21 seconds. Fresh tyres will let you gain half a second per lap on the driver behind. They stay out. Assume you can pass without losing time.

<details>
<summary><b>Box now</b></summary>

You rejoin 3 seconds behind, catch up in 6 laps and finish **2 seconds ahead**. That's a win, provided traffic doesn't eat your margin.

</details>
<details>
<summary><b>Stay out</b></summary>

You keep track position. We don't know how quickly your old tyres will fade, so this can also win. If you lose less than 1.8 seconds per lap on average, you stay ahead.

</details>

### Pick a card

Choose one before opening the others.

<table align="center"><tr>
<td align="center" width="33%"><details><summary><img src="assets/card_back.svg" width="82" alt="Pick card 1"></summary><br><b>Ace of spades</b><br><a href="https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/">Watch two galaxies collide</a></details></td>
<td align="center" width="33%"><details><summary><img src="assets/card_back.svg" width="82" alt="Pick card 2"></summary><br><b>Queen of hearts</b><br><a href="https://github.com/Stfuyogesh/Tiny-Shakshphere-Gpt/blob/main/model.py">Read the mind of a tiny GPT</a></details></td>
<td align="center" width="33%"><details><summary><img src="assets/card_back.svg" width="82" alt="Pick card 3"></summary><br><b>Joker</b><br><a href="https://github.com/Stfuyogesh/LETJESUSDECIDE">Leave it to chance</a></details></td>
</tr></table>

## Contact

I'm up for hackathons, research collaborations and small experiments. If you have an idea, tell me what we could build in a weekend.

<p align="center">
<a href="mailto:yogeshjhd@gmail.com"><img src="assets/ui/mail.svg" height="34" alt="Email me"></a>
<a href="https://github.com/Stfuyogesh/Stfuyogesh/issues/new?title=Guestbook%20%E2%80%94%20Hello"><img src="assets/ui/guest.svg" height="34" alt="Guestbook"></a>
<a href="https://github.com/Stfuyogesh/Stfuyogesh/issues/new?title=Experiment%20idea"><img src="assets/ui/idea.svg" height="34" alt="Pitch an idea"></a>
</p>

*Guestbook entries and project ideas open as public GitHub issues. Use email for anything private.*

---

**Daily transmission**

<!-- daily -->
> *“A galaxy is a lot of small decisions about where to fall.”*
<!-- /daily -->
