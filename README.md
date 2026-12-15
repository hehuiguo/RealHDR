<img src="assets/logo.png" align="left" width="165" alt="RealHDR Logo" />

<h3>RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration</h3>

<p>
  <strong>Huiguo He</strong><sup>1</sup>,&nbsp;
  <strong>Ruixiang Ji</strong><sup>1</sup>,&nbsp;
  <strong>Jiantao Zhang</strong><sup>1</sup>,&nbsp;
  <strong>Cheng Da</strong><sup>2</sup>,&nbsp;
  <strong>Kai Wu</strong><sup>2</sup>,&nbsp;
  <strong>Lianwen Jin</strong><sup>1*</sup><br/>
  <sup>1</sup>South China University of Technology &nbsp;&middot;&nbsp;
  <sup>2</sup>Kolors Team, KlingAI Research
</p>

<p>
  <img src="https://img.shields.io/badge/Venue-AAAI%202027-1E40AF?style=for-the-badge" height="22" alt="AAAI 2027"/>&nbsp;&nbsp;&nbsp;
  <a href="https://arxiv.org/abs/2612.17201"><img src="https://img.shields.io/badge/arXiv-2612.17201-B91C1C?style=for-the-badge&logo=arxiv&logoColor=white" height="22" alt="arXiv 2612.17201"/></a>&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/Dataset-Soon-D97706?style=for-the-badge&logo=huggingface&logoColor=white" height="22" alt="Dataset Soon"/>&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/Checkpoints-Soon-0F766E?style=for-the-badge&logo=github&logoColor=white" height="22" alt="Checkpoints Soon"/>
</p>

---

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
@inproceedings{realhdr,
  title     = {{RealHDR}: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration},
  author    = {He, Huiguo and Ji, Ruixiang and Zhang, Jiantao and Da, Cheng and Wu, Kai and Jin, Lianwen},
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
