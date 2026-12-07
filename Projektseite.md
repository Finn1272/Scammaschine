<html>
<head>
<h1 align="center">Scammaschine</h1> 
</head>
<h3 align="center"> Ein Projekt von Finn Henze und Frida Miltsch</h3>
<h3 align="left">Stormarnschule Ahrensburg <br/> Informatik, Bl <br/> Schuljahr 2026/27, 1. Halbjahr </br> </h3> </div> 
<br>

## Inhaltsverzeichnis
[1.Einleitung](#einf)

[2.technische Umsetzung](#1)

[3.Reflexion](#2)

## Einleitung<a name="einf"></a>
<details>
<summary> über die Entwickler</summary>
  
#### Finn und Frida haben sich im Informatikunterricht zusammengeschlossen, um eine vending machine zu bauen wie man sie aus dem Alltag kennt als Snackautomaten. Da beide von ihnen im Informatikunterricht von Hernn Buhl in der 10. Klasse waren, hatten sie beide gute Vorkenntnisse, um dieses Projekt zu verwirklichen. 

</details>

<details>
<summary> Einführung in das Projekt</summary>

#### Unsere Scammaschine ist ein Verkaufsautomat, in dem wir TicTac Packungen und weitere kleinere Snacks, als Produkte anbieten. Man kann per Tasten auswählen welches Produkt man sich wünscht. Dieses fällt dann aus der Spirale raus und man kann es aus einer Öffnung entnehmen. 
  
</details>


## <a name="1"></a>Die technische Umsetzung
<details>
<summary> Die Idee</summary>

#### *Die Idee - der Arduino*
Als erstes Unterprojekt haben wir eine Konstruktion mit Relais, LEDs und Eingabepad programmiert. Eine LED leuchtet, wenn das Relais an ist und die andere leuchtet, wenn das Relais aus ist. Mit dem Eingabepad schaltet man das Relais an/aus. Drückt man B1 ist das Relais an und bei A2 ist es aus. Hier ist ein Video, das die Konstruktion darstellt + unser Arduino Code:

</details>

<details>
<summary> Hardware</summary>

#### Das Projekt umfasst zwei Motoren, welche mit zwei Spulen verbunden sind, welche wiederum über eine Kupplung verbunden sind. Diese Spulen haben die jeweiligen Produkte in den Zwischenräumen. Wenn die Spulen sich drehen, werden die Waren ausgegeben. Um die Maschine zu aktivieren, Drückt man in das Tastenfeld eine bestimmte Kombination ein. 

# Das Eingabefeld: 
Das Eingabefeld besteht aus 16 Tasten:
                                                          1,2,3,A
                                                          4,5,6,B
                                                          7,8,9,C
                                                          *,0,#,D

Der Stern wird Hierbei als Bestätigen Knopf gedrückt, weil man den eingegeben Code nicht genau auslesen kann, denn die Tasten könnten durch leichte Wackelkontakte doppelt ausgelesen werden und man weiß nicht, ob der eingegebene Code richtig war oder nicht. Um dieses Problem zu beheben wurde sich dafür entschieden, einen bestätigen Knopf einzubauen, in dem Fall der Stern, und ein LCD-Display ,welches den eingegebenen Code anzeigt.
Das Tastenfeld ist an einem Arduino angeschlossen, welcher mit einem Zweiten Arduino verbunden ist (weiteres zu den verbundenen Arduinos unten).
Die Codes bzw. die Tastenkombinationen werden an den steuernden Arduino gesendet und an den 
# Die Relais: 
Die Relais werden verwendet, um die Motoren zu Steuern sodass sie schalten, wenn ein Signal kommt vom Arduino bzw. wenn kein Signal vom Arduino kommt. 

<img width="500" height="261" alt="relais" src="https://github.com/user-attachments/assets/7bed3176-cd9c-44e3-9d9e-a035640e5230" />

Der NO-Port ist der Port der Normalerweise geöffnet ist, deswegen NO für normally Open. Dieser ist mit den Schrittmotoren verbunden, welche sich bewegen wenn ein Signal vom Arduino kommt. Der NC-Port ist der normally closed Port, der wenn kein Signal kommt eine verbundene LED-Lampe mit Strom versorgt. Dieses Prinzip wird für unsere Erfindung zwei mal gebaut.
# Die zwei verbunden Arduinos:
Die Arduinos sind miteinander über die Ports TX1 und RX0 und über den Ground verbunden. Das heißt TX in RX und RX in TX. 

Steuernder Arduino: Der steuernde Arduino ist der Arduino, der die Signale erhält und an den Ausführenden Arduino weitergibt. Mit diesem Arduino ist das Eingabefeld verbunden sowie mit dem anderen Arduino. 

Ausführender Arudino: Der ausführende Arduino ist der Arduino, der Das Signal vom steuernden Arduino erhält und an die Relais weitergibt. 
 
 
</details>

<details>
<summary> Software</summary>

#### **
 
 
</details>

## <a name="2"></a>Reflexion 




