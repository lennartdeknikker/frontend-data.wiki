The final concept I worked out as an assignment for the course [functional programming](https://github.com/lennartdeknikker/functional-programming/wiki/Concept) is used as a starting point for this course, Frontend Data. You can view that application [here](https://lennartdeknikker.github.io/functional-programming/).

# Starting point
As you can see below, I started out with my online data visualisation showing all Indonesian ancestor statues on a map.
![starting concept](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/screenshots/current_application_screenshot.png)

So far, the interaction entailed:
- zooming
- clicking area's to see the name of certain provinces.
- Clicking points to get a list of all statues found at that location.

## Possibilities for additions
- It would be nice to show the list of statues found at the locations in a more interesting way.
  - I could take the time to make a timeline and show the selected objects there. Maybe add the possibility to scroll through the timeline and show images of those objects below.
- Since I programmed the application in a way that makes it not that hard to have it show different objects, I would like to enable users to select different objects and update the map accordingly.

![first sketch](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/sketches/sketch%201.jpeg)
After coming up with these ideas, I worked out this sketch to get an idea of what the application could look like after adding those interactions. I also started writing down some issues to split the process up in more comprehensible parts.

# Final concept
The key idea is to enable visitors of the [Museum Volkenkunde](https://www.volkenkunde.nl/) to explore the (Indonesian) collection online. For now it seemed best to focus on one location first, so the application just works for Indonesian objects. Users can search for keywords and explore the origin locations of the objects on a map. The map shows at what locations objects are found and how many. Users can also click on the points shown on the map to get a more detailed list and pictures of the objects found there. The screenshots below will show all functionalities in more detail:

# Screenshots
## Start screen
![screenshot](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/screenshots/screenshot1.png)
The start screen just shows the map of Indonesia. Users can explore the map by zooming and/or hovering over areas to see the names:

![screenshot](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/screenshots/screenshot10.png)

## Searching for keywords
![screenshot](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/screenshots/screenshot9.png)
The user can search for keywords to explore the collection. A few suggestions are given to get you started. When a keyword is given, objects with that tagword are shown on the map. In the right upper corner, the legend will show the data extent for that object. When given another keyword, the legend will update accordingly.

## Zooming
![screenshot](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/screenshots/screenshot4.png)
When zoomed in, the bigger dots will get transparent, so the smaller dots behind those can be seen.

![screenshot](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/screenshots/screenshot5.png)
At the maximum zoom-level, the dots lose their transparency and will dramatically shrink in size so it's easier to pinpoint the origin location. I added this functionality, because there's no other reason for zooming in that far than wanting to know the exact locations.

## List
### Image view
![screenshot](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/screenshots/screenshot6.png)
When a dot is clicked. The window will automatically scroll down to the list view showing those objects in more detail. On default, it will just show the images.

![screenshot](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/screenshots/screenshot7.png)
Those can be enlarged by clicking on them, so users can see more detail.
### Details view
![screenshot](https://raw.githubusercontent.com/lennartdeknikker/frontend-data/master/wiki-resources/screenshots/screenshot8.png)
Users can also toggle between the default image view and a details view. The details view shows ID-codes, sizes and exact origin locations for all objects.