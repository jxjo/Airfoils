*„Mini is in!“, dachte ich mir, als ich mich fast zeitgleich mit zwei Kollegen über die Auslegung ihres kleinen Hangseglers auf Basis des [JX‑GT3-Straks](https://github.com/jxjo/Airfoils/tree/main/JX-GT) austauschte. Das Außenprofil JX‑GT3‑60 wäre schon eine gute Basis für einen so kleinen Segler, aber nicht ganz optimal: Als „kleiner Bruder“ muss es sich am Hauptprofil JX‑GT3‑100 orientieren.*

 
*Das Angebot an passenden Profilen für diese Modellklasse ist überschaubar – ganz zu schweigen von einem abgestimmten Strak. So reifte der Entschluss, einen eigenen Strak dafür zu entwickeln: den JX‑MT‑Strak.*

*Das „M“ im Namen steht für „Mini“, das „T“ schlägt die Brücke zum JX‑GT-Strak, mit dem er eng verwandt ist.* 

![JX-MT-100](images/JX-MT-100.png)

# JX-MT

Die JX‑MT-Profilfamilie („Strak“) wurde speziell für kleine, flotte Hangsegler der 60‑Zoll-Klasse entwickelt. Der Strak eignet sich für Tragflächen mit einer Spannweite von etwa 100 bis 200 cm und einer Flächenbelastung von 25 bis 55 g/dm².

Um das Leistungspotenzial auszuschöpfen, sollten die Tragflächen verwölbt werden können, entweder als Zwei- oder als Vierklappenflügel. Wegen der relativ geringen Profildicke empfiehlt sich eine Konstruktion in CFK-Bauweise. Für die Umsetzung in Holzbauweise gibt es die [„Wood-Edition“ JX‑MTW](#jx-mtw---die-wood-edition) mit einer geraden Unterseite im hinteren Bereich.

Die Profile wurden mit [Xoptfoil2](https://github.com/jxjo/Xoptfoil2) entworfen und mit dem [AirfoilEditor](https://github.com/jxjo/AirfoilEditor) aufbereitet.


## Auslegungsziele

Die Profile sind auf folgende Ziele ausgelegt:

- gute Eigenschaften bei niedrigen Re-Zahlen und in einem breiten Einsatzbereich
- niedriger Minimalwiderstand bei etwa cl=0,15
- optimierter Widerstand bei cl=0,0 für gute Schnellflugeigenschaften
- hohe maximale Gleitzahl bei ausgewogenem cl_max

Kurz: Ein Profil zum flotten, breitbandigen Herumturnen.

## Download

Das [ZIP-Archiv mit den JX‑MT-Profildateien](JX-MT.zip) enthält die vier Profile der Familie, die gemischten Zwischenprofile sowie die Profile der Wood-Edition JX‑MTW.

## Die Profilfamilie

Die Familie umfasst vier Profile, die jeweils für einen eigenen Re-Zahlbereich optimiert wurden. 

Zusammen ergeben sie einen harmonischen Verlauf der aerodynamischen Eigenschaften entlang der Tragfläche.

<img src="images/JX-MT_family.png"  width="700">

| Profil | Dicke | Wölbung | Einsatz |
| :--- | :---: | :---: | :--- |
| JX‑MT‑30 | 6,9% bei 21%  | 1,8% bei 35%  | Flügelspitze |
| JX‑MT‑70 | 6,9% bei 25%  | 1,7% bei 38%  | für niedrigere Re-Zahlen |
| **JX‑MT‑100** | 7,0% bei 27%  | 1,7% bei 39%  | **Hauptprofil** |
| JX‑MT‑130 | 7,4% bei 28%  | 1,7% bei 40%  | für höhere Re-Zahlen |

Die Profile, skaliert dargestellt an ihren vorgeschlagenen Positionen entlang der Tragfläche:

<img src="images/JX-MT_family_scaled.png"  width="700">


### Benennung und Zwischenprofile

Die Zahl am Ende des Profilnamens gibt an, an welcher Stelle der Tragfläche das Profil eingesetzt wird, bezogen auf das Wurzelprofil. Sitzt JX‑MT‑100 an der Wurzel, kommt JX‑MT‑70 dort zum Einsatz, wo die Profiltiefe 70% der Wurzeltiefe beträgt.

Ist das Wurzelprofil festgelegt, ergeben sich die weiteren Profile und ihre Positionen direkt aus den Zahlen. Wie das Wurzelprofil gewählt wird, steht im Abschnitt „Auswahl des Wurzelprofils“.

Zwischenprofile entstehen durch Mischen zweier benachbarter Grundprofile (der vier Profile der Familie). Die Zahl im Namen gibt die Mischung direkt vor: JX‑MT‑90 besteht zum Beispiel aus zwei Dritteln (67%) JX‑MT‑100 und einem Drittel (33%) JX‑MT‑70. Das Mischen ist mit dem [AirfoilEditor](https://github.com/jxjo/AirfoilEditor) möglich, der auch bei der Ermittlung der Mischanteile unterstützt.

Im Ordner [blended](blended) liegen bereits fertige Zwischenprofile von JX‑MT‑30 bis JX‑MT‑130 in Zehnerschritten.


### Auswahl des Wurzelprofils

Am einfachsten gelingt die Wahl des richtigen Profils über die Bestimmung von Re·√Cl an der Tragflächenwurzel. Re·√Cl fasst Profiltiefe und Flächenbelastung in einer Kennzahl zusammen. Dieser Wert gehört zur Typ-2-Polare (Polare bei konstantem Auftrieb) und beschreibt damit den stationären Gleitflug.

#### Bestimmung von Re·√Cl

Re·√Cl lässt sich mit einer einfachen Näherungsformel berechnen:

`Re·√Cl = 900 · l · √FB` mit `l` = Profiltiefe [cm] und `FB` = Flächenbelastung [g/dm²]

Die folgende Tabelle liefert Re·√Cl in Tausend, abhängig von der Profiltiefe an der Wurzel (in cm, waagerecht) und der Flächenbelastung (in g/dm², senkrecht):

| g/dm² ↓ &nbsp; cm → | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|  :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 25 | 50 | 54 | 59 | 63 | 68 | 72 | 77 | 81 | 86 | 90 |
| 30 | 54 | 59 | 64 | 69 | 74 | 79 | 84 | 89 | 94 | 99 |
| 35 | 59 | 64 | 69 | 75 | 80 | 85 | 91 | 96 | 101 | 106 |
| 40 | 63 | 68 | 74 | 80 | 85 | 91 | 97 | 102 | 108 | 114 |
| 45 | 66 | 72 | 78 | 85 | 91 | 97 | 103 | 109 | 115 | 121 |
| 50 | 70 | 76 | 83 | 89 | 95 | 102 | 108 | 115 | 121 | 127 |
| 55 | 73 | 80 | 87 | 93 | 100 | 107 | 113 | 120 | 127 | 133 |

Bei Flügen mit Ballast wird die Flächenbelastung in der Mitte zwischen unballastiertem und maximal ballastiertem Zustand angesetzt. Liegt der Schwerpunkt der Nutzung deutlich auf einer Seite, gilt tendenziell die Flächenbelastung, mit der am häufigsten geflogen wird.

#### Profil an der Wurzel

Jedes Grundprofil ist für einen Bereich von Re·√Cl ausgelegt:

| Grundprofil | Re·√Cl-Bereich | Mitte |
| :--- | :---: | :---: |
| JX‑MT‑30 | bis 30k | 30k |
| JX‑MT‑70 | 60k – 80k | 70k |
| JX‑MT‑100 | 80k – 100k | 90k |
| JX‑MT‑130 | 120k – 140k | 130k |

Die Tabelle ordnet nur die Grundprofile zu. Liegt die Mitte des Re·√Cl-Bereichs an der Wurzel dazwischen, eignet sich ein Zwischenprofil aus dem Ordner [blended](blended), dessen Zahl ungefähr dem Wert entspricht. Bei 80k ist das JX‑MT‑80 oder JX‑MT‑90, bei 110k JX‑MT‑110 oder JX‑MT‑120. Eine genauere Wahl ist nicht nötig, da die Unterschiede zwischen benachbarten Zwischenprofilen recht gering sind.

#### Profile entlang der Tragfläche

Beispiel: Bei 17 cm Wurzeltiefe und 30 g/dm² ergibt sich Re·√Cl = 84k. Dafür kommt das JX‑MT‑90 aus dem Ordner [blended](blended) zum Einsatz.

Die Position der weiteren Profile folgt aus dem Verhältnis ihrer Zahl zur Zahl des Wurzelprofils. JX‑MT‑70 liegt bei 70/90 ≈ 78% der Wurzeltiefe, also bei rund 13 cm. Mit JX‑MT‑100 an der Wurzel läge JX‑MT‑70 entsprechend bei 70% der Wurzeltiefe.

JX‑MT‑30, das Profil für die Flügelspitze, liegt immer bei 30k, der Mitte seines Bereichs, ganz außen. Im Beispiel entspricht das 30/90 ≈ 33% der Wurzeltiefe, also rund 5,7 cm.

Das Beispiel, dargestellt im [PlanformCreator2](https://github.com/jxjo/PlanformCreator2):

<img src="images/JX-MT_example_wing.png"  width="700">

Typischerweise reichen drei Profile für einen harmonischen Verlauf: das Wurzelprofil, ein Profil bei etwa 70 bis 80% der Wurzeltiefe und das Profil JX‑MT‑30 an der Flügelspitze. Ist das Wurzelprofil einmal festgelegt, ist die Profilierung der gesamten Fläche im Handumdrehen erledigt.


## Profildesign

Kleine Segler haben geringe Profiltiefen. Die Profile arbeiten daher bei niedrigen Re-Zahlen, zur Flügelspitze hin bei 100k und darunter.

Bei diesen niedrigen Re-Zahlen gewinnen laminare Ablöseblasen zunehmend an Einfluss. Die Profile verzögern die Strömung auf der Oberseite deshalb über eine sanfte „Bubble Ramp“: Mit relativ geringer Dickenrücklage und einer nur schwach gekrümmten Oberseite im hinteren Profilbereich erfolgt die Druckrückgewinnung weniger aggressiv. Das reduziert die Empfindlichkeit gegenüber laminaren Ablöseblasen und verbessert das Verhalten im Langsamflug und beim Beschleunigen. Bei höheren Re-Zahlen wird dafür mit einer geringfügig schlechteren Gleitleistung bezahlt.

Die Unterseite hat eine Krümmungsumkehr und ist im hinteren Teil konkav. Dieses „Rear-Loading“ unterstützt den Auftrieb bei mittleren und hohen Anstellwinkeln. Rear-Loading kann den Umschlagpunkt der Grenzschicht bei niedrigem Auftrieb nach vorn verlagern und den Widerstand in diesem Bereich etwas erhöhen. Beim Entwurf gilt es daher, den Auftriebsgewinn durch Rear-Loading gegen gute Beschleunigung und Schnellflugeigenschaften abzuwägen.

Die Profiloptimierung erfolgte bei einer „Design-Re-Zahl“ (Typ-1-Polare, konstante Geschwindigkeit) und einer zweiten Re-Zahl bei rund 60 bis 75% davon, um die Leistung bei geringeren Geschwindigkeiten abzusichern. Die Werte der vier Profile:

| Profil | Design-Re | zweite Re | Einsatz |
| :--- | :---: | :---: |  :--- | 
| JX‑MT‑30 | 100k | 60k | Flügelspitze | 
| JX‑MT‑70 | 200k | 120k | für niedrigere Re-Zahlen |
| JX‑MT‑100 | 300k | 200k | Hauptprofil |
| JX‑MT‑130 | 400k | 300k | für höhere Re-Zahlen |


Die Polaren der vier Profile bei ihrer Design-Re-Zahl:

![Widerstands- und Gleitpolaren der JX-MT-Profile](images/JX-MT_polars_drag_glide.png)


## JX-MTW - Die Wood-Edition

Bei einer Tragfläche in Holzbauweise ist die konkav gewölbte Unterseite des JX‑MT-Straks schwer sauber abzubilden. Für den Holzbau gibt es deshalb eine „Wood-Edition“ mit einer geraden Unterseite ab etwa 50% der Profiltiefe. Als Nebeneffekt erhöht sich dadurch die Profildicke im hinteren Bereich, wodurch sich Klappen einfacher umsetzen lassen. 

Am Beispiel von JX‑MTW‑30, dem Profil für die Flügelspitze („W“ steht für „Wood“), wird der Unterschied zum ursprünglichen JX‑MT‑30 besonders deutlich: 

![Vergleich JX-MT-30 und JX-MTW-30](images/JX-MTW-30.png)

Die gerade Unterseite verschlechtert die Gleitleistung bei höherem cl ein wenig, dafür sinkt der Widerstand nahe cl=0,0. Zumindest bei der Beschleunigung können die Holzbauer den CFK-Kollegen damit zeigen, was in Holz möglich ist. :smiley:     

## Lizenz

Sofern nicht anders angegeben, stehen diese Dateien unter der [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) Lizenz (CC BY-SA 4.0).

