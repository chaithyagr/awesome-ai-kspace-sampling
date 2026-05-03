# awesome-ai-kspace-sampling

A curated list of implementations of AI driven k-space sampling techniques.

---

## 1. Power-Spectrum Based Adaptive Sampling

### Knoll et al. -- Adapted Random Sampling Patterns for Accelerated MRI

MAGMA, 2011. Generates sampling patterns using power spectra of reference image datasets without parameter tuning.

- **Paper:** https://link.springer.com/article/10.1007/s10334-011-0256-4
- **BibTeX:**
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

### Zibetti et al. -- Fast Data-Driven Learning of Parallel MRI Sampling Patterns for Large Scale Problems

Nature Scientific Reports, 2021. Learns sampling patterns for parallel MRI using a data-driven approach that scales to large problems.

- **Paper:** https://www.nature.com/articles/s41598-021-97995-w
- **BibTeX:**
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
  ```
- **Code:** Not publicly available (experiments performed in MATLAB)

### Zibetti et al. -- Alternating Learning Approach for Variational Networks and Undersampling Pattern in Parallel MRI Applications (CLASP / BASS)

IEEE Transactions on Computational Imaging, 2022. A combined learning approach that alternates between improving the sampling pattern using **BASS** (bias-accelerated subset selection) and learning variational network reconstruction parameters.

- **Paper:** https://arxiv.org/abs/2110.14703
- **BibTeX:**
  ```bibtex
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
  ```
- **Code:** https://cai2r.net/resources/combined-learning-of-accelerated-mri-sampling-and-reconstruction/

---

### Bahadir et al. -- Deep-Learning-Based Optimization of the Under-Sampling Pattern in MRI

IEEE Transactions on Computational Imaging, 2020. Introduces **LOUPE** (Learning-based Optimization of the Under-sampling PattErn), an end-to-end framework that jointly optimizes the under-sampling pattern and reconstruction model.

- **Paper:** https://arxiv.org/abs/1907.11374
- **BibTeX:**
  ```bibtex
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
  ```
- **Code:** https://github.com/cagladbahadir/LOUPE

---

### Haladar & Kim -- OEDIPUS: An Experiment Design Framework for Sparsity-Constrained MRI

IEEE Transactions on Medical Imaging, 2019. A deterministic framework based on the Cram\'{e}r-Rao bound that automatically tailors sampling patterns to coil geometry, anatomy, and image contrast.

- **Paper:** https://arxiv.org/abs/1805.00524
- **BibTeX:**
  ```bibtex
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
  ```
- **Code:** Not publicly available

---

### Aggarwal & Jacob -- J-MoDL: Joint Model-Based Deep Learning for Optimized Sampling and Reconstruction

IEEE Journal of Selected Topics in Signal Processing, 2020. Proposes a continuous strategy to jointly optimize the sampling pattern and network parameters using a non-uniform Fourier transform with continuously defined sampling locations.

- **Paper:** https://arxiv.org/abs/1911.02945
- **BibTeX:**
  ```bibtex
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
  ```
- **Code:** https://github.com/hkaggarwal/J-MoDL

---

### Alkan et al. -- AutoSamp: Autoencoding k-space Sampling via Variational Information Maximization for 3D MRI

IEEE Transactions on Medical Imaging, 2024. Introduced a deep learning framework based on variational information maximization enabling joint optimization of sampling pattern and reconstruction for 3D MRI, supporting non-Cartesian trajectories.

- **Paper:** https://arxiv.org/abs/2306.02888
- **BibTeX:**
  ```bibtex
  @article{alkan2024autosamp,
    title={{AutoSamp}: Autoencoding k-space sampling via variational information maximization for 3D {MRI}},
    author={Alkan, Cagan and Mardani, Morteza and Liao, Congyu and Li, Zhitao and Vasanawala, Shreyas S and Pauly, John M},
    journal={IEEE Transactions on Medical Imaging},
    year={2024},
    publisher={IEEE},
    doi={10.1109/TMI.2024.3443292}
  }
  ```
- **Code:** https://github.com/alkanc/AutoSamp

---

### Huang & Ravishankar -- Single-Pass Object-Adaptive Data Undersampling and Reconstruction for MRI

IEEE Transactions on Computational Imaging, 2022. Proposes **MNet**, a CNN-based data-driven sampler that provides object-specific sampling patterns adaptive to each scanned object in a single pass, with a mask-backward training procedure.

- **Paper:** https://arxiv.org/abs/2111.09212
- **BibTeX:**
  ```bibtex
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
  ```
- **Code:** https://github.com/zhishenhuang/mri

---

### Yin et al. -- End-to-End Sequential Sampling and Reconstruction for MR Imaging

arXiv, 2021 (ML4H 2021). Proposes a fully differentiable framework that jointly learns a sequential sampling policy simultaneously with a reconstruction strategy, leveraging the sequential nature of MRI measurements to adapt during acquisition.

- **Paper:** https://arxiv.org/abs/2105.06460
- **BibTeX:**
  ```bibtex
  @article{yin2021endtoend,
    title={End-to-End Sequential Sampling and Reconstruction for {MR} Imaging},
    author={Yin, Tianwei and Wu, Zihui and Sun, He and Dalca, Adrian V. and Yue, Yisong and Bouman, Katherine L.},
    journal={arXiv preprint arXiv:2105.06460},
    year={2021}
  }
  ```
- **Code:** https://github.com/tianweiy/SeqMRI

---

## 3. Reinforcement Learning Based Methods

### Bakker et al. -- Experimental Design for MRI by Greedy Policy Search

NeurIPS, 2020. Explores learning experimental design strategies for accelerated MRI with policy gradient methods. Surprisingly, a simple greedy approximation of the objective performs on-par with the more general non-greedy approach.

- **Paper:** https://proceedings.neurips.cc/paper/2020/hash/daed210307f1dbc6f1dd9551408d999f-Abstract.html
- **BibTeX:**
  ```bibtex
  @inproceedings{bakker2020experimental,
    title={Experimental design for {MRI} by greedy policy search},
    author={Bakker, Tim and Hoof, Herke van and Welling, Max},
    booktitle={Advances in Neural Information Processing Systems},
    volume={33},
    pages={13347--13358},
    year={2020}
  }
  ```
- **Code:** Not publicly available

---

### Pineda et al. -- Active MR k-space Sampling with Reinforcement Learning

MICCAI, 2020. Uses reinforcement learning for active MR k-space sampling, formulating the problem as a sequential decision process and proposing RL-based acquisition trajectories that significantly outperform state-of-the-art.

- **Paper:** https://arxiv.org/abs/2007.10469
- **BibTeX:**
  ```bibtex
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
- **Code:** https://github.com/facebookresearch/active-mri-acquisition

---

## 4. Sampling Patterns & Utilities

### Poisson-Disc Sampling

A widely-used sampling strategy in MRI that ensures a minimum separation distance between sampled k-space points while maintaining randomness. Relevant for VD+PD (Variable Density Poisson Disc) patterns used as baselines in many of the papers above.

- **Code (N-dimensional MATLAB):** https://github.com/mohakpatel/Poisson-Disc-Sampling

---

## Code Implementations Summary

| Method | Year | GitHub / Code |
|---|---|-|
| **LOUPE** (Bahadir et al.) | 2020 | https://github.com/cagladbahadir/LOUPE |
| **J-MoDL** (Aggarwal & Jacob) | 2020 | https://github.com/hkaggarwal/J-MoDL |
| **AutoSamp** (Alkan et al.) | 2024 | https://github.com/alkanc/AutoSamp |
| **MNet/CLASP** (Huang & Ravishankar) | 2022 | https://github.com/zhishenhuang/mri |
| **BASS/CLASP** (Zibetti et al.) | 2022 | https://cai2r.net/resources/combined-learning-of-accelerated-mri-sampling-and-reconstruction/ |
| **ActiveMRI** (Pineda et al.) | 2020 | https://github.com/facebookresearch/active-mri-acquisition |
| **SeqMRI** (Yin et al.) | 2021 | https://github.com/tianweiy/SeqMRI |
| **Poisson-Disc Sampling** | — | https://github.com/mohakpatel/Poisson-Disc-Sampling |
