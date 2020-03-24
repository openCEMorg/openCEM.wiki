# Documentation

This page contains detailed documentation on the design principles, operation and usage of openCEM.

## Quick start guide
The quickest way to start using openCEM is to edit a configuration file and launch a simulation. Read the [Quick Start Guide](QuickStart) to get up and running.

## Overview
openCEM is a capacity expansion model of the National Electricity Market in Australia. The [Overview](Overview) page contains a high level description of the main parts of the capacity expansion model.

## JSON output file description
Successful openCEM runs are saved into the serialised JSON format. Output files contain all the information used in the simulation as well as all the capacity and dispatch decisions  parameters to
[JSON data description](jsonify) for a technical description of the results file produced by openCEM after computing a scenario.

## Reduced dispatch periods
openCEM capacity expansion calculations use a reduced number of time periods to speed up computations. The [Reduced dispatch periods](ReducedDisp) page contains a high level description of the method used to compute capacity expansion with a representative sample of demand and resource data.

Return to the [home page](Home).
