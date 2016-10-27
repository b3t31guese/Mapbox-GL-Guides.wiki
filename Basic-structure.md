# How to display a map


```
<html>
<head>
```

`
    <script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.26.0/mapbox-gl.js'></script>
` 
 
`  <link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.26.0/mapbox-gl.css' rel='stylesheet' />`

```
    <style>
        body { margin:0; padding:0; }
        #map { position:absolute; top:0; bottom:0; width:100%; }
    </style>
```
```
</head>
<body>
```
`<div id='map'></div>`

```
<script>

mapboxgl.accessToken = '< Access Token >';
var map = new mapboxgl.Map({
    container: 'map', // container id
    style: 'mapbox://styles/mapbox/streets-v9', //stylesheet location
    center: [-74.50, 40], // starting position
    zoom: 9 // starting zoom
});
</script>
```

```
</body>
</html>
```
# What's going on here?

## Step 1 - Importing the required elements

A map is displayed on an HTML page using javascript as an embedded script on the page. Everything can be controlled using the the javascript Document Object Model(DOM) and it can be visually tweaked using CSS.

The basic code to display a map does not need to be replicated  each time and is therefore hosted on the mapbox server and just has to to be referenced in the HTML document. 

Inside the [head tag](http://www.w3schools.com/html/html_head.asp), we must import the javascript code using the [script ](http://www.w3schools.com/tags/tag_script.asp) tag and CSS styling elements using the [link ](http://www.w3schools.com/tags/tag_link.asp) tag.

` <script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.26.0/mapbox-gl.js'></script> ` 
 
` <link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.26.0/mapbox-gl.css' rel='stylesheet' /> `


## Step 2 - Defining the style for the elements

The next step is to define custom styles for each element on the page. This is done using the [style ](http://www.w3schools.com/tags/tag_style.asp) tag. For this example we need only a very basic style definition,


```
    <style>
        body { margin:0; padding:0; }
        #map { position:absolute; top:0; bottom:0; width:100%; }
    </style>
```


## Step 3 - Creating a placeholder in the HTML Document

Within the [body ](http://www.w3schools.com/tags/tag_body.asp) tag, we need to add a [div ](http://www.w3schools.com/tags/tag_div.asp) tag that will serve as a placeholder to display the map.

`<div id='map'></div>`


## Step 4 - Setting the mapbox access token

(Note - Step 4 and 5 will be nested under a script tag since these are javascript operations)

`mapboxgl.accessToken = '< Access Token >';`

To access the map, we must set the access token unique to each individual user which is available [here](https://www.mapbox.com/studio/). Read more about access tokens [here](https://www.mapbox.com/help/define-access-token/).

## Step 5 - Create an instance of the map as a Javascript object

(Note - Step 4 and 5 will be nested under a script tag since these are javascript operations)

Now that our HTML page has been prepped to display the map, we now need to actually create an instance of the map as a [Javascript Object](http://www.w3schools.com/js/js_objects.asp) with our desired specifications.

```
var map = new mapboxgl.Map({
    container: 'map', // container id
    style: 'mapbox://styles/mapbox/streets-v9', //stylesheet location
    center: [-74.50, 40], // starting position
    zoom: 9 // starting zoom
});
```

While creating the instance we can define exactly how we want our map to be displayed and there a variety of cusomizations available.

### container
Tell the object which element in our HTML page it needs to bind itself to. In this case, it is our div tag with the id 'map'.

### style
This style refers to the map style that we want to display. This is not the same as the HTML style tag described earlier, rather it refers to either the default map styles offered by mapbox or custom map style  created using mapbox studio. In this example, we are referring to the default map style - 'streets'.

###center
Define where you want the view of the map to be centered. Input the latitude, longitude of the desired location.

### zoom
Set the default zoom level of the map. Refer to this page as a [guide to zoom levels](http://wiki.openstreetmap.org/wiki/Zoom_levels) 

### bearing
Bearing refers to the orientation of the map. Its values range from 0 to 360 and relate to the degrees on a compass.

0 - North

90 - East

180 - South

270 - West

The default value is 0(North)

### pitch
Pitch refers to the camera angle from which the map is being viewed. The values range from 0 to 90. a pitch of 90 means that the camera is directly overhead and provides a top view of the map. As the values keep reducing, the camera angle comes closer and closer to the ground. This is especially useful when using maps with 3D buildings.

### Additional Parameters
These are the most commonly used parameters. A complete list of parameters is avaialable [here](https://www.mapbox.com/mapbox-gl-js/api/#Map).


This should get you up and running with a map displayed on the screen. 