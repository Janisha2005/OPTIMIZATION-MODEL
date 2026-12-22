# Supply Chain Optimization Using Linear Programming

A mathematical optimization exercise that formulates a transportation allocation problem as a linear program and solves it with PuLP. The notebook aggregates supply, demand, and transportation cost data, defines shipment decision variables, and attempts to minimise total transportation cost.

## Problem statement

Determine how much product should be shipped from each supply location to each demand route while respecting supply limits and meeting route demand at minimum modeled transportation cost.

## Dataset

- File: `supply_chain_data.csv`
- Supply is derived from `Location` and `Stock levels`.
- Demand is derived from `Routes` and `Order quantities`.
- Transportation costs are read from `Location`, `Routes`, and `Costs`.

The dataset is included in the repository.

## Mathematical formulation

Let (x_{ij}) represent the quantity shipped from supply location (i) to demand route (j), and let (c_{ij}) be the recorded transportation cost.

The objective is to minimise:

[
min sum_i sum_j c_{ij}x_{ij}
]

Subject to supply constraints:

[
sum_j x_{ij} leq S_i
]

and demand constraints:

[
sum_i x_{ij} geq D_j
]

with non-negative shipment quantities. The notebook uses PuLP to express and solve this linear program.

## Current feasibility limitation

In the supplied dataset, the notebook's aggregate supply is 4,777 units while aggregate demand is 4,922 units. Total demand therefore exceeds total supply by 145 units. Under the current constraints, the model is infeasible: it cannot satisfy every demand requirement while respecting all supply limits.

The original notebook also builds its cost dictionary from rows without explicitly aggregating duplicate location-route pairs. If multiple rows exist for a pair, a later row can overwrite an earlier cost. The resulting objective may depend on row order.

Do not interpret the original notebook's output as a valid optimal shipping plan until these modelling issues are addressed. A revised maintenance branch explores explicit unmet-demand variables with a clearly labelled illustrative shortage penalty; that penalty is a modelling assumption, not a source-data business cost.

## Run locally

```bash
git clone https://github.com/Janisha2005/OPTIMIZATION-MODEL.git
cd OPTIMIZATION-MODEL
python -m venv .venv
# Activate the environment, then:
pip install pandas matplotlib "pulp[cbc]" jupyter
jupyter notebook
```

Open `Task4.ipynb` and run the cells in order. The notebook reads `supply_chain_data.csv` from the repository root.

## Technology

Python, Pandas, PuLP, CBC solver, Matplotlib, and Jupyter Notebook.

## Limitations

- The dataset represents a simplified exercise and may not capture real operational constraints.
- Aggregate demand exceeds aggregate supply in the supplied data.
- Cost aggregation and solver-status handling should be validated before interpreting any solution.
- The model does not include lead times, vehicle capacity, route networks, inventory holding cost, or contractual service-level rules.
- This is an educational optimization exercise, not a production logistics decision system.

## Internship context

CODTECH IT Solutions · Data Science Internship.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha)
