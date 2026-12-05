# Mpemba effect in single-chain magnets

Author: Thomas Doherty, with computational and Theory assistance from Claude (Anthropic)

Single-chain magnets (SCMs) are molecular Ising-like chains that relax by single-spin-flip Glauber kinetics
(Coulon et al., [PRB 69, 132408 (2004)](https://arxiv.org/abs/cond-mat/0404620)). The Markovian Mpemba effect is known
in theory for 1D Ising chains, almost always antiferromagnets in a field. This project asks:
- Does a chain with SCM physics show it: a zero-field ferromagnet, a ferromagnet in a field, a ferrimagnet?
- Could an SCM experiment see it?

## Short answer

1. **Zero-field ferromagnet: no Mpemba effect at any temperature.** This holds exactly for the infinite chain and for
   every finite chain tested.
2. **Ferromagnet in a weak field, temperature quench: a weak effect only.** It grows with segment length, but real
   SCMs cannot reach the required hot start thermally.
3. **Ferrimagnet, field switch: a strong effect.** A field step from an overshoot field h₁\* skips the slow
   magnetisation-reversal mode entirely, a speed-up of up to about 5×10⁵.
   - This extends Vindigni & Pini's zero-target-field result to finite temperature and finite target field.
   - New closed forms explain when it works: a first-flip race between the two sublattices.
4. **Experimental condition.** A ferrimagnetic chain in which the majority-moment ion flips at least ~0.1–0.3× as
   fast as the minority ion. The bath must be well below |J|, and the field step about the minority spin-flip field,
   applied faster than the minority flip time.

## Method

- **Exact master equation** for finite chains (rings and open segments, N ≤ 18), with Glauber and Metropolis rates.
  States are lumped onto symmetry orbits, checked against the full 2^N chain to 10⁻¹³.
- **The overlap.** For each case: the slowest relaxation mode a Gibbs start can excite, and the start's overlap a with
  it.
  - A zero of a at a start other than the bath state is a strong Mpemba effect (exponentially faster relaxation).
  - A turning point of a is a weak one.
- **Two families of starts:**
  - temperature: Gibbs at T_h in the bath field;
  - field: Gibbs at T_b in a field h₁, then switched to h₂.
- **Verification.** Every reported zero or turning point was checked two ways: a direct orbit-level scan with an
  absolute error bound, and 50–60-digit inverse iteration (mpmath) on the same chain (N ≤ 8).
- **Units.** E = −J Σ σᵢσᵢ₊₁ − Σ hμᵢσᵢ, σ = ±1, |J| = 1. The anisotropy barrier Δ_A multiplies every rate by
  exp(−Δ_A/T_b), so at a fixed bath it only rescales time.
- **A real compound in these units.** For Coulon's [Mn₂(saltmen)₂Ni(pao)₂(py)₂](ClO₄)₂ (S = 3 Ising units, J = 0.78 K):
  - J_eff = 2JS² ≈ 14 K, so the measured range 1.8–7 K is T_b ≈ 0.13–0.5, and h = 1 is about 3.5 T.
  - Segments between defects hold about 90–110 units, far shorter than the correlation length (≈ 1500 at
    T_b = 0.25). Real chains therefore sit in the finite-segment regime that small exact chains describe.

## Results

### 1. Zero-field ferromagnet: no effect of any kind
In zero field the slowest mode is the magnetisation, which flip-symmetric Gibbs starts cannot excite, so they relax via
an energy mode.
- **Finite chains.** The energy-resolved slow vector changes sign exactly once in all 240 cases tested (rings
  N ≤ 18, open N ≤ 14, both rules, T_b = 0.25–8). By Laguerre's rule of signs this allows no zero anywhere on the
  real β line, negative temperatures included.
- **Infinite chain, exactly.** Glauber's pair-correlation equations give a late-time amplitude
  ∝ g(η_h) − g(η_b), with g(η) = η/(1 − η)² and η = tanh(J/T). Since g′ > 0 on (−1, 1), there is no zero and no
  turning point at any real temperature.

### 2. Ferromagnet in a weak field, temperature quench: weak effect only
- **No strong zero.** No strong zero survives verification: the float hits at h = J were level-degeneracy noise.
- **The weak effect.** For cold baths (T_b ≤ 0.25) and weak fields (h ≲ 0.1–0.3) the slow-mode overlap peaks at a
  hot start T\* ≈ 0.7–2, so an infinitely hot start ends up closer to equilibrium than the T\* start.
- **It grows with segment length.** At T_b = 0.15, h = 0.1 the hot start's head start is 0.2, 0.3, …, 0.9 slow
  relaxation times for N = 6…13, still rising at N = 13.
- **Where it stops.** It fades by h ≈ 0.3 and is absent for h ≥ 2J, consistent with the no-Mpemba theorem of Ohga,
  Hayakawa & Ito ([arXiv:2410.06623](https://arxiv.org/abs/2410.06623)).
- **Not testable thermally in SCMs.** Near T\* the single-flip time is nanoseconds, so any real cooldown keeps the
  fast modes in equilibrium, and the start never reaches the bath as a hot Gibbs state.

### 3. Field switching, ferromagnet: no effect
No zero or turning point for |h₁| ≤ 5 (mpmath at N = 7, 8; float to N = 12).

### 4. Field switching, ferrimagnet: a strong effect at an overshoot field
Two-sublattice chain, J = −1, moments μ_A = 1 and μ_B = ρ. Flipping the B spins maps it exactly to a ferromagnet in a
uniform field plus a staggered field, a family that runs from the ferromagnet in a field (ρ = −1) to the
antiferromagnet in a field (ρ = 1).

For ferrimagnets there is a field h₁\* > h₂ at which the start has zero overlap with the slow reversal mode, so
relaxation runs at the next rate (Glauber, equal sublattice rates):

| ρ | h₂ | T_b | h₁\* (N = 6 / 8 / 12) | slow rate → next rate | speed-up |
|---|---|---|---|---|---|
| 0.5 | 0.1 | 0.25 | 4.16 / 4.09 / 3.97 | 2.8×10⁻⁷ → 0.156 | 5×10⁵ |
| 0.5 | 0.5 | 0.25 | 3.50 / 3.43 / 3.35 | 2.5×10⁻⁶ → 0.089 | 3.5×10⁴ |
| 0.5 | 0.5 | 0.5 | 3.66 / 3.50 / 3.29 | 1.9×10⁻³ → 0.153 | 80 |
| 0.25 | 1.0 | 0.5 | 4.78 / 4.51 / 4.18 | 1.8×10⁻² → 0.23 | 13 |

- **Checks.** Float and mpmath agree to about 3 digits in all 144 small-chain cases, and Metropolis rates shift h₁\*
  by ≤ 0.1.
- **Limits.**
  - As the target field h₂ → 0, h₁\* runs off logarithmically to saturation. That endpoint is Vindigni & Pini's
    exact result ([arXiv:0811.2118](https://arxiv.org/abs/0811.2118)): the saturated start skips the slow mode when
    the field is removed.
  - As T_b → 0, h₁\* → the minority spin-flip field 2|J|/ρ.
- **Open segments.** The zero survives in 89/96 open-segment cases (N = 6–13). Odd and even segments differ by one
  uncompensated site.
- **Next-nearest-neighbour coupling.** The zero survives J₂ = ±0.1, ±0.2 in 25/25 cases (ring N = 12), shifting by
  ≤ 0.6.
- **The switch must be fast.** With linear ramps h₁ → h₂, the zero disappears once the ramp lasts ≳ 3–10
  single-flip times. Beating the slow mode is not enough; the switch has to beat the fast flips within a basin.

### 5. Why it works: a first-flip race (closed forms)
With unequal attempt rates α_A, α_B on the two sublattices and h₂ = 0, Glauber's single-spin equations stay closed, so
the slow mode is linear in the spins. As T → 0 it becomes a magnetisation weighted by inverse attempt rates:

```
l ∝ Σ_A s_A/α_A − Σ_B s_B/α_B,     l(saturated)/l(ferri) = (α_B − α_A)/(α_B + α_A)
```

- **A race.** If a B spin flips first the chain lands in the right basin; if an A spin flips first, in the wrong one.
  Vindigni & Pini's exact zero is the tie α_A = α_B.
- **Checks.** The ratio holds to 4 digits on rings N = 6–12 and open chains, including the finite-temperature
  version.
- **Faster majority.** For α_A > α_B a strong zero appears at a finite h₁\* even at h₂ = 0. It is located by a closed
  condition on the slow left eigenvector and the equilibrium magnetisations, and matches the exact zeros to 0.001 in
  51/51 cases.
- **Rates matter.** The zero needs α_A/α_B ≳ 0.1–0.3; slower majority flips remove it. Finite anisotropy on the
  majority ion (spin-1 with single-step moves) removes it for D ≳ 2–4; anisotropy on the minority ion keeps it.
- **Ramps with unequal rates.** At α_A/α_B = 100 the zero survives ramps of 3/α_B and is gone by 30/α_B. The switch
  only has to beat the minority flip time.

### 6. Two-sublattice chains, temperature quench (control)
The antiferromagnet in a field reproduces the known strong effect (ρ = 1, h = 2.5, T_b = 2: zero at T_h ≈ 3.8, N = 8,
mpmath-checked).

## Experimental condition

A ferrimagnetic chain where:
- the majority-moment ion flips at least ~0.1–0.3× as fast as the minority ion (best: fast majority, slow anisotropic
  minority);
- T_b is well below |J|;
- a field step of about the minority spin-flip field 2|J|/ρ is applied faster than the minority flip time.

The signature would be a missing slow tail in M(t). With τ₀ ≈ 10⁻¹⁰ s, a millisecond-scale switch needs
Δ_A/T_b ≳ 16, with B₁\* ≈ 1.3 T per kelvin of |J| (S_A = 2, g = 2). That points to a weak-exchange (|J| of a few K),
strongly anisotropic ferrimagnetic chain below about 1 K.

Metal–radical chains, with a slow anisotropic metal as the majority and a fast isotropic radical as the minority, are
the wrong way round.

## New vs known

- **Known:**
  - Mpemba in the 1D antiferromagnet in a field (Lu & Raz 2017; Klich et al. 2019);
  - the energy Mpemba effect in a weak-field ferromagnetic ring, and the strong-field no-Mpemba theorem
    ([arXiv:2410.06623](https://arxiv.org/abs/2410.06623));
  - Glauber's solution of the zero-field chain;
  - the core of result 4 at zero target field with equal rates (Vindigni & Pini, 0811.2118).
- **Not found in the literature:**
  - a Mpemba proposal for single-chain magnets;
  - the zero-field statement as a closed form;
  - the growth of the weak effect with segment length;
  - the finite-temperature, finite-target-field overshoot zero;
  - the rate-weighted slow coordinate, the race formula and the closed-form h₁\* at zero target field;
  - the conditions α_A/α_B ≳ 0.1–0.3 and switch faster than 1/α_B.

## Open questions

- Where does the weak effect stop growing with segment length (N ~ correlation length?), and why is T\* ≈ J?
- A closed form for the ferrimagnet at finite target field, where the single-spin equations no longer close. Why does
  the target field tilt the race?
- Which real ferrimagnetic chains have a fast majority ion, a slow minority ion, and a spin-flip field in reach?
