# TX-election-data-maps

This repository was created to explore Texas election returns and their trends for the period of 2016-2026. 

## The charts
-  **[3D Map of Texas Elections](tx_multi_year_map.html)**: winners and vote margins by county
-  **[Where the Electoral Gains Came From](tx_margin_waterfall4.html)**: aggregated margins by county size
-  **[Rise and Fall: Presidential-to-Midterm Vote Changes in Texas](tx_turnout_change.html)**: changes in total votes by party and county size
-  **[Estimated Votes by Voter Group, Texas Exit Polls](tx_exit_poll_staircase4.html)**: estimated total party votes by exit polling questions and answers

## Data Sources
*Voter results: Texas Secretary of State; 
County populations: US Census Bureau population estimates; 
Polling data: CNN, ABC News, and NBC News, conducted by Edison Research / National Election Pool*

## Method - Texas Election Map

Initially, I wanted to visually explore how county preferences were changing over time. After a cursory review, it appeared there were significant differences between how voters chose higher-profile offices such as President and US Senators, versus lower-profile statewide races. To compare the differences to the latter, I chose Governor and Railroad Commissioner, as at least one was consistently available in all of the Presidential and midterm election years. 

 
--*A WORD ON MARGINS*--

Much of this visual analysis centers on marginal vote totals ("margins"), which is the *extra* amount of votes a candidate received relative to their opponent. Consider, for example, a county that only has 10,000 active voters, of which 5,500 vote Republican and 4,500 vote Democrat. One way to portray both results is with two pylons - red and blue - emerging from the county showing each vote total side by side. 

However, if a Republican candidate only depended on this county to win office, while the initial 4,500 votes they received was indeed necessary, that amount is effectively a wash against the Democrat's 4,500 votes. A more visually succinct way to portray this result would be a single red pole with 1,000 votes, showing the amount the Republican candidate received that put them over the top and allowed them to secure a victory. 

Given that there are 254 counties in Texas and I wished to examine nearly a dozen races over a decade, I chose the simpler version so that the viewer would have a less crowded field to view and wouldn't have to repeatedly perform subtraction equations to determine how well one candidate did over the other. The margin presents that result instantly. 

For the viewer, the margin could be thought of as the extra "enthusiasm" that a population has for one candidate or the other. In this map, taller pylons will denote increased support, while shorter pylons will indicate that the result was relatively closer to a tie in that county. 

 
--*WHY A 3D VIEW WAS CHOSEN*--

A common criticism of two-dimensional election results maps is that they give the impression that large masses of people statewide are overwhelmingly voting for one candidate or the other. This impression betrays the underlying factor of population density, which would show that small groups of people live in many of those areas. Rural communities tend to favor conservative candidates, while urban communities tend to lean liberal. Critics have put it more simply with the phrase, "land doesn't vote, people do." That why I used a combination of indicators here to show multiple facets of voting at once:

- Pylon color = candidate who won the county
- Pylon height = candidate's margin of victory
- Pylon thickness = relative total votes cast
- County shading = color indicates which party won all races listed, or whether the results were split


