Welcome to the offgrid-solar-power-system wiki!

The technologies to provide a building with 100% renewable energy already exists. Solar panels with energy storage can independently provide all the electrical power that a building needs. The question is, how much solar power and how much energy storage are required to make sure the building always has enough power. I wrote an algorithm to compute these quantities and found many possible configurations that are inversely related. In other words, the required amount of energy storage for an off-grid system is inversely related to the PV system size. This is because the minimum PV size requires seasonal storage, storing energy in the summer to use during the winter, which involves a lot of storage. Increasing the PV system size beyond the minimum dramatically reduces the need for seasonal storage. Since each off-grid configuration has a different cost, the algorithm also computes the price of each configuration to determine the most cost-effective off-grid power system. 


![](http://i.imgur.com/PVMhQOt.png)

The algorithm needs two inputs: the expected annual time-series power demand of the building and the expected annual time-series power output of the solar panels. The red graph above shows the expected annual time-series power demand of a commercial building in San Diego that has an electrical consumption of about three homes.  This data, obtained from [OpenEI](https://en.openei.org/datasets/dataset/commercial-and-residential-hourly-load-profiles-for-all-tmy3-locations-in-the-united-states), forecasts the power consumption for every hour of the year. The blue graph above shows the expected annual time-series power output of the solar panels. This data, obtained from [PVWatts](http://pvwatts.nrel.gov/), forecasts the power output for every hour of the year. 

![](http://i.imgur.com/NndMums.png)
The algorithm first finds the PV system size that has an expected annual generation equal to the expected annual consumption of the building. In this example, the expected annual consumption of the building is 17,338 kWh.

Next, the algorithm simulates the energy storage system over three years which is shown on the right. This configuration is considered **unstable** since the energy stored continues to decrease. Next, the algorithm increases the PV system size and simulates the energy storage system again. Note, on the graph, the year starts and ends in the Summer.
![](http://i.imgur.com/Vcxc258.png)
This graph shows the energy stored over three years after scaling the PV system by 2%. This configuration is still **unstable** since the energy stored continues to decrease. Next, the algorithm increases the PV system size and simulates the energy storage system again.
![](http://i.imgur.com/ie6oZTM.png)
This graph shows the energy stored over three years after scaling the PV system by 4%. This configuration is considered **stable** since the energy stored completes the same cycle each year.

The amplitude of this plot specifies the required energy storage capacity for this PV system size. 

Then, the algorithm continues increasing the PV system and calculates the required battery storage capacity each time. However, after stability is achieved, the algorithm limits the energy stored to a maximum value.
![](http://i.imgur.com/YLkkAlW.png)
This graph shows the energy stored over three years after scaling by 10%. The amplitude of this graph is 1190kWh which specifies the required energy storage capacity for this PV system size.
![](http://i.imgur.com/9FtlX0P.png)
The figure on the left shows an inverse relationship between the required energy storage capacity and the PV system size. The figure on the right shows the price of each configuration.