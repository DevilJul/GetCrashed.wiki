Welcome to the GetCrashed wiki!

# Cobi-Links:

* Cobi.js: https://cobi-bike.github.io/COBI.js/
* Demo: https://codepen.io/cobi-bike/pen/VzBOqp?editors=0011
* Testdaten: https://github.com/cobi-bike/DevKit-Simulator/tree/master/tracks
* Accelerometer API: 
  * -https://developer.mozilla.org/en-US/docs/Web/API/Accelerometer-
  * https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/DeviceMotionEvent
  * https://developer.mozilla.org/en-US/docs/Web/API/DeviceAcceleration
* SMS Api: https://developer.nexmo.com/messaging/sms/overview/java

# Weiteres

* Licht- und Tonsignal wenn Handy von Halterung fällt um es wieder zu finden
* Notfall-Fax - SMS Template: https://www.polizei-bw.de/wp-content/uploads/2016/10/notfall_fax112.pdf

# Erkennung von Unfall

* Endposition: Keine Geschwindigkeit (X + Y + Z = ~1G)
* Endposition: Y ~1G (+-)
* Änderung: starker Abbruch der Geschwindkeit
* Barometer: Höhenänderung von ~1 Meter

* Unterschied liegen-stehen: Differenz zwischen x und y (x=y -> stehen, diff(x,y) > 0,5 -> liegen)
