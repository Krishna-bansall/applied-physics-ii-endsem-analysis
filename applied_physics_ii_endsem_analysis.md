# Applied Physics-II Endsem Question Analysis

Source: visible questions from the July 2023, June 2024, and May-June 2025 BS-106 Applied Physics-II endsem papers, matched against the supplied syllabus.

Marks are approximate where the scanned paper only shows a combined total.

## 1. Exam Pattern Observed

- Q1 is compulsory and samples all units through short conceptual/numerical questions.
- After Q1, the paper is unit-wise:
  - Unit I: Q2-Q3
  - Unit II: Q4-Q5
  - Unit III: Q6-Q7
  - Unit IV: Q8-Q9
- The instruction is usually: attempt Q1 plus one question from each unit.
- Each unit therefore matters. You cannot fully skip a unit, but you can prioritize within each unit.
- The exam repeatedly mixes:
  - derivations/proofs,
  - short conceptual comparisons,
  - formula-based numericals,
  - diagrams/band diagrams/planes,
  - short notes.

## 2. High-Level Frequency Table

| Rank | Topic Cluster | Unit | Approx. Appearances | Approx. Marks | Priority |
|---:|---|---:|---:|---:|---|
| 1 | Miller indices, lattice planes, interplanar spacing, Bragg/X-ray diffraction | III | 12+ | 35-45 | Very high |
| 2 | Semiconductors, band diagrams, Fermi level, PN junction, Zener, tunnel diode, LED | IV | 12+ | 35-45 | Very high |
| 3 | Wave function, normalization, probability, expectation values, eigenvalues | I | 10+ | 30-40 | Very high |
| 4 | Particle in a box and Schrödinger equation | I | 7+ | 25-35 | Very high |
| 5 | Quantum statistics: MB, BE, FD, bosons/fermions, photon/electron statistics | II | 8+ | 25-30 | Very high |
| 6 | Black body radiation, Planck law, Wien law, Stefan law | II | 7+ | 20-30 | Very high |
| 7 | Fermi energy, Fermi temperature, free electron theory | II/IV | 6+ | 18-25 | High |
| 8 | Defects: Frenkel and Schottky | III | 4+ | 15-20 | High |
| 9 | de Broglie waves, Davisson-Germer, phase/group velocity | I | 6+ | 18-25 | High |
| 10 | Tunneling/potential barrier | I | 3 | 12-15 | High |
| 11 | Kronig-Penney, Bloch functions, allowed/forbidden bands, E-k diagram | IV | 4 | 18-22 | High |
| 12 | Heisenberg uncertainty principle | I | 2-3 | 9-12 | Medium-high |
| 13 | Crystal structures, BCC/FCC packing, diamond lattice, unit cell basics | III | 5+ | 18-25 | Medium-high |
| 14 | Ideal gas molecular speeds/average energy using MB statistics | II | 4 | 10-15 | Medium |
| 15 | Brillouin zones, effective mass, dying stars | II/IV | 1-2 each | 2-5 each | Low-medium |
| 16 | SEM, quantum harmonic oscillator, finite well as a separate topic, electronic specific heat, photodiode | I/II/IV | 0-1 | Low/absent | Low but do not fully ignore |

## 3. Topic Matching By Unit

## Unit I: Quantum Mechanics

### Repeated Questions Seen

| Topic | 2023 | 2024 | 2025 | Interpretation |
|---|---|---|---|---|
| Wave-particle duality / de Broglie waves | Phase and group velocity; group velocity equals particle velocity | Dual nature and experimental support | Matter waves, Davisson-Germer, electron/proton de Broglie ratios | Very repeatable conceptual + numerical area |
| Heisenberg uncertainty principle | Indirectly through zero energy/box idea | Wave nature gives rise to uncertainty | Statement, experimental proof, electron cannot exist inside nucleus | Must know proof/application |
| Schrödinger equation | Particle in box, zero energy, eigenvalue of operator | Set up Schrödinger equation; properties of wave function | 1D box expectation values | Very high yield |
| Wave function interpretation | Psi vs abs(Psi)^2, physical significance, normalization | Probability in interval for Psi=x | Physical interpretation, orthonormality | Appears every year |
| Particle in a box | Energy varies as n^2; zero energy impossible | Energy level separation; momentum expectation | Position and momentum expectation | One of the most important Unit I topics |
| Tunneling | Not seen in 2023 | Barrier transmission probability | Tunnel effect and approximate transmission probability | Learn derivation and formula |

### Core Unit I Formulas To Practise

```text
de Broglie wavelength:
lambda = h / p

For electron accelerated through potential V:
lambda = h / sqrt(2 m e V)

Uncertainty principle:
Delta x Delta p >= hbar / 2
Delta E Delta t >= hbar / 2

1D time-independent Schrodinger equation:
-(hbar^2 / 2m) d^2 psi/dx^2 + V psi = E psi

Infinite well, width L:
psi_n = sqrt(2/L) sin(n pi x / L)
E_n = n^2 h^2 / (8 m L^2)
<x> = L/2
<p> = 0

Tunneling through rectangular barrier:
T approx exp(-2 kappa L)
kappa = sqrt(2m(V0 - E)) / hbar

Probability:
P(a,b) = integral_a^b |psi|^2 dx

Normalization:
integral |psi|^2 dx = 1

Expectation value:
<A> = integral psi* A_hat psi dx
```

### Pedagogical Priority

Learn Unit I as one connected model:

1. Matter has wave nature, so wavelength and uncertainty appear.
2. The wave function is the state description.
3. The Schrödinger equation gives allowed states and energies.
4. Boundary conditions create quantization, especially in the particle-in-a-box problem.
5. Finite barriers introduce tunneling.

If you understand this chain, many questions become variations of the same idea.

### What To Practise More

- Normalize simple wave functions: `psi = A cos^2 x`, `psi = x`, piecewise wave functions.
- Compute probabilities over intervals.
- Derive and use particle-in-box energy levels.
- Find expectation values of `x` and `p`.
- Explain why `E = 0` is impossible in a box.
- Derive tunneling probability for `E < V0`.
- Explain Davisson-Germer experiment with a diagram.
- Compare phase velocity and group velocity.

## Unit II: Quantum Statistics

### Repeated Questions Seen

| Topic | 2023 | 2024 | 2025 | Interpretation |
|---|---|---|---|---|
| Classical vs quantum statistics | Bosons/Fermions; relative populations | Quantum vs classical statistics; photon/electron statistics | MB, BE, FD comparison | Very high yield |
| Maxwell-Boltzmann applications | Average thermal energy of electron gas; population ratio | Not major | Average energy of ideal gas; rms speed relation | Numericals likely |
| Black body radiation | Planck law, Wien law, Stefan law, solar maximum wavelength | Number of photons in radiation | Black body spectrum features; Dying stars note | Very high yield |
| Fermi-Dirac / Fermi energy | Intrinsic semiconductor Fermi level, indirectly | Fermi energy derivation, Fermi temperature, dying stars | FD distribution, Fermi level | Very high yield |
| Dying stars | Noted | Asked | Asked | Short-note level |

### Core Unit II Formulas To Practise

```text
Maxwell-Boltzmann distribution:
n_i = g_i exp(-(epsilon_i - mu)/kT)

Bose-Einstein distribution:
n_i = g_i / (exp((epsilon_i - mu)/kT) - 1)

Fermi-Dirac distribution:
n_i = g_i / (exp((epsilon_i - mu)/kT) + 1)

Average translational kinetic energy:
<E> = (3/2) kT

RMS speed:
v_rms = sqrt(3kT/m)

Average speed:
v_avg = sqrt(8kT/(pi m))

Most probable speed:
v_mp = sqrt(2kT/m)

Planck radiation law:
u(lambda,T) = (8 pi h c / lambda^5) / (exp(hc/lambda kT) - 1)

Wien displacement law:
lambda_max T = b

Stefan-Boltzmann law:
E = sigma T^4

Fermi energy at T = 0:
E_F = (h^2 / 8m) (3N / pi V)^(2/3)

Fermi temperature:
T_F = E_F / k
```

### Pedagogical Priority

Do not memorize MB, BE, FD as three isolated formulas. Learn the reason for each:

- MB: distinguishable classical particles, no restriction on occupancy.
- BE: indistinguishable bosons, multiple particles can occupy the same state.
- FD: indistinguishable fermions, Pauli exclusion, maximum one particle per quantum state.

Then connect applications:

- photons use BE statistics,
- electrons use FD statistics,
- ordinary gas molecules usually use MB statistics,
- black body radiation needs BE/Planck law,
- metals need FD/Fermi energy.

### What To Practise More

- Derive Planck law from BE statistics at exam-outline level.
- Derive Wien law as a limit/special result of Planck law.
- Numericals on `lambda_max T = b`.
- Numericals on average thermal energy at 300 K.
- Fermi energy and Fermi temperature calculations.
- Conceptual explanation of dying stars using degeneracy pressure.

## Unit III: Crystal Structure

### Repeated Questions Seen

| Topic | 2023 | 2024 | 2025 | Interpretation |
|---|---|---|---|---|
| Miller indices / planes | Definitions, plane intercepts, spacing | Plane equation from intercepts, spacing | Draw planes, interplanar spacing, lattice parameter | Most repeated Unit III area |
| Bragg's law / X-ray diffraction | Why X-rays, Bragg law, reflection numericals | Accuracy at large angle, diffraction numericals | Bragg derivation, Laue method, lattice parameter | Very high yield |
| Unit cell / space lattice / coordination number | Definitions | Crystal systems and lattice parameters | BCC/FCC packing, diamond lattice | Important |
| Defects | Point, Frenkel, Schottky notes | Frenkel defect equilibrium formula | Schottky vs Frenkel | High yield |
| Crystal structure analysis | X-rays and diffraction | Bragg accuracy | Laue method | Learn conceptually |

### Core Unit III Formulas To Practise

```text
Miller indices:
1. Find intercepts in units of a, b, c.
2. Take reciprocals.
3. Clear fractions.
4. Use bars for negative indices.

Cubic interplanar spacing:
d_hkl = a / sqrt(h^2 + k^2 + l^2)

Bragg's law:
n lambda = 2 d sin(theta)

Packing fraction:
BCC = sqrt(3) pi / 8 approx 0.68
FCC = pi / (3 sqrt(2)) approx 0.74

Number of atoms per unit cell:
SC = 1
BCC = 2
FCC = 4

Rock salt / NaCl type:
usually Z = 4 formula units per unit cell

Density relation:
rho = Z M / (N_A a^3)
so a = (Z M / (rho N_A))^(1/3)
```

### Pedagogical Priority

Unit III is geometry plus diffraction. Learn it visually:

1. What is a lattice?
2. How do planes cut axes?
3. How do Miller indices label those planes?
4. How does spacing relate to `(hkl)`?
5. How does X-ray diffraction measure spacing?

This makes the numericals much easier than rote formula use.

### What To Practise More

- Draw `(100)`, `(110)`, `(111)`, `(011)`, `(123)`, `(001)` planes.
- Convert intercepts to Miller indices, including infinity and negative intercepts.
- Use `d_hkl = a / sqrt(h^2+k^2+l^2)` quickly.
- Use Bragg's law for first and second order maxima.
- Calculate lattice constant from density.
- Compare Schottky and Frenkel defects.
- Derive or explain Bragg's law with a diagram.
- Learn BCC/FCC packing fractions.

## Unit IV: Band Theory of Solids

### Repeated Questions Seen

| Topic | 2023 | 2024 | 2025 | Interpretation |
|---|---|---|---|---|
| Kronig-Penney / periodic potential | Asked for 7 marks | Bloch functions and bands | Kronig-Penney model and E-k diagram | Very high yield |
| Intrinsic/extrinsic semiconductors | Distinguish, band diagrams, Fermi level | Intrinsic carrier concentration | Intrinsic/extrinsic difference, intrinsic Fermi level | Very high yield |
| Conductors/semiconductors/insulators | Energy band diagram | Allowed/forbidden bands | Band model context | High |
| PN junction and diodes | PN junction diode short note | PN junction, Zener, tunnel, LED short notes | PN diode band diagram, LED, Zener regulator | Very high yield |
| Effective mass | Not seen | Asked | Not seen | Low-medium |
| Brillouin zones | Not seen | Asked in Q1 | Not seen | Low-medium |

### Core Unit IV Formulas/Ideas To Practise

```text
Intrinsic carrier concentration:
n_i = sqrt(N_c N_v) exp(-E_g / 2kT)

With effective masses:
n_i proportional to (m_e* m_h*)^(3/4) T^(3/2) exp(-E_g / 2kT)

Intrinsic Fermi level, simplified:
E_F approx (E_C + E_V) / 2

More complete form:
E_F = (E_C + E_V)/2 + (3/4) kT ln(m_h* / m_e*)
```

### Pedagogical Priority

Unit IV becomes easier if you learn it as a story:

1. Isolated atoms have discrete energy levels.
2. In solids, many atoms interact and levels split into bands.
3. Periodic potential explains allowed and forbidden energies.
4. Band gap size decides conductor, semiconductor, or insulator.
5. Doping shifts carrier concentration and Fermi level.
6. PN junctions and diodes are band diagrams under bias.

### What To Practise More

- Draw band diagrams for conductor, semiconductor, insulator.
- Explain Kronig-Penney qualitatively and draw allowed/forbidden bands.
- Draw intrinsic and extrinsic semiconductor Fermi levels.
- Derive/show intrinsic Fermi level lies near mid-gap.
- Draw PN junction energy band diagram: unbiased, forward bias, reverse bias.
- Write short notes on Zener diode, tunnel diode, LED, PN junction diode.
- Explain Zener diode as voltage regulator.

## 4. Questions Extracted From Papers

## July 2023 Paper

### Q1: Compulsory

- Eigenfunction of operator `d^2/dx^2` is `psi = e^(ax)`. Find eigenvalue.
- Show that Wien's law is a special case of Planck's radiation law.
- For cubic lattice constant `a`, calculate spacing between `(011)`, `(101)`, `(112)`, `(111)`, `(100)` planes.
- Explain why a semiconductor acts as an insulator at 0 K.
- Wave function `psi = A cos^2 x` for interval `-pi/2` to `pi/2`. Find `A`.

### Unit I

- Particle in a box; show that electron energy varies as square of natural number.
- Prove quantum mechanically that particle cannot exist in a box if its energy is zero.
- Differentiate between `psi` and `|psi|^2`.
- Distinguish phase and group velocity; show de Broglie wave group travels with same velocity as particle.
- Physical significance of wave function.
- Normalize `psi = x` between `a` and `b`.

### Unit II

- State Planck's formula for black body radiation and derive it from BE statistics.
- Sun surface temperature `5700 K`; find wavelength of maximum intensity.
- Define Stefan's law.
- Electron gas obeys MB statistics; calculate average thermal energy at `300 K`.
- Distinguish bosons and fermions.
- Find relative population of first two levels for distinguishable particles with `epsilon_0 = 0`, `epsilon_1 = kT`.

### Unit III

- Why use X-rays to study crystal structure?
- State Bragg's law and its application.
- Short notes: point defects, Frenkel defects, Schottky defects.
- Define unit cell, space lattice, coordination number, Miller indices.
- Deduce Miller indices for plane with intercepts `-2`, `infinity`, `-2`; draw plane.
- X-rays of wavelength `2 x 10^-11 m` reflect first order from `(111)` plane at `45 deg`; find interatomic spacing.

### Unit IV

- Distinguish intrinsic and extrinsic semiconductors.
- Explain Kronig-Penney model for electron in periodic potential.
- Differentiate conductor, insulator, semiconductor using energy-band diagram.
- Show Fermi energy lies midway between conduction and valence bands for intrinsic semiconductor.
- Short notes: Zener diode, PN junction diode.

## June 2024 Paper

### Q1: Compulsory

- Explain how wave nature of particles gives rise to uncertainty principle.
- Electron in 1D box of width `2 Angstrom`; calculate separation between two lowest energy levels in eV.
- BE gas has two particles in ith state with degeneracy `g`; find number of independent ways of selecting particles in the state.
- Draw `(011)`, `(123)`, `(111)`, `(001)` planes in cubic unit cell.
- What are Brillouin zones?

### Unit I

- Meaning of dual nature of matter and wave; describe experiment to support it.
- Set up Schrodinger equation for a free quantum particle; discuss wave-function properties.
- Calculate expectation value `<p_x>` for particle trapped in 1D box.
- Define potential barrier and tunnel effect; calculate transmission probability for rectangular barrier.
- For `psi(x)=2x`, `0<x<1`, calculate probability in interval `(0, 0.4)`.

### Unit II

- Distinguish quantum and classical statistics.
- Number of photons in radiation in `100 cm^3` at `1000 K`.
- Which statistics apply to photons and electrons? Justify.
- Derive Fermi energy of electrons in a metal at `T=0`.
- Fermi energy of gold is `5.54 eV`; calculate Fermi temperature.
- Explain white/black dwarfs using dying-star concept.

### Unit III

- Find Miller indices of a plane with intercepts `3 A`, `4 A`, `5 A` on orthorhombic axes with `a:b:c = 1:2:5`; find plane equation.
- Using Bragg's equation, argue that greater diffraction angle gives greater accuracy in lattice parameter.
- Differentiate amorphous and crystalline solids; write seven crystal systems with lattice parameters.
- Show number of Frenkel defects in equilibrium is proportional to `(N N_i)^(1/2) exp(-E/2kT)`.
- X-rays of wavelength `0.5 A` diffracted at `5 deg` in first order; find spacing and second maximum angle.

### Unit IV

- What are Bloch functions? Explain origin of allowed and forbidden bands. What is number of orbitals in an energy band?
- Intrinsic semiconductor with `E_g = 0.676 eV`, `m_e* = 0.09m`, `m_h* = 0.36m`; calculate intrinsic charge carrier concentration at `300 K`.
- Effective mass of electron and its significance.
- Short notes: Zener breakdown, tunnel diode, LED, Fermi energy, PN junction diode.

## May-June 2025 Paper

### Q1: Compulsory

- What are matter waves? How did Davisson and Germer demonstrate their existence?
- Compare Maxwell-Boltzmann, Bose-Einstein, and Fermi-Dirac distributions.
- Calculate lattice constant for rock salt lattice using molecular weight and density.
- Use of Zener diode as voltage regulator.
- Electron and proton moving with same velocity: find ratio of de Broglie wavelengths, phase velocities, and group velocities.

### Unit I

- State Heisenberg uncertainty principle, give experimental proof, and explain why electrons cannot exist inside atomic nucleus.
- Given 1D box eigenfunction, find expectation values of position and momentum in ground state.
- Physical interpretation of wave function and condition for orthonormal wave functions.
- Compare de Broglie wavelengths of a `1.0 mg` sand grain moving at `20 m/s` and a `40 keV` electron; infer conclusion.
- Define tunnel effect and prove approximate transmission probability through barrier.

### Unit II

- Symmetric and antisymmetric wave functions; explain in terms of BE and FD statistics.
- Using MB statistics, derive average energy of ideal gas.
- Verify rms speed of ideal gas molecule is about 9% greater than average speed.
- Explain features of black body spectrum.
- Describe features of Fermi-Dirac distribution and define Fermi level.
- Short note on dying stars.

### Unit III

- Draw `(110)` and `(100)` planes in cubic unit cell.
- Evaluate packing fraction of BCC and FCC closed-packed structures.
- Short note on diamond lattice.
- Derive Bragg's law of crystal diffraction; discuss Laue method.
- Differentiate Schottky and Frenkel defects.
- Powder of FCC crystal studied with X-rays of wavelength `2 A`; `(210)` reflection observed at Bragg angle `35 deg`; calculate lattice parameter.

### Unit IV

- Explain salient features of Kronig-Penney model and hence E vs K diagram.
- Explain characteristics of PN diode using band diagram.
- Differentiate intrinsic and extrinsic semiconductors.
- Show Fermi level lies midway between valence and conduction band for intrinsic semiconductors.
- Short note on LED.

## 5. What Is Most Important For Scoring

## Tier A: Must Master

These are highly repeated and also conceptually central.

1. Particle in a box:
   - energy eigenvalues,
   - wave functions,
   - zero-point/zero-energy impossibility,
   - expectation values,
   - level spacing numericals.

2. Wave function basics:
   - physical interpretation,
   - normalization,
   - probability,
   - `psi` vs `|psi|^2`,
   - orthonormality.

3. Black body radiation and quantum statistics:
   - Planck law,
   - Wien law,
   - Stefan law,
   - BE statistics for photons,
   - MB/BE/FD comparison.

4. Fermi-Dirac and Fermi energy:
   - Fermi distribution,
   - Fermi level,
   - Fermi energy derivation,
   - Fermi temperature,
   - intrinsic semiconductor Fermi level.

5. Miller indices and Bragg diffraction:
   - plane drawing,
   - intercept conversion,
   - interplanar spacing,
   - Bragg numericals,
   - lattice parameter numericals.

6. Semiconductor band theory and diodes:
   - conductor/semiconductor/insulator diagrams,
   - intrinsic vs extrinsic,
   - PN junction band diagram,
   - Zener, tunnel diode, LED,
   - Kronig-Penney qualitative model.

## Tier B: Very Worth Learning

- de Broglie waves and Davisson-Germer experiment.
- Phase velocity and group velocity.
- Heisenberg uncertainty principle and electron-in-nucleus argument.
- Tunneling and transmission probability.
- Defects: point, Schottky, Frenkel.
- BCC/FCC packing fraction.
- Crystal systems and unit-cell definitions.

## Tier C: Lower Frequency But Easy Marks

- Brillouin zones.
- Effective mass.
- Dying stars.
- Diamond lattice.
- Laue method.
- X-ray use in crystal structure.
- Zener voltage regulator.

## Tier D: Low/Absent In These Papers

These are in the syllabus but barely or not directly seen in the three papers:

- Scanning electron microscope.
- Quantum simple harmonic oscillator, except general zero-point idea.
- Finite well as a separate detailed topic.
- Electronic specific heat.
- Photodiode characteristics.
- Translation vectors as a standalone question.
- Detailed types of solids beyond short classification.

Do not spend your best study time here unless your teacher emphasized them.

## 6. Most Efficient Study Order

## Phase 1: Build The Four Core Models

1. Quantum state model:
   - wave function, normalization, probability, operators, expectation values.

2. Particle in box model:
   - boundary conditions, quantized energy, zero energy impossible, expectation values.

3. Statistics model:
   - MB vs BE vs FD, and where each is used.

4. Band/crystal model:
   - periodic solids create bands; crystal planes diffract X-rays.

## Phase 2: Practise Repeated Numericals

Make sure you can solve these without looking at notes:

- de Broglie wavelength of electron/proton/macroscopic particle.
- Particle-in-box level energy and level separation.
- Normalization constant of simple `psi`.
- Probability over interval.
- Tunneling coefficient `T`.
- Average energy `3kT/2`.
- Wien law numerical.
- Fermi temperature from Fermi energy.
- Miller indices from intercepts.
- `d_hkl` and Bragg's law.
- Lattice constant from density or diffraction.
- Intrinsic carrier concentration/Fermi level simple forms.

## Phase 3: Memorize Diagrams And Short Notes

High-yield diagrams:

- Davisson-Germer setup.
- Particle in box wave functions for `n=1,2,3`.
- Potential barrier and tunneling.
- Black body spectrum curves.
- Miller planes `(100)`, `(110)`, `(111)`.
- Bragg diffraction geometry.
- BCC and FCC structures.
- Energy bands of conductor, semiconductor, insulator.
- Intrinsic/extrinsic semiconductor bands.
- PN junction under unbiased, forward, reverse bias.
- Zener diode reverse breakdown.
- Tunnel diode I-V curve.
- LED band transition.

## 7. Predicted High-Probability Questions

These are the kinds of questions most likely to reappear because they match both frequency and syllabus centrality.

### Unit I

- State and explain physical interpretation/properties of wave function.
- Normalize a given wave function and calculate probability in an interval.
- Derive particle-in-box energy levels.
- Show zero energy is impossible for particle in a box.
- Calculate expectation value of position/momentum in a box.
- Explain de Broglie waves and Davisson-Germer experiment.
- Explain phase and group velocity.
- State uncertainty principle and apply it to electron inside nucleus.
- Define tunneling and derive approximate transmission probability.

### Unit II

- Compare MB, BE, and FD statistics.
- Explain bosons and fermions with symmetric/antisymmetric wave functions.
- Derive average energy of ideal gas using MB statistics.
- Derive Planck black body law from BE statistics.
- Derive Wien or Stefan law from black body radiation.
- Explain Fermi-Dirac distribution and Fermi level.
- Derive Fermi energy at `T = 0`.
- Calculate Fermi temperature.
- Short note on dying stars.

### Unit III

- Define unit cell, space lattice, coordination number, Miller indices.
- Draw common planes in cubic unit cell.
- Calculate Miller indices from intercepts.
- Calculate interplanar spacing in cubic lattice.
- Derive Bragg's law and solve diffraction numericals.
- Explain Laue method.
- Compare Schottky and Frenkel defects.
- Calculate BCC/FCC packing fraction.
- Short note on diamond lattice.

### Unit IV

- Explain Kronig-Penney model and draw E-k diagram.
- Explain origin of allowed and forbidden bands.
- Distinguish conductor, semiconductor, and insulator using band diagrams.
- Differentiate intrinsic and extrinsic semiconductors.
- Show intrinsic Fermi level lies near/midway in band gap.
- Explain PN junction using energy band diagram.
- Explain Zener diode as voltage regulator.
- Short notes: tunnel diode, LED, PN junction diode, Zener breakdown.

## 8. Minimal High-Yield Revision Sheet

If time is short, do this:

1. Unit I:
   - particle in box derivation,
   - wave function normalization/probability,
   - uncertainty principle,
   - de Broglie/Davisson-Germer,
   - tunneling formula.

2. Unit II:
   - MB/BE/FD comparison table,
   - Planck/Wien/Stefan laws,
   - average energy and speeds,
   - Fermi energy/Fermi level.

3. Unit III:
   - Miller indices,
   - `d_hkl`,
   - Bragg's law,
   - BCC/FCC packing,
   - Frenkel/Schottky.

4. Unit IV:
   - Kronig-Penney qualitative explanation,
   - band diagrams,
   - intrinsic/extrinsic,
   - PN junction,
   - Zener/tunnel/LED.

## 9. One Practical Study Strategy

Use this order for learning:

1. First understand derivations:
   - particle in box,
   - tunneling,
   - Planck law,
   - Fermi energy,
   - Bragg law,
   - Kronig-Penney qualitative band formation.

2. Then drill numericals:
   - at least 5 each from Unit I, II, III,
   - at least 2 semiconductor numericals from Unit IV.

3. Then memorize diagrams and short notes:
   - these are high marks for low time.

4. Finally solve previous-year questions unit-wise:
   - do not solve paper-wise first.
   - Unit-wise solving makes repeated patterns obvious and builds confidence.

## 10. Bottom Line

The paper is not trying to cover every syllabus line equally. It heavily rewards a few deep structures:

- quantum confinement and wave functions,
- quantum statistics and radiation,
- crystal planes plus X-ray diffraction,
- band theory plus semiconductor devices.

Master those four structures first. Then use short notes and diagrams to capture the remaining marks.

