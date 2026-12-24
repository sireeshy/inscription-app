[All research topics](../README.md)

# Binarization and stroke detection

Which pixels likely belong to writing?

## Shilalekhya · IIIT Hyderabad

[Reading copy](../shilalekhya.pdf) · [Original PDF](https://arxiv.org/pdf/2601.03609) · [Project, code and data](https://ihdia.iiit.ac.in/shilalekhya-binarization/)

The model estimates character scale before revisiting candidate regions. The mask can include cracks or lose faint strokes.

Pratyush Jena, Amal Joseph, Arnav Sharma and Ravi Kiran Sarvadevabhatla. [Unveiling Text in Challenging Stone Inscriptions: A Character-Context-Aware Patching Strategy for Binarization](https://arxiv.org/abs/2601.03609). The reading copy is compressed from the authors’ arXiv PDF under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use the original for full-resolution figures.

The dataset contains 203 images. In Table 3 the authors report a pixel-level F-measure of 39.69 without patching and 66.03 for the full pipeline. This score balances missed writing against falsely marked background. It does not measure transcription accuracy. Table 2 reports separate results on unfamiliar data.

**Proposed experiment.** Compare the unmodified photograph with an enhanced copy of the same region. Run the same binarizer on both. Ask reviewers to mark lost strokes and cracks mistaken for letters. Retain original colour, especially for painted inscriptions. Show the estimated mask as a removable overlay.

## Surface relief

- [3D local surface representation for ancient steles](https://www.mdpi.com/2076-3417/11/12/5758) — uses 3D scans to investigate scratches and carved relief.
