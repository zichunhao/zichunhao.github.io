---
layout: page
title: "RINO: Renormalization Group Distillation with No Labels"
permalink: /publications/rino/
nav: false
---

Zichun Hao, Raghav Kansal, Abhijith Gandrakota, Chang Sun, Haoyang Li, Zihan Zhao, Jennifer Ngadiuba, Javier Duarte, Maria Spiropulu

**TL;DR** RINO learns from unlabeled jets by aligning views across multiple physical scales, giving representations that transfer better under domain shift to help bridge simulation and real collider data.

Accepted at NeurIPS 2026. An earlier workshop version, "RINO: Renormalization Group Invariance with No Labels," was a spotlight paper at the ML4PS workshop at NeurIPS 2025, offered to about 1% of the workshop's accepted papers. To the best of our knowledge, RINO is the first self-supervised learning framework to construct its training views by clustering each jet at multiple scales.

<div style="text-align: center">
  <img src="/assets/img/publication_preview/rino-page.png" alt="RINO overview: multi-scale kT clustering views of a jet and the self-distillation training pipeline (Figure 1)" style="max-width: min(640px, 100%); border-radius: 8px" loading="lazy">
</div>

## Summary

Supervised machine learning in high-energy physics is trained on labeled simulations that are known to be unfaithful to the underlying physics, so models lose accuracy and pick up biases when they are transferred to real data. Self-supervised learning can instead pretrain directly on real, unlabeled collisions, but existing methods borrow their inductive biases from images and natural language. RINO instead uses the multi-scale, renormalization-group structure of jet formation as a physically grounded source of self-supervised views. The teacher and the student see the same jet at different energy scales, defined by different levels of hierarchical kT clustering, and their representations are aligned with DINO-style self-distillation. To mirror the background-dominated nature of real collider data, RINO pretrains only on QCD jets and is evaluated on out-of-distribution transfer to rare signal classes. In a controlled label-efficiency study it matches fully supervised training after finetuning on a small fraction of the labels. With the full labeled dataset it improves out-of-distribution top-quark classification over the strongest self-supervised baseline, and without retraining it reaches the highest AUC on an unseen Higgs decay channel. Scale-structure diagnostics show that the self-distillation objective lets the backbone retain scale-dependent structure, and in controlled comparisons most of the gain over a single-scale masked-prediction variant comes from aligning views across clustering scales.

## Links

- [arXiv:2610.15919](https://arxiv.org/abs/2610.15919) (full paper, NeurIPS 2026)
- [OpenReview](https://openreview.net/forum?id=AcrP0wGLpF)
- [Code on GitHub](https://github.com/zichunhao/RINO)
- [arXiv:2509.07486](https://arxiv.org/abs/2509.07486) (workshop version)
- [Spotlight talk at the ML4PS workshop at NeurIPS 2025](https://neurips.cc/virtual/2025/loc/san-diego/135882)
- [ML4PS workshop paper](https://ml4physicalsciences.github.io/2025/files/NeurIPS_ML4PS_2025_81.pdf)
- [Poster at the ML4PS workshop at NeurIPS 2025](https://neurips.cc/media/PosterPDFs/NeurIPS%202025/122856.png)

## Cite

{% raw %}

```bibtex
@inproceedings{hao2026rino,
      title={{RINO}: Renormalization Group Distillation with No Labels},
      author={Zichun Hao and Raghav Kansal and Abhijith Gandrakota and Chang Sun and Haoyang Li and Zihan Zhao and Jennifer Ngadiuba and Javier Duarte and Maria Spiropulu},
      booktitle={The Fortieth Annual Conference on Neural Information Processing Systems},
      year={2026},
      url={https://openreview.net/forum?id=AcrP0wGLpF}
}
```

{% endraw %}

Workshop version:

```bibtex
@misc{hao2025rino,
      title={RINO: Renormalization Group Invariance with No Labels},
      author={Zichun Hao and Raghav Kansal and Abhijith Gandrakota and Chang Sun and Jennifer Ngadiuba and Javier Duarte and Maria Spiropulu},
      year={2025},
      eprint={2509.07486},
      archivePrefix={arXiv},
      primaryClass={hep-ph},
      url={https://arxiv.org/abs/2509.07486},
}
```
