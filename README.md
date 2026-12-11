<p align="center">
  <img src="assets/blason.webp" width="120" alt="Academia Valente">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-dark.svg" width="100%" alt="Antonin Valente — experimental nuclear physics and data analysis. Curved detector lines straighten, then get their names.">
  </picture>
</p>

<p align="center">
  <b>PhD in experimental nuclear physics</b> (Caen, 2025) · independent researcher on silicon detectors ·
  data analysis for businesses at <a href="https://valenteanalysis.com">Valente Analysis</a> · Caen, France
</p>

<p align="center">
  <a href="https://dracolai.github.io/cordeau/">Cordeau, the site</a> ·
  <a href="https://dracolai.github.io/cordeau/app/">the app</a> ·
  <a href="https://theses.hal.science/tel-05536659">my thesis</a> ·
  <a href="https://valenteanalysis.com">valenteanalysis.com</a>
</p>

---

## What I am building

### [Cordeau](https://github.com/Dracolai/cordeau) — one map in, every nucleus named

<a href="https://dracolai.github.io/cordeau/app/"><img src="assets/cordeau.png" width="100%" alt="Cordeau: a ΔE–E map straightened, its charges counted from two labels, its isotopes named and laid out on an N–Z chart"></a>

In a ΔE–E telescope, each element draws one curved line. Reading these maps usually means drawing a grid by hand,
one telescope at a time. **Cordeau** finds the lines and straightens them with **no grid and no known gain**. Give it
two lines you recognise: it counts the charges between them and beyond, fits the isotope peaks inside each charge, and
lays every nucleus out on an **N–Z chart**. You keep the last word: any name can be corrected by hand, isotope by isotope.

- **Try it in your browser**, nothing to install: [the app](https://dracolai.github.io/cordeau/app/). The map never leaves your computer.
- **Ten test maps**, five of them real and open (FAZIA, MUGAST, CSHINE, EUCLIDES), with their sources and licences.
- **Install it**: `pip install git+https://github.com/Dracolai/cordeau`, then `cordeau app`.
- **Seven languages**: English, Français, Italiano, Русский, 中文, 日本語, 한국어.
- **Checked the hard way**: the engine was frozen and hashed before each trial, and judged on maps it had never seen.
  The failures are published with the successes.
- **Why the name**: a *cordeau* is the mason's line, pulled taut between two stakes; your two labels are the stakes.
  [The story](https://dracolai.github.io/cordeau/histoire.html).

### Looking for detector data

Cordeau was judged on few real maps. If you have ΔE–E maps from a telescope, real ones, I would like to test it on them.
The conditions are simple: the data are open and shareable under the MIT licence, and weigh less than 500 MB.
The improvements they lead to go into the project, and your contribution is credited.
[Open an issue](https://github.com/Dracolai/cordeau/issues/new) to propose data.

### Talks and collaborations

If you would like a presentation of this work for your group, a seminar, or to work together on detector data,
do not hesitate to get in touch: through [valenteanalysis.com](https://valenteanalysis.com), or by
[opening an issue](https://github.com/Dracolai/cordeau/issues/new) on the Cordeau repository.

## What I do

| | |
|---|---|
| **Research** | Particle identification with silicon and CsI(Tl) telescopes, energy loss of ions in matter, what a measurement can and cannot fix |
| **Method** | Criteria written before the run, code frozen before the test, blind tests on data never seen |
| **Tools** | Python (NumPy, SciPy, Matplotlib), LaTeX, Git |
| **For businesses** | Data analysis at [Valente Analysis](https://valenteanalysis.com) |

<details>
<summary>🇫🇷 En français</summary>

<br>

Docteur en physique nucléaire expérimentale (Caen, 2025), chercheur indépendant sur les détecteurs au silicium, et analyste
de données pour les entreprises chez [Valente Analysis](https://valenteanalysis.com).

Je développe **Cordeau** : un lecteur de cartes ΔE–E qui trouve les lignes et les redresse sans grille ni gain connu. À partir
de deux étiquettes, il compte les charges, ajuste les pics isotopiques dans chaque charge et range tous les noyaux sur une
carte N–Z ; chaque nom se corrige à la main. L'application tourne dans le navigateur, en sept langues, avec dix cartes test.
Le cordeau est la ficelle que le maçon tend entre deux piquets : vos deux étiquettes sont les piquets
([l'histoire du nom](https://dracolai.github.io/cordeau/histoire.html?lang=fr)).

**Je cherche des données de détecteurs** : des cartes ΔE–E réelles, ouvertes, partageables sous licence MIT, de moins de
500 Mo. Les améliorations qu'elles apportent sont intégrées au projet.

**Présentations et collaborations** : si vous souhaitez une présentation de ce travail, un séminaire, ou travailler ensemble
sur des données de détecteurs, n'hésitez pas à me contacter, par [valenteanalysis.com](https://valenteanalysis.com) ou par un
ticket sur le dépôt Cordeau.

</details>
