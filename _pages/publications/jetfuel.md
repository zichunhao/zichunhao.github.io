---
layout: page
title: "JetFUEL: A physics-informed recipe for particle cloud generation with flow matching"
permalink: /publications/jetfuel/
nav: false
---

Arjun Sharma, Zichun Hao, Raghav Kansal, Abhijith Gandrakota, Jennifer Ngadiuba, Maria Spiropulu

Accepted at the ML4PS 2026 workshop. I served as a mentor on this work, led by Arjun.

<div style="text-align: center">
  <img src="/assets/img/publication_preview/arxiv-2611.39235-page.png" alt="JetFUEL architecture pipeline and message-passing layer (Figure 1)" style="max-width: 100%; border-radius: 8px" loading="lazy">
</div>

## Abstract

> Deep generative models are increasingly used across scientific domains to model natural data distributions efficiently. In high-energy physics, previous work has successfully trained generative models of jets: collimated sprays of particles produced in collisions such as those at the CERN Large Hadron Collider. We present JetFUEL (Jet Flow matching with eqUivariancE under the Lorentz group), a generative modeling pipeline for jets with rich physical priors. First, its learned velocity field is Lorentz-equivariant and uses only scalar and four-vector features. Second, the model is trained with Riemannian flow matching, which constrains paths, targets, and sampling trajectories to a regulated mass-shell hyperboloid in momentum space, thereby preventing unphysical states during generation. We find that, in this physics-informed setting, the training recipe is sensitive to the prior distribution, access to jet-axis information, and the coupling between prior and data particle clouds. We train a single model across multiple jet types and use classifier-free guidance to generate jets conditionally at inference time; to our knowledge, this is the first application of classifier-free guidance to jet generation. JetFUEL is competitive with prior work on jet generation: on JetNet, a single class-conditional model with ~0.6M parameters reaches high fidelity on the standard evaluation metrics for gluon, light quark, and top quark jets.

## Links

- [arXiv:2611.39235](https://arxiv.org/abs/2611.39235)
- [Code on GitHub](https://github.com/ArjunS07/jetfuel)

## Cite

```bibtex
@misc{sharma2026jetfuelphysicsinformedrecipeparticle,
      title={JetFUEL: A physics-informed recipe for particle cloud generation with flow matching},
      author={Arjun Sharma and Zichun Hao and Raghav Kansal and Abhijith Gandrakota and Jennifer Ngadiuba and Maria Spiropulu},
      year={2026},
      eprint={2611.39235},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2611.39235},
}
```
