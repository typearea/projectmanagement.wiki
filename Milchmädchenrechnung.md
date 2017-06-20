Dieser Artikel beinhaltet eine kleine Annäherung an das wirtschaftliche Potential von waszulesen.de. Die Zahlen sind zum jetzigen Zeitpunkt alle nicht belastbar.

## Annahme über Kundenstamm und Einnahmen
Laut einer [Studie](http://www.serviceplan.com/de/presse-detail/pendler.html) gibt es 13.000.000 Menschen, die mit dem ÖPNV unterwegs sind - Pendler, Studenten, etc. Davon lesen 52% Nachrichten auf ihrem Smartphone, also ca. 6,5 Millionen.

Erklären wir nun als Annahme von diesen 6,5 Millionen 1% zu unseren Kunden, dann wären dies 65.000 Menschen. Wenn diese 65.000 Menschen monatlich 5€ für wzl ausgeben würden, dann macht das 325.000€ im Monat, also 3.900.000€ pro Jahr.
Dabei ist in dieser Rechnung erstmal uninteressant, ob die 5€ über ein Abo, oder über Crowdfunding einzelner Finanzierungsknoten zustande kommen.
5€/Monat liegt unterhalb dessen, was man derzeit von monatlichen Abos (Netflix, Spotify, etc.) gewöhnt ist.
5€ im Monat ergeben sich interessanterweise auch ungefähr aus folgender Rechnung.
1 Textknoten für 0,10€ pro Fahrt, zwei Fahrten pro Tag, 5 Tage die Woche, 4,5 Wochen im Monat.

## Autoren, Lektoren und Zahl der Textknoten
Nehmen wir weiter an, dass ein Autor bzw. Lektor in Vollzeit ca. 43.000€ Gehalt im Jahr kostet (36.000 Bruttolohn zzgl. Arbeitgeberanteil), könnte man mit 4 Millionen Euro 92 Autoren bzw. Lektoren beschäftigen + 1 Techniker in Teilzeit. 

Wenn ein Autor im Jahr 120 Knoten schreibt (46 Arbeistwochen * 40 Wochenstunden / ca. 15 Stunden pro Knoten), kann er im Monat ca. 10 Knoten schreiben, also pro Woche ca. 3-4. 

Wir müssen nicht nur festangestellte Autoren in Vollzeit einkalkulieren, sondern auch festangestellte Lektoren. Wenn wir davon ausgehen, dass ein Lektor in der Stunde 3 Normseiten lektoriert (vgl. http://www.professionelles-lektorat.de/lektorat-stunden-honorar.html, qualiätsbewusst und mittelmäßiger Text), bräuchte er für einen Knoten ca. 4 Stunden, wenn wir von einer Durchschnittslänge von 12 Normseiten ausgehen (10 ist Minimum, 14 Maximum). In einer Woche sollte er so bis zu 10 Knoten schaffen, im Jahr 460 (46 Arbeitswochen, da 6 Wochen Urlaub).
Ein Lektor könnte somit ca. 3 Autoren betreuen, wenn noch ein zusätzlicher Korrekturvorgang anfällt.

Zusammengenommen hätten wir 23 Lektoren und 69 Autoren in Vollzeit, die im Jahr 8280 Knoten produzieren. Das sind ca. 13 Ebenen in einem Cluster bei jeweils fortführenden Textknoten ohne (!) Ausdünnung.
@todo: 4800 Textknoten * Ausdünnungsfaktor x = y notwendige Ebenen im Jahr

(2^h-1 = Anzahl der Knoten; h ist Ebenenzahl)

## Ungleichgewicht von Angebot und Nachfrage

12 Ebenen sind jedoch nicht genug, um die Leser mit ausreichend Stoff zu versorgen.
In obiger Rechnung (1 Textknoten pro Fahrt, etc.) liest ein Kunde 45 Textknoten pro Monat, was gleichbedeutend ist mit 45 Ebenen, sofern er linear weiterliest. Das sind 540 Ebenen im Jahr.

## Ausdünnung
Diese Lücke muss einerseits durch ein Ausdünnen des Ebenenbaums geschlossen werden:
* Pfade können wieder zusammengeführt werden
* Knoten können (leicht abgewandelt) wiederverwendet werden
* Pfade laufen aus und werden nicht weitergeschrieben
* Es kann auf andere Startknoten verlinkt werden, die weiter zurückliegen

Bei 13 Ebenen, die wir nach obiger Rechnung produzieren können und 540 Ebenen, die wir in einem Binärbaum benötigen, bedeutet dies eine notwendige Ausdünnung von 98%.

Andererseits wird der Leser nicht ewig in einem Strang linear in vorderster Front weiterlesen. Nach einer gewissen Zeit kann der Leser einen neuen Strang zu lesen beginnen.