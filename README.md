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
  <a href="https://huggingface.co/datasets/xiang2020/RealHDR-Dataset"><img src="https://img.shields.io/badge/Dataset-Available-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white" height="22" alt="Dataset available"/></a>&nbsp;&nbsp;&nbsp;
  <a href="https://huggingface.co/xiang2020/RealHDR-model"><img src="https://img.shields.io/badge/Model-Available-0F766E?style=for-the-badge&logo=huggingface&logoColor=white" height="22" alt="Model available"/></a>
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
> **Public release:** The official RealHDR dataset and the released model package are now available through Hugging Face. The model repository uses an automatic access form. Please read and accept its English research-use terms before downloading.

## 🔗 Project Resources

- **Paper:** [RealHDR on arXiv](https://arxiv.org/abs/2612.17201)
- **Dataset:** [xiang2020/RealHDR-Dataset](https://huggingface.co/datasets/xiang2020/RealHDR-Dataset)
- **Model:** [xiang2020/RealHDR-model](https://huggingface.co/xiang2020/RealHDR-model)
- **Copyright notice:** [COPYRIGHT.md](COPYRIGHT.md)

## 🚀 Release Status

- [x] **Paper:** Release the [arXiv preprint](https://arxiv.org/abs/2612.17201) with supplementary material.
- [x] **Datasets and benchmark:** Release the training, test, and benchmark directories through [RealHDR-Dataset](https://huggingface.co/datasets/xiang2020/RealHDR-Dataset).
- [x] **Inference checkpoint:** Release the model package through the gated [RealHDR-model](https://huggingface.co/xiang2020/RealHDR-model) repository.
- [ ] **Data pipeline:** Release AIGC-RDS degradation synthesis, quality filtering, ODA, and DPCC scripts.
- [ ] **Training:** Release training code and configuration recipes.
- [ ] **Evaluation:** Release evaluation scripts and metrics.

## © Copyright and Use

RealHDR project materials, including the dataset, annotations, masks, model weights, configuration files, and release documentation, are protected by the RealHDR project authors and other applicable rights holders. This GitHub page does not place those materials in the public domain or grant a blanket license.

The dataset and model have separate English research-use terms on Hugging Face. Use and redistribution must follow the [dataset terms](https://huggingface.co/datasets/xiang2020/RealHDR-Dataset/blob/main/LICENSE.md), the [model terms](https://huggingface.co/xiang2020/RealHDR-model/blob/main/LICENSE.md), and all applicable third-party licenses. FLUX.1-dev, CCR-CLIP, HisDoc1B, M5HisDoc, and MTHv2 retain their own licenses and source-specific conditions.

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
