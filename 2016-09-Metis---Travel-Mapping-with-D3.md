## [Repo](https://github.com/andrewdblevins/travel-map) used in the talk.

## Data Sources 
- "Google takeout"
- Inside digital photos

## Data Processing
- Typical Python tools

## Phone
- Used a nexus 5 using "Google Project Fi"

## Google Takeout
[Google takeout](https://takeout.google.com/settings/takeout)
- Hear you can download your archived data in a .zip file
- You get .json files

## Camera
-JPG Exif tags
-To get into the data use python's PIL (Pillow) package, ie. `import PIL`

## Data Processing
- Used ipython noteboook "GoogleGPSData"
- Converted to a pandas dataframe
- Converted time
- import HUSL made a color column to represent length of the trip
- import pickle - turns to binary to 
- used flask (note that put
`app.run(debug=True)` after `__main__:` line made things easier for him, restarted server 
- make a new function for each drawing
- plotted a timeline - then added transitions
- Then added more things




