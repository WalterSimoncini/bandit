# BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget

[Walter Simoncini](https://walter.ashita.nl/)<sup>1</sup>, [Dheeraj Varghese](https://dhevarghese.github.io/)<sup>1</sup>, [Pedro M. P. Curvo](https://pedrocurvo.com/)<sup>1</sup>, [Gertjan J. Burghouts](https://gertjanburghouts.github.io/about/)<sup>2</sup>, [Cees G.M. Snoek](https://www.ceessnoek.info/)<sup>1</sup>.

1. VIS Lab, University of Amsterdam.
2. Intelligent Imaging, TNO.

> [!TIP]
> Check out our [project website](https://bandit.ashita.nl/)!.

> Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the endpoint of the sampling trajectory, and obtains any sparsity by removing the lowest-ranked units first. Every sparsity is thus served by the same weights, and can change from one sampling step to the next. To recover the quality lost to pruning, we train a small adapter with 0.9% of the parameters, conditioned on the current sparsity. On ImageNet 256x256, a single frozen DiT-XL/2 with 40% of its compute removed reaches near-dense quality and outperforms pruning methods that correct the weights separately for each sparsity.

Code coming soon!

## Reference

If you found our work useful please cite us as follows:

```
@article{simoncini2026bandit,
  title   = {BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget},
  author  = {Simoncini, Walter and Varghese, Dheeraj and Curvo, Pedro M. P. and Burghouts, Gertjan J. and Snoek, Cees G. M.},
  journal = {arXiv preprint},
  year    = {2026}
}
```