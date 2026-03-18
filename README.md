# Pump Operations Survival Analysis

In this project, the Steering Committee of Center for Risk Management (the Committee") is seeking an analysis for the pump stations in the gulf coast area to help better prepare for future hurricanes. There is a critical 48-hour window in a hurricane, and if a pump fails during this window, flood waters begin to rise too quickly which leads to catastrophic damage to homes and businesses in the area, with severe loss of life. Pumps have a variety of fail reasons during a hurricane, and four are currently tracked by the Committee: Overflow or accumulation of water that submerges the pump (Flood), Mechanical failure of the pump motor (Motor), Onshore gush of water usually associated with a levee or structural failure (Surge), and Accumulation of trash or landslide materials (Jammed). There are several factors that potentially influence the survivability of the pump stations, and my task was to identify these influences and evaluate which pumps should receive upgrades (given that certain pumps have certain eligibility for upgrade).

Given this challenge, I was able to determine that the generalized gamma distribution is best for matching the underlying data. The two influencial variables identified by performing backward elimination with the BIC criterion were Servo and Slope. I discovered that pumps with the servomachanism u0grade have a 47% longer median time to failure than pumps without it, while holding all else equal.

With the budget of $2.5 million, and only one upgrade allowed per pump, I identified the eligible pumps that should receive servo upgrades to increase their expected survival time. In order to save the most pumps possible, I decided to apply the upgrades to only pumps that would survive past the 48-hour window AFTER receiving the upgrade, with the mindset that two almost-surviving pumps are not more valuable than one suriving and one failing pump. Given my selected upgrades, I expect to gain 155 survival hours to the pumps that are upgraded, in total. The 16 selected pumps are now expected to survive the 48-hour window, thus reducing the total damage anticipated from pump failure. 

## Tools Used:
- R
- dplyr
- ggplot2
- foreign
- survival
- survminer
- rms
- flexsurv
- reticulate
