[![Yogesh Singh · CS & IT student in Kolkata · Open Galaxy Collision](assets/spirals.svg)](https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/)

I'm Yogesh, a CS & IT student in Kolkata. I like taking an algorithm apart, building it myself, and seeing where it slows down. Lately I've been comparing how different optimization algorithms perform when they all get the same number of guesses.

**[Fly through two galaxies ↗](https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/)**　 ·　 **[Play three rounds](#arcade)**　 ·　 **[See the code](#projects)**

## Arcade

Three rounds. Give yourself one point for each correct first guess.

## 01　/　Orbit shuffle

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

## 02　/　Beat the qubit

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

## 03　/　Split the galaxy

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

**Your score**　 0/3 · Space debris　 /　 1/3 · Cadet　 /　 2/3 · Pilot　 /　 3/3 · Mission commander

## Projects

### How do you make 4,000 stars run in a browser?

In **Galaxy Collision**, I used Barnes–Hut to approximate the pull of a distant group of stars as a single gravitational force. That saves the browser from calculating every pair of stars individually.

**[Launch the simulation ↗](https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/)** &nbsp; · &nbsp; [Read the JavaScript](https://github.com/Stfuyogesh/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/blob/main/script.js)

> Try turning on **Show tree boxes** to see how the simulation divides up space. Then switch on **Brute force** at the same star count and watch what happens to the frame rate.

### Other experiments

**[Tiny Shakespeare GPT](https://github.com/Stfuyogesh/Tiny-Shakshphere-Gpt/blob/main/model.py)** &nbsp; · &nbsp; Python / PyTorch  
I wrote the attention heads and transformer blocks by hand, then trained the model to predict Shakespeare one character at a time. Start with `class Head` in `model.py`.

**[AeroSentinel](https://github.com/Stfuyogesh/Aerosentinel)** &nbsp; · &nbsp; Space weather / GPS  
A prototype that turns space weather data into a preflight GPS risk estimate for drone crews in India.

---

I also play chess, follow Formula 1, and once built [a website to decide what to do when I'm bored](https://github.com/Stfuyogesh/LETJESUSDECIDE). Apparently the answer was to build a website.

[Email me](mailto:yogeshjhd@gmail.com) &nbsp; · &nbsp; [Suggest an experiment](https://github.com/Stfuyogesh/Stfuyogesh/issues/new?title=Experiment%20idea)

### Daily transmission

<!-- daily -->
> *“A galaxy is a lot of small decisions about where to fall.”*
<!-- /daily -->
