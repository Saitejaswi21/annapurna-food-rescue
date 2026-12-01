# Annapurna — Save Food, Share Happiness

*Surplus Food Redistribution Matching (MoFPI) Platform*

An open-source Operations Research + AI platform that ingests unstructured surplus food alerts, matches commercial kitchens/banquets/hostels to NGOs under strict shelf-life and dietary constraints, optimizes capacitated pickup-and-delivery routes, and tracks avoided food waste in real time.

## Architecture

```mermaid
flowchart LR
    A["Unstructured Donor Alert<br/>(WhatsApp / SMS)"] --> B["AI Intake Engine<br/>(Gemini JSON + Offline Fallback)"]
    S["Seed / Live Donor & NGO Pool"] --> C["MILP Matching Engine<br/>(OR-Tools SCIP / CBC)"]
    B --> C
    C --> D["VRPTW Route Optimizer<br/>(OR-Tools Routing PDPTW)"]
    D --> E["Impact Analytics & SQLite Ledger<br/>(Meals, CO2e, INR Saved)"]
    D --> F["Streamlit Dashboard & Folium Map"]
    E --> F
```

## Mathematical Formulation

### 1. Donor-to-NGO Matching (MILP — `src/solver/matcher.py`)
- **Decision Variables:**
  - $x_{i,j} \ge 0$: kg allocated from batch $i$ to NGO $j$
  - $y_{i,j} \in \{0, 1\}$: active transfer indicator
- **Objective (Maximize):**
  $$\sum_{i,j} \left( w_i \cdot x_{i,j} - \alpha \cdot d_{i,j} \cdot y_{i,j} \right)$$
  where $w_i \in [1.0, 3.0]$ is the AI-estimated `spoilage_urgency_weight`, $d_{i,j}$ is Haversine distance (km), and $\alpha$ is the tunable distance-penalty weight.
- **Constraints:**
  - Supply limit: $\sum_j x_{i,j} \le \text{supply}_i$
  - NGO capacity: $\sum_i x_{i,j} \le \text{capacity}_j$
  - Minimum viable batch: $\text{min\_batch} \cdot y_{i,j} \le x_{i,j} \le \text{supply}_i \cdot y_{i,j}$
  - Dietary compatibility: $y_{i,j} = 0$ if `non_veg` batch & `veg_only` NGO
  - Shelf-life & time-window feasibility: arrival at NGO must precede $\min(\text{expiry\_time}_i, \text{ngo\_close}_j)$

### 2. Pickup & Delivery Routing (PDPTW / VRPTW — `src/solver/router.py`)
- **Dimensions:** Vehicle payload capacity (`0.1 kg` resolution) and time windows (pickup deadline, NGO receiving hours, food expiry ceiling, and `10 min` stop service buffer).
- **Precedence & Atomic Disjunctions:** Each matched allocation's pickup and drop-off share the same vehicle (`VehicleVar`), execute in strict order (`pickup <= dropoff`), and drop gracefully as an atomic pair if fleet capacity or shift windows are exceeded.

## Quickstart

```bash
# 1. Create and activate virtual environment
uv venv .venv --python 3.12
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Linux/macOS

# 2. Install dependencies
uv pip install -r requirements.txt

# 3. Optional: configure Gemini API key (works offline without it)
cp .env.example .env

# 4. Run full test suite
pytest

# 5. Launch Streamlit dashboard
streamlit run app.py
```
