## Visualizations
These first two visualizations compare the average height and weight of the starting lineups of high seeds versus low seeds from the 2026 NCAA tournament. The high seeds are only the one and two seeds from the tournament, which were Duke, Michigan, Florida, Arizona, UConn, Iowa State, Houston, and Purdue. The low seeds are made up of the 15 and 16 seeds from the tournament that these one and two seeds played against in round one, which are Siena, Howard, Praire View A&M, LIU, Furman, Tennessee State, Idaho, and Queens (NC).
<p align="left">
  <img src="00001b.png" width="600">
</p>
<p align="right">
  <img src="000017.png" width="600">
</p>


The next four visualizations look at the effect that physical size has on team success. The first two scatterplots compare average starter height of these same sixteen NCAA tournament teams with their point differential in their round one game as well as their rebounding differential in that game, respectively. The second two compare average starter weights with point and rebounding differential in the teams' round one games. All plots include a line of best fit to help visualize the relationship between the two variables. 
<table>
  <tr>
    <td>
      <img src="000018.png" width="450">
    </td>
    <td>
      <img src="00001a.png" width="450">
    </td>
  </tr>
</table>
<table>
  <tr>
    <td>
      <img src="00001c.png" width="450">
    </td>
    <td>
      <img src="00001e.png" width="450">
    </td>
  </tr>
</table>


## Analysis
The first two visualizations I produced can be used to demonstrate the shear difference in physical size and strength of the starting lineups at these power four schools compared to mid-major universities. I used a five number summary to calculate the summary statistics from these four box plots. Looking at the box plots comparing the average starter height, the median starter height is 78.8 inches compared to 77.3 inches for lower seeds. Other than the one outlier, we can clearly see that high seeds consistently have a higher average starter height. This trend is also proven for average starter weights as the median for high seeds is 215 pounds compared to 203.1 pounds for low seeds. These plots help establish the high major schools as physically dominant.

After establishing the physical dominance of these higher seeds, the second set of plots helped me investigate whether or not these size advantages were actually related to these teams' success on the court. I used codes in r studio to calculate Pearson's correlation coefficient as well as the r squared value of each plot. While each plot represents a positive linear correlation, some were much stronger than others. I found that starter weight tended to have a greater impact on team success than starter height. The correlation between starter weight and point differential was strongest with a value of .78 and an r squared of .61. Starter weight and rebounding differential were close behind with a correlation of .73 and an r squared of .53. On the other hand, starter height had a correlation of .51 with point differential and .44 with rebounding differential, producing r squared values of .26 and .19, respectively. My findings suggest that the average weight of college basketball teams is a far better indicator of success than average height. However, they also demonstrated that these are not perfect correlations as there are so many other variables that contribute to the success of a college basketball team beyond just physical attributes.
