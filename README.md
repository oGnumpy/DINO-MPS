# Different Evidence Needs Different Prompts: Role-Decoupled DINO-to-SAM Prompting for Training-Free Few-Shot Medical Segmentation

**Yingjie Xiang, Yuyao Yan\*, Xi Yang\***
Xi'an Jiaotong-Liverpool University, Suzhou, China
\* Corresponding authors

Accepted to **IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)**.

📄 [Paper (PDF)](paper/WACV_Yingjie.pdf)

## Abstract

Training-free few-shot medical image segmentation enables a new anatomical target to be specified by a single annotated slice without task-specific optimization. Its effectiveness, however, depends on converting pretrained visual representations into accurate spatial predictions. DINOv3 provides strong semantic correspondence, yet its candidate masks can be fragmented and spatially coarse, while SAM requires informative prompts for reliable segmentation. We observe that this fragmentation is structured: the dominant component provides stable geometric information, whereas the complete candidate preserves complementary semantic feature modes. Based on this insight, we present **DINO-MPS**, a training-free framework for the structured reuse of fragmented DINOv3 correspondence evidence. DINO-MPS retains native DINOv3 positional cues for anatomical localization and organizes the available evidence into complementary structural, foreground, and background prompts for frozen SAM refinement.

## Results

Mean Dice (%) under the standard 1-way 1-shot setting:

| Method | Abd-MRI | Abd-CT | Card-MRI |
|---|---|---|---|
| **DINO-MPS (ours)** | **80.03** | **75.22** | **77.40** |

DINO-MPS improves the native-feature DINOv3 candidates by 3.98–5.82 points and outperforms the published training-free method MAUP by 4.27–12.94 points.

## Code

Coming soon.

## Citation

```bibtex
@inproceedings{xiang2027dinomps,
  title     = {Different Evidence Needs Different Prompts: Role-Decoupled DINO-to-SAM Prompting for Training-Free Few-Shot Medical Segmentation},
  author    = {Xiang, Yingjie and Yan, Yuyao and Yang, Xi},
  booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
  year      = {2027}
}
```
