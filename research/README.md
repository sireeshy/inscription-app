# Research library

Start with the three studies below. They address different steps in turning a photograph into a readable inscription. The notes describe published work. We have yet to benchmark these methods on our own photographs.

## From photograph to characters

| Study | What to look for | Sources |
|---|---|---|
| Hybrid method for enhancement of low-resolution ancient Kannada Stone Inscription images (2024) | The authors collected 110 low-resolution web images and separated text areas from surrounding material. A useful comparison for photos submitted by visitors. Notes based on the abstract. | [Publisher and DOI](https://doi.org/10.1016/j.daach.2024.e00385) |
| Shilalekhya, IIIT Hyderabad | Which pixels belong to writing? The model looks at the image at several scales, estimates character size, then revisits regions at a suitable scale. | [Reading copy](shilalekhya.pdf) · [Original PDF](https://arxiv.org/pdf/2601.03609) · [Project, code and data](https://ihdia.iiit.ac.in/shilalekhya-binarization/) |
| EpiSAM, IIIT Hyderabad | Which strokes belong together? The model uses neighbouring characters to estimate character boundaries. | [Paper](https://arxiv.org/abs/2606.28859) · [PDF](https://arxiv.org/pdf/2606.28859) · [Project](https://ihdia.iiit.ac.in/episam/) · [Dataset](https://huggingface.co/datasets/keyfinder08/EpiSAM_Inscriptions_Dataset) · [Weights](https://huggingface.co/keyfinder08/EpiSAM_Inscriptions_Project) |

### Reading Shilalekhya

Pratyush Jena, Amal Joseph, Arnav Sharma and Ravi Kiran Sarvadevabhatla. [Unveiling Text in Challenging Stone Inscriptions: A Character-Context-Aware Patching Strategy for Binarization](https://arxiv.org/abs/2601.03609). The reading copy is compressed from the authors’ arXiv PDF under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use the original for full-resolution figures.

The dataset contains 203 images. In Table 3 the authors report a pixel-level F-measure of 39.69 without patching and 66.03 for the full pipeline. This score balances missed writing against falsely marked background. It does not measure transcription accuracy. Table 2 reports separate results on unfamiliar data.

**Proposed experiment.** Compare the unmodified photograph with an enhanced copy of the same region. Run the same binarizer on both. Ask reviewers to mark lost strokes and cracks mistaken for letters. Retain original colour, especially for painted inscriptions. Show the estimated mask as a removable overlay.

## Capture and lighting

- [Photography of Papyri and Ostraca, section 1.5](https://www.degruyterbrill.com/document/doi/10.1515/9783110712902-004/html) and [lighting experiments on shallow carvings](https://napier-repository.worktribe.com/preview/979612/Final%20Accepted%20text_MI%20layout.pdf) — direction of illumination and shadow visibility.
- [Photogrammetric documentation of epigraphs](https://www.cipaheritagedocumentation.org/wp-content/uploads/2018/11/Jobst-The-photogrammetric-documentation-of-epigraphs-with-small-format-cameras.pdf) and [Barisano and Helly](https://www.hisoma.mom.fr/bhelly/pdf/BH049.pdf) — photographing weathered lettering.
- [Reflectance transformation imaging](https://jubilees.stmarytx.edu/Hanneken%282016%29NewTechnologyImaging.html) and [Relight](https://github.com/cnr-isti-vclab/relight) — exploring surface features under varied lighting.
- [3D local surface representation for ancient steles](https://www.mdpi.com/2076-3417/11/12/5758) — distinguishing relief from damage using scans.
- [Mobile burst photography](https://research.google/pubs/burst-photography-for-high-dynamic-range-and-low-light-imaging-on-mobile-cameras/) and [HDR+ bracketing](https://research.google/blog/hdr-with-bracketing-on-pixel-phones/) — noise, shadows and exposure.
- [Efficient Hybrid Zoom](https://arxiv.org/abs/2401.01461), [Zero-Shot Dual-Lens Super-Resolution](https://openaccess.thecvf.com/content/CVPR2023/papers/Xu_Zero-Shot_Dual-Lens_Super-Resolution_CVPR_2023_paper.pdf), [Pixel depth estimation](https://research.google/blog/improvements-to-portrait-mode-on-the-google-pixel-4-and-pixel-4-xl/) and [Android multi-camera API](https://developer.android.com/media/camera/camera2/multi-camera) — feasibility and limitations of using two lenses. These sources do not establish that phones resolve shallow cuts.

## Related projects and reference material

- [NeoLipi paper](https://ijarcce.com/papers/neolipi-a-multi-script-ancient-inscription-recognition-and-translation-system-using-deep-learning/), [DeepScript](https://github.com/Hanvithreddy17/Deepscript), [Brahmi Inscription Decoder](https://github.com/shubhamos-ai/Brahmi-Inscription-Decoder) and [HALEGANADA-OCR](https://github.com/pavan2515/HALEGANADA-OCR) are leads for later recognition experiments.
- [OpenCV](https://github.com/opencv/opencv), [DINOv2](https://github.com/facebookresearch/dinov2) and [Rock Art Enhancer](https://www.binaryearth.net/RockArtEnhancer/) are implementation references.
- [Akshara Bhandara](https://aksharabhandara.mythicsociety.org/), [DHARMA](https://dharmalekha.info/), [Telugu History](https://teluguhistory.org/) and [Wikimedia Commons](https://commons.wikimedia.org/) are sources for comparative material.

For new references, record the original link, the question it addresses and any evidence limitations. Link to the source unless redistribution rights are clear. Check rights separately for papers, data, images, code and weights.
