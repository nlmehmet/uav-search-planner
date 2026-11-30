# UAV Search Planner — Civilian Search Simulation

An educational multi-agent search simulation for understanding uncertainty in civilian search-and-rescue scenarios. This is a synthetic grid-world study, not an operational flight, surveillance or mission system.

[Original Turkish project documentation and recorded experiments](README.tr.md)

![Synthetic search visualization](results/search_demo.gif)

## Research question

How do different search policies behave in an abstract simulation when prior information is uncertain? The project compares existing baseline policies and illustrates why assumptions about prior information matter when interpreting simulation results.

## Repository evidence

- Existing synthetic benchmark results: [benchmark.csv](results/benchmark.csv).
- Existing visualizations: [detection distribution](results/detection_cdf_2uav.png) and [comparison plot](results/median_vs_uavs.png).
- Python implementation and existing unit tests under `src/` and `tests/`.

The recorded experiments are historical simulation evidence, not independently replicated field results.

## Development and verification

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q tests/test_world.py
```

The basic world tests check probability normalization and abstract observation consistency. The original project contains additional simulation tests and experiments. No operational capabilities or planning algorithms are changed by this documentation update.

## Limitations

The synthetic environment omits physical flight dynamics, terrain, weather, battery constraints, communications, obstacles and false-positive sensing. Results cannot be generalized to real search operations. Real-world civilian deployment would require independent safety, privacy and regulatory evaluation. No repository license has been selected.
