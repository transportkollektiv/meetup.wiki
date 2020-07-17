# 1. Open Transport Meetup - Erstes Kennenlernen und Parkdaten 

## Agenda 
- Was ist das 'Transportkollektiv'?
- Ziele des Meetups
- zukünftiger Ablauf und gemeinsame Themensammlung
- Heutiges Thema: Parkdaten

## Was ist das 'Transportkollektiv'?
Das Transportkollektiv ist ein Netzwerk aus Leuten, die sich für offene Daten und Open Source Software im Bereich des Öffentlichen Nahverkehrs und der Mobilität im Allgemeinen einsetzen. Das Netzwerk selbst sowie die Zusammenarbeit im Netzwerk basieren auf freiwilligem Engagement, Interesse am Thema und der Überzeugung, dass eine Mobiltitätswende nur mit offene Daten und offenen Schnittstellen gelingen kann. Das Transportkollektiv sowie die Open Transport Meetings sind für alle Interessierten offen zugänglich. Das Transportkollektiv möchte ein Ort sein, an dem Themen aus einem technischen Blickwinkel betrachtet und diskutiert werden können und sollen. Darüber hinaus soll mit den Meetups die Möglichkeit geschaffen werden, sich zu oben genannten Themen auszutauschen, zu vernetzten und Ideen und Umsetzungsmöglichkeiten zusammen zu bringen. 

## Ziele des Meetups
Zu Beginn des ersten Treffens haben wir auch über die Ziele gesprochen, die mit einem regelmäßigen Treffen verfolgt werden sollen. Folgende Punkte haben wir gefunden:

- Aufbau und Pfelge einer Community zum Thema Open Data im Mobilitätskontext
- Fokus auf Möglickeiten, den ÖPNV zu verbessern 
- gemeinsame Diskussion und Vernetzung aus technischer Perspektive
- Ansprechpartner für Politk und politische Entscheidungsträger zu Open Transport werden 
- Etablieren von offenen Standards
- Gegenseitige Unterstützung und Weiterhilfe bei Fragen 
- Verbreitung cooler Ideen
- Vernetzung mit themenspezifischen Ansprechpartnern 

## zukünftiger Ablauf und gemeinsame Themensammlung
*zukünftiger Ablauf*
- Meetup sollte 2-wöchentlich und virtuell stattfinden
- Tag: Mittwoche
- Uhrzeit: 20 Uhr
- Planung: im [Slack channel](openknowledgegermany.slack.com/) #transport der Open Knowledge Foundation 
- Inhalt: wird im Vorhinein gesammelt, im Idealfall findet sich bei jedem Meetup jemand, der ein erstes Intro gibt
- es gibt ein öffentliches [Pad](https://hackmd.okfn.de/opentransportmeetup) in dem im Vorhinein Themen und Fragen gesammelt werden können

*Themensammlung*
- Bikesharing und digitransit, Openbike
- Intermodale Mobiltiät und [MOTIS](https://motis-project.de/) **geplant für 12.08.2020**
- frei Echtzeit Information, Pläne der NVBW hierzu, GTFS-RT im Allgemeinen in general
- Was kann auf kommunaler Ebene für mehr offene Daten getan werden (z.B. Dienstleistungsverträge und Nahverkehrspläne) **geplant für 29.07.2020**
-  @einfacheinsteigen und datenbasiert die Tarifplanung angehen

## Parkdaten und der Quasi-Standard "Parken-DD"
Vor vielen Jahren fanden sich Menschen in Dresden und haben sich etwas zu Parkdaten ausgedacht, deswegen DD. Damals gab es nicht wirklich offene Daten in der Stadt, aber es gab eine Website mit einer Auflistung freier Parkplätze in der Stadt – dieselben Daten, die auf den großen Schildern des Parkleitsystems standen. Einige der damals Aktiven haben daraufhin diese Website abgegrast, und daraus entwickelte sich langsam eine Diskussion, wie man diese Daten nachnutzbar machen könnte. Und fertig war der [selbstgebaute Datenstandard](https://github.com/offenesdresden/ParkAPI).

Einige Menschen aus anderen Städten kamen in der Folge auf die Idee, dass es auch sinnvoll währe, auch *ihre* Parkdaten da einfließen zu lassen, und so verteilte sich das langsam durch Deutschland (derselbe Datenstandard für verschiedenste Quellen und Senken).

Passenderweise kann man so z.B. auch die Belegungsdaten in andere System wie digitransit integrieren.

### Integration in [digitransit](https://wiki.openstreetmap.org/wiki/Digitransit)

OpenTripPlanner unterstützt [Park&Ride als Routingfunktion](https://github.com/mfdz/opentripplanner/), im einfachsten Fall einfach nur mit als P&R-Plätzen ausgewiesenen Parkplätzen z.B. an Nahverkehrsknotenpunkten. In der HSL-Version von OSM ist hier auch eine Dynamisierung möglich; z.B.: Wenn das Parkhaus voll ist, wird es nicht als Ziel berücksichtigt. Hier stellen sich aber einige Fragen, wie man am besten/sinnvollsten mit vollen Parkhäusern umgeht.

In der aktuellen Herrenberger/Ulmer Anpassung von OTP sind zwei Modi vorgesehen. Eine Version ist, zu einem weitgehend vollen Parkhaus trotzdem zu routen, aber der Nutzerin einen Warnhinweis über das bereits sehr volle Parkhaus auszugeben. Der zweite mögliche Modus ist, dieses volle Parkhaus als Ziel auszuschließen und ein anderes Ziel (fürs Parken) zu wählen.

### Besonderheiten und Fragen zu ParkenDD
* Beim mappen eines parkenDD-Parkhaus auf das passende OSM-Parkhaus problematisch ist da etwas die Größe etwas problematisch: wenn das Parkhaus als Polygon angelegt ist, sollten die Routen zur passender Einfahrt führen.
* Interessant wird auch die Prognose: Historische Daten werden benötigt um abzuschätzen, wie voll ein Parkhaus/Parkplatz zu ner gewissen Zeit sein könnte, um sowas in das Routing einzubauen.
* Fraglich auch: wie geht man am besten mit einzelnen Parkplätzen um, manchmal sind Sensoren z.b. für einzelne explizit interessantere Plätze wie z.b. explizit für Mobilitätseingeschränkte oder Familienparkplätze reserviert.
* Zuordnung Parkplätze: gibt es IDs? Daten in OSM deutlich feingranularer. Forschung: gleiche ID an viele Plätze dranhängen oder über Relationen lösen.
* Frage ParkenDD vs OSM? Parkplätze sind ein Thema, was redaktioniell betreut werden sollte. Problematisch: Filtern, um z.b. Hinterhofplarkplätze etc. nicht ins Routing aufzunehmen/nicht zu bevorzugen.
**Hinweise auf Thread zu [Erweiterungsmöglichkeiten in der API](https://github.com/offenesdresden/ParkAPI/issues/215) und [Beispieldaten](https://api.parkendd.de/Dresden)**
* Spezialparkplätze: Reserviert für Mitfahrgemeinschaften (Belegung >= 2) bekannt/möglich? Im Konflikt mit StVO, Privat auf alle Fälle möglich.
Ansatz: Firmen und Privatgelände, z.B. DB könnte da explizit Plätze reservieren, als Anreiz.
* Berücksichtigt OTP die Belegungszahlen von Parkhäusern? OTP warnt, aber routet trotzdem. Ermöglicht es in der UI anzuzeigen und die Möglichkeit zu geben, dann dies auszuschließen und anders zu routen.
* Spannend: Nutzererwartung. System versucht mit möglichst vielen Informationen möglichst intelligent zu sein, wenn die User aber die Lage kennt und dann eine erwartete Route nicht bekommt, verliert sie das Vertrauen in das System. Daher trotzdem anzeigen und warnen. Idee ist Element of least Surprise, die Nutzerin sollte nicht verunsichert werden.
* Gibt es bessere/schönere/andere Wege dafür?
* Idee: Zwei Möglichkeiten anzeigen, auch wenn klar ist, dass eine eher nicht ganz brauchbar, weil voll. Könnte aus Performancegründen schwierig werden.
*Aber* : OTP mit vielen Einstellknöpfen ist wie frühes Internet, die Vereinfachung auf ein Suchfeld (Google) vs. früher wäre aus Usersicht schon besser.

Navitia: Kann (auch) ÖPNV mit Bikesharing verknüpfen. Im Test in Barcelona problematisch, weil touristen das sharingsystem nicht einfach benutzen können.

New kid on the block: MOTIS, früher wohl nicht ganz open-open, jetzt schon. Routing anhand von statistischen Prognosen, Wahrscheinlichkeiten etc. Dystonse wird mal gucken :)

Für ehrenamtliche Busdienste (Bürgerbusse,Bürgerfahrdienste) wurde mal Software gebaut, um Fahrpläne zu erstellen (ISA-Format, hacon) , die dann auch in die EFA zu werfen. Es kommt die Möglichkeit durch die NVBW da dranzukommen und die zu opensourcen - later this year.
NVBW könnte auch GTFS importieren, technisch geht das.

### Überblick Parkstandards:
* DATEX hat auch einen Standard für Parkplätze, war eigentlich für LKW-Plätze gedacht, noch nicht wirklich auf innerstädtisch gedacht. 
* [Alliance for Parking Data Standards](https://www.allianceforparkingdatastandards.org/versions) (mehr kommerzieller ansatz)
* ParkenDD (mehr bottom-up, minimal notwendig ist drin, kann erweitert werden, nicht nur in DE verbreitet - auch CH, SE)

DB hat sämtliche Parkplatzinformationen als OpenData, Position, Metadaten, auch Echtzeit Belegung und Prognosen. Gibt noch keinen ParkenDD-Adapter dafür. 
https://data.deutschebahn.com/dataset/api-parkplatz
ParkenDD ist eher Anzahlgenau, DB-API bietet eher Buckets/Cluster "ca. 10 frei, ca. 25 frei, ..."

Falls euch bekannte Städte noch nicht in ParkenDD/ParkAPI sind, gerne auch einfach ein Issue öffnen mit der URL zur Seite, die Echtzeitdaten anzeigt. 
Für Menschen mit Suche nach Programmierübung: gerne für diese Issues ParkenDD-Adapter bauen.

### Zwischenfazit
ParkenDD einfacher, DATEX macht aktuell den Eindruck, dass es in DE nur ein Ingenieurbüro gibt, was überhaupt den Standard noch anpassen/erweitern kann. Communityansatz von ParkenDD daher deutlich freundlicher.

Es gibt einen ParkenDD-Pullrequest für bessere Integration in OTP. Aktuell nur wenig Ressourcen da, anzufangen/den Standard zu erweitern. Evtl. über Födertöpfe bezahlte Zeit für Erweiterungen möglich? 
Städtetag/Smart-City-Töpfe? Evtl auch über Stadtnavi weitergeben.

Wie übergreifend zugänglich machen? Tiles als API hat den vorteil, dass man nicht wissen muss, in welcher Stadt man gerade ist.

[MDM](http://mdm-portal.de/) (Mobiltitätsdatenmarktplatz, Deutscher National Access Point zur Erfüllung der DV1926/2017): Daten von dort werden in Bremen genutzt, Lizenz gerade unklar. Schnittstellenbeschreibung verfügbar, wohl auch DATEX. 

Rechte auf Parkdaten: das sind maschinell erhobene Faktendaten. Es gibt keine auf dem Urheberrecht basierende möglichkeit, die Nutzung von diesen Daten einzuschränken. Falls jemand sonst eine Möglichkeit findet, bekommt von stk ein Eis.

Freigabe der Daten wegen EU DV 1926/2017? Unklar.

Mit Verbündeten in den Verbünden herausfinden, an welchen Stellen es gerade klemmt - und eventuell dort wieder eine politische Kampagne wie rettedeinennahverkehr draus bauen. 

Idee: aus dem MDM Daten holen und im ParkenDD-Format befreien. Datex2parkapi-konverter

MDM ist grade in dem zustand, dass datensätze beantragt werden müssen, bei jedem Datensatz einzeln. Manche haben dann offiziell de-dl (Datenlizenz Deutschland), die Beantragung wurde eingebaut, damit man sich zusätzlich einen Haftungsausschutz besorgen kann.
Note: das ist quatsch. Ziel sollte sein, dass das einfach so offen ist. 
Historie war, dass damals CreativeCommons noch nicht so weit war. Stand jetzt ist die Datenlizenz Deutschland aber überflüssig und durch Creative Commons mit einem internationalen Standard alle Lizenzfragen bedient. [Begründung hier](https://stefan.bloggt.es/2019/11/die-datenlizenz-deutschland-gehoert-auf-den-muell-jetzt/) und [hier](https://stefan.bloggt.es/2019/11/das-pwc-gutachten-fuer-nrw-zur-datenlizenz-deutschland/).

### Einschub Lizenzen
Problem an der Stelle ist, dass die Veröffentlichenden eher nicht so wissen, welche Lizenz sie dranpacken können und dürfen. 
Es gab vor Jahren im GDI-Bereich mal einen großen Vergleich von offnen Lizenzen, vom IM BaWü wurde dann de-dl beschlossen - trotzdem steht es allen frei, davon auch (begründet) abzuweichen.
Wichtig nochmal klarzumachen, dass de-dl-Namensnennung oder auch CC-BY nur dann verwendet werden kann, wenn überhaupt ein Urheberschutz besteht. Wenn der gar nicht da ist, dann hilft CC-0 halt als Label um klar zu zeigen, dass da kein Urheberschutz nötig ist. 

*Was fehlt*: eine gute Handreichung. 
*Was auch fehlt*: Juristen, die erklären können, dass das eben kein Problem ist und möglich wäre.

### EU Delegierte Verordnung 1926/2017 und bereits jetzt zu veröffentlichende Daten
Lieblingswerbeblock zur EU (DV) 1926/2017, nach der bereits *jetzt* mindestens Sollfahrplandaten veröffentlicht werden müssen. Eine gute Zusammenfassung der lt. EU (DV) 1926/2017 zu veröffentlichenden Daten findet sich [hier](http://sfmcon.dk/2019/03/04/9-months-to-nap-openings-in-europe-and-counting/).
Und zu FragDenStaat, wer kontrolliert denn eig. die [Umsetzung der Delegierten Verordnung](https://fragdenstaat.de/anfrage/prufberichte-der-bast-zur-dv-eu-20171926/)

Fragt doch mal eure Verbünde nach Daten auf der Grundlage der DV.
Karte und Tool dafür ist [Rette deine Nahverkehr](https://rettedeinennahverkehr.de/)

### Stand GTFS in Deutschland
* Daten die es aktuell veröffentlicht gibt kommen vom Delfi e.V., veröffentlicht auf opendata-oepnv.de, als NETEX und GTFS. Patrick Brosi baut aus der NETEX-Version eine GTFS-Version auf gtfs.de
* Holger hat [eine Übersicht über Fehler in GTFS-Feeds](https://github.com/mfdz/GTFS-Issues) gebaut, als Public Bugtracker.
* DV in FR und CH: in FR sehr lückenhaft, in CH recht gut, in AT hat die ÖBB ihre Finger drauf, die einzelnen Verbünde in AT wollen die Öffnung.
In einem Jahr muss die [PSI-Richtlinie](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX:32019L1024) umgesetzt werden, sollte für mehr Datenöffnung sorgen. Evtl bricht durch die PSI-Richtline der Gebührenzwang für Geodaten in den Verwaltungen.
* Bremen: Echtzeitdaten als -RT unter CC-BY-SA, von  <link>. Mentz-Adapter um GTFS und VDV-Fahrten zuzuordnen.
* VDV zu GTFS-RT umwandeln: riesiger aufwand, weil matching der trip-ids. hatten keine IDs, die passten. Über PostGIS + Zeiten einigermaßen gematcht, hat nicht ganz so funktioniert.
* Dystonse: Nutzen Daten vom VBN, da einzige Quelle, bei denen GTFS + RT einigermaßen zusammenpasst. Matching Echtzeit funktioniert so zu 80%, 
Bonn? "offen", man darf keine statistischen Auswertungen machen (**booo!**)
* GTFS + EFA-Verknüpfung für Realtime (ubahnverleih): An jedem Stop die Sollabfahrtszeiten der Linie in der EFA mit der aus dem GTFS verknüpfen. Hat funktioniert, aber erzeugt so viele abfragen, dass EFA evtl. kaputt gehen würde.

Forderung nach GTFS-RT muss verpflichtend sein.
Für Echtzeit in der DV dürfen die Länder (leider) selbst entscheiden. Daher Forderungen richtung Politik stellen. Über OKF? Jau, hat bei Rette deinen Nahverkehr gut funktioniert.

Übersicht über GTFS-RT: https://github.com/dystonse/dystonse/blob/master/project-status/Datenquellen.md

### Sonstiges
Einfacheinsteigen: Forderung nach Einnahmedaten aus Tarifen, Verbünden um es überhaupt möglich zu machen, über neue Tarife nachzudenken. Grade passiert der Weg über Parlamente/anfragen, das sollte über IFG (Informationsfreiheitsgesetz) möglich werden.


## Werbeblock
* [Openbike-Konferenz-Werbeblock](https://ulm.dev)
* VM BaWü überlegt mal wieder einen Hackathon im Herbst zu machen. Wer Ideen für Challenges/Mitgestaltung hat, sehr gerne einreichen
* Initiative, die für nächste Landtagswahl in BW Forderungen aufstellt: https://mobilitaetswende-bw.de/
* Infoveranstaltung zu Stadtnavi am Freitag, Aufnahme auf [Youtube](https://www.youtube.com/watch?v=STGYx8QIgQk&feature=youtu.be)

## Nächstes mal:
Was kann man auf kommunaler ebene zaubern (Dienstleistungsverträge und Nahverkehrspläne) um mehr offene Daten zu schaffen?
    
Vorab Fragensammeln für "wer kennt, wer weiß was zu" um noch passend leute einzuladen, die was wissen :)
-> dazu ein [öffentliches Pad vorab](https://hackmd.okfn.de/opentransportmeetup)

