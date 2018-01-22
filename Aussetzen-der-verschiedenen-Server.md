Im laufe des Projekt wurden 3 Server Aufgesetzt und konfiguriert. In dem folgenden Abschnitt wird eine kurze Einführung in die Konfiguration und Installation der verschiedenen Dienste gegeben. Zu Anfang eine Übersicht der Server und Plugins die wir benötigen.

##Elasticsearch 5.5.2

Die Elasticsearch Version 5.5.2 kann auf der folgenden Website heruntergeladen werden. https://www.elastic.co/downloads/past-releases/elasticsearch-5-5-2
Eine Erweiterung von ElasticSearch durch das Carrot2 plugin von 
--Carrot2 plugin for ElasticSearch

##Kibana 5.5.2

Herunterladen der Kibana Version 5.5.2 unter der Website:
https://www.elastic.co/de/downloads/past-releases/kibana-5-5-2 
Starten von Kibana über das Terminal durch den Command: ./kibana_5.5.2/bin/kibana
Die Benutzeroberfläche von Kibana kann über den Port:5601 durch den Web Client aufgerufen werden.
Bei dem ersten Aufruf des Server muss der index pattern eingestellt werden. Der Index unserer Elasticsearch Requests ist "zotero*". Die Option für das "Time Filter field name" wird in unserer Konfiguration nicht verwendet. Im nächsten Schritt müssen die Visualisierungen in Kibana importiert werden. Dafür wählen wir "Management -> Saved Objects -> Import Button" und importieren die Json Datei die in unserem GitHub Repository unter "./doc/ExportVisualisations.json" zu finden ist.

##Java Spring WebServerGUI

Abschließend ist der WebServer, den wir im laufe des Projects entwickelt haben, über den Command "java -jar ..." zu starten. Anschließend kann die GUI mit dem Port:8800 über WebClient angesprochen werden.
