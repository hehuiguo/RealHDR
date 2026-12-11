<h1 align="center">RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration</h1>

<p align="center">
  <strong>Huiguo He</strong><sup>1</sup>,&nbsp;
  <strong>Ruixiang Ji</strong><sup>1</sup>,&nbsp;
  <strong>Jiantao Zhang</strong><sup>1</sup>,&nbsp;
  <strong>Cheng Da</strong><sup>2</sup>,&nbsp;
  <strong>Changqian Yu</strong><sup>2</sup>,&nbsp;
  <strong>Lianwen Jin</strong><sup>1*</sup><br/>
  <sup>1</sup>South China University of Technology &nbsp;&nbsp;&nbsp;
  <sup>2</sup>Kolors Team, KlingAI Research<br/>
  <sup>*</sup>Corresponding author
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Venue-AAAI%202027-0052cc?style=for-the-badge" alt="AAAI 2027"/>
  <a href="https://arxiv.org/abs/2612.17201"><img src="https://img.shields.io/badge/arXiv-2612.17201-b31b1b?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv 2612.17201"/></a>
  <img src="https://img.shields.io/badge/Dataset-Coming%20Soon-ff9d00?style=for-the-badge&logo=huggingface&logoColor=white" alt="Dataset Coming Soon"/>
  <img src="https://img.shields.io/badge/Checkpoints-Coming%20Soon-2ea44f?style=for-the-badge" alt="Checkpoints Coming Soon"/>
</p>

<p align="center">
  <img src="assets/teaser.png" width="100%" alt="Overview of RealHDR"/>
</p>

<p align="left">
  <em><strong>Overview of RealHDR.</strong> (Left) Our AIGC-based Realistic Degradation Synthesis (<strong>AIGC-RDS</strong>) matches the distribution of real historical documents more closely than rule-based pipelines, yielding the pixel-aligned <strong>RealDeg-11K</strong> dataset. (Right) Trained on RealDeg-11K, our Radical-Aware Diffusion Transformer (<strong>RA-DiT</strong>) recovers accurate historical character structures while preserving the original paper texture and ink appearance.</em>
</p>

---

> [!NOTE]
> **Release in Progress:** This is the official repository for **RealHDR** (accepted to **AAAI 2027**). We are currently organizing and verifying the inference/training code, pretrained checkpoints, and datasets (**RealDeg-11K** and **RealHDR-Bench**) for public release. Feel free to **Star** or **Watch** this repository for updates!

## 🚀 Release Plan

- [x] **Paper**: Release the [arXiv preprint](https://arxiv.org/abs/2612.17201) (extended version with full supplementary material).
- [ ] **Inference & Checkpoints**: Release inference code and pretrained **RealHDR** (`RA-DiT` + `SARE`) checkpoints.
- [ ] **Datasets & Benchmark**: Release **RealDeg-11K** (11,046 training + 1,000 synthetic test pairs) and **RealHDR-Bench** (340 genuinely damaged real-world crops).
- [ ] **Data Pipeline**: Release **AIGC-RDS** degradation synthesis, quality filtering, ODA, and DPCC scripts.
- [ ] **Training**: Release training code and configuration recipes.
- [ ] **Evaluation**: Release evaluation scripts and metrics (FID / KID / ACC).

## 📝 Citation

If you find **RealHDR**, **RealDeg-11K**, or **RealHDR-Bench** useful for your research, please consider citing our paper:

```bibtex
@inproceedings{he2027realhdr,
  title     = {{RealHDR}: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration},
  author    = {He, Huiguo and Ji, Ruixiang and Zhang, Jiantao and Da, Cheng and Yu, Changqian and Jin, Lianwen},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```

## 🙏 Acknowledgements

This project builds upon [FLUX.1-dev](https://github.com/black-forest-labs/flux), [CCR-CLIP](https://github.com/FudanVI/FudanOCR/tree/main/image-ids-CTR), and [HisDoc1B](https://github.com/SCUT-DLVCLab/HisDoc1B), and draws clean source pages from collections including [M5HisDoc](https://github.com/HCIILAB/M5HisDoc) and [MTHv2](https://github.com/HCIILAB/MTHv2_Datasets_Release). We also thank the High Performance Computing Platform at South China University of Technology and KlingAI for their support.

## ✉️ Contact

For questions regarding the paper, dataset, or code release, please open an issue or contact:

- Huiguo He (`hehuiguo@scut.edu.cn`)
- Lianwen Jin (`eelwjin@scut.edu.cn`)
