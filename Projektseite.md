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
Die Codes bzw. die Tastenkombinationen werden an den steuernden Arduino gesendet und an den ausführenden Arduino weitergeleitet, welcher dann den Befehl ausführt.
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

#### **
 
 
</details>

## <a name="2"></a>Reflexion 




