# ML Zoomcamp 2026 — Homework 8 Setup (GitHub Codespaces)

Quick checklist to prepare your **GitHub Codespaces** environment before running `08-homework.ipynb`.

## 1. Create the Python 3.11 Environment & Install Dependencies

Open the Codespaces **bash** terminal in the project folder (where `requirements-cpu.txt` and `08-homework.ipynb` live).

### Create virtual environemnt using `uv`
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv --python 3.11 .venv
uv pip install --python .venv/bin/python --index-strategy unsafe-best-match -r requirements-cpu.txt ipykernel jupyter 
```

## 2. Register and Select the Jupyter Kernel

Register the `.venv` kernel so VS Code / Jupyter recognizes it:
```bash
.venv/bin/python -m ipykernel install --user --name mlzoomcamp-hw08 --display-name "Python 3.11 (ML Zoomcamp HW08)"
```

## 3. Activate the virtual environment and Run the notebook

Activate the environment:
```bash
$ source /{your_workspace_directory}/.venv/bin/activate
```

Open the notebook in web browser:
```bash
jupyter notebook
```

`Copy and paste` or `Ctrl + click` the given URLs directly.

## 4. Before You Click "Run All"

- **Dataset download:** Cell 2 downloads and verifies `data.zip` automatically in Python, so no manual download is required.
- **Runtime:** All 20 epochs run on CPU (`~20 minutes`). Keep the Codespaces tab active (or raise your Codespaces idle timeout above 30 minutes in GitHub settings) so the container doesn't suspend mid-training.