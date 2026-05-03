# awesome-ai-kspace-sampling

A curated list of implementations of AI driven k-space sampling techniques.

---

## 1. Power-Spectrum Based Adaptive Sampling

| Paper | Year | Paper Link | Recon Learned | Key Contribution |
|---|---|---|---|---|
| **Adapted Random Sampling Patterns for Accelerated MRI** | 2011 | [Link](https://link.springer.com/article/10.1007/s10334-011-0256-4) | No | Generates sampling patterns from power spectra of reference images without parameter tuning. |
| | | | | |

```bibtex
@article{knoll2011adapted,
  title={Adapted random sampling patterns for accelerated {MRI}},
  author={Knoll, Florian and Clason, Christof and Diwoky, Christian and Stollberger, Rudolf},
  journal={Magnetic Resonance Materials in Physics, Biology and Medicine},
  volume={24},
  number={6},
  pages={427--435},
  year={2011},
  publisher={Springer},
  doi={10.1007/s10334-011-0256-4}
}
```
- **Code:** Not publicly available

---

## 2. Data-Driven Learning of Sampling Patterns

| Paper | Year | Paper Link | Recon Learned | Key Contribution |
|---|---|---|---|---|
| **Fast Data-Driven Learning of Parallel MRI Sampling Patterns** | 2021 | [Link](https://www.nature.com/articles/s41598-021-97995-w) | No | Scales data-driven sampling pattern learning to large-scale parallel MRI problems. |
| [CLASP / BASS](Alternating Learning Approach for Variational Networks and Undersampling Pattern) | 2022 | [Link](https://arxiv.org/abs/2110.14703) | Yes | Alternates between BASS-based sampling and variational network learning for joint optimization. |
| **Deep-Learning-Based Optimization of the Under-Sampling Pattern (LOUPE)** | 2020 | [Link](https://arxiv.org/abs/1907.11374) | Yes | End-to-end framework that jointly optimizes under-sampling pattern and reconstruction in a single network. |
| **OEDIPUS: An Experiment Design Framework for Sparsity-Constrained MRI** | 2019 | [Link](https://arxiv.org/abs/1805.00524) | No | Deterministic sampling via the Cramér-Rao bound, adapted to coil geometry, anatomy, and contrast. |
| **J-MoDL: Joint Model-Based Deep Learning for Optimized Sampling and Reconstruction** | 2020 | [Link](https://arxiv.org/abs/1911.02945) | Yes | Continuous optimization of sampling locations via non-uniform Fourier transform within a deep unrolled network. |
| **AutoSamp: Autoencoding k-space Sampling via Variational Information Maximization for 3D MRI** | 2024 | [Link](https://arxiv.org/abs/2306.02888) | Yes | Variational information maximization for joint sampling and reconstruction on non-Cartesian 3D trajectories. |
| **Single-Pass Object-Adaptive Data Undersampling and Reconstruction** | 2022 | [Link](https://arxiv.org/abs/2111.09212) | Yes | CNN sampler (MNet) predicts object-specific k-space masks in one pass from low-frequency data. |
| **End-to-End Sequential Sampling and Reconstruction for MR Imaging (SeqMRI)** | 2021 | [Link](https://arxiv.org/abs/2105.06460) | Yes | Fully differentiable policy that adaptively selects k-space points during acquisition based on intermediate reconstructions. |

### BibTeX

```bibtex
@article{zibetti2021fast,
  title={Fast data-driven learning of parallel {MRI} sampling patterns for large scale problems},
  author={Zibetti, Marcelo V. W. and Herman, Gregory T. and Regatte, Ravinder R.},
  journal={Scientific Reports},
  volume={11},
  pages={19312},
  year={2021},
  publisher={Nature Publishing Group},
  doi={10.1038/s41598-021-97995-w}
}

@article{zibetti2022alternating,
  title={Alternating learning approach for variational networks and undersampling pattern in parallel {MRI} applications},
  author={Zibetti, Marcelo V. W. and Knoll, Florian and Regatte, Ravinder R.},
  journal={IEEE Transactions on Computational Imaging},
  volume={8},
  pages={449--461},
  year={2022},
  publisher={IEEE},
  doi={10.1109/TCI.2022.3176129},
  eprint={2110.14703},
  archivePrefix={arXiv}
}

@article{bahadir2020deep,
  title={Deep-learning-based optimization of the under-sampling pattern in {MRI}},
  author={Bahadir, Cagla D. and Wang, Alan Q. and Dalca, Adrian V. and Sabuncu, Mert R.},
  journal={IEEE Transactions on Computational Imaging},
  volume={6},
  pages={1139--1152},
  year={2020},
  publisher={IEEE},
  doi={10.1109/TCI.2020.3004094},
  eprint={1907.11374},
  archivePrefix={arXiv}
}

@article{haldar2019oedipus,
  title={{OEDIPUS}: an experiment design framework for sparsity-constrained {MRI}},
  author={Haldar, Justin P. and Kim, Daeun},
  journal={IEEE Transactions on Medical Imaging},
  volume={38},
  number={11},
  pages={2524--2534},
  year={2019},
  publisher={IEEE},
  doi={10.1109/TMI.2019.2896180},
  eprint={1805.00524},
  archivePrefix={arXiv}
}

@article{aggarwal2020jmodl,
  title={{J-MoDL}: Joint model-based deep learning for optimized sampling and reconstruction},
  author={Aggarwal, Hemant Kumar and Jacob, Michael},
  journal={IEEE Journal of Selected Topics in Signal Processing},
  volume={14},
  number={6},
  pages={1068--1081},
  year={2020},
  publisher={IEEE},
  doi={10.1109/JSTSP.2020.3004094},
  eprint={1911.02945},
  archivePrefix={arXiv}
}

@article{alkan2024autosamp,
  title={{AutoSamp}: Autoencoding k-space sampling via variational information maximization for 3D {MRI}},
  author={Alkan, Cagan and Mardani, Morteza and Liao, Congyu and Li, Zhitao and Vasanawala, Shreyas S and Pauly, John M},
  journal={IEEE Transactions on Medical Imaging},
  year={2024},
  publisher={IEEE},
  doi={10.1109/TMI.2024.3443292}
}

@article{huang2022singlepass,
  title={Single-pass object-adaptive data undersampling and reconstruction for {MRI}},
  author={Huang, Zhishen and Ravishankar, Saiprasad},
  journal={IEEE Transactions on Computational Imaging},
  volume={8},
  pages={333--345},
  year={2022},
  publisher={IEEE},
  doi={10.1109/TCI.2022.3167454},
  eprint={2111.09212},
  archivePrefix={arXiv}
}

@article{yin2021endtoend,
  title={End-to-End Sequential Sampling and Reconstruction for {MR} Imaging},
  author={Yin, Tianwei and Wu, Zihui and Sun, He and Dalca, Adrian V. and Yue, Yisong and Bouman, Katherine L.},
  journal={arXiv preprint arXiv:2105.06460},
  year={2021}
}
```

- **Code:**
  - LOUPE: [github.com/cagladbahadir/LOUPE](https://github.com/cagladbahadir/LOUPE)
  - J-MoDL: [github.com/hkaggarwal/J-MoDL](https://github.com/hkaggarwal/J-MoDL)
  - AutoSamp: [github.com/alkanc/AutoSamp](https://github.com/alkanc/AutoSamp)
  - MNet: [github.com/zhishenhuang/mri](https://github.com/zhishenhuang/mri)
  - CLASP: [cai2r.net/resources/combined-learning-of-accelerated-mri-sampling-and-reconstruction](https://cai2r.net/resources/combined-learning-of-accelerated-mri-sampling-and-reconstruction)
  - All others: Not publicly available

---

## 3. Reinforcement Learning Based Methods

| Paper | Year | Paper Link | Recon Learned | Key Contribution |
|---|---|---|---|---|
| **Experimental Design for MRI by Greedy Policy Search** | 2020 | [Link](https://proceedings.neurips.cc/paper/2020/hash/daed210307f1dbc6f1dd9551408d999f-Abstract.html) | No | Greedy policy search for MRI experimental design, outperforming non-greedy gradients by lower variance. |
| **Active MR k-space Sampling with Reinforcement Learning** | 2020 | [Link](https://arxiv.org/abs/2007.10469) | No | RL-based sequential acquisition that adaptively selects k-space points given a fixed reconstruction model. |

### BibTeX

```bibtex
@inproceedings{bakker2020experimental,
  title={Experimental design for {MRI} by greedy policy search},
  author={Bakker, Tim and Hoof, Herke van and Welling, Max},
  booktitle={Advances in Neural Information Processing Systems},
  volume={33},
  pages={13347--13358},
  year={2020}
}

@inproceedings{pineda2020active,
  title={Active {MR} k-space sampling with reinforcement learning},
  author={Pineda, Luis and Basu, Sumana and Romero, Adriana and Calandra, Roberto and Drozdzal, Michal},
  booktitle={International Conference on Medical Image Computing and Computer-Assisted Intervention},
  pages={23--33},
  year={2020},
  publisher={Springer},
  doi={10.1007/978-3-030-59713-9_3},
  eprint={2007.10469},
  archivePrefix={arXiv}
}
```

- **Code:**
  - SeqMRI (also RL-based, see Data-Driven section): [github.com/tianweiy/SeqMRI](https://github.com/tianweiy/SeqMRI)
  - ActiveMRI: [github.com/facebookresearch/active-mri-acquisition](https://github.com/facebookresearch/active-mri-acquisition)
  - All others: Not publicly available

---

## 4. Sampling Patterns & Utilities

| Paper | Year | Paper Link | Notes |
|---|---|---|---|
| **Poisson-Disc Sampling** | — | — | N-dimensional MATLAB utility ensuring minimum point separation; widely used as VD+PD baseline. |

- **Code:** [github.com/mohakpatel/Poisson-Disc-Sampling](https://github.com/mohakpatel/Poisson-Disc-Sampling)
