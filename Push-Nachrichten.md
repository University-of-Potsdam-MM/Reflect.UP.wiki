Für die Zustellung von Push-Nachrichten sind drei Parteien notwendig: Ein Server (uniqush-push in unserem Fall), ein Netzwerk (bei Android zum Beispiel das GCM) und ein empfangendes Smartphone. Eine Einführung gibt es unter http://www.androidhive.info/2012/10/android-push-notifications-using-google-cloud-messaging-gcm-php-and-mysql/.

## Push für Android

Das API-Projekt findet sich unter https://code.google.com/apis/console/b/0/?noredirect#project:38438927043:overview

## Uniqush-Push

Der GCM-Provider wird über die URL
http://musang.soft.cs.uni-potsdam.de:9898/addpsp?service=reflectup&pushservicetype=gcm&projectid=38438927043&apikey=THE_GIVEN_API_KEY
hinzugefügt.

Der Provider lässt sich über
http://musang.soft.cs.uni-potsdam.de:9898/rmpsp?service=reflectup&pushservicetype=gcm&projectid=38438927043&apikey=THE_GIVEN_API_KEY
wieder entfernen.

Smartphone-Clients tragen sich über
http://musang.soft.cs.uni-potsdam.de:9898/subscribe?service=reflectup&subscriber=SOME_NAME&pushservicetype=gcm&regid=THE_GIVEN_REG_ID
ein.

Push-Nachrichten lassen sich über
http://musang.soft.cs.uni-potsdam.de:9898/push?service=reflectup&msg=Test-Push-Nachricht&subscriber=*
verschicken.