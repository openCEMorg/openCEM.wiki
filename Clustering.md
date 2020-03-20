# Clustering of data
openCEM capacity expansion calculations (i.e. new generators, storage, hybrid and interconnectors) are performed simultaneously with dispatch decisions with the resulting operational capacity of the system. This process is computationaly expensive and therefore openCEM by default computes capacity decisions with a reduced number of hourly dispatch periods, under the assumption that if the selected hourly time periods reflect the demand and resource conditions for a given year, capacity expansion decisions will be adequate.

## Demand data
The operational demand data for a given year is divided into 168 consecutive hour periods (7 days) to form representative periods of demand for each region that are also sufficiently long to represent multi-day storage charge and discharge dynamics.

![Clustering](img/cluster.svg)

To capture data for all regions, the demand data of all regions in a given period is joined together to form "individuals" of 840 "features". For example, an individual would be 168 hours of NSW hourly demand data starting on the 7th of January 2045, followed by 168 hours of demand data from QLD, SA, TAS and VIC.
Each hourly demand value in this individual MW is a feature and it is compared with the same feature in other individuals, e.g. the hourly demand at midday in NSW on the Wednesday of this indivudual is compared against the Wednesday midday demand in NSW in all the other weeks in the demand data for the year.

openCEM uses hierarchical clustering to group similar individuals into clusters. Then the closest individual to the cluster average is selected as a representative week. By default
openCEM obtains 6 sample weeks but this is configurable.

## Peak week index
The peak week is inserted
## Dark doldrum index
The dark doldrum week is inserted

## Clustered simulation
PyPS is used to compute the capacity that satisfies all weeks at the same time in their weighted averages.


Return to [Documentation](Docs) or the [home page](Home)
