# NoSA: Native Dots Sparse Attention

[Read the paper on alphaXiv](https://www.alphaxiv.org/abs/2612.nosa-native-dots-sparse-attention)

Fanxu Meng, Cheng Qin, Zhuo Xia, and Taosong Fang

## Method

![DSA and NoSA indexer training, with forward and backward paths](figures/architecture.png)

**Figure 1.** DSA trains the indexer by distilling attention weights. NoSA adds the selected indexer scores to each head’s attention logits so the language modeling loss trains the indexer directly.

## Main Results

![Comparison of six models on nine metrics after training on 100B tokens](figures/results.png)

**Figure 2.** After 100B training tokens, NoSA leads on all three long-context benchmarks, scoring 80.16 on RULER, 26.03 on MRCR v2, and 28.63 on LongBench v2. Bold values mark the best result in each panel. Vertical axes start above zero.

## Citation

If you use NoSA in your research, please cite our paper.

```bibtex
@misc{2612.nosa-native-dots-sparse-attention,
  title={NoSA: Native Dots Sparse Attention},
  author={Fanxu Meng and Cheng Qin and Zhuo Xia and Taosong Fang},
  year={2026},
  publisher={alphaXiv},
  url={https://www.alphaxiv.org/abs/2612.nosa-native-dots-sparse-attention},
}
```
