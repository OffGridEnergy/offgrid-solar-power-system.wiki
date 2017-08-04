Welcome to the offgrid-solar-power-system wiki!
## Introduction
A major challenge of designing renewable, off-grid power systems is the seasonal imbalance between the power supply of the PVs and the power demand of the building. A majority of the PV generation occurs during the summer when the sun shines brighter and for longer periods of time. The standard PV size—the PV size with an expected annual generation equal to the expected annual consumption of the building—doesn’t produce enough energy during winter days to power the building and charge up the batteries for the nighttime. By adding more solar panels to the system the power output year-round increases. An algorithm was written to estimate how much more solar power is required to power the building and charge up the batteries. This approach represents the initial method to design renewable off-grid power systems. Afterward, the algorithm was modified to change the frame of reference from a day to a year, and by doing so, many possible PV/storage configurations were found. This wiki describes the modified algorithm. 

The algorithm requires two inputs: the expected annual time-series power demand of the building and the expected annual time-series power output of the solar panels. The red graph in Figure 1 shows the expected annual time-series power demand of a commercial building in San Diego. The building has an energy consumption of 17,338 kWh which is the consumption of about three homes.  This data was obtained from [OpenEI](https://en.openei.org/datasets/dataset/commercial-and-residential-hourly-load-profiles-for-all-tmy3-locations-in-the-united-states), and it forecasts the power consumption for every hour of the year. The blue graph in Figure 1 shows the expected annual time-series power output of solar panels in that region. This data was obtained from [PVWatts](http://pvwatts.nrel.gov/), and it forecasts the power output for every hour of the year. 

![](http://i.imgur.com/7rbBSX8.png)
**Figure 1:** Expected annual time-series power supply and power demand data

## Algorithm
The algorithm first scales the PV system size such that the expected annual generation equals the expected annual consumption of the building. For this example, the expected annual consumption of the building is 17,338 kWh. So the algorithm scaled the PV system size such that the generation was 17,338 kWh.

Next, the scaled PV power output and power demand were used to simulate the amount of stored energy in the energy storage system over the year. The stored energy was simulated by iterating through the power supply and power demand data. Starting at the first hourly interval, the total generation and the total consumption were computed. If generation exceeded consumption, the extra energy was added to storage. Since storage systems have losses, the extra energy was multiplied by the efficiency and then the result was added to storage. 

Figure 2 shows the power supply and power demand for the first day and the corresponding stored energy. For this illustration, the initial stored energy was arbitrarily selected as 100kWh; This value is arbitrary since the entire waveform can be shifted up or down; Shifting the waveform up or down is analogous to incrementing or decrementing the initial stored energy value and repeating the iterative process.

![](http://i.imgur.com/H8yGy84.png)

**Figure 2:** a) Power supply and demand for Day 1 b) Stored energy for Day 1

For each interval between hour 1 and hour 9, consumption was greater than the generation, so the storage supplied the energy shortage; As a result, the stored energy decreased from hour 1-9. For each interval between hour 9 and hour 16, generation was greater than consumption, so overgeneration was stored in the storage; As a result, the stored energy increased from hour 9-16. For each interval between hour 16 and hour 24, consumption was greater than generation, so the storage supplied the energy shortage; As a result, the stored energy decreased from hour 16-24. The algorithm performs this iterative process for each hourly intervals in the year. After the iterative process, the stored energy waveform was shifted such that the minimum value was greater than zero; Energy storage cannot storage negative energy. 

Figure 3 shows the result of the iterative process when generation equals consumption. The initial stored energy was 1024 kWh, and the stored energy at the end of the year was 0kWh. This energy difference is due to storage losses. The generation must supply the consumption and storage losses. Therefore, as a rule, for off-grid systems, the generation must always exceed consumption. 

![](http://i.imgur.com/zKiwVOO.png)
**Figure 3:** Stored Energy for the year (generation equals consumption)

The challenge is the storage losses depend on the generation size. Increasing generation increases the amount of energy to store which increases the storage losses. The off-grid generation size was determined by gradually increasing the generation until generation equals consumption plus storage losses. Table 1 shows the storage losses as generation increases. As generation increases, storage losses increase and consumption remains fixed. 

![](http://i.imgur.com/m01lzfd.png)
**Table 1:** Storage Losses as Generation increases

7% increase is the smallest generation size for an off-grid system since at 7% generation exceeds the addition of consumption and storage losses. Figure 4 shows the stored energy for the year with a 7% increase. The initial stored energy was 451 kWh. From Day 1 through Day 70, the stored energy gradually decreased reaching a minimum around Day 70. From Day 70 through Day 190, the stored energy gradually increased reaching a maximum of 1840 kWh around Day 190. From Day 190 through Day 365, the stored energy gradually decreased from 1840 kWh to 530 kWh. This result shows two properties of renewable, off-grid power systems. First, the stored energy at the beginning of the year must be equal to or greater than the stored energy at the end of the year. Second, the off-grid energy storage capacity is determined from the amplitude of the waveform in Figure 4. Therefore, this generation size of 18,552 kWh would require a storage capacity of 1840 kWh.

![](http://i.imgur.com/oAUt0W7.png)
**Figure 4:** Stored Energy for the year (generation increased by 7%)

Next, the algorithm continues to increase the generation and stimulate the stored energy. Since generation will exceed consumption plus storage losses, there will be energy losses due to overgeneration. For the remaining simulation, a limit is placed on the energy storage capacity. If there is overgeneration and energy storage limit is reached, the extra energy is discarded. 

Figure 5 shows the relationship between generation and storage. As the PV system size increases the energy storage capacity dramatically decreases. 

![](http://i.imgur.com/M4hF41v.png)
**Figure 5:** Energy Storage Capacity vs PV system size

##  Cost Analysis
The relationship between generation and storage in Figure 5 is valuable for determining the most cost-effective system. Since solar panels and energy storage have different costs, the algorithm can compute the total system cost of each configuration. Assuming PVs cost $4 per watt installed and battery storage cost $400 per kWh, Figure 6 shows the total system cost for each off-grid configuration.

![](http://i.imgur.com/8zwkEva.png)
**Figure 6:** Total System Cost vs PV system size

## Energy Losses
One of the main disadvantages of the method described is the energy losses due to overgeneration. Since the system is off-grid, energy losses due to overgeneration cannot be sold to the grid. Figure 7 shows the graph of energy losses due to overgeneration. 

![](http://i.imgur.com/Tt2OJfM.png)
**Figure 7:** Energy Losses vs PV system size

## Future Work
The simulation can be improved to make the simulation more realistic. Future work could include statistical distribution of power data. 
