# supply-chain-network-optimization
Prescriptive analytics and data governance case study optimizing multi-tier depot routing and constrained supplier blending, complete with data dictionaries and executive memos.

# Multi-Tier Supply Chain & Constrained Procurement Optimization

> **Executive Summary:** An end-to-end prescriptive analytics and data governance case study solving multi-echelon depot distribution (**$541,000 optimal freight cost**) and constrained multi-vendor procurement blending (**$73.27M optimal material spend** across **1.225M tons**).

---

## 1. Situation
Industrial, marine, and defense sustainment operations depend on moving critical materials from multiple suppliers through regional transfer depots to end operational sites. Without structured data governance and mathematical optimization, organizations face two costly operational risks:
1. **Inefficient Network Routing:** Overpaying for freight when shipping across multi-tier distribution networks with uneven depot throughput capacities and direct-to-site options.
2. **Suboptimal Vendor Selection:** Inflating procurement budgets by disqualifying low-cost suppliers whose raw materials fall slightly below strict technical quality specifications, rather than blending inventory across vendors.

---

## 2. Task
Design a repeatable, auditable analytics workflow—without relying on manual spreadsheet guesswork—to solve two interconnected logistics challenges:
* **Part A (Distribution Network Routing):** Satisfy **430,000 tons** of demand across **6 terminal sites** from **2 supply hubs** and **4 intermediate transfer depots** at the lowest possible freight cost while respecting facility throughput limits.
* **Part B (Constrained Multi-Vendor Procurement):** Procure **1,225,000 tons** (`1,225 kilotons`) of raw material across **8 competing suppliers** at minimum cost while strictly enforcing:
  * **Technical Quality Specification:** Weighted average volatility **$\ge 19.0\%$**.
  * **Supply Continuity Hedge:** At least **$50.0\%$** sourced from union-certified suppliers.
  * **Receiving Infrastructure Caps:** Rail deliveries **$\le 650\text{ kilotons}$** and Truck deliveries **$\le 720\text{ kilotons}$**.
* **Deliverable Standard:** Document standardized data schemas, pre-solve validation rules, visual flow maps, and a jargon-free decision memo for leadership.

---

## 3. Approach

### Step 1: Data Governance & Pre-Solve Quality Assurance (QA)
Before building optimization models, raw vendor bids and freight cost matrices were standardized and audited (documented in [`docs/data_dictionary.md`](docs/data_dictionary.md)):
* **Unit Reconciliation:** Standardized all volume inputs to `tons` (Part A) and `kilotons` (`1 kiloton = 1,000 tons`, Part B) to prevent scale mismatches.
* **Infeasible Lane Masking:** Filtered out unavailable origin-depot-site routes (`NULL` entries) so the solver never treats missing lanes as zero-cost paths.
* **Feasibility Verification:** Confirmed aggregate supply and depot capacities exceeded site demand prior to optimization.

### Step 2: Prescriptive Linear Optimization Modeling
Formulated two linear programming (LP) models (`Python / Gurobipy` and `Excel Solver`) to guarantee globally optimal solutions:
* **Distribution Model:** Minimized total shipping cost subject to hub supply limits, exact site demand fulfillment, depot flow conservation ($\text{Inbound} = \text{Outbound}$), and depot throughput caps.
* **Procurement Blending Model:** Linearized the technical quality requirement ($\sum (v_s - 19.0)q_s \ge 0$) so lower-cost, lower-volatility bids could be blended with higher-volatility bids to hit exact engineering specs at minimum cost.

### Step 3: Post-Solve Auditing & Executive Translation
Verified mass-balance conservation (`< 1e-6` numerical tolerance) and translated binding constraints into plain-English recommendations for non-technical decision-makers ([`docs/executive_decision_memo.md`](docs/executive_decision_memo.md)).

```mermaid
flowchart LR
    A["Raw Freight & Bid Tables"] --> B["Schema & Unit QA"]
    B --> C["Linear Optimization"]
    C --> D["Mass-Balance Audit"]
    D --> E["Executive Memo & Visuals"]
```

---

## 4. Result

### Part A: Multi-Tier Distribution Network (Total Freight Cost: **$541,000**)
Solved in 7 simplex iterations (`0.02s`), achieving an average freight cost of **$1.26/ton** across **430,000 tons**:

| Origin | Destination | Route Type | Optimal Volume (Tons) | Unit Cost ($/Ton) | Lane Cost ($) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| Hub Alpha | Site S1 | Direct | 100,000 | $1.20 | $120,000 |
| Hub Alpha | Site S6 | Direct | 40,000 | $1.20 | $48,000 |
| Hub Beta | Depot Central | Hub → Depot | 100,000 | $0.50 | $50,000 |
| Hub Beta | Depot East | Hub → Depot | 110,000 | $0.70 | $77,000 |
| Hub Beta | Depot South | Hub → Depot | 80,000 | $0.40 | $32,000 |
| Depot Central | Site S2 | Depot → Site | 20,000 | $0.70 | $14,000 |
| Depot Central | Site S4 | Depot → Site | 70,000 | $1.20 | $84,000 |
| Depot Central | Site S5 | Depot → Site | 10,000 | $0.70 | $7,000 |
| Depot East | Site S5 | Depot → Site | 110,000 | $0.70 | $77,000 |
| Depot South | Site S3 | Depot → Site | 80,000 | $0.40 | $32,000 |
| **Total Network** | **10 Active Lanes** | **Hybrid Routing** | **430,000** | **$1.26 (Avg)** | **$541,000** |

* **Key Insight:** Combining direct hub shipments (`140,000 tons` from Hub Alpha) with depot transfers (`290,000 tons` from Hub Beta) minimized handling fees while saturating **Depot Central (100%)** and **Depot South (100%)**.

### Part B: Constrained Vendor Procurement (Total Material Spend: **$73,267,500**)
Achieved an average cost of **$59.81/ton** across **5 selected vendors** while satisfying every technical and policy rule:

| Vendor | Bid ($/Ton) | Volatility (%) | Mode | Labor Status | Max Bid (kilotons) | Optimal Award (kilotons) | Total Spend ($) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Vendor A | $49.50 | 15% | Rail | Union | 300 | **55.0** | $2,722,500 |
| Vendor B | $50.00 | 16% | Truck | Union | 600 | **600.0** | $30,000,000 |
| Vendor C | $61.00 | 18% | Rail | Non-Union | 510 | **0.0** | $0 |
| Vendor D | $63.50 | 20% | Truck | Union | 655 | **20.0** | $1,270,000 |
| Vendor E | $66.50 | 21% | Truck | Non-Union | 575 | **100.0** | $6,650,000 |
| Vendor F | $71.00 | 22% | Truck | Union | 680 | **0.0** | $0 |
| Vendor G | $72.50 | 23% | Rail | Non-Union | 450 | **450.0** | $32,625,000 |
| Vendor H | $80.00 | 25% | Rail | Non-Union | 490 | **0.0** | $0 |
| **Total / Weighted** | **$59.81/ton** | **19.00%** | **505 Rail / 720 Truck** | **55.10% Union** | — | **1,225.0** | **$73,267,500** |

* **Key Insight:** Blending lower-volatility coal (`Vendors A & B`) with high-volatility coal (`Vendors D, E & G`) hit the **19.00% technical target** exactly while saving millions over high-volatility-only sourcing. **Truck receiving capacity (720/720 kilotons)** emerged as the primary infrastructure bottleneck.

*(Visual charts and network flow maps are available in [`visuals/`](visuals/).)*

---

## 5. Reflection
* **Data Hygiene Drives Model Trust:** Even a mathematically optimal model fails in practice if unit conversions (`tons` vs. `kilotons`) or unavailable transport lanes are poorly documented. Establishing a clear **Data Dictionary** and automated mass-balance checks proved just as critical as the solver itself.
* **Bottlenecks Guide Capital Planning:** Identifying **binding constraints**—such as Depot Central/South throughput limits and the 720-kiloton Truck receiving cap—gives operational leaders clear evidence on where infrastructure expansion yields immediate cost savings.
* **Future Enhancement:** In a production naval sustainment or crewing environment, this deterministic model could be extended with **sensitivity analysis (shadow prices)** and **stochastic lead-time scenarios** to stress-test supply plans against weather delays or vendor disruptions.

---

## Repository Contents
* `README.md` — STARR case study summary and verified results.
* `docs/data_dictionary.md` — Standardized field schemas, units, and QA validation rules.
* `docs/executive_decision_memo.md` — Plain-language briefing for operational leadership.
* `visuals/` — High-resolution capacity, allocation, and constraint audit charts.
