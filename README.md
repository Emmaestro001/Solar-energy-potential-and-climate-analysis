# Section 4 - Results (revised): notebook version

Contents
- `Section 4 - Results (revised).ipynb`  the complete analysis (all code is inside the notebook)
- `data/raw/`  the eight unedited NASA POWER monthly CSV files

To run (Anaconda, Mac)
1. Keep the notebook and the `data` folder together in one folder.
2. Open Anaconda Navigator > Jupyter Notebook, go to that folder and open the notebook
   (or in Terminal: `cd` to the folder, then `jupyter notebook`).
3. In the first code cell, remove the `#` before `%pip install pymannkendall openpyxl`, run it once, then choose Kernel > Restart.
4. Kernel > Restart & Run All (about two minutes).

Results appear in `outputs/tables/` and `outputs/figures/` next to the notebook.
Tested with Python 3.12 using pandas 2.2 / NumPy 1.26 / SciPy 1.13 / Matplotlib 3.8 and with newer versions; the outputs are identical.
