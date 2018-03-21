# Mapping 2018 Fort Lauderdale Polling Locations

## Setup

1. Create an account on [carto.com](https://carto.com/)
2. Install a text editor that supports regex find & replace (e.g. [Notepad++](https://notepad-plus-plus.org/download/v7.5.6.html), [SublimeText](https://www.sublimetext.com/3), [Visual Studio Code](https://code.visualstudio.com/Download))
3. Open the [spreadsheet from Fort Lauderdale's website](http://www.fortlauderdale.gov/home/showdocument?id=26903)

![test](https://github.com/ryanvgates/FTL-2018-Polling-Locations/blob/master/images/Polling_Locations_Spreadsheet.png)

## Formatting the Data

### Create CSV Headers

1. Copy all of the text from the pdf into a text editor that supports regex find & replace
2. Remove the empty line at the top of the file
4. Open Find & Replace (`Ctrl` + `H` in Sublime Text)
3. Enter `(\w+)\n(\w+)\n(\w+)\n(\w+)` in Find
5. Enter `$1,$2,$3` in Replace
5. Click Replace All

![Create CSV Headers](../blob/master/images/Create_CSV_Headers.png?raw=true)

### Eliminate word wrapping

6. This will create the header row
4. Open Find & Replace (`Ctrl` + `H` in Sublime Text)
7. Enter `(R\d{3}\n[' \.\#\w]+)\n([^\d]+)` in Find
5. Enter `$1$2` in Replace
5. Click Replace All
6. This will remove the word wrapping for long location names

![Eliminate Word Wrapping](../blob/master/images/Eliminate_Word_Wrapping.png?raw=true)

### Merge lines to CSV format

4. Open Find & Replace (`Ctrl` + `H` in Sublime Text)
7. Enter `(R\d{3})\n([' \.\#\-\w&]+)\n([\w& \.]+)\n([\w ]+)` in Find
5. Enter `$1,$2,$3$4` in Replace
5. Click Replace All

![Merge lines to CSV format](../blob/master/images/Merge_Lines_To_CSV.png?raw=true)

### Save and Open in spreadsheet

6. This will convert the data into a csv format
7. Save this file as `2018_FTL_Polling_Locations.csv`
8. Open the `2018_FTL_Polling_Locations.csv` in spreadsheet editor (e.g. Libre Office Calc or Microsoft Excel)

![Libre Office Calc](../blob/master/images/Libre_Calc.png?raw=true)

## Grabbing the geocodes

1. Open the free [batch geocode tool](http://www.mapdevelopers.com/batch_geocode_tool.php).
2. Copy all of the addresses in the column from the spreadsheet editor
3. Paste them into the form in the [batch geocode tool](http://www.mapdevelopers.com/batch_geocode_tool.php)
4. Click Find Addresses
5. Wait a minute or two

![Batch Geo Tool](../blob/master/images/batch_geo_tool.png?raw=true)

6. Copy all the text from that field into a new file in your text editor
7. Open Find & Replace
7. Enter `.*(26\.\d{4,6})[\t\s]+(-80.\d{4,6})` in Find
5. Enter `$1\t\t\t\t$2` in Replace
5. Click Replace All
7. Don't merge latitude and longitude. Carto likes to do that.
6. Vertically Select all the latitudes (`Alt` + `Shift` + arrow keys in Sublime Text)
7. Copy and Paste into the next column after the address on the spreadsheet
8. Add a Heading for Latitude
6. Vertically Select all the longitudes (`Alt` + `Shift` + arrow keys in Sublime Text)
7. Copy and Paste into the next column after the address on the spreadsheet
8. Add a Heading for Longitude
9. Save the file in csv format as `2018_FTL_Polling_Locations.csv`

## Upload to Carto

1. Login to [carto.com](https://carto.com/)
2. Click the `Your Datasets` link
3. Click `New Dataset`
4. Click `Browse` or drag and drop your file into the area
5. Click `Connect Dataset`
6. Notice carto has added and populated the `cartodb_id` and `the_geom` column
7. Click Create Map

## Adding pop-ups

1. Click the newly created map layer
2. Click `POP-UP`
3. Select Pop-up Dark
4. Select `precinct`, `location` and `address`
5. Click one of the dots (polling locations) to view the pop-up

## Add an outline of the cities

1. Go to [FGDL Metadata Explorer](https://www.fgdl.org/metadataexplorer/explorer.jsp)
2. Click `Download` at the bottom
3. Go to  [carto.com](https://carto.com/)
4. Open the recently created map
5. Click `+ Add New Layer`
6. Click `Connect Dataset`
4. Click `Browse` or drag and drop your file into the area
8. Click `Add Layer`

## Filter to only Fort Lauderdale

1. Click the `par_citylm_2015_1` layer
2. Click `Data`
3. Click the toggle that says `Switch to SQL View`
4. Add the where clause ` WHERE name='FORT LAUDERDALE'`
5. Click `Apply`
6. Click `Back`

## Style the city shape on the map

1. Click the `par_citylm_2015_1` layer
2. Click `Style`
3. Click `Color`
4. Adjust the color and the transparency to see the polling places through the layer
5. Click `Back`
6. Click `Publish`
7. Click `Publish`
8. Copy the link to a new tab or window
9. Gaze upon your work

![Finished Product](../blob/master/images/Finished.png?raw=true)

## Future Work

I just found out about a [great gis site](http://gis.fortlauderdale.gov/arcgis/rest/services) through email, but I haven't had a chance to examine it. It would be a great candidate to use in the future.

# References
1. [Fort Lauderdale GIS Election Polling Places](http://gis.fortlauderdale.gov/ElectionPollingPlaces/)
2. [Carto: Prepping and Formatting Data](https://carto.com/learn/guides/intro/preparing-and-formatting-data/)
3. [OpenData StackExchange: City boundary for Fort Lauderdale, Florida](https://opendata.stackexchange.com/q/12539/193)