# Two-View LSH for Scalable Product Duplicate Detection

Code for the paper *Two-View Locality-Sensitive Hashing for Scalable Product Duplicate Detection*

2V-LSH finds duplicate televisions across four Web shops without comparing every pair. Each product is described in two ways, called views: the model words in its title, and its specifications as `attribute=value` tokens such as `size=60` and `hz=60`. Each view has its own minhash signatures and LSH index. Candidate pairs from either view are classified with a Random Forest and grouped with complete-linkage clustering. The MSMP+ representation is run through the same steps as a benchmark.

## Files

- `lsh_duplicate_detection_final.ipynb`: the complete code. Each section starts with a short explanation.
- `TVs-all-merged.json`: the data set (1624 televisions from Amazon, Newegg, Best Buy and TheNerds).
- `results.pdf`: Figure 1 in the paper (PQ, PC, F1* and F1 against the fraction of comparisons).

## Structure of the notebook

1. Load the data
2. Cleaning
3. Title view
4. Attribute view
5. Benchmark: MSMP+ representation
6. Size of the representations
7. Minhashing
8. LSH
9. Classifying the candidate pairs
10. Evaluation
11. Bootstraps
12. Results
13. Does the attribute view help?

## How to use

```
pip install numpy pandas matplotlib scikit-learn scipy jupyter
jupyter notebook lsh_duplicate_detection_final.ipynb
```

Keep `TVs-all-merged.json` in the same folder as the notebook and run all cells. The random seeds are fixed, so the results match the paper.
