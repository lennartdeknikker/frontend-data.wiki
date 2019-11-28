The final concept I worked out as an assignment for the course [functional programming](https://github.com/lennartdeknikker/functional-programming/wiki/Concept) will be used as starting point for this course, Frontend Data. You can view that application [here](https://lennartdeknikker.github.io/functional-programming/).

# Starting point
As you can see below, I built an online data visualisation showing all Indonesian ancestor statues on a map.
![starting concept](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/screenshots/current_application_screenshot.png)

Right now, the interaction entails:
- zooming
- clicking area's to see the name of certain provinces.
- Clicking points to get a list of all statues found at that location.

# Possibilities for additions
- It would be nice to show the list of statues found at the locations in a more interesting way.
  - I could take the time to make a timeline and show the selected objects there. Maybe add the possibility to scroll through the timeline and show images of those objects below.
- Since I programmed the application in a way that makes it not that hard to have it show different objects, I would like to have users be able to select different objects and update the map accordingly.

![first sketch](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/sketches/sketch%201.jpeg)
After coming up with these ideas, I worked out this sketch to get an idea of what the application would look like after adding those interactions.
I also wrote down some issues to split the process up in more comprehensible parts.

# Final concept
### Start screen

![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot2.png)
The start screen just shows the map of Indonesia. Users can explore the map by zooming and/or hovering over areas to see the names

### Searching for keywords
![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot3.png)
The user can search for keywords to explore the collection. A few suggestions are given to get you started. When a keyword is given, objects with that tagword are shown on the map. In the right upper corner, the legend will show the data extent for that object. When given another keyword, the legend will update accordingly.

### Zooming
![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot4.png)
When zoomed in, the bigger dots will get transparent, so the smaller dots behind those can be seen.

![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot5.png)
At the maximum zoom-level, the dots lose their transparency and will dramatically shrink in size so it's easier to pinpoint the origin location. I added this functionality, because there's no other reason for zooming in that far than wanting to know the exact locations. 
### List
#### Image view
![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot6.png)
![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot7.png)
#### Details view
![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot8.png)
### Legend
![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot9.png)
### Location
![screenshot](https://github.com/lennartdeknikker/frontend-data/blob/master/wiki-resources/screenshots/screenshot10.png)
Check out my [wiki](https://github.com/lennartdeknikker/frontend-data/wiki/) for more information on the concept.