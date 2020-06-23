This page documents the process for how to get from a spreadsheet of companies to a new map, deployed to the site.

## 1. The spreadsheet

At this point, we assume you have a list of POIs in a spreadsheet, and it's been exported to a csv. The csv MUST contain the following columns, in any order:
```
idx company city tax1 tax2 tax3 website lat lng
```
where `idx` is a unique numeric ID, `tax` means "taxonomy", and `lat`/`lng` == "latitude"/"longitude". (The csv CAN contain other columns; they will be discarded later on.) **If `lat`/`lng` are not present at this point, you'll need to ensure that there's an `address` column in the csv and you'll have to go through the process of [geocoding](#geocoding).**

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

Now that you have a final GeoJSON, we need to configure the new map:
* Clone this repository and get started developing by running `npm install` and `npm start` to run the dev server.
* Create a config in **(TODO)** that follows the example in **(TODO)**. This should contain at least:
  - The ID of the dataset
  - The title (name of location)
  - The `flyTo` and `center` locations (longitude/latitude pairs)
  - etc.
* Verify that the new map loads!

Once things are looking good, create a pull request with the code changes, and we'll review/merge/deploy.
  - The `flyTo` 