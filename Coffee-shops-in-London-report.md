# Finding gaps in the market for coffee shops near London Underground stations

Simon Cottrell

10 April 2021

## Introduction

### Background
The London Underground (informally known as the "tube") is a very heavily used local rail system in London, the capital city of the United Kingdom.  In normal times (outside of the COVID-19 pandemic), tens of thousands of people pass through a typical central London tube station each day, and it can be observed that there is a high demand for light food and drink establishments, such as coffee shops, from station users.  This report aims to help a business looking to set up a coffee shop in central London to identify where there may be a gap in the market.

### Problem
Obviously the number of existing coffee shops in the vicinity of a station is one factor in predicting where there may be a gap in the market.  However, the size of the potential market is determined by the number of people passing through the area.  As a proxy for this, we will make use of station usage data.  We will identify stations that have a low density of coffee shops nearby, in relation to the number of station users.  We will then geographically cluster such stations, to see if there are any particular parts of the city where they occur.


## Data

### Data sources
A list of London Underground stations, including fare zones and usage statistics for 2019 (before the COVID-19 pandemic) is available on [Wikipedia](https://en.wikipedia.org/wiki/List_of_London_Underground_stations).  Geographic coordinates for each station are available on [OpenStreetMap](https://wiki.openstreetmap.org/wiki/List_of_London_Underground_stations).  We will scrape these two pages and combine the tables.  We will restrict our analysis to the central zone (Zone 1), as the other zones are predominantly residential areas, so there is likely to be less demand there for coffee shops from station users.

For each station in Zone 1, we will use the Foursquare API to find coffee shops within 200 metres of each station.  We will then calculate the number of coffee shops per million station users for each station, and further analyse the locations of the stations with a low value of this ratio.


## Methodology

### Station data retrieval and cleaning
A list of London Underground stations, including fare zones and usage statistics, was downloaded from [https://en.wikipedia.org/wiki/List_of_London_Underground_stations](https://en.wikipedia.org/wiki/List_of_London_Underground_stations) and the table was parsed using `pandas`.  Only stations in Zone 1 (including those lying on the Zone 1/2 boundary) were retained for analysis.  A similar table of London Underground stations, but containing geographical co-ordinates of the stations, was obtained from [https://wiki.openstreetmap.org/wiki/List_of_London_Underground_stations](https://wiki.openstreetmap.org/wiki/List_of_London_Underground_stations).  This was merged with the main table to produce a table of all zone 1 stations with the following information:
* Name
* 2019 usage (millions)
* Latitude
* Longitude

Unfortunately there are a few anomalies in the data, which were resolved as follows:
* In the Wikipedia table, `Edgware Road` in fact refers to two nearby stations, which each have their own usage figure.  The OpenStreetMap table uses suffixes to distinguish them.  The table extracted from Wikipedia was manually edited to use the same suffixes as the OpenStreetMap table before merging.
* Some large stations have two parts, which are listed separately in the Wikipedia table and/or the OpenStreetMap table, but there is just a combined usage figure for the whole station.  In order to retain just one entry for the whole station, duplicate station names were removed after merging the tables.

### Obtaining data on existing coffee shop locations
The Foursquare API was used to obtain a list of coffee shops within a 200-metre radius of each zone 1 station.  The 200-metre threshold was chosen because in most cases this avoids overlap between the areas around nearby stations, which can be seen by plotting the area around each station on a map.

The density of coffee shops in relation to the number of station users was then calculated by dividing the number of coffee shops by the usage figure for each station.  The stations with the lowest ratio of coffee shops to station users (<0.3 per million, which includes 20 stations), were taken for further analysis.

### Clustering the stations with a low density of coffee shops
The locations of the stations with a low density of coffee shops (relative to station users) were clustered using _k_-means clustering, to see whether there was any pattern to where in London these stations were located.  Local knowledge was applied to use the most appropriate value of _k_.  These clusters were plotted on a map.


## Results
The map below shows the locations of the 20 stations with the lowest ratio of coffee shops to station users:

![](https://github.com/simoncottrell/Coursera_Capstone/blob/master/Low%20coffee%20stations.png)

_k_-means clustering was performed using various values of _k_, and using local knowledge, it was judged that _k_=6 gave the most appropriate grouping of stations.  The map below shows the clusters, with the radius of the marker proportional to the number of stations in the cluster:

![](https://github.com/simoncottrell/Coursera_Capstone/blob/master/Low%20coffee%20stations%20clustered.png)


## Discussion
Six geographical clusters of stations were identified where there may appear to be a gap in the market for coffee shops, based on numbers of existing coffee shops and station usage figures.  I have identified three groups from these clusters:
1. This group comprises two clusters around the edge of the royal parks (Hyde Park and Green Park).  Whilst in principle there may be a gap in the market for coffee shops in these areas, the proximity to the parks may mean that the availability of suitable premises is limited.
2. This group comprises two clusters on the edge of the central London area, around South Kensington and Vauxhall/Pimlico.  These are primarily residential areas, so many of the station users will be near to their homes as they are passing through the station, so they may be less inclined to stop and visit coffee shops.
3. This group comprises two clusters in the most central part of London - one around Covent Garden, which is a major tourist area, and one around the City of London/London Bridge, which is a major business district.  Users of these stations are particularly likely to be visitors to the area, which may increase their demand for coffee shops.

I therefore recommend that someone looking to establish a new coffee shop should consider the Covent Garden or City of London/London Bridge areas, as these areas are likely to have a particularly high demand, relative to what the raw figures would suggest.


## Conclusion
I have performed an analysis of the density of coffee shops, relative to station usage figures, around central London Underground stations, to identify where there may be a gap in the market.  I identified several geographical clusters of stations with a low number of coffee shops, and applied additional local knowledge to suggest which of these may be particularly suitable to look to establish a new coffee shop.