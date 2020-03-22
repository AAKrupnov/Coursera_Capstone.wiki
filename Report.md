### Data sources

For building recommendation system I used primarily Foursquare location data 

### Data preparation

For making departure neighbourhood profile I require list of venues surrounding given address along with their categories and caegory IDs. 

I tried using bounding box in Foursquare queries, but it appeared that it doesn't work properly: within same neighbourhood where I've got 39 venues using radius 

Target city is divided to equally sized areas partially overlapping one another. Total number of adeas should cover most part of big city square Partial overlapping is used to solve 'one more step' problem, when some required venues are located just beyond the border of Area 1 and some - just in front of it. In a case like this, Area 2 that overlaps a part of Area 1 from that particular side, will contain all of them. 

For target region I make queries limiting results to the list of venue categoty IDs present at the departure point. Thus I achieve two goals. First, I select only the information relevant to the task of comparing new neighbourhoods with the old one. 

Second, I deal with a problem of limit for number of results of one SEARCH query. Foursquare applies a limit so you can't get more than 50 venues within 1 query and daily number of queries is limited as well. For a big city like London you should make approx. 120-150 queries to cover the substantial part of the map.

I use One hot encoding 

### Recommendation system 

I used content-based recommendation system algorythm. 

 