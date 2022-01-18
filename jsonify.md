# openCEM JSON output

A record for the results of an openCEM scenario is a file with a record object containing metadata for the simulation in the first line and object with fields for each year of simulation in subsequent lines.

An instance should have this structure:

```python
{    "meta":  {        '''metadata as outlined below'''    }'\n'
{    "year1":  { "sets": { '''set data as outlined below''' },
                 "params": {'''parameter data as outlined below''' },
                 "vars": { '''variable data as outlined below''' },
                 "duals": { '''dual data as outlined below''' },
        "objective_value": XXXXX  '''calculated total cost''' }'\n'
{    "year2":  { "sets": { '''set data as outlined below''' },
                 "params": { '''parameter data as outlined below''' },
                 "vars": { '''variable data as outlined below''' },
                 "duals": { '''dual data as outlined below''' },
        "objective_value": XXXXX  '''calculated total cost''' }'\n'
...
```

# Metadata

The `meta` field contains information of each simulation as a whole, including configuration options that are not reflected in the yearly data. Currently `meta` is an array with the following fields:

- `Name`: A short name for the simulated case
- `Years`: A list of calendar years on which to run the simulation (as configured in the scenario)
- `Template`: A Pyomo data command file structuring queries to the CEMO database to obtain data for a scenario
- `Clustering`: A boolean indicating whether clustering (time slicing) has been employed in the simulations
- `Cluster number`: The number of time slices used in the clustering algorithm (N/A if no clustering used)
- `Solver`: The name of the LP solver used to compute capacity and dispatch
- `Discount rate`: Discount rate used to compute the fixed cost rate for capital investments
- `Emission cost`: The cost in $/kg applied to emissions
- `Description`: A text description of the case with general notes
- `NEM wide RET as Ratio`: Array containing user defined RET policy for the entire NEM as ratio
- `NEM wide RET as GWh`: Array containing user defined RET policy for the entire NEM in GWh
- `Regional based RET`: Array containing user defined RET policy for each region in the NEM as ratio
- `System emission limit`: Array containing user defined Emission limits in gigatonnes
- `Custom costs`: User defined overriding costs
- `Exogenous capacity decisions`: User defined building and retirement decisions

# Year data
Each year field contains the following four fields:

- `sets`
- `params`
- `vars`
- `object_value`



## Sets

Sets is an object holding a reference to the following sets by their name. They constitute the dimensionality and indexing for all parameters and variables in the data. There are two types of sets that are stored in this object. Simple sets, and complex sets.

### Simple Sets

Simple sets have no keys, and are essentially stored as a list of values. Two such examples are the `zones` set and `gen_tech_in_zones` which are stored as follows

```python
{
"zones": [9,10,11,12,16],
"gen_tech_in_zones": [[9,2], [9,3], [11,1]]
}
```

`gen_tech_in_zones` being a list of tuples encoded as a list of lists. The following variables are stored as simple sets.

Set                    | Description
:--------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------
`regions`              | NEM regions declared in model
`zones`                | NEM planning zones declared in modelling
`all_tech`             | List of all technologies considered in the model
`t`                    | List of dispatch time intervals (as timestamps) in the model
`zones_in_regions`     | NEM planning zones declared in each region_net_demand
`fuel_gen_tech`        | List of technologies that use fuel (and emit CO2)
`retire_gen_tech`      | List of generator technologies that the model may retire
`nobuild_gen_tech`     | List of generator technologies for which no capacity is to be built
`hyb_tech`             | List of hybrid (generation +storage) declared in the model
`stor_tech`            | List of storage technologies declared in the model
`gen_tech_in_zones`    | List of pairs mapping `(z,g)` NEM planning zones and generator technologies
`fuel_tech_in_zones`   | List of pairs mapping `(z,g)` NEM planning zones and fuel generators
`retire_tech_in_zones` | List of pairs mapping `(z,r)` NEM planning zones and retireable generators
`hyb_tech_in_zones`    | List of pairs mapping `(z,h)` NEM planning zones and hybrid generators
`stor_tech_in_zones`   | List of pairs mapping `(z,s)` NEM planning zones and storage devices
`region_intercons`     | List of pairs mapping `(r1,r2)` transmission interconnectors between two regions (**Note**: bi-directional connections require two pairs `(r1,r2)` and `(r2,r1)`

## Complex Sets

So called "Complex" sets, are sets which have (Index, Member) mappings. These objects are stored as a list of objects of the following format.

```python
[{"index": key_1, "value": [values_1]},
{"index": key_2, "value": [values_2]},
...]
```

An example of such a set is`zones_per_region` which looks like the following

```python
{"zones_per_region": [
  {"index": 4, "value": [16]},
  {"index": 5, "value": [9, 10, 11, 12]}
  ]
}
```

The following variables are stored as Complex Sets.

Set                        | Description
:------------------------- | :---------------------------------------------------------------
`zones_per_region`         | list of regions with a list of zones per region
`gen_tech_per_zone`        | list of zones with a list of generator types per zone
`fuel_gen_tech_per_zone`   | list of zones with a list of fuel generator types per zone
`retire_gen_tech_per_zone` | list of zones with a list of retireable generator types per zone
`hyb_tech_per_zone`        | list of zones with a list of hybrid generator types per zone
`stor_tech_per_zone`       | list of zones with a list of storage devices per zone
`intercon_per_zone`        | list of zones with a list of transmission links to other zones

## Params

Params is an object with each field being a parameter from the model.

There are three distinct types of parameters from the perspective of JSON storage. These are:

- Scalar valued
- (index, value) maps with scalar keys
- (index, value) maps with tuple keys

These three classes are stored distinctly as set out below

### Scalar Valued Parameters

These parameters are simple to store as just a value against the paramter name. For example `cost_trans` shown below.

```python
"params": {
  "cost_trans": 0.0203,
}
```

The following variables are stored as scalar parameters:

Parameter                    | Description
:--------------------------- | :------------------------------------------------------------------
`cost_unserved`              | Cost penalty $/MWh for unserved energy in any region
`cost_emit`                  | Cost penalty in $/Ton for total emissions from fuel based generators
`cost_trans`                 | Usage cost in $/MWh for energy transmission between zones
`all_tech_discount_rate`     | Yearly discount rate for combined investment
`year_correction_factor`     | Scaling factors to adjust all calculations to a per year basis
`intercon_fixed_charge_rate` | Fixed charge rate for transmission builds
`emit_limit`                 | Emission rate cap NEM wide region
`nem_ret_ratio`              | Renewable energy target expressed as a ratio of total generation
`nem_ret_gwh`                | Renewable energy target expressed as GWh

### Maps with Scalar Keys

Maps with Scalar keys can be safely stored using the index as the identifier within the JSON. In this case, the index is converted to a string and the value is stored against the index. `stor_rt_eff` is an example of such a parameter, and it looks like this:

```python
"params": {
  "stor_rt_eff": {
    "14": 0.8,
    "15": 0.7
  }
}
```

The following variables are encoded as maps with scalar keys:

Parameter                | Description                                                              | Indexed by
:----------------------- | :----------------------------------------------------------------------- | :----------------
`cost_gen_fom`           | Fixed O&M cots for generators                                            | `all_tech`
`cost_gen_vom`           | Variable O&M cots for generators                                         | `all_tech`
`cost_stor_fom`          | Fixed O&M cots for storage                                               | `all_tech`
`cost_stor_vom`          | Variable O&M cots for storage                                            | `all_tech`
`cost_hyb_fom`           | Fixed O&M cots for hybrid generators                                     | `all_tech`
`cost_hyb_vom`           | Variable O&M cots for hybrid generators                                  | `all_tech`
`all_tech_lifetime`      | Lifetime in years of new generator                                       | `all_tech`
`fixed_charge_rate`      | Fixed charge rate for yearly build costs per technology                  | `all_tech`
`cost_retire`            | Retirement costs in $/MW for retireable capacity                         | `retire_gen_tech`
`stor_rt_eff`            | Return trip efficiency for storage device technology                     | `stor_tech`
`stor_charge_hours`      | Hours of storage per storage device technology                           | `stor_tech`
`hyb_col_mult`           | Collection multiple for hybrid technologies                              | `hyb_tech`
`hyb_charge_hours`       | Hours of storage for hybrid technologies                                 | `hyb_tech`
`hydro_gen_mwh_limit`    | Maximum hydropower energy per generator per zone                         | `zones`
`fuel_emit_rate`         | Rate of emissions in kg/MWh for fuel based technologies                  | `fuel_gen_tech`
`cost_cap_carry_forward` | Annual cumulative capital cost carry over from previous year investments | `zones`

### Maps with Complex Keys

Parameters that are Maps with Complex keys have a slightly different encoding to their scalar key counterparts. Instead of having the "index": value mapping, the object has a list of `{"index": index, "value": value}` objects. One example of such a parameter is `CC` which is encoded as:

```python
"params": {
  "cost_gen_build": [
    {"index": [9, 2], "value": 122.7},
    {"index": [9, 3], "value": 942223.214}
  ]
}
```

The following are the parameters that are so encoded:

Parameter              | Description                                                               | Indexed by                  | Indexed as
:--------------------- | :------------------------------------------------------------------------ | :-------------------------- | :------------------------
`cost_gen_build`       | Build cost in $/MW for generator types in different zones                 | `gen_tech_in_zones`         | `[zone,tech]`
`cost_stor_build`      | Build cost in $/MW for storage types in different zones                   | `stor_tech_in_zones`        | `[zone,tech]`
`cost_hyb_build`       | Build cost in $/MW for hybrid generator types in different zones          | `hyb_tech_in_zones`         | `[zone,tech]`
`cost_intercon_build`  | Build cost in $/MW/km for transmission links between zones                | `intercon_in_zones`         | `[zone_source,zone_dest]`
`cost_fuel`            | Fuel costs in $/GJ for fuel generator types in different zones            | `fuel_gen_tech_in_zones`    | `[zone,tech]`
`fuel_heat_rate`       | Emission rate in GJ/MWh for fuel based generators                         | `fuel_gen_tech_in_zones`    | `[zone,tech]`
`intercon_loss_factor` | Interconnector loss factor (e.g. 0.05 is 5pct)                            | `intercons_in_zones`        | `[zone_source,zone_dest]`
`gen_cap_factor`       | Capacity factor modulating generator output                               | `gen_tech_in_zones` and `t` | `[zone,tech,t]`
`hyb_cap_factor`       | Capacity factor modulating hybrid generator output                        | `hyb_tech_in_zones` and `t` | `[zone,tech,t]`
`gen_build_limit`      | Build limits for a type of generator in a given zone                      | `gen_tech_in_zones`         | `[zone,tech]`
`gen_cap_initial`      | Existing/initial generator capacity for simulation period                 | `gen_tech_in_zones`         | `[zone,tech]`
`stor_cap_initial`     | Existing/initial storage capacity for simulation period                   | `stor_tech_in_zones`        | `[zone,tech]`
`hyb_cap_initial`      | Existing/initial hybrid generator capacity for simulation period          | `hyb_tech_in_zones`         | `[zone,tech]`
`intercon_cap_initial` | Existing/initial interconnector capacity for simulation period            | `intercons_in_zones`        | `[zone_source,zone_dest]`
`gen_cap_exo`          | Exogenously built capacity for a type of generator in a given zone        | `gen_tech_in_zones`         | `[zone,tech]`
`stor_cap_exo`         | Exogenously built capacity for a type of storage in a given zone          | `stor_tech_in_zones`        | `[zone,tech]`
`hyb_cap_exo`          | Exogenously built capacity for a type of hybrid generator in a given zone | `hyb_tech_in_zones`         | `[zone,tech]`
`intercon_cap_exo`     | Exogenously built capacity for interconnector across two zones            | `intercons_in_zones`        | `[zone_source,zone_dest]`
`ret_gen_cap_exo`      | Exogenously retired capacity for a type of generator in a given zone      | `retire_gen_tech_in_zones`  | `[zone,tech]`
`region_net_demand`    | Hourly electricity demand in each region                                  | `regions` and `t`           | `[region,t]`

## Vars

Variables are in all cases, a list of mappings from tuple keys to scalar values. They are encoded similarly to 'Complex' parameters.

One example is `gen_cap_new` which looks something like the following:

```python
"vars": {
  "gen_cap_new": [
    {"index": [9, 2], "value": 600.0},
    {"index": [10, 8], "value": 0.0}
  ]
}
```

The following are the variables that are stored in the JSON.

Variable           | Description                                                                                              | Indexed by                   | Indexed as
:----------------- | :------------------------------------------------------------------------------------------------------- | :--------------------------- | :---------------------------
`gen_cap_new`      | New capacity in MW for a generator type in a given zone                                                  | `gen_tech_in_zones`          | `[zone,tech]`
`gen_cap_op`       | Total operating capacity in MW for a generator type in a given zone                                      | `gen_tech_in_zones`          | `[zone,tech]`
`stor_cap_new`     | New capacity in MW for a storage type in a given zone                                                    | `stor_tech_in_zones`         | `[zone,tech]`
`stor_cap_op`      | Total operating capacity in MW for a storage type in a given zone                                        | `stor_tech_in_zones`         | `[zone,tech]`
`hyb_cap_new`      | New capacity in MW for a hybrid generator type in a given zone                                           | `hyb_tech_in_zones`          | `[zone,tech]`
`hyb_cap_op`       | Total operating capacity in MW for a hybrid generator type in a given zone                               | `hyb_tech_in_zones`          | `[zone,tech]`
`intercon_cap_new` | New capacity in MW for an interconnector link between two zones                                          | `intercons_in_zones`         | `[zone_source,zone_dest]`
`intercon_cap_op`  | Total operating capacity in MW for a given interconnector                                                | `intercons_in_zones`         | `[zone_source,zone_dest]`
`gen_cap_ret`      | Retired capacity in MW of retireable generators in a given zone                                          | `retire_gen_tech_in_zones`   | `[zone,tech]`
`gen_cap_ret_neg`  | Negative retired capacity (numerical stability purposes) in MW of retireable generators in a given zone  | `retire_gen_tech_in_zones`   | `[zone,tech]`
`gen_cap_exo_neg`  | Negative exogenous capacity (numerical stability purposes) in MW of generators in a given zone           | `_gen_tech_in_zones`         | `[zone,tech]`
`gen_disp`         | Dispatched energy in MWh by a generator type in a given zone and a given dispatch interval               | `gen_tech_in_zones` and`t`   | `[zone,tech,t]`
`stor_disp`        | Dispatched energy in MWh by a storage type in a given zone and a given dispatch interval                 | `stor_tech_in_zones` and `t` | `[zone,tech,t]`
`stor_charge`      | Stored energy in MWh by a storage type in a given zone and a given dispatch interval                     | `stor_tech_in_zones` and `t` | `[zone,tech,t]`
`stor_level`       | Level of charge in MWh for a storage device type in a given zone and given dispatch interval             | `stor_tech_in_zones` and `t` | `[zone,tech,t]`
`hyb_disp`         | Dispatched energy in MWh by a hybrid generator type in a given zone and a given dispatch interval        | `hyb_tech_in_zones` and `t`  | `[zone,tech,t]`
`hyb_charge`       | Stored energy in MWh by a hybrid generator type in a given zone and a given dispatch interval            | `hyb_tech_in_zones` and `t`  | `[zone,tech,t]`
`hyb_level`        | Level of charge in MWh for a hybrid generator type in a given zone and given dispatch interval           | `hyb_tech_in_zones` and `t`  | `[zone,tech,t]`
`unserved`         | Amount of energy in MWh that was unserved in a zone at a given dispatch interval                         | `zones` and `t`              | `[zone,t]`
`surplus`          | Amount of energy in MWh that was in surplus in a zone at a given dispatch interval                       | `zones` and `t`              | `[region,t]`
`intercon_disp`    | Amount of energy in MWh flowing through an interconnector between two zones at a given dispatch interval | `intercons_in_zones` and `t` | `[zone_source, zone_dest,t]`

## Object Value

The `objective_value` is simply the calculated value of the instance and stored as a scalar like so

```python
"object_value": 431.2
```

## Duals

The `duals` are post-solution quantities that contain information on the sensitivity of the simulation to parameters. Duals are in all cases a list of mappings from tuple keys to scalar values.

One example is `srmc` which looks something like the following:

```python
"duals": {
  "srmc": [
    {"index": [3, '2020-01-03 12:00:00'], "value": 25.091},
    {"index": [3, '2020-01-03 13:00:00'], "value": 26.091}
  ]
}
```

The following duals are stored in the JSON file.

Variable | Description                                                    | Indexed by      | Indexed as
:------- | :------------------------------------------------------------- | :-------------- | :---------
`srmc`   | Short run marginal cost for each zone and dispatch period zone | `zones` and `t` | `[zone,t]`



## Appendix: Core sets

There are four sets that define indices for the model: `regions`, `zones`, `all_tech` and `t`.

### `regions`

Index | Short name | Description
:---- | :--------- | :--------------
1     | NSW        | New South Wales
2     | QLD        | Queensland
3     | SA         | South Australia
4     | TAS        | Tasmania
5     | VIC        | Victoria

### `zones`

Index | Short name | Description
:---- | :--------- | :-------------------------
1     | 'NQ'       | North Queensland
2     | 'CQ'       | Central Queensland
3     | 'SWQ'      | South West Queensland
4     | 'SEQ'      | South East Queensland
5     | 'SWNSW'    | South West New South Wales
6     | 'CAN'      | Canberra
7     | 'NCEN'     | Central NSW
8     | 'NNS'      | Northern NSW
9     | 'LV'       | Latrobe Valley
10    | 'MEL'      | Melbourne
11    | 'CVIC'     | Central Victoria
12    | 'NVIC'     | Northern Victoria
13    | 'NSA'      | North South Australia
14    | 'ADE'      | Adelaide
15    | 'SESA'     | South East South Australia
16    | 'TAS'      | Tasmania

### `all_tech`

Index | Short name          | Description
:---- | :------------------ | :----------------------------------------------
1     | 'biomass'           | Biomass
2     | 'ccgt'              | Combined Cycle Gas Turbine
3     | 'ccgt_ccs'          | Combined Cycle Gas Turbine (CCS)
4     | 'coal_sc'           | Coal
5     | 'coal_sc_ccs'       | Coal (CCS)
6     | 'brown_coal_sc'     | Brown Coal
7     | 'brown_coal_sc_ccs' | Brown Coal (CCS)
8     | 'ocgt'              | Open Cycle Gas Turbine
9     | 'solar_pv_dat'      | Solar PV, Dual Axis tracking
10    | 'solar_pv_ffp'      | Solar PV, fixed tilt
11    | 'solar_pv_sat'      | Solar PV, Single Axis tracking
12    | 'wind'              | Wind
13    | 'cst_6h'            | Concentrating Solar Thermal 6 hours of storage
14    | 'phes_6h'           | Pumped hydro energy storage 6 hours of storage
15    | 'battery_2h'        | Large Scale battery 2 hours of storage
16    | 'recip_engine'      | Reciprocating engine
17    | 'wind_h'            | Wind (high)
18    | 'hydro'             | Hydro
19    | 'gas_thermal'       | Gas (thermal)
20    | 'pumps'             | Pumps
21    | 'phes_168h'         | Large scale PHES, e.g. Snowy 2.0
22    | 'cst_3h'            | Concentrating Solar Thermal 3 hours of storage
23    | 'cst_12h'           | Concentrating Solar Thermal 12 hours of storage
24    | 'phes_3h'           | Pumped hydro energy storage 3 hours of storage
25    | 'phes_12h'          | Pumped hydro energy storage 12 hours of storage
26    | 'battery_1h'        | Large Scale battery 1 hour of storage
27    | 'battery_3h'        | Large Scale battery 3 hour of storage
28    | 'coal_sc_new'       | Black coal HELE (new entrant)
29    | 'brown_coal_sc_new' | Brown coal HELE (new entrant)
30    | 'wind_offshore'     | Wind (offshore)
31    | 'phes_24h'          | Pumped hydro energy storage 24 hours of storage
32    | 'phes_48h'          | Pumped hydro energy storage 48 hours of storage
33    | 'battery_4h'        | Large Scale battery 4 hours of storage
34    | 'biomass_new'       | Biomass (new entrant)
35    | 'ocgt_new'          | Open Cycle Gas Turbine (new entrant)
36    | 'ccgt_new'          | Combined Cycle Gas Turbine (new entrant)


### `t`

Temporal sets are defined as a sequence of timestamps with the format `YYYY-MM-DD HH:MM:SS`. Temporal data for openCEM simulations is hourly, therefore a non leap year of dispatch is defined as 8760 consecutive timestamps.

Return to the [home page](Home)
