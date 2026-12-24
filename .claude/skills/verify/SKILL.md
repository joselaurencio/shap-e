---
name: verify
description: Check a change in this repo actually works before calling it done
---

Try to break the change, don't just confirm it.

## Steps

1. `python -m compileall -q shap_e`
2. `pip install -e .` in a venv and import the changed module.

## Report

- what you ran and what it printed
- what you could not test: model sampling, which needs a GPU and downloaded weights
