# Zendure SolarFlow
Dies ist mein Versuch, meine gemachten Erfahrungen im Hinblick auf die Einbindung des Zendure SolarFlow-Systems, bestehend aus Hub 1200 und Energiespeicher AB1000, in das Heimautomatisierungsökosystem Home Assistant, zugänglich zu machen. Das ganze funktioniert natürlich auch mit dem Hub 2000 und dem Energiespeicher AB2000, sowie dem Hyper 2000 und dem Ace 1500. Das Komplettsystem AIO 2400 lässt ebenso einbinden.
### Hinweis
Mittlerweile gibt es von Zendure eine [offizielle Home Assistant Integration](https://github.com/Zendure/Zendure-HA). Mit dieser lassen sich alle aktuell vorhandenen Zendure-Systeme nutzen. Über diese ist auch die Anbindung an einen lokalen MQTT-Broker möglich.
### Einbinden in Home Assistant
Im weiteren Kapitel [hier](https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant), werde ich versuchen euch zu beschreiben, auf welchen Wegen ihr das SolarFlow-System in Home Assistant einbinden könnt.
### Nutzung in Verbindung mit einem Hoymiles-Wechselrichter
Für diejenigen, die einen Wechselrichter der Marke Hoymiles ihr eigen nennen, diesen an ihren PV-Hub angeschlossen haben und für die Steuerung und den Abruf der Wechselrichterwerte auf [OpenDTU](https://github.com/tbnobody/OpenDTU) oder [AhoyDTU](https://ahoydtu.de/) setzen, findet ihr [hier](https://github.com/z-master42/solarflow/wiki/Nulleinspeisung-mit-einem-Hoymiles%E2%80%90Wechselrichter) meine Realisierung für eine Nulleinspeisung.
