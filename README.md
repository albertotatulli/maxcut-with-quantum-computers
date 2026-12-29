# MaxCut with quantum computers

<p align="center">
  <img src="figures/cover.png" alt="Two graphs and their maximum cuts" width="100%">
</p>

How can a quantum computer help us solve a combinatorial problem? A natural idea is to encode the solution in the ground state of a Hamiltonian, and then let physics find that ground state for us. This project develops this idea on a single problem, **MaxCut**, from the theory to the simulation of a real device.

## The problem

Take a graph and split its nodes into two groups: MaxCut asks for the split that cuts as many edges as possible. The statement is simple, but the problem is NP-hard. However, if each node is associated with a qubit, the maximum cuts of a graph with edges $E$ are the ground states of the antiferromagnetic Ising Hamiltonian

```math
H_P = \frac{1}{2} \sum_{(i,j)\in E} ( \sigma_{i}^{z} \, \sigma_{j}^{z} - I )
```

How do we reach them? The **adiabatic theorem** suggests a way: we prepare the ground state of a simpler Hamiltonian, and slowly turn that Hamiltonian into $H_P$. If the evolution is slow enough, the system stays close to the instantaneous ground state of the total, time-dependent Hamiltonian and at the end we measure a maximum cut with high probability. This is the idea behind **quantum annealing**, and all the approaches below are built on it or inspired by it.

We test them on two small graphs, with 5 and 8 nodes, so that every result can be compared with the exact solution.

## Three approaches

| | How it works | Designed for |
|---|---|---|
| **QAOA** | A short circuit whose angles are optimized classically | Gate-based computers |
| **Digitized annealing** | The same circuit, but with the angles fixed by an annealing schedule | Gate-based computers |
| **Annealing on neutral atoms** | A continuous evolution, with the graph encoded in the positions of the atoms | Neutral-atom computers |

Everything is simulated on a classical computer: the circuits with [PennyLane](https://pennylane.ai/), the atoms with [Pulser](https://docs.pasqal.com/pulser/), which includes the main features of the device and of its noise.

## Main results

- **QAOA.** With only 3 layers, about 84% of the samples are maximum cuts on the 5-node graph, and about 55% on the 8-node graph (a random guess would succeed 12.5% and 0.8% of the time, respectively).

- **Digitized annealing.** For long annealing times $T$ the error follows the law predicted by Morita and Nishimori (2008), $P_{\rm err}\propto T^{-2m}$, where $m$ grows with the smoothness of the function dictating the annealing schedule. For short times the order is reversed, and the simple linear schedule is the best.

<br>

  <p align="center">
    <img src="figures/error_scaling.png" alt="Error probability of digitized annealing as a function of the annealing time, for four schedules" width="80%">
    <br>
    <br>
    <em>Error probability for four given schedules, from the linear one (f<sub>1</sub>) to the smoothest (f<sub>4</sub>). At large T the fitted slopes agree with the theory and reproduce the results of Morita and Nishimori (2008).</em>
  </p>

<br>

- **Neutral atoms.** To encode MaxCut, each atom needs its own detuning. Without noise, longer evolutions always help in the end. With noise there is an optimal annealing time, here around $2\ \mu\text{s}$, at which we find a maximum cut in almost 80% of the samples.

<br>

  <p align="center">
    <img src="figures/optimal_time.png" alt="Success probability on neutral atoms as a function of the annealing time, with and without noise" width="80%">
    <br>
    <br>
    <em>Success probability with and without noise. Beyond the optimal time, the loss of coherence outweighs the benefit of a slower evolution.</em>
  </p>

  <br>

The graphs considered here are small enough to be solved exactly, which makes them a good test bench to see how these algorithms work. How they scale to larger graphs is a different and much harder question, which is beyond the scope of this project and still the subject of ongoing research.

## Contents

| File | Description |
|---|---|
| [`maxcut_with_quantum_computers.ipynb`](maxcut_with_quantum_computers.ipynb) | Theory, code and results, step by step |
| [`maxcut_with_quantum_computers.pdf`](maxcut_with_quantum_computers.pdf) | Slides, with the parts of the theory that the notebook only recaps: the adiabatic theorem, Landau-Zener transitions and the bound on the Trotter error |


## How to run it

Open the notebook in [Google Colab](https://colab.research.google.com/) or in Jupyter and run all the cells in order. The packages are installed by the notebook itself. To install them by hand:

```bash
pip install pennylane matplotlib pulser
```

The whole notebook takes a few minutes. The slowest cell is the one that computes the error for long annealing times, with circuits of up to about $10^4$ layers.

## References

**Quantum annealing**
- S. Morita, H. Nishimori, *Mathematical foundation of quantum annealing*, [J. Math. Phys. 49, 125210 (2008)](https://doi.org/10.1063/1.2995837)
- C. Zener, *Non-adiabatic crossing of energy levels*, [Proc. R. Soc. Lond. A 137, 696 (1932)](https://doi.org/10.1098/rspa.1932.0165)
- D-Wave documentation, [*Annealing Implementation and Controls*](https://docs.dwavequantum.com/en/latest/quantum_research/annealing.html)

**QAOA and digitized annealing**
- E. Farhi, J. Goldstone, S. Gutmann, *A Quantum Approximate Optimization Algorithm*, [arXiv:1411.4028](https://arxiv.org/abs/1411.4028) (2014)
- R. Barends et al., *Digitized adiabatic quantum computing with a superconducting circuit*, Nature 534, 222 (2016), [arXiv:1511.03316](https://arxiv.org/abs/1511.03316)
- L. K. Kovalsky et al., *Self-healing of Trotter error in digital adiabatic state preparation*, Phys. Rev. Lett. 131, 060602 (2023), [arXiv:2209.06242](https://arxiv.org/abs/2209.06242)

**Neutral atoms**
- H. Bernien et al., *Probing many-body dynamics on a 51-atom quantum simulator*, [Nature 551, 579 (2017)](https://doi.org/10.1038/nature24622)
- N. Bauer, K. Yeter-Aydeniz, E. Kokkas, G. Siopsis, *Solving Power Grid Optimization Problems with Rydberg Atoms*, [arXiv:2404.11440](https://arxiv.org/abs/2404.11440) (2024)
- J. Wurtz et al., *Aquila: QuEra's 256-qubit neutral-atom quantum computer*, [arXiv:2306.11727](https://arxiv.org/abs/2306.11727) (2023)
- Pasqal, [*Pulser documentation*](https://docs.pasqal.com/pulser/)
- Amazon Braket Developer Guide, [*Explore Experimental Capabilities*](https://docs.aws.amazon.com/braket/latest/developerguide/braket-access-local-detuning.html) (local detuning on Aquila)
- QuEra glossary, [*Rydberg Atom*](https://www.quera.com/glossary/rydberg-atom)

The QAOA code was initially based on the PennyLane tutorial [*QAOA for MaxCut*](https://pennylane.ai/qml/demos/tutorial_qaoa_maxcut), here modified, generalized to arbitrary graphs and extended to digitized annealing.

## Usage

The notebook, the slides and the drawings of the graphs (made with [TikZ](https://tikz.dev/)) are original work. If you would like to reuse any of them, please ask for permission first by opening an [issue](../../issues).

## Author

Alberto Pio Tatulli, Department of Physics, University of Pavia