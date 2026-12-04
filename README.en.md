# Pulsar Timing Arrays and the Nanohertz Stochastic Gravitational-Wave Background

- Date: 2026-12-04 22:09 (Asia/Shanghai)
- Field: Physics (astrophysics / gravitational-wave astronomy)
- Status: Open — formal statement, NOT proved

## Background

Ground-based interferometers such as LIGO, Virgo and KAGRA detect high-frequency gravitational waves, at hertz to kilohertz frequencies, from mergers of stellar-mass compact objects. At the much lower nanohertz (nHz) band, where oscillations have periods of years to decades, a detector far larger than Earth is required. A pulsar timing array (PTA) treats a sample of millisecond pulsars in the Milky Way as natural atomic clocks; by precisely timing pulse arrivals over long periods, it records spacetime deformation on a galaxy-wide scale.

On 28–29 June 2023, five international PTA collaborations — North American NANOGrav, European EPTA, Indian InPTA, Australian Parkes PPTA and Chinese CPTA — independently reported consistent evidence for ultra-low-frequency gravitational waves. Using a 15-year data set of 67 millisecond pulsars, NANOGrav detected a common timing-correlated signal among pulsars, whose correlation pattern agrees with the Hellings-Downs quadrupolar curve predicted by general relativity. This direction is viewed as opening an entirely new low-frequency observing window on the gravitational-wave spectrum.

Verified public facts: the NANOGrav paper is Agazie et al., 2023, The Astrophysical Journal Letters 951(1): L8, DOI 10.3847/2041-8213/acdac6 (arXiv:2306.16213); fitting an f^-2/3 characteristic-strain spectrum at the reference frequency 1 yr^-1 gives a strain amplitude of about 2.4(+0.7/-0.6)×10^-15. Verifiable participants reported publicly include Stephen Taylor (Vanderbilt University, current NANOGrav chair, co-leader of the search), Maura McLaughlin (West Virginia University, co-director of the NANOGrav PFC) and Chiara Mingarelli (Yale University, NANOGrav member); an early pioneer of the PTA concept was Donald Backer (1943–2010).

## Proposition

The core open question is whether the common-spectrum signal seen across the array is in fact produced by a stochastic nanohertz gravitational-wave background, uniquely identifiable through its inter-pulsar Hellings-Downs correlation pattern; and whether its dominant physical origin is a population of inspiraling supermassive black-hole binaries in merging galaxies, or whether cosmological sources such as cosmic strings, early-universe first-order phase transitions or scalar-induced gravitational waves contribute.

In plain language: taking the angular separation of any two pulsars on the sky as the horizontal axis and the cross-correlation of their timing residuals as the vertical axis, a gravitational-wave background should produce the theoretically predicted Hellings-Downs curve. On longer baselines, larger pulsar samples and internationally combined data, this correlation must be confirmed as statistically significant, stable, and not explainable by clock errors, ephemeris errors, radio interference or pulsar spin noise.

## Expected Contribution

If the low-frequency background is conclusively confirmed and its angular distribution and spectrum are resolved, it will constrain the formation and evolution of supermassive black-hole binaries, the history of galaxy mergers, and the final merger path of galaxy-centre black holes. It can also provide an indirect probe of relic gravitational waves from early-universe processes such as cosmic strings and phase transitions, extending gravitational-wave astronomy from stellar-mass mergers to galactic and cosmological scales.

## Limits and Risks

- This is an evidence stage, not a conclusive detection: NANOGrav reports about 3σ Bayesian significance against the no-correlation null, and about 3.5–4σ from a frequentist test; EPTA/InPTA evidence for the full Hellings-Downs angular pattern remains marginal.
- The source is not settled: supermassive black-hole binaries are the leading candidate, but cosmological alternatives cannot be excluded; model interpretations of amplitude and spectrum depend on noise and astrophysical assumptions.
- Systematics are complex: radio and satellite interference, interstellar scattering, pulsar spin instability, clock and ephemeris errors can all mimic a common-spectrum signal.
- This repository does not present any observational conclusion as established; future data sets and combined analyses may revise the current interpretation.

## References

- NANOGrav press release: 15-year data and low-frequency gravitational-wave evidence: https://nanograv.org/news/15yrRelease
- NANOGrav background overview: Evidence for a Gravitational-Wave Background: https://nanograv.org/15yr/Summary/Background
- Agazie et al., 2023, The NANOGrav 15-year Data Set: Evidence for a Gravitational-Wave Background, arXiv:2306.16213: https://arxiv.org/abs/2306.16213
- Paper DOI (ApJ Letters 951: L8): https://doi.org/10.3847/2041-8213/acdac6
- LIGO Laboratory joint statement on the five PTA teams: https://www.ligo.caltech.edu/news/ligo20230628
- Max Planck Institute for Radio Astronomy: EPTA/InPTA 25-year results: https://www.mpifr-bonn.mpg.de/pressreleases/2023/7
- Science report: first evidence for the low-frequency gravitational-wave hum: https://www.science.org/content/article/long-sought-hum-of-gravitational-waves-from-giant-black-holes-heard-for-first-time

## Repository Structure

- `README.md`: Chinese abstract (this repository's Chinese file).
- `README.en.md`: English version aligned section by section with the Chinese.
- `Topic.lean`: Lean 4 open-conjecture stub, `namespace NobelDaily`.
- `lakefile.toml`, `lean-toolchain`: Lean 4 project configuration (toolchain leanprover/lean4:v4.37.0-rc1, library name NobelDaily).
- `.gitignore`: ignores `.lake`, build artifacts and `lake-manifest.json`.
- `CHANGELOG.md`: changelog (bilingual Chinese/English).

## Honesty Note and License

- The Nobel-track framing here is a topic selection based only on public research visibility, impact and existing observational progress; it is not a prize prediction and does not represent original research conclusions.
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass. The `sorry` in `Topic.lean` marks an open goal and does not represent a completed proof.
- This repository does not write or commit any credentials, tokens or passwords.
- Code and documentation are released under the Apache-2.0 license; reference materials remain the copyright of their original authors and publishers.
