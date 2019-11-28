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
