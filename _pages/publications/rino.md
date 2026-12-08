---
layout: page
title: "RINO: Renormalization Group Distillation with No Labels"
permalink: /publications/rino/
nav: false
---

Zichun Hao, Raghav Kansal, Abhijith Gandrakota, Chang Sun, Haoyang Li, Zihan Zhao, Jennifer Ngadiuba, Javier Duarte, Maria Spiropulu

Accepted at NeurIPS 2026. An earlier workshop version, "RINO: Renormalization Group Invariance with No Labels," was a spotlight paper at the ML4PS workshop at NeurIPS 2025, offered to about 1% of the workshop's accepted papers. RINO is a step towards self-supervised foundation models for jets.

<div style="text-align: center">
  <img src="/assets/img/publication_preview/rino-page.png" alt="RINO overview: multi-scale kT clustering views of a jet and the self-distillation training pipeline (Figure 1)" style="max-width: min(640px, 100%); border-radius: 8px" loading="lazy">
</div>

## Summary

Supervised machine learning in high energy physics is trained on labeled simulations that do not match real collisions perfectly, so models lose accuracy when deployed on data. RINO is a self-supervised method that can instead pretrain directly on unlabeled collision data. It exploits the multi-scale, renormalization-group-like structure of jet formation: the same jet is clustered to different numbers of subjets with the kT algorithm, and a transformer is trained with DINO-style self-distillation to align its representations across these physical scales. Pretraining uses only QCD jets, mirroring the background-dominated nature of real data. In a controlled simulation-to-simulation proxy for deployment, RINO improves out-of-distribution generalization over fully-supervised training, matches supervised performance with far fewer labels, and transfers without retraining to unseen Higgs decay channels. Ablations attribute most of the gain to the multi-scale views.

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
