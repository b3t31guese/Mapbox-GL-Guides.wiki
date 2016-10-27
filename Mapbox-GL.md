Mapbox GL JS is a JavaScript library that uses WebGL to render interactive maps from vector tiles and Mapbox styles. This library is what enables the display on maps on web pages and allows customizations. Given below is a list of the diferent elements and features of the Mapbox GL JS library.



##Styles

Creating custom styles with Mapbox Studio

Display a map with a custom style

Change a map's style 

Display a satellite map


##Layers

Add a new layer

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add a data layer

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add an image layer

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add a video layer

Show and hide layers

Modify a layer

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Adjust a layer's opacity

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Change a layer’s color


##Overlays
Line

Point

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Create a draggable point

Polygon

Multi-Polygon

Add custom icons with Markers

Display a popup

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Attach a popup to an element


##Map Controls

Center the map

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Fit a map to a bounding box

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Fit to the bounds of a LineString

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;on User Events

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Restrict map panning to an area

Change a map's language

Disable map rotation

Disable interactive map

Map navigation and controls

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Map navigation controls

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add custom map controls (Change a layers colour with buttons)


##Events
 
MapMouseEvent

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;onClick

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;onHover

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;On button click

Get coordinates of the mouse pointer

Get features under the mouse pointer

MapTouchEvent

MapBoxZoomEvent

MapDataEvent

Toggle interactions

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BoxZoomHandler 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ScrollZoomHandler 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DragPanHandler 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DragRotateHandler 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KeyboardHandler 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DoubleClickZoomHandler 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TouchZoomRotateHandler 



##External Data Sources

Vector tile source

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Geojson

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Third party vector tile source

Raster tile source

WMS source

Add live realtime data


##Map Animations

[Camera Options](https://github.com/b3t31guese/Mapbox-GL-Guides/wiki/Camera-Options)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Pitch](https://github.com/b3t31guese/Mapbox-GL-Guides/wiki/Camera-Options#pitch-link)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Bearing](https://github.com/b3t31guese/Mapbox-GL-Guides/wiki/Camera-Options#bearing-link)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Center](https://github.com/b3t31guese/Mapbox-GL-Guides/wiki/Camera-Options#center-link)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Zoom](https://github.com/b3t31guese/Mapbox-GL-Guides/wiki/Camera-Options#zoom-link)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Around](https://github.com/b3t31guese/Mapbox-GL-Guides/wiki/Camera-Options#around-link)

Animation Options

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Duration 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Easing 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Offset

Animate

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Animate a point

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Slowly fly to a location

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Fly to a location

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Fly to a location based on scroll position

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Animate a point along a route

Highlight features within a bounding box

Create a timeline animation

Play map locations as a slideshow

Navigate the map with game-like controls


##Map Functions

Display driving directions

Add a geocoder

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set a point after Geocoder result

Swipe between maps

Add a scroll list (Fly to a location based on scroll position)

##Area and Distance

Measure distances

Measure areas


##Data Visualization

Create a heatmap from points

Update a choropleth layer by zoom level

Style circles using data-driven styling

Filter symbols by toggling a list

Filter features within map view

Filter symbols by text input

Highlight features containing similar data

Create and style clusters


##3D Maps

Extrude polygons for 3D indoor mapping.

Display buildings in 3D


##Other Functions

Change the default position for attribution

Check for browser support

