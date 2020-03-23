### Introduction/Business Problem

According to the latest information published by the U.S. Census Bureau the percentage of people that move every year equates to 14% of the population (or roughly 40 million). According to U.N. data the number of international migrants worldwide has continued to grow over the past seventeen years, reaching 258 million in 2017, up from 248 million in 2015, 220 million in 2010, 191 million in 2005 and 173 million in 2000. These people relocating in search of new jobs, career opportunities etc. They leave their neighbourhoods they are used to and come to mostly unknown places.

How can we make relocations more comfortable to reduce inevitable stress of coming to a new city andmake people fill people as much at home as possible? This will surely be useful for their productivily, health and wellbeing. 

Imagine you want to move to another city to join a team of Data Scientists working on a project of your dreams (imagine there's no cononavirus quarantines either). You like the neighbourhood you live in and you want to have similar set of venues (shops, caffees etc.) around your new home. So, where it should be? In what neighbourhood should you look for an apartment to rent when you come to your new city?

Well, the answer can be obtained using the recommendation system 'There's No Place Like Home'. 

First, a user should submit his/her current address (or, if user is not quite happy with his/her current neighbourhood, he/she may submit any other known address that seems attractive enough). Geographical coordinates of the place will be acquired as well as a list of venues situated around it. 

Then, a user should provide the name of the city he/she is to move to. City map will be divided to squares and then the system will determine the one that's most similar to user's present address according to the set of venues in it. 

The result would be presented to user in the form of an address of the center of the most similar square, so that user would have a starting point to look for a property to rent.

### Data sources

User should enter his/her present (or departure) address and the city he/she is about to relocate to. System is not limited to any geographical location, the only limitation is the amount of information in Foursquare base. 

Geographical coordinates of user's home will be acquired using Nominatim Geocoder. 

Then Foursquare queries will be used to acquire data on venues surrouding given location and build a dataset to perform collaborative filtering to figure out the perfect location for our user to move to.




Finally reverse geocoder will provide an address of the location (based on it's coordinates) that was choosen as the most suitable for relocation.

### Data preparation

For making departure neighbourhood profile I require list of venues surrounding given address along with their categories and caegory IDs. 

I tried using bounding box in Foursquare queries, but it appeared that it doesn't work properly: within same neighbourhood where I've got 39 venues using radius 

Target city is divided to equally sized areas partially overlapping one another. Total number of adeas should cover most part of big city square Partial overlapping is used to solve 'one more step' problem, when some required venues are located just beyond the border of Area 1 and some - just in front of it. In a case like this, Area 2 that overlaps a part of Area 1 from that particular side, will contain all of them. 

For target region I make queries limiting results to the list of venue categoty IDs present at the departure point. Thus I achieve two goals. First, I select only the information relevant to the task of comparing new neighbourhoods with the old one. 

Second, I deal with a problem of limit for number of results of one SEARCH query. Foursquare applies a limit so you can't get more than 50 venues within 1 query and daily number of queries is limited as well. For a big city like London you should make approx. 120-150 queries to cover the substantial part of the map.

I use One hot encoding 

### Recommendation system 

I used content-based recommendation system algorythm. 

 