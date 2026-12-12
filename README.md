# FreeLong

### Far, Not Just Long: What Limits Long-Context Speculative Decoding

[![arXiv](https://img.shields.io/badge/arXiv-2612.03576-b31b1b.svg)](https://arxiv.org/abs/2612.03576)
[![Project page](https://img.shields.io/badge/Project-page-2f6fe4.svg)](https://tuda-hwai.github.io/projects/FreeLong/)

Xiaolin Lin<sup>1</sup>, Kai-Chiang Wu<sup>2</sup>, Freddy Gabbay<sup>3</sup>, Shaoyi Huang<sup>4</sup>, Bing Li<sup>5</sup>, Grace Li Zhang<sup>1</sup>

<sup>1</sup>TU Darmstadt, <sup>2</sup>NYCU, <sup>3</sup>The Hebrew University of Jerusalem, <sup>4</sup>Stevens Institute of Technology, <sup>5</sup>TU Ilmenau

> **Code coming soon.** We will release the code in this repository once the paper is accepted.

![Figure 1 of the paper](assets/teaser.png)

Speculative drafters lose acceptance on long inputs. The main reason is **distance**: the text a drafter needs lies farther back than it met in training or can attend to. **FreeLong** lets the target pick that text and moves it close, **without training and without changing the output**.

On RULER at 32K, FreeLong lifts Qwen3-4B DFlash from 1.67 to 4.03 tokens per step, and across ten released drafters it decodes 1.6–6.6× faster than the target alone in SGLang.

## Method

![Figure 5 of the paper: the method](assets/method.png)

*Figure 5 of the paper.* FreeLong moves the needed text into the drafter's effective range. Four semantic retrieval heads (SRHs) of one target layer score the input's sentences. The best sentences, two more copies of the best three, and the 512 most recent tokens form the working set, whose positions are renumbered from 0. In this real step (target Qwen3-4B, drafter DFlash), the needed sentence starts at position 19,735 of the input, 12,814 tokens back and beyond R; the working set places it 535 tokens back (position 1,513), within R. Over the whole answer, τ rises from 1.60 with the original drafter to 4.30 with FreeLong.

More results and an animated walk-through of the method are on the [project page](https://tuda-hwai.github.io/projects/FreeLong/).

## Citation

```bibtex
@misc{lin2026far,
  title         = {{Far, Not Just Long}: What Limits Long-Context Speculative Decoding},
  author        = {Lin, Xiaolin and Wu, Kai-Chiang and Gabbay, Freddy and Huang, Shaoyi and Li, Bing and Zhang, Grace Li},
  year          = {2026},
  eprint        = {2612.03576},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2612.03576}
}
```
