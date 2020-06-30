This page documents the process for how to get from a spreadsheet of companies to a new map, deployed to the site.

<img alt="map creation workflow" src="https://github.com/energy-society/energy-industry-maps/raw/develop/doc/map-creation-workflow.png" width="800" />

## 1. The spreadsheet

At this point, we assume you have a list of POIs in a spreadsheet, and it's been exported to a csv. The csv MUST contain the following columns, in any order:
```
idx company city tax1 tax2 tax3 website lat lng
```
where `idx` is a unique numeric ID, `tax` means "taxonomy", and `lat`/`lng` == "latitude"/"longitude". (The csv CAN contain other columns; they will be discarded later on.) **If `lat`/`lng` are not present at this point, you'll need to go through the process of [geocoding](#geocoding), which requires an `address`.**

### <a name="geocoding"></a> a. Geocoding (optional)

If you need to obtain `lat`/`lng` from `address`, there are a few options. You can:
* Go to the [U.S. Census Bureau's Geocoder](https://geocoding.geo.census.gov/geocoder/), which does batch geocoding via CSV file upload, or programmatic REST access. For these maps, batch is probably good. They offer a sample CSV that shows what format is needed in order to get valid results.
* Use the [geocoding script](https://github.com/energy-society/energy-industry-maps/pipeline) in this repo to geocode the data using the Google Geocoding API. In order to use it, you'll need to paste your API key into the script. (It should be obvious where.) Prerequisite: A valid API key. **N.B.: Google's geocoding API is not free!** There are plenty of resources elsewhere online about how to set up an API key/account. Usage:
```
python geocode_w_google.py <input_csv> <output_csv>
```
This script requires Python 3.8 or later.

## 2. The pipeline

Next, run the csv through the normalization script **(link TODO)**.

## 3. Upload to Mapbox Studio

Upload the csv to Mapbox Studio as a new dataset **(TODO: username/account details?)**. You can edit this data in the studio editor, which provides a map view, especially handy for editing lat/lng by clicking and dragging. This upload process also converts the csv into a [GeoJSON](https://geojson.org/), a common format for geo data.

### a. Move to hosting service? (unsure)

## 4. Hooking up the new map

Now that you have a final GeoJSON, we need to configure the new map. This requires the following pieces of information:
  - A short, unique identifier for the location. By convention, this should be all lowercase, with no spaces, with the only special character allowed being a hyphen ("`-`"). This will be used as the internal identifier for the location, and will show up in the location bar after the `#` character (e.g. `#chicago`).
  - `title`: The title to be displayed on the map when your location is selected.
  - `shortName`: The short name of the location, e.g. "Silicon Valley" where the `title` was "Silicon Valley Energy Ecosystem". This value will appear in the location selector dropdown.
  - `datasetId`: The unique identifier assigned to your newly created dataset when uploaded to Mapbox. This will be used to retrieve the data from the Mapbox API.
  - `center`: `[lng, lat]`, the initial position of the map while the data loads for your location.
  - `flyTo`: `[lng, lat]`, the position the map will fly to when the data loads for your location. For best visual impact, this should be slightly different from `center`, so as to create a small amount of motion.

You can see an example of these properties in [the config](https://github.com/energy-society/energy-industry-maps/blob/develop/src/config.js).

### In-depth Git update instructions

To make these changes yourself, you'll have to fork the repository, update the config, and submit a pull request. If you know how to do all that, great! If not, read on:

* Fork the repository and clone locally
* Update [the config](https://github.com/energy-society/energy-industry-maps/blob/develop/src/config.js) with the values described above
* Check that the change has taken effect:
  - Get started developing by running `npm install` (or `yarn install`) and `npm start` (or `yarn start`) to run the dev server. (See the main README if you're not sure what `npm` and `yarn` are.)
  - Navigate to http://localhost:3000 and verify that your new location shows up in the dropdown and the dataset loads properly.
* Commit your changes locally (`git add src/config.js; git commit`)
* Push your changes to GitHub (`git push origin develop`)
* Open a pull request to this repository ([help](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests))

That's it! Wait for our review, and we'll merge your changes (or suggest edits) and deploy the updated app.