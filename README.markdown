# QubitNoiseSim

Simulates the decoherence of a single qubit under amplitude damping by solving the Lindblad master equation with QuTiP, and compares the result with the analytical solution.

![Amplitude damping](amplitude_damping.png)

## What it does

- Starts from the superposition state (|0⟩ + |1⟩)/√2
- Evolves it with H = 0 and the collapse operator √γ σ₋, with γ = 0.1
- Plots the coherence |ρ₀₁| and the expectation values ⟨σx⟩, ⟨σy⟩ and ⟨σz⟩ over time
- Prints the initial and final density matrices and compares the final values with theory

## Analytical solution

|ρ₀₁|(t) = ½ e^(−γt/2)

⟨σx⟩(t) = e^(−γt/2),  ⟨σy⟩(t) = 0,  ⟨σz⟩(t) = e^(−γt) − 1

In QuTiP's convention, `sigmam()` takes `basis(2, 0)` (excited state) to `basis(2, 1)` (ground state), so the qubit relaxes towards ⟨σz⟩ = −1.

## How to run

```bash
git clone https://github.com/Ronanasr/QubitNoiseSim.git
cd QubitNoiseSim
pip install numpy matplotlib qutip jupyterlab
jupyter lab QubitNoiseSim.ipynb
```

## License

MIT License, see [LICENSE](LICENSE).
