# Battery & EV EMS Optimization for PV Self-Consumption

**Service:** Battery & EV EMS Optimization for PV Self-Consumption
**TEF:** TEF EV
**End User:** EMOT EMOTION SRL, Energy Community Operator / Aggregator
**Version:** 1
**Last Updated:** 20 Feb 2026

---

# Overview

The **Battery & EV EMS Optimization for PV Self-Consumption Service** provides coordinated, settlement-aware optimization of **stationary battery systems** and **electric vehicle charging assets** to maximize **on-site photovoltaic (PV) self-consumption** within residential or community energy systems.

The service acts as an **Energy Management System (EMS)** layer that integrates:

* PV generation forecasts
* electricity demand forecasts
* EV availability constraints
* battery technical parameters
* optional tariff or market signals

These inputs are combined in a unified optimization framework that produces coordinated control recommendations for both **battery dispatch** and **EV charging**.

Energy communities with increasing penetration of rooftop solar and EVs often experience structural inefficiencies when flexible assets operate independently. Excess PV generation may be exported at low financial value, while EV charging may increase peak imports during expensive periods. This service addresses those inefficiencies by treating both **battery storage** and **EV charging** as flexibility assets that can be optimized jointly over time while respecting physical and operational constraints.

The service operates at **15-minute resolution**, aligned with **TEF EV metering conventions and settlement intervals**. Optimization is executed in a **rolling-horizon Model Predictive Control (MPC)** framework so that dispatch decisions continuously adapt to updated forecasts and measurements.

---

# 1. Business Context & Definitions

| Term                                 | Definition                                                                                                                  |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Battery Energy Storage System (BESS) | A stationary battery characterized by energy capacity, power limits, efficiency parameters, and state-of-charge constraints |
| EV availability window               | Time interval during which an EV is connected and available for controlled charging                                         |
| State of Charge (SOC)                | Energy level of a battery or EV expressed in percentage or kWh                                                              |
| Self-consumption ratio               | Proportion of locally generated PV energy that is consumed on-site rather than exported                                     |
| Settlement-aware optimization        | Optimization approach consistent with measured grid imports/exports and community energy sharing logic                      |
| Rolling-horizon MPC                  | Repeated optimization solved over a future horizon where only the first action is applied                                   |

---

## 1.1 End User Context

The service is designed for:

* **energy community managers**
* **aggregators**
* **site operators**

These users aim to increase renewable utilization and reduce operational costs through coordinated control of flexibility assets.

Operationally, the service generates:

* battery dispatch schedules
* EV charging recommendations
* projected grid import/export trajectories
* KPI improvements versus baseline

The service helps users to:

* increase PV self-consumption
* reduce exported PV energy
* reduce grid import peaks
* guarantee EV departure energy requirements
* coordinate stationary and mobile storage assets

Unlike standalone EV flexibility optimization, this service integrates **battery dispatch and EV charging within one EMS architecture**, enabling coordinated flexibility management across asset types.

---

# 2. Problem Statement

The objective is to deliver a **production-grade EMS optimization service** coordinating battery dispatch and EV charging to maximize PV self-consumption and improve grid interaction KPIs.

The optimization integrates:

* forecasted PV production
* forecasted electricity demand
* EV availability constraints
* battery technical parameters
* optional tariff or market signals

The optimization must:

1. maintain physical feasibility at each 15-minute interval
2. produce deterministic outputs for identical inputs
3. respect battery power limits and SOC bounds
4. respect EV arrival/departure constraints and required departure SOC
5. optionally enforce grid import/export limits
6. maintain system power balance
7. ensure valid SOC state transitions

Evaluation focuses on:

* improved self-consumption
* reduced export and import peaks
* robustness to forecast uncertainty
* computational stability

---

# 3. Data Description

## 3.1 Input Schema

Each time-indexed input record follows a consistent structure.

| Field            | Description                                            |
| ---------------- | ------------------------------------------------------ |
| Timestamp        | Start of interval                                      |
| Interval length  | Expected value: 15 minutes                             |
| Value            | Numeric value                                          |
| Unit             | Measurement unit (kW, kWh, %, €/kWh)                   |
| Source           | Forecast, measurement, configuration, or market signal |
| Asset Identifier | Battery, EV, charger, or site identifier               |
| Version          | Dataset or configuration version                       |

Input categories include:

* forecast inputs
* battery configuration parameters
* EV availability inputs
* tariff and market signals

---

## 3.2 Data Tables

### Forecast Inputs

| Variable             | Variable name          | Type      | Unit     | Description                 | Example          |
| -------------------- | ---------------------- | --------- | -------- | --------------------------- | ---------------- |
| Timestamp            | `timestamp`            | Timestamp | datetime | Interval start              | 2026-02-20 14:00 |
| PV Forecast          | `pv_forecast_kw`       | Numeric   | kW       | Forecast PV production      | 120              |
| Load Forecast        | `load_forecast_kw`     | Numeric   | kW       | Forecast base demand        | 85               |
| EV Baseline Forecast | `ev_baseline_kw`       | Numeric   | kW       | Baseline EV demand forecast | 20               |
| Grid Import Limit    | `grid_import_limit_kw` | Numeric   | kW       | Optional site import cap    | 250              |
| Grid Export Limit    | `grid_export_limit_kw` | Numeric   | kW       | Optional export cap         | 100              |
| Forecast Version     | `forecast_version`     | String    | —        | Forecast dataset version    | PV_v1            |

---

### Battery Configuration Parameters

| Variable             | Variable name                | Type    | Unit | Description             | Example |
| -------------------- | ---------------------------- | ------- | ---- | ----------------------- | ------- |
| Battery ID           | `battery_id`                 | String  | —    | Battery identifier      | BESS_01 |
| Capacity             | `battery_capacity_kwh`       | Numeric | kWh  | Battery energy capacity | 250     |
| Max Charge Power     | `battery_p_charge_max_kw`    | Numeric | kW   | Max charging power      | 100     |
| Max Discharge Power  | `battery_p_discharge_max_kw` | Numeric | kW   | Max discharging power   | 100     |
| Min SOC              | `battery_soc_min_pct`        | Numeric | %    | Lower SOC limit         | 10      |
| Max SOC              | `battery_soc_max_pct`        | Numeric | %    | Upper SOC limit         | 95      |
| Initial SOC          | `battery_soc_initial_pct`    | Numeric | %    | SOC at issue time       | 55      |
| Roundtrip Efficiency | `battery_efficiency_rt`      | Numeric | —    | Battery efficiency      | 0.92    |

---

### EV Asset and Availability Inputs

| Variable           | Variable name         | Type      | Unit     | Description               | Example          |
| ------------------ | --------------------- | --------- | -------- | ------------------------- | ---------------- |
| EV ID              | `ev_id`               | String    | —        | Vehicle identifier        | EV_042           |
| Charger ID         | `charger_id`          | String    | —        | Charger identifier        | CP_01            |
| Battery Capacity   | `ev_capacity_kwh`     | Numeric   | kWh      | EV battery capacity       | 60               |
| Initial SOC        | `ev_soc_initial_pct`  | Numeric   | %        | SOC at arrival            | 30               |
| Required SOC       | `ev_soc_required_pct` | Numeric   | %        | Required SOC at departure | 80               |
| Arrival Time       | `arrival_ts`          | Timestamp | datetime | EV connection time        | 2026-02-20 18:00 |
| Departure Time     | `departure_ts`        | Timestamp | datetime | EV departure              | 2026-02-21 07:00 |
| Max Charging Power | `ev_p_charge_max_kw`  | Numeric   | kW       | Charger power limit       | 11               |
| Availability       | `ev_available`        | Boolean   | —        | EV connected status       | True             |

---

### Tariff and Market Signal Inputs

| Variable      | Variable name          | Type        | Unit     | Description       | Example          |
| ------------- | ---------------------- | ----------- | -------- | ----------------- | ---------------- |
| Timestamp     | `timestamp`            | Timestamp   | datetime | Interval start    | 2026-02-20 14:00 |
| Import Price  | `import_price_eur_kwh` | Numeric     | €/kWh    | Electricity price | 0.25             |
| Export Price  | `export_price_eur_kwh` | Numeric     | €/kWh    | Feed-in tariff    | 0.05             |
| Tariff Period | `tariff_period`        | Categorical | —        | Pricing category  | Peak             |

---

### Optimization Output Package

| Variable          | Variable name        | Type      | Unit     | Description                        | Example          |
| ----------------- | -------------------- | --------- | -------- | ---------------------------------- | ---------------- |
| Run ID            | `run_id`             | String    | —        | Optimization run identifier        | EMS_001          |
| Issue Time        | `issue_time_utc`     | Timestamp | datetime | Optimization execution time        | 2026-02-20 13:45 |
| Valid From        | `valid_from`         | Timestamp | datetime | Horizon start                      | 2026-02-20 14:00 |
| Valid To          | `valid_to`           | Timestamp | datetime | Horizon end                        | 2026-02-21 14:00 |
| Battery Power     | `battery_power_kw`   | Numeric   | kW       | Battery dispatch setpoint          | -40              |
| EV Charging Power | `ev_charge_power_kw` | Numeric   | kW       | EV charging schedule               | 7.4              |
| Battery SOC       | `battery_soc_pct`    | Numeric   | %        | Battery SOC trajectory             | 60               |
| EV SOC            | `ev_soc_pct`         | Numeric   | %        | EV SOC trajectory                  | 80               |
| Grid Import       | `grid_import_kw`     | Numeric   | kW       | Projected grid import              | 30               |
| Grid Export       | `grid_export_kw`     | Numeric   | kW       | Projected export                   | 50               |
| Config Version    | `config_version`     | String    | —        | Optimization configuration version | OPT_v1           |

---

# 3.3 Physical and Reconciliation Constraints

The optimization must maintain system **power balance** at every interval.

Example power balance identity:

```
PV generation + grid import + battery discharge
=
demand + EV charging + battery charge + grid export
```

Battery SOC transitions follow discrete energy dynamics:

```
SOC(t+1) = SOC(t) + charged_energy − discharged_energy
```

subject to:

* SOC bounds
* charge/discharge power limits
* efficiency losses

EV SOC transitions must respect:

* charging power limits
* connection availability
* required departure SOC

All constraints are enforced deterministically. Infeasible configurations produce structured error responses.

---

# 4. Analytics, Scope & Update Frequency

| Parameter        | Value       |
| ---------------- | ----------- |
| Default horizon  | 24 hours    |
| Extended horizon | 48 hours    |
| Resolution       | 15 minutes  |
| Execution mode   | Rolling MPC |

Optimization runs every **15 minutes** in operational mode.

At each decision step:

1. forecasts and measurements are updated
2. optimization is solved
3. only the **first control action** is applied

The service supports:

* on-demand execution
* scheduled execution
* historical backtesting

---

# 5. Evaluation Protocols & Metrics

Evaluation ensures the service delivers reliable operational performance.

---

## 5.1 Backtesting Protocol

Backtesting uses a **rolling historical evaluation**:

1. select historical timestamp
2. use only data available at that time
3. generate forecasts
4. run optimization
5. apply first control action
6. compare KPIs vs baseline strategies

Baselines include:

* uncontrolled EV charging
* battery-only control

---

## 5.2 Data Gaps and Exceptions

Handling rules include:

* missing inputs are flagged
* invalid configurations trigger structured errors
* infeasible optimization setups return clear diagnostics

Fallback behaviors may include:

* no-control mode
* safe baseline schedules

---

## 5.3 Service Evaluation Metrics & KPIs

### Energy KPIs

| KPI                          | Description                           |
| ---------------------------- | ------------------------------------- |
| PV Self-Consumption Increase | Improvement in locally used PV energy |
| Export Reduction             | Reduction of exported PV energy       |
| Peak Import Reduction        | Reduction in maximum grid import      |

### Asset KPIs

| KPI                     | Description                            |
| ----------------------- | -------------------------------------- |
| SOC Stability           | Smooth battery and EV SOC trajectories |
| EV Departure Compliance | EV sessions meeting required SOC       |
| Control Smoothness      | Limited ramping of control actions     |

### Service Performance KPIs

| KPI                   | Description                                |
| --------------------- | ------------------------------------------ |
| Optimization Latency  | Time required to compute schedule          |
| Determinism           | Identical inputs produce identical outputs |
| Endpoint Availability | Operational uptime of service              |

---

# 6. Deliverables & Submissions

Three reports are delivered during the service lifecycle.

---

## 6.1 Deliverable Reports

### Pre-Service Deliverable – Service Design & Setup Report

Includes:

* optimization formulation
* constraint definitions
* configuration parameters
* baseline definitions
* integration architecture

---

### Intermediate Deliverable – Interim Performance & Operations Report

Includes:

* preliminary KPI improvements
* forecast sensitivity analysis
* SOC trajectory behavior
* operational observations

---

### Final Deliverable – Final Evaluation & Recommendations Report

Includes:

* full KPI evaluation
* quantified operational benefits
* robustness assessment
* readiness for integration with broader flexibility markets

---

## 6.2 Technical Specifications & Submissions

Required artifacts include:

* **Service interface documentation**

  * endpoints
  * request/response schemas
  * authentication

* **Deployment artifacts**

  * Docker containerization or equivalent setup

* **Configuration and versioning guide**

  * optimization configuration versions
  * forecast versions
  * run IDs

* **Security and data protection documentation**

  * data handling procedures
  * access controls
  * compliance requirements

