# Smartphone Warehouse Inventory Optimization Using Linear Programming

> A Master's-level Operations Research project applying Linear Programming to maximize warehouse profit and optimize smartphone inventory allocation under real-world constraints.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Team](#team)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Mathematical Formulation](#mathematical-formulation)
- [Algorithms](#algorithms)
- [Project Structure](#project-structure)
- [Setup & Usage](#setup--usage)
- [Results & Findings](#results--findings)
- [Visualizations](#visualizations)
- [Recommendations](#recommendations)
- [Conclusions](#conclusions)

---

## Project Overview

Warehouse managers of consumer electronics face a constant balancing act: stock too little and you miss sales, stock too much and holding costs eat your margins. This project tackles that exact problem by modeling a smartphone warehouse as a **Linear Programming (LP)** problem and solving it with two distinct optimization algorithms — the **Simplex Method** and the **Interior-Point Method**.

Using real inventory data spanning 2022–2024 across 12 smartphone models from brands including Apple, Samsung, Google, OnePlus, and Xiaomi, the LP model finds the optimal stock levels that:

- **Maximize** total warehouse profit
- **Respect** warehouse capacity limits (80% utilization cap)
- **Stay within** a $5,000 holding cost budget
- **Fit inside** a 10,000 m² storage space constraint

The project compares both solver methods side-by-side, producing concrete inventory actions (remove excess, reorder understock) and data-driven business recommendations.

---

## Team

| Name | Student ID |
|------|-----------|
| Alifka Iqbal Lazuardi R | AS24DXB010 |
| Kaleemulla Shahansha Arab | AS24DXB013 |
| Ronaldo Rajan Salamon | AS24DXB004 |

**Submitted:** February 5, 2025
**Course:** OPT — Optimization, Term 2 (Master's Program)

---

## Problem Statement

### Background

Smartphones are high-velocity consumer goods. Demand is seasonal, product lifecycles are short, and margins vary significantly across price tiers (budget, mid-range, flagship). A warehouse that stocks reactively — rather than optimally — will suffer from one or more of the following:

- Excess inventory tying up capital and space
- Stockouts on high-demand, high-profit items
- Holding costs that erode margins
- Misaligned reorder points that don't track demand

### Core Question

> **What is the optimal stock level for each smartphone model that maximizes warehouse profit, given capacity, cost, and space constraints?**

### Objectives

1. Formulate the inventory problem as a Linear Program
2. Implement and compare Simplex and Interior-Point solvers
3. Identify which products are overstocked vs. understocked
4. Produce actionable inventory adjustment recommendations

---

## Dataset

**File:** `Warehouse_smarphone_holding.xlsx`

### Overview

| Property | Value |
|----------|-------|
| Records | 30 rows |
| Features | 16 columns |
| Time Span | 2022 – 2024 |
| Products | 12 smartphone models |
| Brands | OnePlus, Samsung, Google, Xiaomi, Apple |
| Suppliers | Oppo, Samsung, Hon Hai, BYD, Foxconn |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| Year | Numeric | Transaction year |
| Month | Numeric | Transaction month |
| Supplier | Categorical | Manufacturing supplier |
| Serial Number | ID | Unique item identifier |
| Product Number | ID | Product code |
| Brand | Categorical | Smartphone brand |
| Item Name | Categorical | Specific model name |
| Item Description | Categorical | Tier: Budget / Mid-range / Flagship |
| Stock in Warehouse | Numeric | Current units in inventory |
| Holding Cost | Numeric | Cost per unit per period ($) |
| Demand Forecast | Numeric | Predicted demand (units) |
| Lead Time (days) | Numeric | Days from order to delivery |
| Order Quantity | Numeric | Units per order |
| Reorder Point | Numeric | Threshold to trigger reorder |
| Storage Space (m²) | Numeric | Physical space per unit |
| Warehouse Profit per Unit | Numeric | Profit margin per unit ($) |

### Product Catalog

| Model | Tier | Notes |
|-------|------|-------|
| Galaxy S23 Ultra | Flagship | Top profit contributor (14.4%) |
| OnePlus Nord 2 | Mid-range | Second largest profit share (13.8%) |
| OnePlus Nord CE 3 | Budget/Mid | Third (13.7%), prone to overstock |
| OnePlus 11 | Mid-range | 11.0% profit share |
| Redmi 10 | Budget | 10.8% profit share |
| Pixel 8 | Flagship | High demand (933 units), often understocked |
| Pixel 7 | Mid-range | Moderate demand |
| iPhone SE 2022 | Budget/Mid | 6.1% profit share |
| iPhone 14 Pro | Flagship | 5.9% profit share |
| Xiaomi 13 Pro | Flagship | Lowest demand (~117 units) |
| Redmi Note 12 | Budget | Very high demand (931 units), critical gap |

---

## Mathematical Formulation

### Decision Variables

Let $x_i$ = optimal stock level for product $i$, where $i = 1, 2, ..., n$ (n = 30 records)

### Objective Function

$$\text{Maximize } Z = \sum_{i=1}^{n} x_i \cdot p_i$$

Where $p_i$ is the warehouse profit per unit for product $i$.

### Constraints

| Constraint | Formula | Limit |
|------------|---------|-------|
| Warehouse Capacity | $\sum x_i \leq 0.8 \times \sum s_i$ | 80% of total current stock |
| Holding Cost | $\sum x_i \cdot h_i \leq 5{,}000$ | $5,000 budget cap |
| Storage Space | $\sum x_i \cdot a_i \leq 10{,}000$ | 10,000 m² |
| Non-negativity | $0 \leq x_i \leq s_i$ | Cannot exceed current physical stock |

Where:
- $s_i$ = current stock in warehouse for product $i$
- $h_i$ = holding cost per unit for product $i$
- $a_i$ = storage space per unit for product $i$

This is a **bounded linear program** — the upper bound on each decision variable is the current physical stock, ensuring the solution is grounded in real inventory levels.

---

## Algorithms

### Simplex Method

**Invented by:** George Dantzig, 1947
**Implemented via:** `scipy.optimize.linprog(..., method='simplex')`

The Simplex Method navigates the **edges** of the feasible polytope, moving from vertex to vertex in the direction of improving objective value until the optimum is reached.

```
Start at a feasible vertex
  While improving direction exists:
    Move along an edge to an adjacent vertex with better objective value
  Return current vertex as optimal solution
```

**Strengths:**
- Fast in practice for small-to-medium problems
- Simple to interpret and debug
- Warm-start capable

**Weaknesses:**
- Worst-case exponential time complexity
- Can cycle on degenerate problems

---

### Interior-Point Method (HiGHS)

**Invented by:** Narendra Karmarkar, 1984
**Implemented via:** `scipy.optimize.linprog(..., method='highs')`

Rather than traversing the boundary, the Interior-Point Method moves through the **interior** of the feasible region using logarithmic barrier functions that keep iterates away from constraint boundaries.

```
Start at an interior feasible point
  While not converged:
    Compute Newton step toward optimum using barrier function
    Move to new interior point
  Return converged point as optimal solution
```

**Strengths:**
- Polynomial-time complexity
- Better suited for large-scale and highly constrained problems
- More numerically robust on ill-conditioned problems

**Weaknesses:**
- Higher per-iteration cost than Simplex
- Less intuitive to inspect intermediate solutions

---

### Why Compare Both?

The two methods represent fundamentally different geometric strategies. For this dataset (30 records, 3 constraints), both should find the same global optimum — but comparing them validates results and illustrates the practical trade-offs relevant as warehouse data scales.

---

## Project Structure

```
Linear Programming/
│
├── optimization.py                  # Main Python script (exported from Colab)
├── Warehouse_smarphone_holding.xlsx # Dataset: 30 records × 16 features
├── LP Report.pdf                    # Full written report with analysis
├── LP ppt.pptx                      # Presentation slides
└── README.md                        # This file
```

---

## Setup & Usage

### Prerequisites

```bash
pip install numpy pandas matplotlib seaborn scipy plotly openpyxl
```

### Running the Script

The script was developed in **Google Colab**. To run it locally:

1. Clone or download this directory.
2. Open `optimization.py` and update the dataset path on line 19:

```python
# Change this:
df = pd.read_excel("/content/Warehouse_smarphone_holding.xlsx")

# To your local path, e.g.:
df = pd.read_excel("Warehouse_smarphone_holding.xlsx")
```

3. Run the script:

```bash
python optimization.py
```

### Expected Output

The script will print to console:

```
--- Decision-Making Analysis (Simplex Method) ---
Initial Total Profit: XXXXX.XX
Optimized Total Profit: XXXXX.XX
Accuracy Improvement: X.XX%
1. Reduce inventory by a total of X units to free up space.
   - [Item Name]: Remove X units
   ...
2. Prioritize storage for these high-profit items:
   ...
3. Optimize reordering strategies to prevent excessive holding costs:
   - Reorder a total of X units.
   ...
4. Adjust stock levels dynamically based on demand forecasts
   ...
5. Regularly update inventory data to refine optimization models.
```

Followed by identical output for the **Interior-Point Method**, then **7 visualizations**.

---

## Results & Findings

### Correlation Analysis

The correlation heatmap revealed several key relationships:

| Variable Pair | Correlation | Interpretation |
|--------------|-------------|----------------|
| Lead Time ↔ Profit per Unit | +0.37 | Longer, well-planned lead times correlate with higher margins |
| Storage Space ↔ Profit per Unit | +0.28 | Efficient space usage drives profitability |
| Stock ↔ Demand Forecast | **−0.014** | **Critical signal:** stock and demand are nearly uncorrelated |
| Order Quantity ↔ Demand Forecast | +0.24 | Weak alignment in ordering decisions |
| Stock ↔ Holding Cost | +0.064 | Holding costs driven by factors beyond stock volume alone |

The near-zero correlation between current stock and demand forecast is the most important finding in the analysis — it means the warehouse is **not stocking to demand**. This is the root cause of both overstock and understock situations simultaneously.

---

### Profitability Breakdown

| Product | Profit Share |
|---------|-------------|
| Galaxy S23 Ultra | 14.4% |
| OnePlus Nord 2 | 13.8% |
| OnePlus Nord CE 3 | 13.7% |
| OnePlus 11 | 11.0% |
| Redmi 10 | 10.8% |
| Pixel 8 | 8.4% |
| Pixel 7 | 6.7% |
| iPhone SE 2022 | 6.1% |
| iPhone 14 Pro | 5.9% |
| Xiaomi 13 Pro | 4.8% |
| Redmi Note 12 | 4.5% |

**The top 3 products alone contribute ~42% of total warehouse profit.** Stockouts on Galaxy S23 Ultra, OnePlus Nord 2, or OnePlus Nord CE 3 have an outsized negative impact on the warehouse's bottom line.

---

### Stock vs. Demand Gaps

The table below highlights the most critical inventory mismatches:

| Product | Current Stock | Demand Forecast | Gap | Action |
|---------|--------------|-----------------|-----|--------|
| Pixel 8 | ~352 | ~933 | −581 | **Urgent reorder** |
| Redmi Note 12 | ~112 | ~931 | −819 | **Urgent reorder** |
| Galaxy S23 Ultra | ~278 | ~902 | −624 | **Urgent reorder** |
| OnePlus Nord CE 3 | ~414 | ~153 | +261 | **Reduce stock** |

---

### Optimization Results

Both methods successfully solved the LP to optimality. Key outcomes:

- **Profit improvement** was realized in both cases relative to the pre-optimization state
- The Simplex method ran faster on this dataset size
- The Interior-Point (HiGHS) method produced comparable results with higher numerical robustness
- Both methods agreed on the direction of adjustments (which products to reduce vs. reorder), confirming the validity of the solution

**Simplex vs. Interior-Point comparison:**

| Metric | Simplex | Interior-Point |
|--------|---------|----------------|
| Solution Quality | Optimal | Optimal |
| Computation Speed | Faster | Slightly slower |
| Scalability | Limited | Better for large-scale |
| Numerical Robustness | Good | Higher |
| Recommended For | Current dataset size | Future larger datasets |

---

## Visualizations

The script generates 7 charts:

| # | Chart | Tool | Purpose |
|---|-------|------|---------|
| 1 | Correlation Heatmap | Seaborn | Reveals relationships between all numeric warehouse variables |
| 2 | Stock Levels Comparison (Interactive) | Plotly | Current vs. Simplex-optimized vs. Interior-optimized vs. Forecast |
| 3 | Inventory Level Comparison (Static) | Matplotlib | Current stock vs. demand forecast with value labels |
| 4 | Profitability Distribution | Plotly Pie | Profit share breakdown by product |
| 5 | Profit Before vs. After | Plotly Bar | Side-by-side profit comparison for both methods |
| 6 | Adjustments Overview — Simplex | Seaborn | Per-product stock removals (negative) and reorders (positive) |
| 7 | Adjustments Overview — Interior-Point | Seaborn | Same as above for Interior-Point method |

---

## Recommendations

Based on the optimization results and exploratory analysis, five strategic actions are recommended:

### 1. Reduce Excess Inventory Immediately
Overstocked products (most notably OnePlus Nord CE 3 with ~261 excess units) are consuming storage space and accumulating holding costs without contributing demand-driven value. Clearing this excess is the fastest lever to free up capacity.

### 2. Urgently Reorder High-Demand, High-Profit Items
Three products face both high demand forecasts **and** current stock deficits:
- **Galaxy S23 Ultra** (top profit contributor, ~624-unit gap)
- **Pixel 8** (high demand, ~581-unit gap)
- **Redmi Note 12** (very high demand, ~819-unit gap)

Stockouts on these items directly suppress realized profit.

### 3. Align Stock Levels to Demand Forecasts
The near-zero correlation (−0.014) between stock and demand is a systemic problem. Inventory decisions should be driven by updated demand forecasts, not historical stock inertia. Implementing a demand-driven replenishment model will close this gap over time.

### 4. Optimize Lead Time Planning
The moderate positive correlation (+0.37) between lead time and profit per unit suggests that products ordered with better planning (longer, deliberate lead times rather than emergency orders) achieve higher margins. Improve procurement planning cycles for the top 3–5 profit contributors.

### 5. Continuously Refresh the Model
This LP model is only as good as its inputs. Demand forecasts, holding costs, and profit margins change over time. A monthly re-run of the optimization with updated data will ensure decisions remain relevant and the model self-corrects as inventory dynamics shift.

---

## Conclusions

This project demonstrates that Linear Programming is a practical, effective tool for warehouse inventory optimization — even with a relatively small dataset. Key takeaways:

1. **LP works.** Both Simplex and Interior-Point methods identified optimal stock allocations that improve total warehouse profit relative to the current unoptimized state.

2. **The biggest inefficiency is the stock-demand disconnect.** A correlation of −0.014 between current stock and demand forecast means inventory decisions are essentially decoupled from market signals — fixing this has more impact than any algorithmic improvement.

3. **Portfolio concentration matters.** The top 3 products drive ~42% of profit. Resource allocation, reorder priority, and safety stock should be weighted accordingly.

4. **Both methods converge to the same answer at this scale.** Simplex is faster for the current 30-record dataset. Interior-Point becomes the better choice as the warehouse catalog expands.

5. **Optimization is a loop, not a one-time event.** The model's value compounds when re-run regularly with fresh data. Static optimization quickly becomes stale in a fast-moving product category like smartphones.

---

## References

- Dantzig, G.B. (1947). *Maximization of a Linear Function of Variables Subject to Linear Inequalities.* Activity Analysis of Production and Allocation.
- Karmarkar, N. (1984). *A New Polynomial-Time Algorithm for Linear Programming.* Combinatorica, 4(4), 373–395.
- SciPy Documentation: [`scipy.optimize.linprog`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html)
- Hillier, F.S. & Lieberman, G.J. (2015). *Introduction to Operations Research* (10th ed.). McGraw-Hill.
