# MFDNN Project

Final project for **MFDNN (Mathematical Foundations of Deep Neural Network)**.

How well does attention retrieve a value when the number of key–value pairs grows? This project compares softmax and linear attention in the same single-block Transformer. The models train on 8 pairs and are tested on 8, 16, and 32 pairs. A separate CPU benchmark measures how attention runtime changes with sequence length.

[Read the report (PDF)](./Project5_2024-10297_DonghyunKim.pdf) · [View the notebook](./Project5_2024-10297_DonghyunKim.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/joshua2031/MFDNN-Project/blob/main/Project5_2024-10297_DonghyunKim.ipynb)

## Reproduce the experiments

Open the notebook in Google Colab and select **Runtime → Run all**. The notebook generates the data, trains both attention variants with Adam and Muon across three seeds, and plots retrieval accuracy and timing results. No external dataset is required.
