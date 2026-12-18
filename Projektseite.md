<html>
<head>
<h1 align="center">Scammaschine</h1> 
</head>
<h3 align="center"> Ein Projekt von Finn Henze und Frida Miltsch</h3>
<h3 align="left">Stormarnschule Ahrensburg <br/> Informatik, Bl <br/> Schuljahr 2026/27, 1. Halbjahr </h3>
<br>

## Inhaltsverzeichnis
[1. Einleitung](#einf)

[2. Technische Umsetzung](#1)

[3. Reflexion](#2)

## Einleitung<a name="einf"></a>
<details>
<summary> Über die Entwickler</summary>
  
#### Finn und Frida haben sich im Informatikunterricht zusammengeschlossen, um einen Verkaufsautomaten zu bauen, wie man ihn als Snackautomaten aus dem Alltag kennt. Da beide im Informatikunterricht von Herrn Buhl in der 10. Klasse waren, hatten sie beide gute Vorkenntnisse, um dieses Projekt zu verwirklichen. 

</details>

<details>
<summary> Einführung in das Projekt</summary>

#### Unsere Scammaschine ist ein Verkaufsautomat, in dem wir Tic-Tac-Packungen und weitere kleinere Snacks als Produkte anbieten. Man kann per Tasten auswählen, welches Produkt man sich wünscht. Dieses fällt dann aus der Spirale heraus und man kann es aus einer Öffnung entnehmen. 
  
</details>


## <a name="1"></a>Die technische Umsetzung
<details>
<summary> Die Idee</summary>

#### *Die Idee - der Arduino*
Als erstes Unterprojekt haben wir eine Konstruktion mit Relais, LEDs und Eingabepad programmiert. Eine LED leuchtet, wenn das Relais an ist, und die andere leuchtet, wenn das Relais aus ist. Mit dem Eingabepad schaltet man das Relais an/aus. Drückt man B1, ist das Relais an, und bei A2 ist es aus. Hier ist ein Video, das die Konstruktion darstellt sowie unser Arduino-Code:

</details>

<details>
<summary> Hardware</summary>

#### Das Projekt umfasst zwei Motoren, die jeweils über eine Kupplung mit einer Spirale verbunden sind. In den Zwischenräumen der Spiralen liegen die jeweiligen Produkte. Wenn die Spiralen sich drehen, werden die Waren ausgegeben. Um die Maschine zu aktivieren, gibt man über das Tastenfeld eine bestimmte Kombination ein. 

# Das Eingabefeld: 
Das Eingabefeld besteht aus 16 Tasten:
                                                          1,2,3,A
                                                          4,5,6,B
                                                          7,8,9,C
                                                          *,0,#,D

Der Stern wird hierbei als Bestätigungstaste gedrückt, weil man den eingegebenen Code nicht genau auslesen kann: Die Tasten könnten durch leichte Wackelkontakte doppelt ausgelesen werden, und man weiß nicht, ob der eingegebene Code richtig war oder nicht. Um dieses Problem zu beheben, haben wir uns entschieden, eine Bestätigungstaste einzubauen, in diesem Fall den Stern, und ein LCD-Display, das den eingegebenen Code anzeigt.
Das Tastenfeld ist an einen Arduino angeschlossen, der mit einem zweiten Arduino verbunden ist (weiteres zu den verbundenen Arduinos unten).
Die Codes bzw. die Tastenkombinationen werden an den steuernden Arduino gesendet und an den 
# Die Relais: 
Die Relais werden verwendet, um die Motoren zu steuern, sodass sie schalten, wenn ein Signal vom Arduino kommt bzw. wenn kein Signal vom Arduino kommt. 

<img width="500" height="261" alt="relais" src="https://github.com/user-attachments/assets/7bed3176-cd9c-44e3-9d9e-a035640e5230" />

Der NO-Port ist der Port, der normalerweise geöffnet ist, deshalb NO für „normally open“. Dieser ist mit den Schrittmotoren verbunden, die sich bewegen, wenn ein Signal vom Arduino kommt. Der NC-Port („normally closed“) versorgt eine verbundene LED-Lampe mit Strom, wenn kein Signal kommt. Dieses Prinzip wird für unsere Erfindung zweimal gebaut.
# Die zwei verbundenen Arduinos:
Die Arduinos sind miteinander über die Ports TX1 und RX0 und über GND (Masse) verbunden. Das heißt, TX an RX und RX an TX. 

Steuernder Arduino: Der steuernde Arduino ist der Arduino, der die Signale erhält und an den ausführenden Arduino weitergibt. Mit diesem Arduino ist das Eingabefeld verbunden sowie mit dem anderen Arduino. 

Ausführender Arduino: Der ausführende Arduino ist der Arduino, der das Signal vom steuernden Arduino erhält und an die Relais weitergibt. 
 
 
</details>

<details>
<summary> Software</summary>

# Verwendete Software
- Arduino IDE zum Schreiben, Bearbeiten und Hochladen der Programme.
- Programmiersprache: C/C++ (Arduino).
- Bibliothek Stepper.h zur Ansteuerung der Schrittmotoren.
# Programmierung des ersten Arduinos (Tastenfeld)
- Auslesen der Tasteneingaben über das 4×4-Matrix-Tastenfeld.
- Speichern der eingegebenen Zeichen.
- Stern auf dem Eingabepad dient zur Bestätigung und Übertragung der Eingabe.
- Übertragung des fertigen Befehls an den zweiten Arduino.
# Serielle Kommunikation
- Verbindung der beiden Arduinos über die serielle Schnittstelle (TX/RX).
- Übertragung der Befehle mit einer Baudrate von 9600 Baud.
- Der zweite Arduino empfängt und verarbeitet die gesendeten Zeichenfolgen.
- Beispielbefehle: A2 und B1.
# Programmierung des zweiten Arduinos (Motoren und Relais)
- Auswertung der empfangenen Befehle.
- Zuordnung der Befehle zu den jeweiligen Schrittmotoren.
- Ansteuerung der Relais zur Steuerung der angeschlossenen Verbraucher.
- Festlegung der Drehrichtung, Drehgeschwindigkeit und Schrittanzahl der Motoren.
- Rücksetzen der Relais nach Ausführung des jeweiligen Befehls.
 
 
</details>

## <a name="2"></a>Reflexion 
<details>
<summary> Projektverlauf</summary>

Am Anfang wollten wir eine Slot-Maschine wie im Casino bauen. Nach einer Woche haben wir aber gemerkt, dass wir die Mechanik dafür in der Zeit nicht umsetzen können. Deshalb haben wir uns Ende August für einen Verkaufsautomaten entschieden. Im Nachhinein war das die richtige Entscheidung, weil wir dadurch ein Ziel hatten, das wir auch wirklich erreichen konnten. Danach haben wir zuerst recherchiert, welche Bauteile wir brauchen und was sie kosten, und dann Schritt für Schritt kleine Teilprojekte gebaut: zuerst den Taster, dann das Relais mit den LEDs, dann das Tastenfeld und zum Schluss die Motoren und die zwei verbundenen Arduinos.

</details>

<details>
<summary> Probleme und Lösungen</summary>

Während des Projekts sind wir auf viele Probleme gestoßen, die wir vorher nicht erwartet hatten:
- Die Schrittmotoren brauchen mehr Strom, als der Arduino liefern kann. Mit dem Tipp von Herrn Buhl haben wir ein Netzteil für LED-Lampen verwendet.
- Die Kupplung passte nicht zwischen Motor und Spirale. Das haben wir mit einem 3D-gedruckten Übersetzungsteil gelöst.
- Beim Tastenfeld wurden Tasten durch Wackelkontakte doppelt gelesen. Deshalb gibt es jetzt die Stern-Taste zum Bestätigen und ein LCD-Display, das den eingegebenen Code anzeigt.
- Zwischen den beiden Arduinos kam lange kein Signal an, und die Relais haben die Motoren nicht geschaltet. Am Ende lag es an der Stromversorgung eines Relais. Geholfen hat uns, die Bauteile einzeln zu testen, statt immer alles zusammen.

Daraus haben wir gelernt, dass man Fehler am schnellsten findet, wenn man ein großes Problem in kleine Teile zerlegt.

</details>

<details>
<summary> Zusammenarbeit</summary>

Wir haben die Arbeit oft aufgeteilt: Frida hat sich mehr um die Programmierung und das Löten gekümmert, Finn mehr um die Projektseite, die Dokumentation und den Aufbau. Das hat gut funktioniert, weil jeder an seinem Teil weiterarbeiten konnte, auch wenn einer von uns mal gefehlt hat. Manchmal hätten wir uns aber besser absprechen müssen, damit beide wissen, wie der aktuelle Stand im Code und in der Verkabelung ist.

</details>

<details>
<summary> Was wir beim nächsten Mal anders machen würden</summary>

- Bauteile früher bestellen, weil wir am Anfang einige Wochen ohne die richtigen Teile arbeiten mussten.
- Mehr Zeit für die Fehlersuche einplanen, denn die hat fast immer länger gedauert als gedacht.
- Das Arbeitstagebuch und den Code regelmäßiger auf GitHub hochladen.

</details>

<details>
<summary> Fazit</summary>

Insgesamt sind wir mit unserem Projekt zufrieden. Wir haben viel über Arduino, Relais, Schrittmotoren und die Verbindung von Hardware und Software gelernt. Auch wenn nicht alles auf Anhieb geklappt hat, haben wir am Ende einen funktionierenden Prototyp gebaut, bei dem man über das Tastenfeld einen Code eingibt und die Motoren die Spiralen drehen. Als Nächstes möchten wir z. B. das Gehäuse fertigbauen und die Snacks einfüllen.

</details>




