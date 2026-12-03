### College Basketball: The Relationship Between Player Size and Team Success
## Motivation
As an undersized college basketball player, I have always wished to be a little bit taller. College basketball coaches and teams have always sought after taller and more physically dominant players, for obvious reasons. However, do they sometimes put too much of an emphasis on physical size? For this project, I decided to investigate the relationship between team's average physical size and its impact on success. Are taller and stronger college basketball teams always at an advantage?
## Data Source
I was able to find all the data that I needed on sports-reference.com college basketball page. I used it to access the starting lineups from all sixteen NCAA tournament teams that I collected data on as well as each starter's player profile that included their height and weight. It also provided me with each team's NCAA tournament first round game result and full team statistics from that game.
## Processing Steps
I began by accessing sports reference's college basketball page to collect my raw data. I first listed out the sixteen NCAA tournament teams that I would be using in my dataset in an excel spreadsheet, including every one, two, three, and four seed in the tournament. I then gathered my raw data by going through each team's starting lineup and recording every starter's height, weight, and position. Cleaning this raw data was the most strenuous part of my project. For the heights, I converted each player's height to inches before calculating the average guard height, forward height, and overall height of each team's starting lineup. I then calculated the average weight of each team's starting lineup in pounds; no converting had to be done here. Finally, I looked at each team's first round NCAA tournament game and recorded their point differential and rebounding differential from that game, using negatives when they lost those categories. All these steps helped me to produce a clean and clear data set that allowed to perform a proper analysis.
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

After establishing the physical dominance of these higher seeds, the second set of plots helped me investigate whether or not these size advantages were actually related to these teams' success on the court. I used codes in r studio to calculate Pearson's correlation coefficient as well as the r squared value of each plot. While each plot represents a positive linear correlation, some were much stronger than others. I found that starter weight tended to have a greater impact on team success than starter height. The correlation between starter weight and point differential was strongest with a value of .78 and an r squared of .61. Starter weight and rebounding differential were close behind with a correlation of .73 and an r squared of .53. On the other hand, starter height had a correlation of .51 with point differential and .44 with rebounding differential, producing r squared values of .26 and .19, respectively. My findings suggest that the average weight of college basketball teams is a far better indicator of success than average height. Thus, this would make strength a more important attribute than height. However, they also demonstrated that these are not perfect correlations as there are so many other variables that contribute to the success of a college basketball team beyond just physical attributes.
