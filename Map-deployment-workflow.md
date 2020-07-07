This page documents the process for how to get from a spreadsheet of companies to a new map, deployed to the site.

## Table of Contents

- [The spreadsheet](#spreadsheet)
- [The pipeline](#pipeline)
  - [Geocoding (optional)](#geocoding)
  - [Lat/lng correction (optional)](#latlng-correction)
  - [Normalization](#normalization)
  - [Validation](#validation) <- you should at least get through this
  - [Finalization](#finalization)
- [Hooking up the new map](#hooking-it-up)
  - [In-depth Git update instructions](#in-depth-git)

## <a name="spreadsheet"></a> The spreadsheet

At this point, we assume you have a list of POIs in a spreadsheet, and it's been exported to a csv. The csv MUST contain the following columns, in any order:
```
idx company city tax1 tax2 tax3 website lat lng
```
where `idx` is a unique positive integer index, `tax` means "taxonomy", and `lat`/`lng` are latitude and longitude. The csv CAN contain other columns; they will be discarded during finalization. **If `lat`/`lng` are not present at this point, you'll need to go through the process of [geocoding](#geocoding), which requires an `address`.**

## <a name="pipeline"></a> The pipeline

The pipeline consist of several distinct "flows", steps which together take the data from initial spreadsheet to final form. They should be run in order. Geocoding and lat/lng correction are optional.

All the scripts for the pipeline are in [the `pipeline/` folder](https://github.com/energy-society/energy-industry-maps/blob/master/pipeline).

### <a name="geocoding"></a> Geocoding (optional)

<img alt="geocoding flow diagram" src="https://github.com/energy-society/energy-industry-maps/raw/develop/doc/geocoding-flow.png" width=400 />

If you need to obtain `lat`/`lng` from `address`, there are a few options. You can:
* Go to the [U.S. Census Bureau's Geocoder](https://geocoding.geo.census.gov/geocoder/), which does batch geocoding via CSV file upload, or programmatic REST access. For these maps, batch is probably good. They offer a sample CSV that shows what format is needed in order to get valid results.
* Use the [geocoding script](https://github.com/energy-society/energy-industry-maps/blob/master/pipeline/geocode_w_google.py) in this repo to geocode the data using the Google Geocoding API. In order to use it, you'll need to paste your API key into the script. (It should be obvious where.) Prerequisite: A valid API key. **N.B.: Google's geocoding API is not free!** There are plenty of resources elsewhere online about how to set up an API key/account. Usage:
```
python geocode_w_google.py <input_csv> <output_csv>
```
This script requires Python 3.8 or later.

### <a name="latlng-correction"></a> Lat/lng correction (optional)

<img alt="lat/lng correction flow diagram" src="https://github.com/energy-society/energy-industry-maps/raw/develop/doc/latlng-correction-flow.png" width=600 />

If you've attached lat/lng to all the data by hand, it's possible you won't need this step. If you used a geocoding service, however, then there's a good chance that several entities will have ended up at exactly the same location, and will end up stacked on top of one another in the map.

To resolve this, we want to spread out the entities that get clustered. (We haven't figured out a fancy way to do this automagically yet.) [Mapbox Studio](https://studio.mapbox.com/) is a great way to accomplish this, since you can click and drag entities to update their lat/lng.

Upload the source-of-truth CSV to Mapbox Studio as a new dataset. You'll have to create an account to do this. **(TODO: Should we provide an account?)**. Edit this data in the studio editor, which provides a map view, where you can edit lat/lng by clicking and dragging as described above. This upload process also converts the csv into a [GeoJSON](https://geojson.org/), a common format for geo data.

Once you're done editing, save the dataset and download it as a GeoJSON. You'll then use
```
python convert_geojson_to_csv.py <input_geojson> <output_csv>
```
to convert this file back into a CSV, which should now replace the source of truth.

### <a name="normalization"></a> Normalization

**TODO: add diagram**

It's possible there are alternate names floating around for categories, e.g. "Buildings" vs. "Built Environment". And was it "IoT/IIoT" or "IIoT/IoT"? For us _homo sapiens_, we don't care, but the code can't handle it. Run
```
python normalize.py <csv_input> <csv_output>
```
to fix these things. The script is [here](https://github.com/energy-society/energy-industry-maps/blob/master/pipeline/normalize.py).

### <a name="validation"></a> Validation

<img alt="validation flow diagram" src="https://github.com/energy-society/energy-industry-maps/raw/develop/doc/validation-flow.png" width=750 />

Now we want to check that the data is valid. This consists of several checks:
- all listed categories are valid members of the official taxonomy
- no duplicate entities
- no missing values in critical fields (e.g. lat/lng, company name, primary category)
- no misspelled cities (detected by low-frequency entries similar to others)

Validate the data using [the validation script](https://github.com/energy-society/energy-industry-maps/blob/master/pipeline/validate.py) by running
```
python validate.py <source_of_truth_csv>
```

If validation fails, there are issues that need to be corrected in the data before going on to the last step. 

If validation passes, we can move on!

### <a name="finalization"></a> Finalization

<img alt="finalization flow diagram" src="https://github.com/energy-society/energy-industry-maps/raw/develop/doc/finalization-flow.png" width=750 />

Once the data has been validated, we can _finalize_ it, i.e. convert the data into the form in which it will be served in the app. To do this, run [the finalization script](https://github.com/energy-society/energy-industry-maps/blob/master/pipeline/finalize.py) with
```
python finalize.py <source_of_truth_csv> <location_id>
```
where `location_id` is the ID of the particular map you're working on, as defined in [the config](https://github.com/energy-society/energy-industry-maps/blob/master/src/config.json), e.g. `silicon-valley` or `chicago`.

If the data is invalid, the operation will fail and you'll have to go back to the validation step.

If the data is valid, the operation will succeed and create a JSON in the appropriate folder.

## <a name="hooking-it-up"></a> Hooking up the new map

Now that you have a final GeoJSON, we need to configure the new map. This requires the following pieces of information:
  - A short, unique identifier for the location. By convention, this should be all lowercase, with no spaces, with the only special character allowed being a hyphen ("`-`"). This will be used as the internal identifier for the location, and will show up in the location bar after the `#` character (e.g. `#chicago`).
  - `title`: The title to be displayed on the map when your location is selected.
  - `shortName`: The short name of the location, e.g. "Silicon Valley" where the `title` was "Silicon Valley Energy Ecosystem". This value will appear in the location selector dropdown.
  - `center`: `[lng, lat]`, the initial position of the map while the data loads for your location.
  - `flyTo`: `[lng, lat]`, the position the map will fly to when the data loads for your location. For best visual impact, this should be slightly different from `center`, so as to create a small amount of motion.
  - `datasetHash`: **AUTOGENERATED** by the finalization script; usually doesn't need hand-editing.

You can see an example of these properties in [the config](https://github.com/energy-society/energy-industry-maps/blob/develop/src/config.json).

### <a name="in-depth-git"></a> In-depth Git update instructions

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