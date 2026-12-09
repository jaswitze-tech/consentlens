# Research notes: photo protection against unwanted AI editing

Reviewed December 9, 2026. These are literature findings, not ConsentLens results.

| Work | Useful idea | Implication for our project |
| --- | --- | --- |
| PhotoGuard, Salman et al. (2023) | Encoder-level and diffusion-level adversarial image protection; public MIT-licensed code | Reproduce the encoder baseline before designing our own protection. |
| Sandoval-Segura et al. (2023) | JPEG compression can undermine protective perturbations | Test common sharing operations on both clean and protected arms. |
| BlurGuard, Kim et al., NeurIPS 2025 | Adaptively smooths protective noise by region to improve resistance to reversal | Candidate second experiment; not equivalent to simply blurring the photo. |
| FaceLock, Wang et al., CVPR 2025 | Targets recognizable identity after editing rather than only edit disruption | Useful future portrait protocol; edited identity loss is distinct from preventing edits or anonymizing the original. |
| DiffVax, Ozden et al., ICLR 2026 | A trained immunizer produces perturbations with a single forward pass | Consider later; fast application follows training and tested assumptions. |
| BODYBENCH, Qiwei et al. (November 2026 preprint) | Harm-aligned evaluation reveals weaknesses in four defenses under its benchmark | General editing benchmarks cannot substantiate claims about protection against intimate-image abuse. |

## Decision

Build a modest evaluation harness before downloading models. First reproduce one baseline against one named editor, using benign prompts and licensed non-personal images. Measure edit outcomes, content preservation, runtime and robustness separately from image-quality metrics. Report failures and unmeasured conditions clearly.

Code adaptation requires checking the exact upstream commit and preserving its licence. FaceLock's repository did not display a licence in the reviewed file listing; do not assume code-reuse permission from public visibility alone. Model weights and datasets have separate terms.

## Sources

- PhotoGuard paper: https://arxiv.org/abs/2302.06588 ; code: https://github.com/MadryLab/photoguard
- Compression study: https://arxiv.org/abs/2304.02234
- BlurGuard proceedings: https://proceedings.neurips.cc/paper_files/paper/2025/hash/29806b2e4dcb35e42abed21d43e2b7d8-Abstract-Conference.html ; code: https://github.com/jsu-kim/BlurGuard
- FaceLock paper: https://arxiv.org/html/2411.16832v2 ; code: https://github.com/taco-group/FaceLock
- DiffVax paper: https://proceedings.iclr.cc/paper_files/paper/2026/file/0054c8a2c903d46496ca1f98d1322988-Paper-Conference.pdf ; project: https://diffvax.github.io/
- BODYBENCH: https://arxiv.org/abs/2611.31774
- Apple-silicon execution guidance: https://huggingface.co/docs/diffusers/optimization/mps
