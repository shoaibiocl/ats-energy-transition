# Extended Model Documentation

This document extends the Supplementary Material of *Evaluating Hydrogen Transition of the Air Transport System under Cross-Sectoral Energy Competition*. It gives the detailed agent logic and full pseudocode. Assumptions, parameter choices, verification, validation, and sensitivity results are in the Supplementary Material.

## 1. Hydrogen Production agent

### 1.1 Functions at each time step (12 months)

- **Assessing Market Demand:** Aggregating total demand from the *Energy Demand* agent
- **Managing Production:** Producing hydrogen within capacity and allocated electricity limits
- **Financial Management:** Updating sales revenue, operational (OPEX and electricity) costs, and the costs of capital (both debt and equity)
- **Capacity Expansion:** Investing in new capacity if market demand and cash on hand permit

Annual revenues are determined by the quantity of hydrogen sold, the hydrogen price, and interest earned on retained capital.

### 1.2 Annual decision cycle

The cycle consists of five sequential stages: (i) production planning under resource constraints, (ii) cost and price updates, (iii) margin accounting, (iv) capacity expansion decision, and (v) financial update.

The logic first checks whether a capacity expansion is underway; if so, no further expansion occurs in the ongoing cycle. Total hydrogen demand is obtained from the *Energy Demand* agent, and the required production level is estimated from this demand and the agent's production capacity, preventing overproduction. The electricity required is relayed to the *Energy Coordinator* agent, which returns the quantity actually allocated, given grid-wide competition. Actual production is determined solely by this allocation, making the electricity constraint binding in periods of grid scarcity.

If capital is insufficient for the forecast expansion, the agent invests only in the maximum number of blocks it can afford. Investment may therefore only occur once demand reaches a critical threshold.

### 1.3 Algorithm 1: Production, costs, and financial accounting

Source: `_alp/Agents/HydrogenProducer_PEM/`. Names are simplified from the model code.

```text
HELPER FUNCTIONS
  maxProduction():
      return (currentCapacity_kW / 1000) * 8760 * availabilityFactor * 25.4

  annualRevenue():
      return min(actualProduction_kg, demand_kg) * hydrogenPrice

  annualCost(production_kg):                      # used for profit
      production_kWh <- production_kg / 25.4 * 1000
      return sum of annual loan payments
             + currentCapacity_kW * fixedOpexRate
             + production_kWh * variableOpexRate
             + allocatedElectricity_MWh * electricityPrice

  annualCostWithEquity(production_kg):            # used for cost per kg
      return annualCost(production_kg) + sum of annualised equity costs

  Loan payments and equity costs use the standard annuity formula:
      P * r * (1 + r)^n / ((1 + r)^n - 1)

STAGE 1 - PRODUCTION PLANNING
  demand_kg                <- total hydrogen demand (TWh) * 25,400,000
  plannedProduction_kg     <- min(demand_kg, maxProduction())
  electricityRequired_MWh  <- plannedProduction_kg / 25.4 / efficiency
  allocatedElectricity_MWh <- allocation by the Energy Coordinator
  actualProduction_kg      <- allocatedElectricity_MWh * efficiency * 25.4

STAGE 2 - COSTS, PRICES, AND COST REPORTING
  electricityPrice <- price from the Energy Coordinator
  hydrogenPrice    <- price from the Energy Coordinator
  costPerKg        <- annualCostWithEquity(plannedProduction_kg) / actualProduction_kg
  report costPerKg to the Energy Coordinator as the hydrogen base price

STAGE 3 - MARGIN ACCOUNTING
  interestEarned <- max(0, currentCapital) * capitalInterestRate
  profit         <- annualRevenue() + interestEarned - annualCost(plannedProduction_kg)
  currentCapital <- currentCapital + profit
```

### 1.4 Algorithm 2: Capacity expansion decision

```text
HELPER FUNCTIONS
  shouldExpand():
      return demand_kg > maxProduction() * (1 + expansionThreshold)

  forecast():                                     # returns kWh of hydrogen
      currentGap   <- demand_kg - annualCapacity_kg
      growthATS    <- annual increase in ATS hydrogen demand (kg)
                      * min(remainingTransitionTimeATS, forecastPeriod)
      growthOthers <- annual increase in other sectors' hydrogen demand (kg)
                      * min(remainingTransitionTime, forecastPeriod)
      return (currentGap + growthATS + growthOthers) / 25.4 * 1000

STAGE 4 - CAPACITY EXPANSION DECISION
  if not isExpansionInProgress and shouldExpand():
      ambitiousCapacity_kW <- forecast() / 8760
      if ambitiousCapacity_kW > 0:
          blocksToAdd        <- ceil(ambitiousCapacity_kW / expansionBlock_kW)
          actualExpansion_kW <- blocksToAdd * expansionBlock_kW
          capex              <- actualExpansion_kW * capexRate_per_kW
          equityNeeded       <- capex * (1 - riskProfile)
          if currentCapital >= equityNeeded:
              invest(actualExpansion_kW, capex, equityNeeded)
          else:
              continue with Algorithm 3

  invest(expansion_kW, capex, equityNeeded):
      currentCapital <- currentCapital - equityNeeded
      add a loan of capex * riskProfile (loanInterestRate, loanRepaymentPeriod)
      add an equity investment of equityNeeded (capitalInterestRate, plantLife)
      isExpansionInProgress <- true
      after buildTime years: add expansion_kW to capacity and
                             set isExpansionInProgress <- false
```

### 1.5 Algorithm 3: Budget-constrained fallback and financial update

```text
STAGE 4 (CONTINUED) - BUDGET-CONSTRAINED FALLBACK STRATEGY
  possibleExpansion_kW <- currentCapital * (1 - riskProfile) / capexRate_per_kW
  blocksToAdd          <- possibleExpansion_kW / expansionBlock_kW   # not rounded
  if blocksToAdd >= 1:
      actualExpansion_kW <- blocksToAdd * expansionBlock_kW
      capex              <- actualExpansion_kW * capexRate_per_kW
      invest(actualExpansion_kW, capex, capex * (1 - riskProfile))
  else:
      no expansion initiated

STAGE 5 - FINANCIAL UPDATE
  age each loan by one year; remove loans that have reached their term
  reduce each equity investment's remaining periods by one; remove those at zero
  if currentCapacity_kW > baseCapacity_kW:
      doublings        <- floor(log2(currentCapacity_kW / baseCapacity_kW))
      capexRate_per_kW <- baseCapexRate * (1 - 0.07)^doublings
```

## 2. Energy Coordinator agent

At each simulation step, the agent receives the total available electricity and hydrogen supply and the sector-specific energy requests from the *Energy Demand* agent.

### 2.1 Allocation policies

- **Proportional (used in the paper):** when supply is sufficient, each sector receives its full demand; under scarcity, each receives a proportion equal to the ratio of total supply to total demand. This reflects a market-oriented environment in which shortages propagate evenly.
- **Priority-based (retained for future work):** supply is allocated sequentially by pre-set sector priority, with higher-priority sectors receiving full demand before lower-priority sectors.

### 2.2 Pricing

```text
electricityPrice <- electricityBasePrice * (demandSupplyRatio / activeBaseLF)
hydrogenPrice    <- min(hydrogenBasePrice * demandSupplyRatio_H2, 3 * hydrogenBasePrice)
```

`activeBaseLF` is the reference electricity load factor. `hydrogenBasePrice` is the cost per kg reported by the *Hydrogen Production* agent.

Elevated electricity prices increase electrolysis costs and reduce hydrogen margins, while hydrogen scarcity raises hydrogen prices and strengthens investment incentives.

## 3. Energy Demand agent

- **Sectors:** Society, Other Sectors, Transport, ATS, Industry, Non-Energy
- **Carriers:** Fossil, Electricity, Hydrogen, Other

After the transition period of *T* years, the transition is complete and demand levels stabilise. The linear trajectory can be substituted with S-curve dynamics in later work.
- Smaller energy categories (e.g., sour gas, pumped storage, and other fuels) are aggregated under an "Other" class.
- The transition is enabled for society, transport, the ATS, and industry, which account for the overwhelming majority of final fossil energy demand.

## 4. Supplementary experiment settings

- **Starting capital sensitivity:** £0.44 million to £14 million in increments of £0.9 million.
- **Initial production capacity sensitivity:** 30 MW to 60 MW in increments of 5 MW, holding all other parameters at their baseline values.
- **DUKES comparison:** installed capacity is the sum of coal, gas, oil, nuclear, biomass, hydro, onshore wind, offshore wind, solar and wave. Available energy is installed capacity × availability factor × 8,760 h. The hydro factor is applied to all hydro capacity.
