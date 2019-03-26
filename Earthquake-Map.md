Course **"Object Oriented Programming in Java"** is part of **"Object Oriented Java Programming: Data Structures and Beyond Specialization"** by **University of California San Diego**. 

## Module 6: my final project "**Airport map**".

**Implemented airport map:**
1. added the name of the map.
2. you can hide / show local and international airports.
3. added buttons to zoom the map.
4. when clicking on the airport, the routes from this airport and destination airports are shown.
5. when you moved the mouse on the airport, information about this airport is displayed (on top of other markers).
6. disabled zoom map using the mouse wheel.
7. enter the name of the airport from the keyboard, click on the "find" button: the items found appear on the map. 
8. "clear" button remove the typed text and returns the map to the normal state.

_Used PImage method loadImage for loading images for background, airport marker, zoom buttons._

**Created methods:**
* **'overButton'** - checks if the button is clicked.
* **'clearText'** - Clear the "textFindCity" variable (contains the name of the search airport and return the normal state of the map (method 'setLastStatus').
* **'findAirportByName'** - If the "find" button is pressed, then in the list of airports we are looking for an airport containing the value of the variable "textFindCity" in the name (this is the name we entered from the keyboard). Display all found airports on the map. Hide all routes.
* **'setLastStatus'** - allows you to return the map to its normal state (takes into account the state of the buttons “show/hide international airports” and “show/hide local airports”, also hides all routes).	
* **'setMapZoom'** - changes the zoom level. The zoom varies from level 2 to 8. To set the center of the map, map.getCenter () is used. To set the zoom, use map.zoomAndPanTo.
* **'changeLastSelected'** - used to get the location of the selected airport and information about it.
* **'hideRoutes'** - hide all routes on the map.
* **'checkAirportsForClick'** - If you clicked on the airport, then we display the routes from this airport, the airport itself and the destination airports. If you clicked on an empty space on the map, then we return the normal state of the map (method 'setLastStatus').

**Override methods:**
* **'mouseWheelMoved'** - disabled zoom vof map using the mouse wheel.
* **'keyPressed'** - saves the key pressed in a variable 'textFindCity'. textFindCity - keeps airport name for search.
* **'mousePressed'** - implements the event "click on the button": show / hide international airports; show / hide local airports; set the level of map scaling; find the airport.
* **'mouseMoved'** - show information about airport.
* **'mouseClicked'**  - the routes from this airport, the airport itself and the destination airports are shown on map (use 'checkAirportsForClick'). 

![](https://github.com/MargaritaOstrovskaia/UCSDUnfoldingMaps/blob/master/instructions/screenshots/screen1.png)
![](https://github.com/MargaritaOstrovskaia/UCSDUnfoldingMaps/blob/master/instructions/screenshots/screen2.png)
![](https://github.com/MargaritaOstrovskaia/UCSDUnfoldingMaps/blob/master/instructions/screenshots/screen3.png)
![](https://github.com/MargaritaOstrovskaia/UCSDUnfoldingMaps/blob/master/instructions/screenshots/screen4.png)