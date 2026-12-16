**English** | [简体中文](README.zh-CN.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24096361.svg)](https://doi.org/10.5281/zenodo.24096361)

# Four Concepts, Four Types: Levels, Boundaries, and a Translation Protocol for Intelligence, Human Intelligence, Artificial Intelligence, and AGI

**Yugui Yu** (YYG Strategy Lab)

Fourth paper of the [human-referential fitting theory](https://github.com/yuyuguilab/practice-fitting-theory) program, after the theory paper *Fitting the Practice, Not the Works: A Human-Referential Theory of AGI*, the methodology paper *Fitting the Practice: A Data Methodology for Frontier Model Training*, and the concept-unbundling paper *Two Different Goals: Dissociating the Machine Mind from Artificial Intelligence*.

The four terms do not sit on one ladder: intelligence asks for measurement; human intelligence asks for norms; artificial intelligence asks for artifact criteria; AGI asks for a reference frame.

1. **Typology**: the four terms are four concept types — a capacity concept (intelligence), a sample concept (human intelligence), an artifact concept (artificial intelligence), and a reference-frame concept (AGI). Each type has a different form of "completed definition"; the popular "narrow–general–super" ladder is a narrative device that strings four concept types on a single line.
2. **Layered structure**: within each concept, distinguish the ontological layer (what it is), the epistemic layer (what evidence supports attributing it), and the methodological layer (what procedure detects it). A shared structural source of the chronic difficulty of definitional disputes is three illicit slides: operationalism (measurement passing as definition), the mereological fallacy (mechanism passing as the location of a capacity), and criterion promotion (artifact criteria passing as conceptual content).
3. **Translation protocol**: a table mapping engineering observations (circuits, features, gradients, benchmark scores) to the conceptual claims they license, each row with conditions of validity; plus a catalogue of four illicit forms (locational, part-whole misattribution, promotion, universalization).

## Build

```bash
tectonic paper_zh.tex   # Chinese primary edition
tectonic paper_en.tex   # English edition
```

Requires [tectonic](https://tectonic-typesetting.dev/). The first run downloads the CTAN bundle over the network; later builds work offline with `tectonic --only-cached`.

## Contents

- `paper_zh.pdf` / `paper_zh.tex` — Chinese primary edition
- `paper_en.pdf` / `paper_en.tex` — English edition
- `references.bib` / `references_en.bib` — bibliographies (Chinese-language entries in the English edition follow sinological convention)
- `figures/` — the paper's figures

## Cite

Yugui Yu (2026). *Four Concepts, Four Types: Levels, Boundaries, and a Translation Protocol for Intelligence, Human Intelligence, Artificial Intelligence, and AGI*. v1.1.0. doi:[10.5281/zenodo.24096361](https://doi.org/10.5281/zenodo.24096361) (concept DOI; resolves to the latest version) · [GitHub](https://github.com/yuyuguilab/four-concepts)

```bibtex
@article{yu2026concepts,
  author  = {Yugui Yu},
  title   = {Four Concepts, Four Types: Levels, Boundaries, and a Translation Protocol for Intelligence, Human Intelligence, Artificial Intelligence, and AGI},
  journal = {Zenodo},
  year    = {2026},
  version = {v1.1.1},
  doi     = {10.5281/zenodo.24096361},
  url     = {https://doi.org/10.5281/zenodo.24096361}
}
```

## Division of labor with predecessors

- Theory paper (*A Human-Referential Theory of AGI*): its "generality is a relational property" supplies the ready-made theoretical form of the reference-frame concept;
- Concept-unbundling paper: its "functional intelligence" becomes the criterion of the artifact concept; its "asymmetry of evaluation" receives an explanation in the layered structure;
- Methodology paper: its disclosure audit serves as the exemplar of correctly formed methodological-layer instruments (conditions travel with the translation).

## License

CC BY 4.0. Author: Yugui Yu (YYG Strategy Lab).
