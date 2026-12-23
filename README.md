# Low-Carbon Multi-Compartment Cold Chain Delivery with Slot Leasing and Slot Swapping

Parameter specification and benchmark instance data accompanying the manuscript.

## 1. Mathematical Model Parameters

| Parameter | Description | Value |
| :--- | :--- | :--- |
| $\lvert I \rvert$ (`nDC`) | Number of distribution centers (DCs) | 3 |
| $\lvert J \rvert$ (`nCust`) | Number of demand points (customers) | Real-world instance: 25; small-scale exact comparison instances: 5–50; large-scale benchmark and ablation instances: 25–200 |
| $\lvert P \rvert$ (`nZone`) | Number of temperature zones (product categories) | 3 (chilled / refrigerated / frozen) |
| $\lvert K \rvert$ (`Kpool`) | Own-fleet vehicle pool size | Real-world instance: 8 (2/3/3 across DCs); small-scale instances: 3–10; large-scale instances: 6–48 (per `instances.csv`) |
| $B_k$ (`Bcar`) | Fixed cost of activating vehicle $k$ | 150 RMB/vehicle |
| $Q$ (`Q`) | Rated total loading capacity of a vehicle | 600 kg |
| $Q_p$ (`Qp`) | Loading capacity of one compartment in temperature zone $p$ | 100 kg |
| $M_p$ (`Mp`) | Maximum number of compartments of temperature zone $p$ per vehicle | 2 |
| $N_{\max}$ (`Nmax`) | Maximum total number of compartments per vehicle | 6 |
| $us_{pk}$ (`us`) | Initial number of owned compartments of temperature zone $p$ on vehicle $k$ | 1 (initial configuration: 1/1/1 per vehicle) |
| $\lambda_f$ (`lamf`) | Unit fuel (diesel) price | 7.3 RMB/L |
| $\lambda_e$ (`lame`) | Unit carbon emission price | 0.07 RMB/kg (70 RMB/t) |
| $\psi$ (`psi`) | Fuel-to-carbon emission conversion factor | 2.621 kg $\mathrm{CO_2}$/L |
| $\beta_1$ (`b1`) | Engine module coefficient | $1.004 \times 10^{-3}\ \mathrm{L/min}$ |
| $\beta_2$ (`b2`) | Speed module coefficient | $1.265 \times 10^{-11}\ \mathrm{L\cdot min^2/m^3}$ (`1.265e-2 / 1e9` in meter units; equivalent to $1.265 \times 10^{-2}\ \mathrm{L\cdot min^2/km^3}$ in km units) |
| $\beta_3$ (`b3`) | Load module coefficient | $4.312 \times 10^{-7}\ \mathrm{L/(kg\cdot m)}$ (`4.312e-4 / 1e3` in meter units; equivalent to $4.312 \times 10^{-4}\ \mathrm{L/(kg\cdot km)}$ in km units) |
| $w_0$ (`w0`) | Empty vehicle weight | 1,930 kg |
| $\sigma_1$ (`sigma1`) | Refrigeration fuel consumption rate during driving | 3 L/h |
| $\sigma_2$ (`sigma2`) | Refrigeration fuel consumption rate during service | 6 L/h |
| $v$ (`v`) | Average travel speed of a vehicle | 800 m/min (48 km/h) |
| $d_{ij}$ | Distance from node $i$ to node $j$ | Computed from planar node coordinates per instance (unit: m) |
| $D$ (`Dmax`) | Maximum travel distance of a vehicle | 150,000 m (150 km) |
| $s_i$ | Service time at node $i$ | 0 min for DCs ($i \in I$); instance-specific for customers (10, 20, or 30 min in the real-world instance; see Table 6) |
| $E_j, L_j$ | Earliest and latest service start times at customer $j$ | Instance-specific (unit: min) |
| $q_{jp}$ | Demand of customer $j$ in temperature zone $p$ | Instance-specific (unit: kg) |
| $o_k$ | Home DC of vehicle $k$ | Assigned per `K_dc` in `instances.csv` |
| $b_j$ | Home DC of customer $j$ | Nearest-DC assignment per instance (customer 16 assigned to DC 2 via `home_fix` in the real-world instance) |
| $e_{pk}$ (`eOut`) | Unit revenue for leasing out one compartment of temperature zone $p$ | 10 RMB/slot (vehicle-independent, $e_{pk} = e_p = 10$) |
| $e'_{pk}$ (`eIn`) | Unit cost for leasing in one compartment of temperature zone $p$ | 15 RMB/slot (vehicle-independent, $e'_{pk} = e'_p = 15$) |
| $H_p^{\mathrm{in}}$ (`Hin`) | Maximum number of compartments of temperature zone $p$ that partner enterprises can lease in to the enterprise | (4, 4, 3) (chilled / refrigerated / frozen) |
| $G_p^{\mathrm{out}}$ (`Gout`) | Maximum number of compartments of temperature zone $p$ that partner enterprises can accept for lease-out | (8, 8, 8) (chilled / refrigerated / frozen) |
| $\Delta_p^{\mathrm{in}}$ (`Din`) | Maximum number of compartments of temperature zone $p$ that partner enterprises can provide in slot swapping | (2, 2, 1) (chilled / refrigerated / frozen) |
| $\Gamma_p^{\mathrm{out}}$ (`Gsw`) | Maximum number of compartments of temperature zone $p$ that the enterprise can swap out to partner enterprises | (8, 8, 8) (chilled / refrigerated / frozen) |
| $\chi$ (`chi`) | Minimum retention ratio of owned compartments | 0 (range $[0, 1]$) |
| $\bar{\alpha}_j$ (`alphaElig`) | Binary eligibility indicator for full delegation of customer $j$ | 0 (full delegation disabled across all test instances) |
| $\kappa$ (`kappa`) | Maximum number of customers eligible for full delegation | $\infty$ (i.e., $\lvert J \rvert$, unconstrained) |
| $\pi_j$ (`piDel`) | Fixed delegation fee when customer $j$ is fully delegated | 200 RMB/customer (default retained model parameter) |
| $M_T$ (`big_m`) | Sufficiently large constant in time-window constraints | $\max_{j \in J} L_j + \max_{i \in N} s_i + \max_{(i,j) \in A}(d_{ij}/v) - \min_{j \in J} E_j$ |
| `penUnserved` | Penalty per unserved customer in metaheuristic evaluation | $10^5$ per unserved customer |

## 2. RL-ALNS Algorithm Parameters

| Parameter | Description | Value |
| :--- | :--- | :--- |
| $I_{\mathrm{nom}}$ (`alnsMaxIter`) | Maximum (nominal) number of iterations under fixed-iteration stopping | 500 |
| `attempts` | Maximum construction trials for shared initial solution generation | 80 (early stop after 25 consecutive non-improving trials; random seed among the 2nd–4th nearest feasible customers from trial 2 onward) |
| `nD` / `nR` | Number of destroy / repair operators | 5 / 4 |
| $\omega_s$ | Demand-difference weight in Shaw relatedness removal | 30 |
| $\epsilon$ | Random noise factor in noisy greedy insertion | $\epsilon \sim U[-0.15, 0.15]$ (insertion increment multiplied by $1 + \epsilon$) |
| $G_Q$ (`qlGen`) | Number of iterations per Q-learning generation | 10 |
| $N_Q$ (`qlN`) | Decay interval (in generations) for variance baseline $B_{\mathrm{var}}^t$ | 10 |
| $\beta_Q$ (`qlBeta`) | Decay factor for variance baseline | 0.9 |
| $\alpha_Q$ (`qlAlpha`) | Q-learning learning rate | 0.1 |
| $\gamma_Q$ (`qlGamma`) | Q-learning discount factor | 0.9 |
| $\tau_Q$ (`qlTau`) | Softmax action-selection temperature | 0.3 (set to $10^6$ in ablation variant `w/o QL`) |
| $\varepsilon_Q$ (`qlEps`) | $\varepsilon$-greedy exploration probability | 0.1 |
| $\eta_{\min}$ (`alnsQmin`) | Minimum number of removed customers per destroy step | 2 |
| $\eta_0$ (`alnsQmax`) | Base upper bound on removed customers | 7 |
| $\rho_\eta$ (`rlQfrac`) | Scale factor for scale-adaptive upper removal bound | 0.5 ($`\eta_{\max}(\lvert J \rvert) = \max\lbrace \eta_{\min}, \min\lbrace \max\lbrace \eta_0, \mathrm{round}(\rho_\eta \lvert J \rvert) \rbrace, \lvert J \rvert \rbrace \rbrace`$; set to 0 in ablation variant `w/o ADI`) |
| $\bar{N}_L$ (`qlSizeLv`) | Maximum number of destruction intensity levels | 5 (active levels $`N_L = \min\lbrace \bar{N}_L, \eta_{\max} - \eta_{\min} + 1 \rbrace`$) |
| $T_0$ (`alnsT0rel`) | Initial temperature for SA acceptance criterion | $0.06 f(X_0)$ (relative factor 0.06) |
| $c_T$ (`alnsCool`) | Per-iteration cooling factor for SA acceptance criterion | 0.9998 |
| $T_{\min}$ (`Tmin`) | Minimum temperature threshold for reheating | $10^{-3}$ (reheated to $0.06 f(X^*)$ when $T < 10^{-3}$) |
| $N_{\mathrm{st}}$ (`qlStall`) | Consecutive non-improving generations triggering stagnation restart | 3 (set to 0 in ablation variant `w/o RS`) |
| $\rho_{\mathrm{rs}}$ (`qlRestartFrac`) | Random removal ratio during stagnation restart | 0.2 (removal count $`\eta_{\mathrm{rs}} = \max\lbrace 2, \mathrm{round}(\rho_{\mathrm{rs}} \lvert J \rvert) \rbrace`$, repaired via regret-2) |

## 3. Benchmark Algorithms, Exact Solver, and Experimental Control Parameters

| Parameter | Description | Value |
| :--- | :--- | :--- |
| `alnsMaxIter` (ALNS) | Maximum number of iterations for standard ALNS | 500 |
| $[\eta_{\min}, \eta_0]$ (ALNS) | Removal count range for standard ALNS | $[2, 7]$ (bounded by $\lvert J \rvert$) |
| `alnsT0rel` (ALNS) | Initial temperature ratio for standard ALNS | 0.06, i.e., $T_0 = 0.06 f(X_0)$ |
| `alnsCool` (ALNS) | Per-iteration cooling factor for standard ALNS | 0.9998 ($T_{\min} = 10^{-3}$) |
| `alnsSegLen` (ALNS) | Segment length for adaptive operator weight updates | 100 |
| `alnsRho` (ALNS) | Reaction factor for operator weight updates | 0.20 |
| `sig1` / `sig2` / `sig3` (ALNS) | Operator scores (new global best / improved current / accepted) | 33 / 9 / 3 |
| `nGen` (GA) | Maximum number of generations for GA | 500 |
| `popSize` (GA) | Population size for GA | 100 |
| $P_c$ (`pc`, GA) | Crossover rate (BCRC route crossover) | 0.8 |
| $P_m$ (`pm`, GA) | Mutation rate | 0.1 |
| `elite` (GA) | Number of elite individuals preserved per generation | 1 |
| `gaInitFrac` (GA) | Fraction of customers randomly removed and reinserted for initial population | 0.3 (30%) |
| `gaMutMax` (GA) | Maximum number of customers removed and reinserted per mutation | 3 (randomly drawn from 1–3) |
| `tsIter` (TS) | Maximum number of iterations for TS | 500 |
| `tabuLen` (TS) | Tabu tenure | 15 |
| `nbSize` (TS) | Number of candidate neighbors evaluated per iteration | 20 |
| `maxDet` (TS) | Maximum allowable deterioration relative to current solution | 0.05 (5%) |
| `pSwap` / `pRent` / `pExch` / remaining (TS, SA) | Selection probabilities for swap / relocate / similar-swap / intra-route 2-opt reversal | 0.50 / 0.10 / 0.15 / 0.25 |
| `saIter` (SA) | Number of temperature levels for SA | 500 |
| `saLen` (SA) | Markov chain length per temperature level | 20 |
| `saT0rel` (SA) | Initial relative temperature ratio for SA | 0.05 (at each temperature level, $`T = \tau f(X^*)`$ with $`\tau_0 = 0.05`$, so initially $`T_0 = 0.05 f(X_0)`$) |
| `saCool` (SA) | Cooling factor per temperature level for SA | 0.99 |
| Gurobi time limit | Maximum runtime per instance for Gurobi 13.0.2 | 3,600 s |
| `NRUNS` | Number of independent runs per instance | 20 |
| `BASE_SEED` | Base random seed (`twister`) | 20260909 (run $g$ uses seed $20260909 + g - 1$, $g = 1, \dots, 20$) |
| $T_B$ (`tlPerCust`) | Equal-time CPU budget per instance | $0.2\lvert J \rvert\ \mathrm{s}$ (`tlPerCust = 0.2`, iteration cap `tlMaxIter = 10^5`) |
| `STRATEGY` | Operational slot-sharing strategy switch | Strategy 1 (`S1`, leasing + swapping), Strategy 2 (`S2`, swapping only), Strategy 3 (`S3`, leasing only), Strategy 4 (`S4`, independent operation) |

## 4. Dataset Structure and Instance Files

All instance metadata (`instances.csv`) and raw Excel data files (`.xlsx`) are organized under `data/`:

| Folder | Contents | Description |
| :--- | :--- | :--- |
| `data/real_case/` | `instances.csv` + 1 `.xlsx` file (`real_case_25.xlsx`) | Real-world cold chain instance (3 DCs, 25 customers; Tables 5–8 and Table 13) |
| `data/benchmark_small/` | `instances.csv` + 15 `.xlsx` files (`R202`, `C204`, `RC202` with 5–50 customers) | Small-scale instances for exact comparison against Gurobi 13.0.2 (Table 9) |
| `data/benchmark_large/` | `instances.csv` + 26 `.xlsx` files (24 Solomon-adapted 25–100 customer instances + `GRC121-200.xlsx` and `GRC2210-200.xlsx`) | Multi-scale benchmark and ablation instances (Tables 10–13 and Figure 7) |
