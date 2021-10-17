# Deutsch

## Einleitung
Nachfolgende Kurzdokumentation erhebt keinen Anspruch auf Vollständigkeit oder Richtigkeit. Sie verfolgt einzig und alleine das Ziel, dem Leser einen Überblick über die Implementierung, die Idee hinter der Architektur sowie an einem Beispiel die Anwendung zuvor genannter Punkte darzustellen. 

Ganz nach dem Motto: "Besser eine schlechte Doku, als keine" hoffen wir dem Leser die Einarbeitung in die Software, genauer in diesem Abschnitt der CAN-Implementierung, zu erleichtern.

Da die Software in ANSI C geschrieben ist existieren keine Klassen, allerdings wurde die Implementierung objektorientiert durchgeführt. Daher wird nachfolgend, wissentlich dass es inkorrekt ist, die Bezeichnung "Klasse" genutzt.

## Auflistung der einzelnen "Klassen" und ihre Bedeutung

![Grobes Klassendiagramm](https://trello.com/1/cards/60aa83b92450ba8b35a0a865/attachments/60af9b58b7c578338891f301/download/CAN_DriverInterface.jpg)

### CAN
Die Klasse CAN stellt die zentrale Sammelstelle für grundlegende CAN-Instanzen sowie der Kommunikationskonfiguration dar.

### CANID
Die Klasse CANID hat die Aufgabe die verwendeten IDs zu verwalten und im Fall einer Mehrfachbelegung die Zuweisung zu unterbinden. Des weiteren werden zusätzliche (lokale) Funktionalitäten, welche im Kontext der IDs stehen, bereitgestellt. Zu jetzigen Zeitpunkt (07/09/2021) besteht die Annahme, dass die Benutzung des Standard 11-Bit Formates ausreicht. Basierend hierauf wurde die weitere Implementierung auf diese beschränkt. Eine Adaption/Unterscheidung auf die erweiterte ID sollte möglich sein. 

### CANSubscriber
Die Klasse CANSubscriber verfolgt die Aufgabe einen Busteilnehmer darzustellen. Er wird über den Typ (Art der Nachricht für spätere Unterscheidung im Dispatch Prozess) sowie der ID definiert. Alle Subscriber werden verwaltet, im Weiteren Verlauf ermöglicht dies die Relevanz festzustellen und im affirmativen Fall eine Weiterverarbeitung in die Wege zu leiten. 

### CANFilterCalculator
Die Klasse CANFilterCalculator hat die Idee dynamisch, also in Abhängigkeit der CANSubscriber, eine Vorfilter zu definieren. Die dynamik ist erwünscht um beim Hinzufügen von neuen Teilnehmern präventiv Fehler vorzubeugen und dies zu erleichtern. Die Sinnhaftigkeit der Implementierung wurde bereits eigenständig in Frage gestellt, allerdings vorerst belassen.

### CANDispatcher
Die Klasse CANDispatcher hat die Aufgabe die vorgefilterten Nachrichten nochmals in der Subscriberverwaltung auf Vorhandensein zu überprüfen und im affirmativen Fall die Weiterverarbeitung in Form von Daten- und Typenkonversion an den DisplayDispatcher zu übermitteln. 

### DataConverter
Die Klasse DataConverter erfüllt die Aufgabe eine saubere Trennung zwischen Display und CAN zu schaffen. Hierfür werden teilweise lediglich enums umdefiniert damit man in den Display Dateien nicht CAN-Typen benutzen muss. Ebenfalls wurden Funktionen zur Konvertierung der erhaltenen Daten bereitgestellt. Da zum Zeitpunkt der Implementierung und auch jetzt (07/09/2021) unbekannt ist in welcher Form die Daten sind die Konversionen noch nicht implementiert. 

### DisplayDispatcher
Die Klasse DisplayDispatcher hat die Aufgabe die Konvertierten Daten an das Display zu vermitteln. Hierfür wird in Abhängigkeit des Nachrichtentypes die zugehörige "OnSet"-Methode aufgerufen. Wie im Bereich "Offene Punkte" genannt sind diese "OnSet"-Methoden bisher leider erfolglos in der Realisierung und somit nicht funktional. 

## Gedanklicher Ablauf einer Implementierung
Der gedankliche Ablauf bei der Implementierung beschreibt wie die Klassen verwendet werden. CANSubscriber beinhaltet die Busteilnehmer und die IDs die Nachrichten, welche sich in der Klasse CANID befinden. CANSubscriber wird beim Aufruf von CANDispatcher verwendet um die CAN Daten der Subscriber zu dispatchen. Außerdem werden durch die Methode bDispatchToDisplay(...) die Daten von CANDispatcher zu DisplayDispatcher gesendet. Dort werden die Nachrichten/Daten konvertiert (falls erforderlich) und die Nachrichten/Daten zum Display gesendet. Die Klasse DataConverter kann in CANDispatcher verwendet werden oder in DisplayDispatcher. Der CANFilterCalculator wird verwendet um die Subscriber die sich in dem Array befinden zu filtern. Die Klassen CANFilterCalculator und CANDispatcher verwenden die Klasse CAN.

## Ablauf beim anliegen einer Nachricht auf dem Bus
Sobald eine Nachricht empfangen wurde, wird geschaut ob die Nachricht relevant für das Driver Interface ist oder nicht. Dieser Teil wird durch einen CAN-Filter durchgeführt. Jede Nachricht hat eine CAN_Subscriber_Type, diese beschreibt die Aufgabe der Nachricht. Nach der Filterung wird in der for-Schleife geschaut, ob die CAN_ID der Nachricht im ID-Array vorhanden ist, falls nicht wird die Nachricht verworfen ansonsten wird sie weiter verarbeitet. Danach erfolgt eine Datenkonvertierung, welche die Sensordaten in eine, für das Driver Interface, kompatible Darstellung konvertiert. Am Ende werden die Daten über den DisplayDispatcher an das Display gesendet und angezeigt. 
  
## Offene Punkte
* Momentan ist die Frage offen, wie das Interface zu EmbeddedWizard erstellt werden kann. Es wurden bereits diverse Versuche angestellt. Leider bisher Erfolgslos. Bis zum DisplayDispatcher ist die Implementierung theoretisch vollständig. Es fehlen lediglich jene Funktionen welche im switch/case die Schnittstelle zur graphischen Oberfläche darstellen und die einzelnen Felder ansprechen. 
* Die gesamte CAN-Implementierung wurde noch nicht getestet sondern bisher lediglich implementiert.
* Realisierung in FreeRTOS 


# English