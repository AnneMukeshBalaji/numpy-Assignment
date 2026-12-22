# NumPy exercises for machine learning

[Open the notebook](Mukesh_Balaji_numpy.ipynb) to work through array shapes, vectorized operations and preprocessing. The exercises use arrays defined in the notebook, so you do not need a separate dataset.

## Try one exercise

Section C1 turns exam scores into pass/fail labels without a Python loop. The threshold is inclusive: a score of 40 passes.

```python
import numpy as np

scores = np.array([35, 45, 55, 30, 60])
labels = np.where(scores >= 40, "P", "F")
print(labels)
```

The notebook shows `['F' 'P' 'P' 'F' 'P']`. To check the boundary, change the first score to `40` and rerun the cell.

## Run the notebook

```bash
git clone https://github.com/AnneMukeshBalaji/numpy-Assignment.git
cd numpy-Assignment
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install numpy jupyterlab
python -m jupyterlab Mukesh_Balaji_numpy.ipynb
```

Use a Python 3 kernel and run the cells in order. Some cells contain written explanations rather than printed output.

## Where to start

| Section | Focus | Question to test your understanding |
| --- | --- | --- |
| A | Array fundamentals | When do `*` and `@` produce different results? |
| B | Output prediction | Which dimensions survive slicing or aggregation? |
| C | Vectorized code | How does `X @ w + b` produce one prediction per row? |
| D | Preprocessing and debugging | Which axis represents the batch in an RGB image array? |
| E | Scaling and classification | What happens when every value in one feature is identical? |

For a reproducibility check, rerun C6 from the line that initializes `default_rng(seed=42)`. It generates a `(10, 3)` array. In E1, try a constant column: the current min–max formula divides by the column range, which is zero in that case.
