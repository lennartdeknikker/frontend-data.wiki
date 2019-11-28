# Splitting up the code using a bundler
As part of the last feedback session for functional programming, Danny recommended splitting up the code in different modules or utilities. That will be the first part of improving my application. I started off installing the Parcel bundler, which gave me an error right away saying:
```
map.js:52 Uncaught ReferenceError: regeneratorRuntime is not defined
```
After some research, apparently Babel, which is used by Parcel doesn't support async await. By adding `import "babel-polyfill";` this could easily be fixed.

# Adding Item search
After splitting up the code, it became easier to see how to implement a search bar to change the map to display different kind of items. I now have a settings object that just needs to get a different query when sent to the `addDataVisualisation` function to establish that.

First, I added a searchbar to my html:
`<div id="search_bar">Search for items: <input type="text" id="search_input"></div>`

Then I wrote a function to store different variables in the SPARQL query like this

```js
function loadMapWithItemType(searchWord) {
  document.querySelector('#map_container').innerHTML = "";
  // endpoint and query definitions
  const query = `
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX dc: <http://purl.org/dc/elements/1.1/>
  PREFIX dct: <http://purl.org/dc/terms/>
  PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
  PREFIX edm: <http://www.europeana.eu/schemas/edm/>
  PREFIX foaf: <http://xmlns.com/foaf/0.1/>
  PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
  PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
  PREFIX geo: <http://www.opengis.net/ont/geosparql#>
  PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
  PREFIX gn: <http://www.geonames.org/ontology#>
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
  SELECT (SAMPLE(?identifier) AS ?identifierSample) ?title ?placeName ?imageLink ?extent ?lat ?long WHERE {
    <https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
    ?place skos:prefLabel ?placeName .
    VALUES ?type {"${searchWord}"}
    ?cho    dct:spatial   ?place ;
            dc:title      ?title ;
            dc:type       ?type ;
            dc:identifier ?identifier ;
            dct:extent    ?extent ;
            edm:isShownBy ?imageLink .
    ?place  skos:exactMatch/wgs84:lat   ?lat .
    ?place  skos:exactMatch/wgs84:long  ?long .
  }
  GROUP BY ?identifier ?title ?place ?placeName ?type ?imageLink ?lat ?long ?extent
  `;

  console.log(query);

  // application settings
  const settings = {
    init: {
      targetDiv: '#map_container',
      endpoint: "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-29/sparql",
      query: query,
      mapJson: 'https://raw.githubusercontent.com/rifani/geojson-political-indonesia/master/IDN_adm_1_province.json',
      svgSize: ['100%', '100%']
    },
    render: {
      scaleExtent: [.5, 20],
      minValueInData: 3,
      maxValueInData: 200
    },
    projection: {
      center: [120,-5],
      scale: 1600,
      translation: [window.innerWidth / 1.8, window.innerHeight/2.3]
    }
  }

  AddDataVisualisation(settings);
}
```

Then I added an eventlistener to the `<input id="search_input">` like this:
```js
document.querySelector('#search_input').addEventListener('keypress', function (e) {
  let searchWord;
  let key = e.which || e.keyCode;
  if (key === 13) {
    searchWord = this.value;
    loadMapWithItemType(searchWord);
  }
});
```
# Changing the file structure
Later on, when the settings object became a little bigger, I decided to store it in a seperate `settings.json` file:
```json
{
	"init": {
		"targetDiv": "#map_container",
		"endpoint": "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-29/sparql",
		"keyWord": "",
		"mapJson": "https://raw.githubusercontent.com/rifani/geojson-political-indonesia/master/IDN_adm_1_province.json",
		"svgSize": ["100%", "100%"]
	},
	"render": {
		"scaleExtent": [0.5, 20],
		"dataExtent": [0, 1]
	},
	"projection": {
		"center": [120, -5],
		"scale": 1400,
		"translation": [2, 2.6]
	},
	"legend": {
		"enabled": true,
		"targetDiv": "#legend",
		"height": "6.5em",
		"width": "150px"
	}
}
```
I added a main.js file that is loaded into the index.html. Right now, main.js just contains some imports and running `addDataVisualisation()` with the obtained settings from `settings.json`
```js
import 'babel-polyfill';
import { AddDataVisualisation } from './datavis/index';
import * as settings from './datavis/settings.json';

// adds the datavisualisation to the html using the settings defined in settings.json.
AddDataVisualisation(settings);
```
My file structure of the `.src/` folder now looks like this:

---
- index.html
- main.js
- styles.scss
---
- datavis/
  - index.js
  - zoom.js
  - map.js
  - datapoints.js
  - search.js
  - legend.js
  - list.js
  - utilities.js
  - settings.json
---
- assets/
  - logo-volkenkunde.svg
---
- favicon.png

## datavis seperation
All JavaScript needed to load the datavisualisation is now contained in a seperate `.datavis/` folder.

### index.js
This file contains just one function, rendering the datavisualisation by importing all necessary functions from the other files.
``` js
// imports for d3 and the loadMap function that is the basis of the visualisation.
import * as d3 from 'd3';
import { loadMap } from './map';
// imports for different functionalities.
import { addZoomToSvg } from './zoom';
import { addSearch } from './search';
import { addLegendSvg } from './legend';
```
As you can see, I split up different functionalities into different modules. There's one function to add zoom-functionality, one to add search and one to add the legend. The visualisation can be rendered without either one of these, so the different modules work independently now and can be removed, added or changed whenever needed.

```js
// Adds a datavisualisation with specific settings.
function AddDataVisualisation(settings) {
	document.querySelector(settings.init.targetDiv).innerHTML = '';
	const svg = d3
		.select(settings.init.targetDiv)
		.append('svg')
		.attr('width', settings.init.svgSize[0])
		.attr('height', settings.init.svgSize[1]);
```
First, the svg is created, using the different settings obtained from `index.json`.
```js
	// map and datapoint projection settings
	const translation = [
		window.innerWidth / settings.projection.translation[0],
		window.innerHeight / settings.projection.translation[1],
	];
	const projection = d3
		.geoMercator()
		.center(settings.projection.center)
		.scale(settings.projection.scale)
		.translate(translation);
```
Then the translation and projection is stored in two variables.
```js
	// add zoom functionality to svg, then load the map, then load the datapoints
	addZoomToSvg(settings, svg).then(g =>
		loadMap(settings.init.mapJson, g, projection).then(
			addSearch(g, projection, settings, settings.init.endpoint).then(
				addLegendSvg(settings)
			)
		)
	);
}

export { AddDataVisualisation };
```
Finally, the asynchronous functions are called one by one, using `.then()`-statements. This structure makes sure that the functionalities load after the elements they influence, passing any necessary variables to the next.

### zoom.js
This file exports two functions: 
- `addZoomToSvg()` used in `index.js`
- `adjustCirclesToZoomLevel()` called on zoom events and used in `datapoints.js` to render the right circle radius when the points are rendered first.

#### AddZoomToSvg()
This function first creates an object `zoom` using the `scaleExtent` defined in `settings.json`.
```js
async function createZoomObject(settings) {
	const zoom = d3.zoom().scaleExtent(settings.render.scaleExtent);
	return zoom;
}
```
#### addZoomHandlers()
Then handlers are added to accommodate zoom functionality on events:
```js
function addZoomHandlers(zoom, zoomGroup, settings, svg) {
	function zoomHandler() {
		zoomGroup.attr('transform', d3.event.transform);
		adjustCirclesToZoomLevel(d3.event.transform.k, zoomGroup, settings);
	}

	function clickToZoom(zoomStep) {
		svg
			.transition()
			.duration(500)
			.call(zoom.scaleBy, zoomStep);
	}

	function resetProjection() {
		svg
			.transition()
			.duration(500)
			.call(zoom.transform, d3.zoomIdentity);
	}

	zoom.on('zoom', zoomHandler);

	// makes it possible to zoom on click with adjustable steps,
	// and resets the projection when search input is changed.
	d3.select('#btn-zoom--in').on('click', () => clickToZoom(2));
	d3.select('#btn-zoom--out').on('click', () => clickToZoom(0.5));
	d3.select('#search_input').on('select', () => resetProjection());
	d3.select('#search_input').on('click', () => resetProjection());
	return zoomGroup;
}
```
The function `clickToZoom()` is used to make it possible to zoom by using the buttons as well as zooming in by scrolling. `resetProjection` makes the projection reset when the user goes back to using the search input to search for different objects.

#### adjustCirclesToZoomLevel()
As you can see in `addZoomHandlers()`, the before mentioned `adjustCirclesToZoomLevel()` function is called on each zoom event. This function has a few helper functions to obtain the extent in radius, depending on the zoom-level and to calculate the factor by which the data needs to be multiplied to get the right radius.

When those variables are calculated, the function then calls two functions to both change the radius for each circle as well as the opacity, based on how far a user has zoomed in/out at that moment.
```js
// adjusts the shown datapoints to the zoomlevel using the functions above.
function adjustCirclesToZoomLevel(zoomLevel, zoomGroup, settings) {
	const [minRadius, maxRadius] = calculateRadiusExtent(zoomLevel);
	const maxZoomLevel = settings.render.scaleExtent[1];
	const factor = calculateFactor(minRadius, maxRadius, settings);

	changeCircleRadius(zoomGroup, factor, minRadius, maxRadius);
	changeCircleOpacity(zoomGroup, zoomLevel, maxZoomLevel);
}
```
##### Helper function 1:   calculateRadiusExtent()
This first helper function uses a formula I broke my head on for an hour to calculate a minimum and maximum radius extent, based on the current zoom level. When the user zooms in 7 times or more, the radius of the circle returned, is either 1 or 2.5, depending on what side of the median the amount of objects is at. This results in smaller circles that make it easier to pinpoint the location when zoomed in at the maximum level.
```js
// calculates the extent of the circle radius.
function calculateRadiusExtent(zoomLevel) {
	const min = zoomLevel / 3 < 2 ? 3 - zoomLevel / 3 : 1;
	const max = zoomLevel * 7 < 37.5 ? 40 - zoomLevel * 7 : 2.5;
	return [min, max];
}
```
##### Helper function 2: calculateFactor()
This second helper function calculates the factor by which the radius needs to be multiplied in order to get the right radius. This function uses the radius extent supplied by the previous helper function and the data extent provided in `settings.json`.
```js
// calculates the factor on which to transform the size of the circles.
function calculateFactor(minRadius, maxRadius, settings) {
	return (
		(maxRadius - minRadius) /
		(settings.render.dataExtent[1] - settings.render.dataExtent[0])
	);
}
```
#### changeCircleRadius()
This function uses the factor and radius extent provided by the helper function to change the radius for all circles shown on the map. When the result is bigger or smaller than the min or max radius, respectively either is returned. I also added a transition to have the circles change in size gradually.
```js
// changes the radius of the datapoint circles according to zoomlevel.
function changeCircleRadius(g, factor, minRadius, maxRadius) {
	g.selectAll('circle')
		.transition()
		.duration(500)
		.attr('r', d => {
			if (d.amount * factor < minRadius) {
				return minRadius;
			}
			if (d.amount * factor > maxRadius) {
				return maxRadius;
			}
			return d.amount * factor;
		});
}
```
#### changeCircleOpacity()
This function then changes the opacity of all datapoints according to the zoom level. When zoomed in more than halfway the maximum zoomlevel, the opacity is set to 1 again. I did that for the same reason the radius gets smaller when zoomed in at the maximum. Users can then see clearly at what location the data is pinpointed.
```js
// changes the opacity of the datapoint circles according to zoomlevel.
function changeCircleOpacity(g, zoomLevel, maxZoomLevel) {
	if (zoomLevel < maxZoomLevel / 2) {
		g.selectAll('.datapoint').attr('fill-opacity', 0.3 + 0.7 / zoomLevel);
	} else {
		g.selectAll('.datapoint').attr('fill-opacity', 1);
	}
}
```

