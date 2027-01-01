[![Yogesh Singh · CS & IT student in Kolkata · Open Galaxy Collision](assets/horizon-cover.svg)](https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/)

I'm a CS & IT student in Kolkata. I build simulations and test optimization algorithms. My current question is simple. **If every algorithm gets the same number of guesses, which one gets closest?**

### Arcade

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

### Behind the code

**[Galaxy Collision ↗](https://stfuyogesh.github.io/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/)**　[JavaScript](https://github.com/Stfuyogesh/Galaxy-Collision-An-Interactive-3D-Barnes-Hut-Simulation/blob/main/script.js)  
How do you simulate 4,000 stars in a browser? Switch between Barnes–Hut and **Brute force** and watch the frame rate.

**[Tiny Shakespeare GPT](https://github.com/Stfuyogesh/Tiny-Shakshphere-Gpt/blob/main/model.py)**　`PyTorch`  
I built the attention heads from scratch to see how a model learns Shakespeare one character at a time.

**[AeroSentinel](https://github.com/Stfuyogesh/Aerosentinel)**　`GPS`  
A prototype that uses space weather data to flag potential GPS problems before a drone flight.

[Email me](mailto:yogeshjhd@gmail.com)　 ·　 [Suggest an experiment](https://github.com/Stfuyogesh/Stfuyogesh/issues/new?title=Experiment%20idea)　 ·　 [I'm bored](https://github.com/Stfuyogesh/LETJESUSDECIDE)

---

**Daily transmission**

<!-- daily -->
> *“A galaxy is a lot of small decisions about where to fall.”*
<!-- /daily -->
