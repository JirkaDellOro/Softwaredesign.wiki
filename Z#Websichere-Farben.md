b) Stellen Sie die „websicheren Farben“ dar. Der Algorithmus zur Ermittlung ist recht einfach: ausgehend von Schwarz (#000000) werden die Farbkanäle einzeln um je 0x33 erhöht, so dass sich  -z.B. angefangen mit Blau- folgendes Muster ergibt:

#000000, #000033, #000066,…, #0000ff, dann wird der Grüne Kanal erhöht und es geht weiter mit 
#003300, #003333, #003366,…, #0033ff, #006600, #006633.... bis #00ffff, dann kommt Rot dran:
#330000, #330033,... und das vorangegangene läuft wieder mehrfach ab bis zu Weiß #ffffff.