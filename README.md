# US particulate emissions — exploratory analysis

**Historical coursework | Environmental data visualization**

## Question
How do recorded PM2.5 emissions vary by year, geography and source category in the course National Emissions Inventory extract (1999, 2002, 2005, 2008)?

## Reproduction
1. Install R and ggplot2.
2. Run from the repository root. Scripts download and extract the legacy course NEI ZIP containing `summarySCC_PM25.rds` and `Source_Classification_Code.rds`. If the old URL is unavailable, obtain the matching authorized course extract.
3. Load ggplot2, then run each of `plot1.R` through `plot6.R`.
   ```r
   library(ggplot2)
   for (i in 1:6) source(paste0("plot", i, ".R"))
   ```
4. Inspect the resulting PNGs and check geographic/source filters and units against the original question.

## Archived outputs
| Plot | Question |
| --- | --- |
| [1](plot1.png) | National total emissions by year |
| [2](plot2.png) | Baltimore total emissions |
| [3](plot3.png) | Baltimore emissions by source type |
| [4](plot4.png) | Coal combustion-related emissions |
| [5](plot5.png) | Baltimore motor vehicle emissions |
| [6](plot6.png) | Baltimore versus Los Angeles motor vehicle emissions |

![Archived national emissions plot](plot1.png)

## Scope
These are descriptive aggregations of reported emissions, not causal estimates of policy effects or human exposure. The archived scripts may need compatibility fixes for current R/ggplot2. Plot 6 contains a title with 1998 although the course data begin in 1999. No new run was performed. Original course instructions remain in Git history.
