Welcome to the GetCrashed wiki!

# Cobi-Links:

* Cobi.js: https://cobi-bike.github.io/COBI.js/
* Demo: https://codepen.io/cobi-bike/pen/VzBOqp?editors=0011
* Testdaten: https://github.com/cobi-bike/DevKit-Simulator/tree/master/tracks
* Accelerometer API: https://developer.mozilla.org/en-US/docs/Web/API/Accelerometer


# Erkennung von Unfall

* Endposititon:
** Keine Geschwindigkeit (X + Y + Z = ~1G)
** 

** Starker Abbruch der Geschwindkeit

** Y: Permanenter starker Ausschlag (~1G +-) => Fahrrad liegt (mit Lenker gerade), wird nicht mehr bewegt 
** X: Permanenter starker Ausschlag (~1G +-) => Fahrrad liegt (mit Lenker gedreht), wird nicht mehr bewegt 
** X+Y: ~1G
** Gegenprüfen mit Z: Darf sich auch nicht ändern