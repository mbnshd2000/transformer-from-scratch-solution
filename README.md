# Transformer From Scratch: Exercises and Solutions

An educational implementation of an encoder–decoder Transformer in PyTorch for English to German translation.

## Notebooks

| Notebook | Description |
| --- | --- |
| [Transformers Question.ipynb](Transformers%20Question.ipynb) | Original exercise notebook with TODOs |
| [Transformers Question Solved.ipynb](Transformers%20Question%20Solved.ipynb) | Completed exercises and four additional experiments |

## Topics

1. Positional encoding and scaled dot product attention
2. Multihead attention, feed forward networks and residual normalization
3. Encoder, decoder and causal masking
4. Teacher forcing, training and validation
5. Greedy decoding and beam search
6. Experiments with attention heads, causal mask removal and additional training epochs

## How to run

Open the solved notebook in Jupyter or Google Colab. Use Python with PyTorch, NumPy, Matplotlib and Hugging Face Datasets. A GPU is recommended. Run the cells in order; the notebook downloads the OPUS Books English–German dataset. The extra training exercise runs three epochs and compares validation translations before and after training. To compare an already trained baseline with extra training, first run the training routine for a few epochs after defining `run_epoch`.

This is a small educational model, not a production translation system.

## Attribution

The original assignment and starter notebook were not authored by the repository owner. Their original author and license are unknown. The repository owner completed the solutions. Existing references are retained; no ownership of the original exercise or permission to redistribute its material is claimed. No blanket license is applied to the original assignment.

## References

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [OPUS Books dataset](https://huggingface.co/datasets/Helsinki-NLP/opus_books)
