# Splitting up the code using a bundler
As part of the last feedback session for functional programming, Danny recommended splitting up the code in different modules or utilities. That will be the first part of improving my application. I started off installing the Parcel bundler, which gave me an error right away saying:
```
map.js:52 Uncaught ReferenceError: regeneratorRuntime is not defined
```
After some research, apparently Babel, which is used by Parcel doesn't support async await. By adding `import "babel-polyfill";` this could easily be fixed.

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
