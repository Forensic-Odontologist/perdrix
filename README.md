# PERDRIX — an open norm for filling in DVI records

*[Version française](README.fr.md)*

**PERDRIX** says *how to fill in* the dental part of the disaster victim identification (DVI) forms of INTERPOL, ante mortem (AM) and post mortem (PM), so that records entered by different experts, in different countries, stay comparable. It does not replace the INTERPOL forms: it is compatible with them.

> **Status: working draft** (version `0.33.0-draft`). The norm changes from one version to the next and is under review by forensic odontology experts: **use fictitious data only.**

## What is here

| Path | Content |
|---|---|
| `norm/perdrix_norm_0.33.0-draft.json` | **The norm** (the version is in the name of the file): a single JSON file (vocabularies, rules, parameters of the AM/PM comparison, labels in English, French and Spanish, correspondences with the fields of the INTERPOL forms and the PlassData codes). |
| `norm/` (other files) | The earlier versions, kept for reference: the latest one prevails. |

This repository holds the norm only. Its structure and the reasons for choosing JSON are presented on the site: <https://perdrix-dvi.org/en/standard.html>. The application that applies it, **PERDRIX-DVI** (a prototype that keeps its data in the user's browser), is at <https://perdrix-dvi.org/app/>.

## Licence

The norm and the texts of this repository are published under [CC BY 4.0](LICENSE): use, translate, adapt and redistribute them, **crediting the author and indicating any change**. The file carries the credit to give in `meta.attribution`:

> PERDRIX, an open norm for filling in DVI records, by Hadrien Diakonoff, <https://perdrix-dvi.org/> (CC BY 4.0).

**The name.** CC BY 4.0 does not license the name. "PERDRIX" designates the norm as published here: a modified version must say so and must not be called PERDRIX. What may be called "compatible with PERDRIX", and how, is in [NAME-POLICY.md](NAME-POLICY.md).

## Citing

See `CITATION.cff` (GitHub's "Cite this repository" reads it). In short: Diakonoff H. *PERDRIX, an open norm for filling in DVI records*, version 0.33.0-draft, 2026. <https://perdrix-dvi.org/>

## Contributing

Remarks, errors and proposals are welcome as [issues](https://github.com/Forensic-Odontologist/perdrix/issues). Until this review is complete and a first stable version is out, the author decides what enters the norm.

## Disclaimers

PERDRIX is compatible with the INTERPOL DVI forms; it is neither produced nor endorsed by INTERPOL. The norm is provided without warranty (see the licence). Nothing here is medical, forensic or legal advice, and a comparison of AM and PM records never replaces the expert's conclusion.

Contact: <contact@perdrix-dvi.org>
