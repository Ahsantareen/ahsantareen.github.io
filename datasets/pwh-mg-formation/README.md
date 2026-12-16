# Input data set: power-water-hydrogen microgrid formation

Input data of two coupled power-water-hydrogen distribution test systems.

Authors: Muhammad Ahsan Khan, Talha Rehman, Hak-Man Kim

| Folder | Test system |
|---|---|
| `33bus_15node/` | Modified IEEE 33-bus PDS coupled with the 15-node WDS |
| `123bus_30node/` | Modified IEEE 123-bus PDS coupled with two 15-node WDSs |

- High RES penetration uses the RES capacities as listed; low RES penetration (33-bus system only) multiplies `max_res_pmw` and `max_res_qmvar` by 0.2064.
- The hourly profiles and prices are the same for both systems; the time step is 1 h over 24 h.
- Base networks: IEEE 33-bus distribution feeder (Baran and Wu, IEEE Trans. Power Delivery, 1989), IEEE 123-node test feeder, and the 15-node water distribution system with a desalination plant of the U-Smart data sets (https://usmart.ece.utah.edu/datasets/).

## Files and columns (each system folder)

| File | Columns (units) |
|---|---|
| `bus.csv` | bus_id; vn_kv (kV); type (slack/pq); geo_x, geo_y (drawing coordinates) |
| `line.csv` | id; from_bus; to_bus; r, x (ohm); capacity (MVA); switchable (1 = sectionalizing switch) |
| `demand.csv` | id; bus_id; max_demand_pmw (MW); max_demand_qmvar (Mvar); critical_load_percentage (share, 0-1); profile |
| `grid.csv` | bus_id; base_smva (MVA); vn_kv (kV); max_pmw (MW), max_qmvar (Mvar) import limits; v_min_pu, v_max_pu, v_ref_pu |
| `dg.csv` | id; bus_id; max_dg_pmw, min_dg_pmw (MW); cost_dg ($/MWh); max_dg_qmvar (Mvar) |
| `ess.csv` | id; bus_id; max_ess_emwh (MWh); max_ess_pmw (MW); eff_ess; soc_ess_init, soc_min, soc_ess_max, soc_ess_reserve (share); max_ess_qmvar (Mvar); grid_forming (1 = yes) |
| `res.csv` | id; bus_id; max_res_pmw (MW); profile; max_res_qmvar (Mvar) |
| `heus.csv` | id; bus_id; water_node; max_el_pmw, max_fc_pmw (MW); max_hss_hmw (MWh of H2); h2_demand_kg_day (kg/day); eff_el, eff_fc, eff_hss; mw2kg (kg H2 per MWh); mass_factor_h2o (kg water per kg H2); soc_hss_init, soc_hss_reserve, soc_hss_min; max_fc_qmvar (Mvar); grid_forming (FC, 1 = yes) |
| `desal.csv` | id; bus_id; outlet_node; max_des_mw (MW); eff_des_m3_per_mwh (m3/MWh); outlet_head_m (m); pf |
| `water_nodes.csv` | node_id; elevation_m (m); min_pressure_m (m) |
| `water_arcs.csv` | id; from_node; to_node; type (pipe/pump/desal); length_m, diameter_m (m); q_max_m3s (m3/s); hw_c (Hazen-Williams C); segments (piecewise-linear head loss); valve (1 = throttling valve) |
| `water_pumps.csv` | id; arc_id; bus_id; a (m), b, c: head gain w^2(a - b(q/w)^c); d (kW), e: power w^3(d - e q/w); w_min, w_max (relative speed); q_max_m3s (m3/s); n_q, n_w (linearization grid); pf |
| `water_tanks.csv` | id; node_id; volume_m3 (m3); area_m2 (m2); base_elev_m (m); max_rate_m3h (m3/h); init_frac, min_frac (share of volume) |
| `water_reservoirs.csv` | id; node_id; head_m (m); max_rate_m3s (m3/s); alpha_unavail (freshwater unavailability index); cost_per_m3 ($/m3) |
| `water_demand.csv` | id; node_id; max_demand_m3h (m3/h); critical_fraction (share); profile; label |
| `electric_demand_profiles.csv` | t (h, 0-23); ed_1 (multiplier of the peak power demand) |
| `renewable_profiles.csv` | t; profile_1 ... profile_7 (available RES power, share of capacity) |
| `water_demand_profiles.csv` | t; wd_res, wd_com, wd_ind, wd_flat (multipliers of the peak water demand) |
| `prices.csv` | t; buy_price, sell_price ($/MWh) |

## How to cite

If you use this data set, please cite the paper it was developed for:

> M. A. Khan, T. Rehman, and H.-M. Kim, "Resilient operation of coupled power-water-hydrogen systems through microgrid formation considering critical multi-energy demands," *Applied Energy*, under review, 2026.

Please also cite the base networks listed above (IEEE 33-bus and 123-node feeders, U-Smart water data sets) where relevant.

Main site: https://ahsantareen.github.io/
