# Änderungen

[English](CHANGELOG.md) · Deutsch

Alle Versionen von CabPlay (bis 1.12: ETS2 CarPlay). Die aktuelle Version gibt es unter [Releases](../../releases/latest).

## 1.25.0 (28.12.2026)

- **Ziele direkt in CabPlay suchen**: In der Karten-App gibt es jetzt „Suchen“ – Städte, Firmen, Tankstellen, Rastplätze, Werkstätten und Händler, dazu Favoriten und zuletzt gesuchte Ziele. Vor dem Start siehst du bis zu drei Routen mit Fahrzeit, Entfernung und Straßen und wählst eine aus; gefahren wird sie mit dem Navi des Spiels. Mit Auftrag kommt der Ort als Zwischenstopp dazu, dein Auftragsziel bleibt. Im Stil von Apple Karten oder Google Maps, je nach Einstellung.
- **Sechs neue Sprachen**: Französisch, Spanisch, brasilianisches Portugiesisch, Tschechisch, Ungarisch und Russisch – Oberfläche, Ansagen, Bildschirmtastatur und Menü im Spiel. Feste Sprachbefehle gehen jetzt auch auf Französisch und Spanisch, wenn das Sprachpaket in Windows installiert ist. Die neuen Übersetzungen hat noch kein Muttersprachler geprüft – falsche oder holprige Texte gern als Issue melden. Polnisch und Türkisch sind überarbeitet.
- **Neue Hintergründe**: „Schichten“ in acht Farben, jeweils hell und dunkel.
- **Apps überarbeitet**: Fahrzeug, Auftrag, Fahrtenbuch, Blitzer, Wetter und CabPlay Ultra sind übersichtlicher, Schrift und Farben besser lesbar – hell wie dunkel. Glasränder leuchten dezenter, Apps öffnen sich aus ihrem Symbol.
- **Routenlinie auf der richtigen Spur**: Auf einfachen Straßen liegt die blaue Linie jetzt auf deiner Fahrbahnseite statt in der Mitte, in Großbritannien links. Kreuzungen und breite US-Highways laufen sauber durch.
- **Richtige Straßennummern**: Tankstellen und Rastplätze zeigen die Nummer der Straße, an der sie wirklich liegen. Lässt sich keine sicher zuordnen, steht dort keine.
- **Road Trip**: CabPlay erkennt Autos jetzt über die Spieldateien, auch RAM und Dodge. Displayformat und Parkkamera sind für diese beiden noch nicht angepasst – wer das DLC hat, hilft mit einem Issue samt `cabplay.log` weiter.
- **Absturz mit TMRealWalk behoben**: Zusammen mit anderen Plugins, die sich ins Bild des Spiels einklinken, konnte das Spiel kurz nach dem Start abstürzen (Issue #20).
- **CabPlay Ultra**: Der kurze Hänger beim ersten Öffnen der App ist weg.
- **Kleinere Fehler**: Seitenpunkte liegen nicht mehr doppelt oder über der Ankunftsleiste, die Zurück-Taste schließt auch Melden und Ton, Kartenknöpfe sind mit Lenkrad-Tasten erreichbar. Logdateien sind komplett auf Englisch.

## 1.24.2 (12.12.2026)

- **Rückwärtsgang im Kombiinstrument**: In der Draufsicht beim Rückwärtsfahren fehlte die obere Hälfte des Bodens – Straße und Gelände liefen in der Bildmitte ins Schwarze aus. Jetzt ist der Boden überall gleichmäßig.
- **Dashboard aufgeräumt**: Die Kacheln sind wieder genau so hoch wie die Seitenleiste. Die Punkte unten blenden im Dashboard und auf der Widget-Seite nach drei Sekunden aus und kommen bei jeder Berührung zurück, auf den App-Seiten bleiben sie stehen. Das Tempolimit sitzt im Kartenstil Apple ganz oben rechts.
- **Liquid Glass**: Die Glasflächen haben eine feine Schattierung in der Wölbung und wirken dadurch plastischer.
- **Tablet und Zubehör-Displays stabiler**: Mehrere Absicherungen im Plugin, unter anderem beim Wechsel des Lkw und beim Ausbauen des Tablets. Ist ein anderes Plugin geladen, das ebenfalls das Navi-Display steuert (z. B. WestPlay), steht ein Hinweis im Log (Issue #17).

## 1.24.1 (07.12.2026)

- **YTHQ-Tablet zeigt CabPlay**: Mit eingebautem Tablet (YTHQ Tablet/GPS u. ä.) blieben Tablet und Navi-Display schwarz – das Tablet zeichnete über das Bild von CabPlay. Jetzt zeigen beide CabPlay. Andere Zubehör-Displays wie Kameraspiegel laufen unverändert weiter (Issue #17, #19).
- **Format passend zum Tablet**: CabPlay erkennt das Tablet selbst und zeichnet das Bild in dessen Format. Tablet und Lkw-Display teilen sich ein Bild – unter Einstellungen › Anzeige & Helligkeit › Display im Truck › „Bild bei Tablet“ wählst du, welches genau passen soll. Baust du das Tablet aus, gilt nach wenigen Sekunden wieder das Format des Lkw-Displays.

## 1.24.0 (04.12.2026)

- **Seitenpunkte wie bei CarPlay**: Alle Punkte unten sind jetzt gleich große runde Punkte – auch für Widget-Seite und Dashboard – in Größe und Abstand wie im echten CarPlay. Auf Widget-Seite und Dashboard bleiben sie immer sichtbar und stehen an derselben Stelle wie auf dem Home-Bildschirm.
- **Navi-Bildschirm in ATS**: Das Plugin lädt den Bildschirm jetzt schon im Menü nach, sobald das Spiel fertig geladen hat – damit z. B. das YTHQ-Tablet nicht schwarz bleibt (Issue #17).
- **Routen über Mod-Straßen**: Kennt CabPlay ein Stück der Route nicht (Straßen aus Mods), zählt die Restentfernung dieses Stück jetzt mit. Vor der Lücke kommt keine falsche „Ankunft“ mehr und keine Abbiegeansage über die Lücke hinweg.
- **Namen aus Mods**: Mods mit Umlauten oder chinesischen Zeichen im Namen werden jetzt gefunden. Hängt das Lesen sehr großer Mods, macht CabPlay eine Pause, statt es immer wieder zu versuchen.
- **Handy-Steuerung**: Sperrt ein Virenscanner kurz die Datei mit dem Code, bleiben deine Handys trotzdem verbunden. Loslassen außerhalb der Fläche und abgebrochene Berührungen werden richtig erkannt.
- **Viele Fehler behoben**: Kompass bei „Norden oben“, Wegweiser einer alten Route, Wechsel zwischen zwei Fremdsprachen, Sortieren in Sport, Songtext, „Positionen zurücksetzen“ in allen Kartenstilen, Assistenz im Standby, verschluckte Tipps nach dem Wischen, Widget „Jetzt läuft“, Symbole von Webseiten im Browser, 3D-Gebäude und Kartenkacheln.

## 1.23.2 (29.11.2026)

- **Kein Absturz mehr bei YouTube im Browser**: Mit eingeschaltetem Werbeblocker konnte CabPlay nach wenigen Sekunden auf YouTube abstürzen. Die Skripte des Werbeblockers gehen jetzt gezielt und abgesichert in die Seite.
- **Namen aus Mods zuverlässiger**: CabPlay sieht während der Fahrt regelmäßig nach, ob sich deine Mods geändert haben – auch wenn das Spiel die Mod-Liste erst nach der Profilwahl meldet. Geänderte Dateien in entpackten Mods werden erkannt, sehr große Spielprotokolle bremsen nicht mehr.
- **Fehler behoben**: Die Knöpfe „Zurück“ und „Mehr …“ im Kartenmenü springen beim Antippen nicht mehr weg. Glasknöpfe wölben sich im PC-Fenster genauso vor wie im Truck. „Positionen zurücksetzen“ setzt auch Ankunft und Kompass zurück.

## 1.23.1 (28.11.2026)

- **Keine Hänger mehr mit großen Mods**: CabPlay liest Firmen- und Städtenamen aus deinen Mods jetzt im Hintergrund. Bei großen Mods stand das Fenster vorher minutenlang auf „Keine Rückmeldung“ – auch nach jedem Speichern einer Einstellung. Gelesen wird nur noch, wenn sich deine Mods ändern, und deutlich schneller.
- **Apple Karten**: Im Vollbild oben rechts ein Kompass mit Himmelsrichtung (N, NO, O …), solange die Knöpfe ausgeblendet sind. Alle Flächen auf der Karte – Knöpfe, Ankunft, Abbiegehinweis, Blätter, Kartenmenü – haben jetzt dasselbe Glas wie die Seitenleiste. Der Positionspfeil liegt in der 3D-Ansicht wie eine Scheibe auf der Straße.
- **3D-Gebäude**: runde Ecken, hellere Dächer und weich schattierte Wände – wie bei Apple Karten.
- **Liquid Glass**: Die Lichtkante leuchtet in den diagonalen Ecken, mit feinem Farbsaum; Schalter und Regler brechen das Licht an der Kante leicht farbig. Glasknöpfe wölben sich beim Antippen je nach Größe vor. Die App-Icons haben echte Glasschichten mit Glanz von oben.
- **Fehler behoben**: Mit der App-Leiste rechts füllt die Karte wieder den ganzen Bildschirm. Das X in den Blättern „Ton“ und „Melden“ springt beim Antippen nicht mehr weg. „Symbole anpassen“ ist mittig. Eine eigene Position für die Ankunft bleibt gespeichert.
- **Chinesisch**: aktualisierte Übersetzung von KloseY.

## 1.23.0 (26.11.2026)

- **Widget-Seite wie bei CarPlay**: Links vom Dashboard liegt jetzt eine eigene Seite mit Widgets – Uhr, Datum, Wetter, Vorhersage, Sonnenaufgang und -untergang, Jetzt läuft, Füllstände, Mitteilungen, Meine Teams und mehr. Zwei oder drei Stapel nebeneinander, im Stapel nach oben oder unten wischen. Einstellen unter Einstellungen › Widgets.
- **Apple Karten wie im Auto**: Oben rechts das Tempolimit, die Knöpfe erscheinen erst nach einem Tipp auf die Karte – Routenübersicht, Ton (Ton an, Nur Hinweise, Ton aus), Melden, Verschieben mit Pfeilen und „Fertig“, dazu + und −. Neuer Positionspfeil, größere Ankunftsanzeige, ohne Route keine leere Anzeige.
- **Icons**: Navi- und Musik-Symbol hängen nicht mehr zusammen – das Musik-Symbol folgt der App, die am PC spielt (Spotify oder Apple Musik). „Symbole anpassen“ mit Standard, Dunkel und Klar wie bei Apple, klarere App-Icons, Seitenpunkte und Einstellungen im CarPlay-Stil.
- **Mit der PC-Tastatur tippen**: In Textfelder von CabPlay im Truck – Browser, Suche, Einstellungen – tippst du jetzt direkt mit der Tastatur des PCs. Abschaltbar im Ingame-Menü unter „PC-Tastatur in CabPlay“.
- **Browser**: In der Adresszeile setzt Antippen den Cursor an die Stelle, Gedrückthalten zeigt eine Lupe, dazu „Einsetzen“ und „Alles auswählen“. Die Tastatur ist deckend und rund wie bei iOS, ein Tipp auf die Seite schließt sie.
- **Einfachere Einrichtung**: Liegt das Spiel nicht in der Steam-Bibliothek, wählst du den Spielordner einfach selbst – das Plugin wird gleich mit installiert. Einstellungen übersichtlicher, Widgets mit eigener Zeile.
- **Absturz mit NVIDIA-Funktionen**: Mit NVIDIA Smooth Motion und ähnlichen Schichten sucht das Plugin das Bild des Spiels jetzt in einem eigenen Hilfsprozess – das Spiel selbst wird dabei nicht mehr angefasst.
- **Sicherer und zuverlässiger**: Die Spotify-Anmeldung wird verschlüsselt gespeichert, der Code der Handy-Steuerung lässt sich neu erzeugen, Truck-Bildschirm und PC-Fenster überschreiben beim Speichern nicht mehr gegenseitig ihre Einstellungen, Updates überschreiben nichts mehr, solange CabPlay noch läuft.
- **Viele Fehler behoben**: Wetter in °F und richtige Wochentage in den USA, Kombiinstrument mit britischen Einheiten, Strafen und Mauten nach einem Neustart des Spiels, Kilometer nach Lkw-Wechsel, Blitzer-Warnton im Stau, Steam-Ordner mit Umlauten, Spotify nach abgelaufener Anmeldung und mehr.

## 1.22.1 (24.11.2026)

- **Chinesisch mit Pinyin**: Die Bildschirmtastatur tippt Chinesisch jetzt wie auf dem iPhone – Pinyin eingeben, das Schriftzeichen in der Leiste über den Tasten antippen (Leertaste nimmt den ersten Vorschlag). Für vereinfachtes und traditionelles Chinesisch, Wörterbuch von KloseY. Dazu weitere chinesische Ortsnamen.
- **Absturz mit NVIDIA-Funktionen behoben**: Mit NVIDIA Smooth Motion, Spielfiltern oder Grafik-Mods wie Snowy Moon stürzte das Spiel beim Ändern der Grafik oder Fenstergröße ab. CabPlay findet das Bild des Spiels jetzt auch hinter solchen Schichten.
- **Anrufe am PC**: Nimmst du einen Anruf im CabPlay-Fenster auf dem PC an, hörst du den Anrufer jetzt auch – vorher kam dort nur der Text.
- **App Assistenz schneller**: Die Straßenszene folgt der „Bildrate der Karte“ und zeichnet zusammen mit der Karte. Bei 15 oder 20 Bildern braucht sie nur noch etwa halb so viel Rechenzeit, bei 30 ebenfalls etwas weniger.
- **Bildrate 20 stimmt**: Die Einstellung „20“ lieferte bisher nur 15 Bilder pro Sekunde – jetzt wirklich 20.

## 1.22.0 (22.11.2026)

- **Neue App „Browser“**: Webseiten direkt auf dem Display im Truck, gebaut wie Safari – Startseite mit Favoriten, zuletzt besuchten Seiten und Datenschutzbericht, bis zu fünf Tabs mit Übersicht, privates Surfen und Videos samt Livestreams. Beim Fahren zeigt er auf Wunsch nur Ton.
- **Werbe- und Pop-up-Blocker**: Werbung, Tracker und viele Cookie-Hinweise blockiert der Browser mit den Filterlisten von Ghostery. Fenster, die eine Seite ohne dein Tippen öffnet, werden blockiert – mit „Öffnen“, falls du sie doch willst.
- **Bedienung wie Safari**: Adresse antippen zeigt sie markiert (ⓧ leert sie), vom Rand wischen geht zurück oder vor, ein Link gedrückt gehalten öffnet ein Menü (Öffnen, In neuem Tab, Link kopieren), lange auf Zurück zeigt den Verlauf und lange auf Tabs bietet neuen oder privaten Tab und Schließen an.
- **Bildschirmtastatur in vier Sprachen**: Deutsch, Englisch, Polnisch und Türkisch mit Weltkugel-Taste, Sonderzeichen durch Gedrückthalten, Wortvorschläge über den Tasten, vorsichtige Autokorrektur, Großschreibung am Satzanfang und zweimal Leertaste für einen Punkt. Alles unter Einstellungen › Allgemein › Tastatur; gelernte Wörter bleiben auf deinem PC.
- **Im Design von iOS 27**: Liquid Glass mit echter Lichtbrechung an den Kanten, Lichtkante auf Symbolen, eine Glaslinse, die in jeder Leiste zur Auswahl gleitet – und die du auch mit dem Finger ziehen kannst. Einstellungen mit Kopfleiste, Suche als Kapsel unten und größeren Schaltern; Regler „Tönung“ für das Glas.
- **Neue Symbole** für Assistenz, Browser, CabPlay Ultra, Fahrzeug, Mitteilungen und Dashboard; Musik, Radio und Blitzer sind im hellen Design besser lesbar.
- **Suche in den Einstellungen** findet jetzt auch auf Englisch, Polnisch, Türkisch und Chinesisch die passenden Einträge – vorher nur mit deutschen Wörtern.
- **Schneller**: Bei Installationen von vor dem 17. Oktober war die GPU-Übertragung noch aus – CabPlay lief dann ohne Grafikkarte und brauchte etwa doppelt so viel Rechenzeit. Sie wird mit diesem Update einmal eingeschaltet (Einstellungen › Allgemein › Plugin & Spiel).
- **Kartenbau sparsamer**: Die Karte braucht beim Bauen deutlich weniger Arbeitsspeicher, wartet bei knappem Speicher und versucht es nach einem Speicherfehler erneut – besonders bei ATS mit vielen DLCs.

## 1.21.0 (21.11.2026)

- **Neue App „Assistenz“**: links die Karte, rechts die Fahrassistenz wie im Kombiinstrument – Straße mit Spuren, Route als blaues Band, Verkehr ringsum, Ampeln und Schilder. Antippen zeigt nur die Szene, mit Abbiegehinweis und Ankunft darüber. Das Zahnrad führt direkt zu den Einstellungen der Fahrassistenz; Hintergrund und Einstellungen sind dieselben wie im Kombiinstrument.
- **Gelände in der Fahrassistenz**: Tankstellen, Firmengelände, Rastplätze, Häfen und Steinbrüche erscheinen als Fläche – beim Einfahren steht der Truck nicht mehr im Schwarzen.
- **Licht bei Nacht**: Entgegenkommende Fahrzeuge haben Scheinwerfer, und mit Abblendlicht fällt ein warmer Lichtkegel vor den eigenen Truck (mit Fernlicht weiter).
- **Ruhigeres Bild**: Fahrzeuge blenden am Rand der Sichtweite weich ein statt plötzlich aufzutauchen, ferne Straßen laufen zum Horizont sanft aus, und das blaue Band zeigt während der Fahrt einen feinen Lichtschimmer. Im hellen Design heben sich die Fahrzeuge deutlicher ab.
- **Flüssiger**: Neue Kartenausschnitte werden in kleineren Portionen aufgebaut – weniger kurze Ruckler in der Fahrassistenz.
- **ATS**: Auffahrten und Abfahrten haben links den gelben Rand wie im Spiel.
- **Karte für ATS**: Ohne die DLCs Oregon und Washington ließ sich die Karte zwar bauen, die Kartenprüfung schlug aber fehl und die alte Karte blieb. Behoben.

## 1.20.2 (20.11.2026)

- **Menüs in hohen Auflösungen**: Das Menü (Strg+F8) und das Touch-Fenster wachsen mit der Auflösung mit – in 1440p und 4K sind sie nicht mehr winzig, die Schrift bleibt scharf. Die Größe lässt sich auch selbst wählen: Strg+F8 › Start & Darstellung › Menügröße.
- **Großes Zweit-Display**: Das Touch-Fenster (Strg+Alt+M) kann CabPlay jetzt auch nur anzeigen – praktisch bei Trucks mit kleinem Navi. Die Maus bleibt dabei beim Spiel, du kannst dich weiter umschauen; bedienen lässt es sich bei geöffnetem Menü. Einschalten unter Strg+F8 › Touch › Fenster nur anzeigen.
- **Kartenelemente je Kartenstil**: Jeder Kartenstil merkt sich die Positionen von Abbiegehinweis, Tempo-Anzeige und Co. – nach einem Stilwechsel stehen sie wieder dort, wo du sie für diesen Stil eingestellt hast.
- **Größe des Truck-Symbols**: Einstellungen › Karten › Truck-Symbol: Klein, Mittel oder Groß.
- **CabPlay Ultra**: Beim Anlassen des Motors erscheint nicht mehr jedes Mal die Warnung „Öldruck niedrig“, solange sich der Druck noch aufbaut.
- **Karte für ATS**: Fehlen einige Staats-DLCs, bricht der Kartenbau nicht mehr ab – die Karte zeigt dann die Staaten, die du besitzt.
- **Stabilität**: CabPlay legt beim Start keine Hilfs-Swapchain mehr an. Das betraf Systeme, auf denen das Spiel beim Ändern der Grafikeinstellungen oder bei Alt+Tab abstürzte.

## 1.20.1 (18.11.2026)

- **Mit OptiScaler**: Das Spiel stürzt beim Laden nicht mehr ab, wenn OptiScaler (auch zusammen mit anderen Grafik-Mods) im Spielordner liegt.
- **Grafikeinstellungen und Alt+Tab**: CabPlay mischt sich nicht mehr ein, wenn das Spiel seinen Bildpuffer neu anlegt – das betraf vor allem Systeme mit NVIDIA-Treiber und Vollbild.
- **Beenden mit anderen Plugins**: Laufen weitere Plugins mit (z. B. BeyondCab), stürzt das Spiel beim Beenden nicht mehr ab.
- **Navi im Bus**: Nach dem Laden zeigt das Display sofort CabPlay statt des alten Spiel-Navis – vorher erst nach einmal Rückwärtsgang.
- **Traditionelles Chinesisch**: Ist keine Taiwan-Stimme installiert, liest jetzt eine Hongkong-Stimme (z. B. Tracy) vor statt der Stimme für vereinfachtes Chinesisch – so wie es die Einstellungen anzeigen.

## 1.20.0 (17.11.2026)

- **Natürliche chinesische Stimme**: Chinesische Ansagen liest jetzt auf Wunsch die AI-Stimme Xiaoyu (Kokoro) vor – direkt in der App, ohne Internet. Laden unter Einstellungen › Sprachassistent, sobald die Ansagen auf Chinesisch stehen. Orts- und Straßennamen werden dafür ins Chinesische übertragen; drei weitere Stimmen stehen zur Wahl.
- **Sprache der Ansagen frei wählbar**: Navi, Disponent, Blitzer und Durchsagen können eine andere Sprache haben als die Oberfläche. Die Sprachauswahl zeigt jede Sprache auch in deiner, etwa „Chinesisch, vereinfacht (简体中文)“.
- **Ruhigere Spuranzeige**: Auffahrten und Beschleunigungsstreifen erscheinen nicht mehr als zusätzliche Spur. Die Spuren einer Ausfahrt kommen etwa 300 m vorher und bleiben stehen, und vor Kreisverkehren zeigt jede Spur das Kreisverkehr-Symbol mit ihrer Ausfahrt.
- **Blinker-Kamera**: Nach einem Wechsel in die Außenansicht und zurück bleibt das Bild nicht mehr stehen.
- **Kombiinstrument**: Uhrzeit und Temperatur weichen aus, wenn viele Kontrollleuchten leuchten. Die Displaytaste schaltet jetzt auch zum Design „Auftrag“. In der Fahrassistenz ist der Abbiegehinweis über der Straße besser lesbar.
- **Mit Grafik-Mods**: Mit einer `dxgi.dll` im Spielordner (z. B. TAA-/DLSS-Mods oder ReShade) erkennt CabPlay das Navi-Display jetzt auch dann, und das Spiel stürzt beim Ändern der Grafikeinstellungen nicht mehr ab.
- **Buslinien**: Die englische Durchsage an der Endhaltestelle klingt freundlicher, und vor dem letzten Halt bleibt das Buslinien-Widget mittig.
- **Aufgeräumt**: Die alte Stimme Kerstin ist entfernt – ihre Dateien löscht CabPlay selbst, an ihre Stelle tritt Olivia. Hinweise ohne Karte nennen keinen Dateipfad mehr, sondern den Weg zur Einstellung.

## 1.19.0 (16.11.2026)

- **Einstellungen aufgeräumt wie bei Apple**: Jede Einstellung hat jetzt genau einen Platz. Neu sind eigene Seiten für die Spiegelkamera, für das Display im Truck sowie für Instrumente und Fahrassistenz im Kombiinstrument. Unter Allgemein › Zurücksetzen lassen sich einzelne Bereiche oder alles zurücksetzen. Die Hinweistexte sind kürzer, und alle Lautstärkeregler laufen in 1er-Schritten.
- **Neues Kombi-Design „Auftrag“**: Rundinstrumente links und rechts, dazwischen der Auftrag mit Strecke, Ladung, Restweg, Lieferfrist, Lohn und Fortschritt – im Bus die Buslinie mit nächstem Halt, Abweichung und Fahrgästen.
- **Google- und Apple-Kartenstil frei anordnen**: Abbiegehinweis und Tempo-Anzeige lassen sich dort jetzt in eine Ecke legen – das Aussehen bleibt wie im Original. Ein Knopf setzt alle Positionen zurück.
- **Buslinien**: Die Auftrags-App zeigt die Halte übersichtlicher, mit Pfeilen für Ein- und Aussteiger. „Nächster Halt“ kommt erst, wenn der Bus losfährt, und Navi-Ansagen unterbrechen eine Durchsage nicht mehr.
- **Navi genauer**: Bei zwei Abbiegungen kurz hintereinander zeigt der Pfeil die richtige an, falsche Spurpfeile der vorigen Kreuzung sind weg, und das nächste Tempolimit beachtet nur noch Schilder der eigenen Route.
- **Karte**: Die Insel unter der A16-Brücke in Rotterdam und das Autobahnkreuz an der A12 bei Antwerpen sind jetzt Land statt Wasser.
- **Blinker-Kamera mit Mods**: Hat ein Lkw Kameraspiegel aus einer Mod, lässt sich die Blinker-Kamera für ihn unter Einstellungen › Spiegelkamera einschalten.
- **Fehler behoben**: CabPlay startet mit dem Spiel auch, wenn es als Administrator eingestellt ist. Bei reduzierter Texturqualität bleibt das Navi-Display nicht mehr schwarz. Im Scania mit Smartdash ist der farbige Rand ums Display weg. Ohne Zugriff auf Wikimedia erscheint kein kaputtes Logo mehr, und KI-Stimmen laden bei gesperrtem Hugging Face über einen Spiegel.

## 1.18.8 (15.11.2026)

- **Lange Songtitel wie bei Apple CarPlay**: Passt ein Titel nicht ganz hin, steht er linksbündig, läuft nach einer kurzen Pause weich bis zu seinem Ende, wartet dort und beginnt dann von vorn – im Navi und in CabPlay Ultra. Interpret und Album enden einfach mit „…“. Im Kombiinstrument läuft ein langer Titel nicht mehr über die Instrumente, und der Lauftext zittert nicht mehr.
- **Blinker-Kamera im MAN Lion's Coach und Iveco S-Way**: Beide zeichnen die Trennlinie zwischen den Spiegeln nicht schwarz, sondern grau bzw. braun-grau – CabPlay erkennt sie jetzt und zeigt beim Blinken die Kamera, auch bei grauem Himmel.
- **Keine falsche Blinker-Kamera mehr**: Fahrzeuge ohne Kameraspiegel im Spiel – etwa alle Scania, Mercedes Actros oder ältere Volvo und DAF – zeigten beim Blinken teils ein Bild mit der Karte. Die Blinker-Kamera gibt es jetzt nur noch bei Fahrzeugen, die im Spiel wirklich Kameraspiegel haben.
- **Fahrassistenz in CabPlay Ultra**: In ATS liegt kein roter Haltebalken mehr unter dem eigenen Truck, wenn er schon in der Kreuzung steht, und die Restzeit der Ampel steht neben der Ampel statt über der eigenen Spur. Der Abstand zum Vordermann zählt ab der eigenen Front, im Bus also richtig. In Großbritannien steht das angedeutete Tempolimit-Schild am linken Rand.
- **Ampeln im Navi**: In Großbritannien zeigt das Navi die Ampel der eigenen Fahrbahn statt der des Gegenverkehrs. In ATS zeigt es an Kreuzungen, an denen die Route abbiegt, keine Ampel des Gegen- oder Querverkehrs mehr.
- **Stabiler und sicherer**: Ein seltener Spielabsturz beim Wechsel der Bildgröße (z. B. Lkw-Wechsel mit anderem Displayformat) ist behoben. Eine von Hand bearbeitete Einstellungsdatei setzt nicht mehr alle Einstellungen zurück – ist sie wirklich kaputt, bleibt eine Sicherung erhalten. Die Handy-Steuerung nimmt nur noch Verbindungen aus dem Heimnetz an, und das App-Protokoll läuft auch in langen Sitzungen weiter.

## 1.18.7 (15.11.2026)

- **Auftrags-App und -Widget für Buslinien**: Fährst du eine Linie mit dem Bus-DLC, zeigt das Auftrags-Widget wie das Fahrerdisplay im echten Bus den nächsten Halt mit Plan, Abweichung („+3 Min.“ / „pünktlich“) und den Halt danach, an der Haltestelle die Abfahrt mit Restzeit und wie viele ein- und aussteigen. Die Auftrags-App zeigt die ganze Linie als Zeitleiste, dazu Fahrgäste an Bord, Pünktlichkeit und die Strecke bis zum nächsten Halt. Auch im Kombiinstrument steht der nächste Halt als Widget – nur die Abweichung ist farbig, orange erst ab 5 Minuten Verspätung.
- **Haltestellen-Durchsagen mit 3D-Klang**: Auf Wunsch (Einstellungen › Navigation & Hinweise, nur im Bus) sagt CabPlay „Nächster Halt“ und „Wir erreichen gleich …“ als Durchsage mit Gong an – sie klingt aus einem Lautsprecher hinten im Bus und bleibt dort, wenn du in der Innenkamera den Kopf drehst. Lautstärke getrennt einstellbar, mit „Durchsage testen“ zum Anhören.
- **Lautstärke mit Schiebereglern**: In Töne & Lautstärke und im Kartenmenü stellst du die Lautstärken jetzt mit Reglern in 5er-Schritten ein, per Tippen oder Ziehen – auch im Spiel per Touch. Der Gong ist leiser, und ab Werk sind Ansagen und Durchsagen leiser eingestellt.
- **App-Leiste oben oder unten**: Die Leiste mit den Apps lässt sich jetzt auch oben oder unten anordnen (Einstellungen › Home-Bildschirm & App-Icons › Seitenleiste). Karte, Musik und Hintergründe laufen unter der Leiste durch.
- **Ingame-Menü in HDR**: Spielst du mit HDR, erscheint das Ingame-Menü (Strg+F8) jetzt in der richtigen Helligkeit statt blass oder grell. Im Menü lässt sich das HDR-Menü bei Bedarf umstellen.
- **Großbritannien**: Das nächste Tempolimit zeigt in Großbritannien mph wie auf den Schildern, und die Spurhinweise im Kombiinstrument rechnen mit Linksverkehr – auch nach Autobahnen und Auffahrten.
- **Ruhigere Spurhinweise**: An Rastplätzen und Ausfahrten, an denen du nicht abfährst, springt der Spurhinweis nicht mehr hin und her. Ausfahrten mit zwei Abfahrspuren werden jetzt auch richtig gezeigt.
- **Chinesische Ansagen mit chinesischer Stimme**: Ist die Oberfläche auf Chinesisch und eine chinesische Windows-Stimme installiert, liest diese die Ansagen jetzt wieder vor – ohne Buchstabieren. Abbiegungen, Lieferfrist, Pausen, Blitzer, Wetter und Telefon sind in allen Sprachen vollständig übersetzt. Danke an KloseY, YaYu-87 und yzget für die Hinweise!
- **Motorkontrollleuchte in CabPlay Ultra**: Hat der Motor 10 % Schaden oder mehr, leuchtet im Kombiinstrument die gelbe Motorkontrollleuchte – Zeit für die Werkstatt.
- **Weitere Verbesserungen**: Startet die App mit dem Spiel nicht beim ersten Mal, versucht das Plugin es bis zu dreimal. Das Plugin schreibt sein Protokoll jetzt in `cabplay.log` neben der DLL. Bei Google und Apple Karten lassen sich Abbiegehinweis, Ankunftszeit und Tempo-Anzeige wieder ausblenden. Der Live-Ticker zeigt jetzt auch Länderspiele (Nations League, Freundschaftsspiele).

## 1.18.6 (14.11.2026)

- **CabPlay erkennt das Cockpit**: Manche Lkw gibt es mit verschiedenen Innenausstattungen. CabPlay liest jetzt aus dem Spiel, welche eingebaut ist, und stellt das Navi-Bild passend ein. Beim Scania R/S 2016 füllt es mit Smartdash das große Display und liegt bei der normalen Ausstattung im sichtbaren Streifen. Genauso beim Renault T (2019 / 2024) und beim Freightliner Cascadia (mit Zeigern / digital). Touch trifft in beiden Fällen.
- **Widgets in CabPlay Ultra** (Einstellungen › Kombiinstrument › Widgets): Zwischen Tacho und Drehzahlmesser zeigt eine kleine Karte wie bei CarPlay Ultra der Reihe nach Pause, Lieferfrist, Reichweite und Verbrauch. Wird etwas knapp, springt es nach vorn und leuchtet orange oder rot. Welche Widgets und ob sie wechseln, lässt sich einstellen.
- **CabPlay Ultra näher an Apple**: Unten im Tacho steht jetzt die Reichweite mit Tank-Bogen, im Drehzahlmesser wahlweise Kühlwasser, AdBlue oder Luftdruck. Musik allein in der Mitte steht frei mit großem Cover, im Design Musik mit Fortschritt und Restzeit. Auf farbigem Hintergrund liegen die Rundinstrumente auf einer dunklen Glasscheibe. Der Bordcomputer ist eine schlichte Liste, und das Balken-Design zeigt je Seite zwei Balken mit der Straßenszene der Fahrassistenz in der Mitte.
- **Karte, Musik und nächstes Tempolimit**: Die Designs Karte und Musik haben jetzt wie bei CarPlay Ultra unten eine Glasleiste mit Tempo, Limit und Gang. Bei der Karte steht der Abbiegehinweis oben links, bei Musik Titel und Künstler groß mit dickem Fortschrittsbalken, rechts das Cover. Das nächste Tempolimit erscheint in allen Designs grau und klein neben dem aktuellen Schild, mit Entfernung.
- **Neue Instrumente und Leiste**: Die Stile „Klassisch“ (heller Ring mit Skala) und „Sportlich“ (rot) sind neu. Auf Wunsch zeigt die Leiste unten nur noch den Kilometerstand, Uhrzeit und Temperatur stehen dann oben (Einstellungen › Kombiinstrument › Stil der Leiste). Steht die Reichweite schon im Tacho oder im Balken, zeigt die Leiste sie nicht noch einmal.
- **Neue App CabPlay Ultra**: Das Kombiinstrument lässt sich jetzt direkt im Navi anpassen, wie bei Apple. Neben der Live-Vorschau wählst du Design, Hintergrund, Farbe, Mitte und Instrumente und schaltest Widgets, Start-Animation, Hinweise und Leiste per Tipp. Jede Wahl gilt sofort, ein Tipp auf die Vorschau wechselt zum nächsten Design. Beim Design-Wechsel gleiten Tempo, Gang, Limit und Navi an ihren neuen Platz, nachts dunkelt der Hintergrund weich ab, und auf Wunsch gleiten Mitteilungen des Navis als Hinweis-Karte oben ins Instrument (Einstellungen › Kombiinstrument › Hinweis-Karten).
- **Neue Hintergründe und weicherer Start**: Wellen, Polarlicht und Sternenhimmel sind als Hintergründe für CabPlay Ultra dazugekommen, alle in der gewählten Hintergrundfarbe. Beim Einschalten blendet das Logo weich ein, die Zeiger laufen hoch, halten kurz und gleiten dann direkt auf das echte Tempo, während Navi und Musik schon hereingleiten.
- **CabPlay Ultra ohne Rätselraten**: Beim Scania R/S 2016, Renault T und Cascadia weiß CabPlay jetzt, ob das Kombiinstrument digital ist. Mit digitalem Display ist CabPlay Ultra voll verfügbar, mit Zeigern bleibt es aus, statt auf dem kleinen Display dazwischen zu landen.
- **Traditionelles Chinesisch (繁體中文)**: Die Oberfläche mit Orts- und Vereinsnamen, das Ingame-Menü (Strg+F8), das Update-Fenster und die Dateidialoge gibt es jetzt auch in traditionellem Chinesisch mit Hongkonger Wortwahl – wieder übersetzt von KloseY, danke! Ist Windows auf Chinesisch für Taiwan, Hongkong oder Macau eingestellt, wählt CabPlay es von selbst. Im vereinfachten Chinesisch sind Update-Fenster, Dateidialoge und die Bus-Hinweise neu übersetzt.
- **Rückfahrkamera im Bus, englische Ansagen bei Chinesisch**: In den drei Bussen (MAN Lion's Coach, Volvo 9700, Scania Touring) zeigt das Navi im Rückwärtsgang wie im Spiel das Bild der Rückfahrkamera über das ganze Display. Wie im Original bleibt die Kamera nach dem Rangieren an, bis es schneller als 15 km/h geht, das gilt auch für F-150 und Bronco (Ingame-Menü › Rückfahrkamera des Spiels). Ist die Oberfläche auf Chinesisch, kommen die Sprachansagen jetzt auf Englisch, statt dass eine englische Stimme den chinesischen Text vorliest.

## 1.18.5 (13.11.2026)

- **Navi-Bild passt bei 20 weiteren Lkw von selbst**: Bei vielen älteren Lkw zeigt das Cockpit-Display nur einen Ausschnitt des Navi-Bilds. CabPlay hat den sichtbaren Bereich jetzt aus den Cockpit-Modellen des Spiels berechnet, unter anderem für DAF XF, Iveco Stralis und Hi-Way, MAN TGX, Mercedes Actros 2014, Scania S 2024e und Volvo FH (2012). In ATS gilt das auch für Kenworth, Peterbilt, Mack, International, Volvo VNL und Western Star. Eigene Einstellungen gehen weiter vor. Danke an yzget!
- **Chinesisch automatisch**: Mit „Automatisch (wie Windows)“ erscheint CabPlay bei chinesischem Windows jetzt auf Chinesisch statt Englisch. Danke an 782553362!
- **Meer westlich von Island**: Westlich der Westfjorde und vor Reykjavík lief auf der Karte eine schräge Landkante durchs Meer. Dort ist jetzt überall Wasser. CabPlay baut die Karte dafür einmal neu.
- **CabPlay Ultra im MAN TGX 2020**: Die Leiste unten mit Temperatur, Reichweite und AdBlue war vom Rahmen des Displays verdeckt. Sie sitzt jetzt wie beim Lion's Coach höher, und Blinkerpfeile und Leistenenden rücken aus den schrägen Ecken.
- **Blinker im Display** (Einstellungen › Kombiinstrument): Automatisch, an oder aus. Automatisch richtet sich nach dem Original-Display. Beim MAN TGX, Lion's Coach, DAF, Iveco S-Way, Kenworth T680, Volvo VNL und Ford Bronco sitzen echte Blinkerleuchten neben dem Display, dort bleiben die Pfeile in CabPlay Ultra aus.
- **Behoben**: Im Touch-Fenster (Strg+Alt+M) landeten Klicks bei Lkw mit eingestelltem Bereich (z. B. Scania R) zu weit unten. Außerdem bekommt der Scania R/S 2016 keinen voreingestellten Bereich mehr: Mit Smartdash lag das Bild sonst als Streifen oben im großen Display.
- **Ingame-Menü**: Beim Händler und im Hauptmenü steht unter „Spieldaten“ jetzt grau „Gerade nicht verfügbar“ statt rot „Passt nicht zur Spielversion“.

## 1.18.4 (12.11.2026)

- **Meer um Island**: Island hat auf der Karte jetzt eine echte Küste mit offenem Meer drumherum. Vorher war rundherum alles Land, und es blieben nur rechteckige Wasserstücke an der Küste. CabPlay baut die Karte dafür einmal neu.
- **Spiegelkamera im Bus**: Beim Blinken zeigt CabPlay jetzt auch im Volvo 9700 und im MAN Lion's Coach die Kameraspiegel. Vorher erschien dort manchmal die Karte des Spiels oder gar nichts.
- **CabPlay Ultra im Bus**: Das Kombiinstrument ist jetzt auch im Volvo 9700 und im MAN Lion's Coach einschaltbar. Beim Lion's Coach rücken Blinkerpfeile und die Leiste unten aus den abgerundeten Ecken des Displays.
- **Sichtbarer Bereich im Kombiinstrument** (Einstellungen › Kombiinstrument): Fehlt bei einem Fahrzeug am Rand etwas, lässt sich der Rand oben, unten, links und rechts je Fahrzeug einstellen.
- **Song-Titel im Kombiinstrument**: Lange Titel bleiben kurz stehen und laufen dann wie bei CarPlay gleichmäßig nach links durch, ohne zurückzuspringen.
- **Behoben**: Ein automatischer Kartenbau konnte abbrechen, wenn gleichzeitig eine zweite CabPlay-Instanz startete. Bei einem Fehler bleibt das Protokoll jetzt als `map-update-failed.log` erhalten.

## 1.18.3 (12.11.2026)

- **Bus-DLC (Coaches)**: CabPlay erkennt MAN Lion's Coach, Scania Touring und Volvo 9700 als Bus. Das Navi-Bild passt ins Display des Lion's Coach, die Blinker-Kamera nutzt die Kameraspiegel von Volvo 9700 und Lion's Coach (der Touring hat nur Glasspiegel), und das Kombiinstrument zeigt den Bus in echter Länge.
- **Buslinie in der Auftrags-App**: alle Halte mit Fahrplanzeiten, ein- und aussteigenden Fahrgästen und wie viele an Bord sind. Für erreichte Halte und den nächsten steht „pünktlich“ oder „+N Min.“ wie im Spiel.
- **Zwischenhalte im Navi**: Die Ankunft zeigt Zeit und Strecke bis zum nächsten Halt („Ankunft Osnabrück“), die Halte stehen als nummerierte Punkte an der Route, und kurz davor kündigt die Navi-Karte „Halt · Osnabrück“ an.
- **Displayformat je Lkw** (Einstellungen › Anzeige & Helligkeit): Bei älteren Lkw wie Scania R oder MAN TGX lässt sich das Format des Cockpit-Displays wählen und der sichtbare Bereich einstellen, damit nichts verzerrt oder abgeschnitten ist. Für Scania R und Streamline ist der Bereich schon eingestellt. Dazu gibt es die Textgröße „Klein“. Danke an yzget für die Meldung!
- **Behoben**: Die Spurführung zeigt an Kreuzungen nicht mehr zu viele Pfeile, das nächste Tempolimit erscheint nicht mehr zu früh, Touch (Strg+Alt+M und direkt im Cockpit) trifft auch bei Lkw mit Ausschnitt und im Bus, und in der klassischen Karte liegt die Ankunft nicht mehr unter dem Tacho.
- Dazu: Der automatische Kartenbau nach Spiel-Updates und neuen DLCs läuft zuverlässiger und hebt bei einem Fehler das Protokoll auf.

## 1.18.2 (11.11.2026)

- **Behoben**: Im Kartenstil „Apple Karten“ stand ohne Route oben ein leerer Abbiegehinweis mit nur „Dann“ – jetzt verschwindet er wieder, solange keine Route aktiv ist.
- **Behoben**: Auf Chinesisch heißt der Zoom-Knopf „Auto“ jetzt richtig „自动“ (automatisch) statt „汽车“.

## 1.18.1 (11.11.2026)

- **Nächstes Tempolimit im Navi**: Wie bei Mercedes MBUX steht das kommende Limit klein neben dem aktuellen Schild, mit Entfernung – wahlweise als Leiste darunter (Einstellungen › Navigation & Hinweise). In ATS als US-Schild. Idee von KloseY, danke!
- **Apple-Karten-Stil wie in CarPlay**: Spurpfeile oben im Abbiegehinweis mit kleinen Trennstrichen, Abbiegepfeil auf grauer Kreuzung (nur mit den Armen, die es wirklich gibt), Tempolimit-Schild oben rechts, Kompass mit Himmelsrichtung (abschaltbar), Ankunft unten links und die Navi-Karte im Dashboard aus Glas.
- **Chinesisch erweitert**: KloseYs neue Übersetzung mit Städte-, Orts- und Schildernamen (auch Island), Vereinsnamen im Sport und chinesischen Einheiten. Songtitel, Kennzeichen und Fahrzeugnamen bleiben im Original. Auch das Spielmenü (Strg+F8) gibt es jetzt auf Chinesisch.
- **Karte genauer**: In Autobahnkreuzen und an Anschlussstellen zeichnet die Karte keine falschen Brücken mehr über die Fahrbahn (gemeldet von KloseY bei Felixstowe). CabPlay baut die Karte dafür einmal neu.
- **Behoben**: Ampeln der Gegenrichtung erscheinen nicht mehr als deine, die blaue Spur landet nach Kreuzungen nicht mehr auf der Gegenseite, dreistellige Tempolimits passen ins Schild, und das Kartenmenü liegt sauber neben der App-Leiste.
- Dazu: Protokolle und Fehlermeldungen an GitHub sind jetzt auf Englisch, damit alle sie lesen können.

## 1.18.0 (10.11.2026)

- **Chinesisch (vereinfacht)**: CabPlay gibt es jetzt auch auf 简体中文 – mit Navi, Kombiinstrument, Einstellungen und Ansagetexten. Die Übersetzung stammt von KloseY, vielen Dank! Wählbar unter Einstellungen › Allgemein › Sprache, bei Windows auf Chinesisch automatisch.
- **Fahrassistenz wie bei Tesla**: Fahrzeuge in deinem geplanten Weg werden blau (abschaltbar unter „Vordermann blau markieren“), geparkte Fahrzeuge am Straßenrand erscheinen jetzt auch, und der Weg wird beim Beschleunigen kräftiger und beim Bremsen blasser. Die Straße ist ruhiger, an der roten Ampel liegt ein breiter roter Balken.
- **Gebäude werden durchsichtig**, wenn sie deinen Weg verdecken – etwa an einer Abbiegung in der Stadt.
- **Übergänge wie bei Apple**: Designs blenden weich ineinander, Abbiegehinweis, Musik und Warnungen gleiten herein, und im Rückwärtsgang rücken die Instrumente zur Seite und machen Platz für die Rangierhilfe.
- **Totwinkel-Warnung genauer**: Sie warnt nur noch vor Fahrzeugen in deiner Richtung, nicht vor dem Gegenverkehr, und färbt nur das Fahrzeug rot.
- **Behoben**: Die Spiegelkamera im Kombiinstrument zeigt nicht mehr zeitweise ein falsches Bild, die Ampel verschwindet beim Warten nicht mehr, die Haltelinie sitzt an der Ampel, Fahrzeuge dicht hintereinander überlappen sich nicht mehr, und der Abbiegepfeil hat wieder die richtige Größe.
- Dazu: Der Kalender zeigt das Datum in deiner Sprache, und der Lenkwinkel für die Rangierhilfe erzeugt keine Fehlermeldungen mehr im Spiel-Log.

## 1.17.0 (09.11.2026)

- **Rangierhilfe**: Im Rückwärtsgang zeigt die Fahrassistenz, wohin dein Heck fährt – gekrümmt nach deinem Lenkeinschlag, berechnet mit den echten Maßen von Truck und Auflieger. Dazu der Knickwinkel mit Warnung vor dem Einknicken. Steht ein Fahrzeug im Weg, enden die Linien dort und der Abstand wird angezeigt. Auch ohne Auflieger.
- **Totwinkel-Warnung und Tempolimit voraus**: Blinkst du, während jemand neben dir fährt, wird die Nebenspur rot. Unter dem Tempolimit steht das nächste Limit mit Entfernung, und dein Auflieger knickt im Bild so ein wie im Spiel.
- **Blaue Spur genauer**: Sie liegt jetzt auf den echten Fahrspuren der Karte, läuft durch Kreuzungen und Abbiegungen und bleibt auf der Spur, auch wenn du daneben stehst.
- **Mehr Apple-Stil im Kombiinstrument**: Tempomat als Punkt auf dem Tacho, Schaltempfehlung bei Handschaltung, Instrumente dünn, breit oder mit Zeiger, mehr Farben inklusive „Bunt“, Blinker im Apple-Stil und auf Wunsch „hello“ in Schreibschrift beim Start.
- **Neue Hintergründe**: Farbfläche, Farbverlauf, Berge und Höhenlinien in einer wählbaren Hintergrundfarbe oder das Hintergrundbild des Navis, weichgezeichnet. In den Einstellungen mit Vorschau-Kacheln und Farbkreisen.
- **CabPlay-Fenster beim Spielen**: Läuft das Spiel, wird das CabPlay-Fenster entlastet, damit nichts ruckelt. Über das Symbol im Infobereich lässt sich CabPlay jederzeit beenden.
- Dazu: Lange Beschriftungen im Service-Design werden nicht mehr abgeschnitten, das Ende des Drehzahl-Rings ist sauber, und das Balken-Design zeigt den roten Bereich fest auf der Spur.

## 1.16.0 (08.11.2026)

- **CabPlay Ultra im Kombiinstrument (Beta)**: CabPlay übernimmt auf Wunsch auch das digitale Kombiinstrument hinter dem Lenkrad – mit acht Designs von Rundinstrumenten über Musik mit großem Cover bis zur Karte. Einschalten im CabPlay-Menü im Spiel unter „Kombiinstrument · Beta“, die Displaytaste (ab Werk I) schaltet durch die Designs.
- **Fahrassistenz**: Die Straße vor dir aus der Karte deines Spiels – mit Spuren, Kreuzungen, Höhen und Brücken – und der Verkehr ringsum als Pkw, Transporter, Lkw und Busse mit Bremslichtern. Die blaue Spur zeigt deinen Weg, der Abstandstempomat markiert den Vordermann, dazu Ampeln mit Restzeit, Tempolimits und Baustellen. In ATS mit gelben Linien und US-Schildern, auch für die Road-Trip-Autos.
- **Karte genauer**: Straßen so breit wie im Spiel (schmale Landstraßen schmaler), Kreuzungsflächen in ihrer echten Form, weiche Kurven und Steigungen, dazu Ortsstraßen, die auf der Spielkarte fehlen, aber befahrbar sind. Die Karte baut sich nach dem Update einmal neu.
- **Kein Standbild mehr**: Mit Spiegelkamera oder Bild im Bild konnte die App nach einer Weile einfrieren – das ist behoben.
- **Spiegelkamera**: Sie sucht die Trennlinie nur noch dort, wo sie laut Spieldateien liegt, und verwechselt keine Schilder mehr damit. Nachts steht das Bild nicht mehr auf dem Kopf.
- **Fahrtenbuch**: Einzelne Fahrten lassen sich löschen. Lädst du einen älteren Spielstand, fragt CabPlay, ob spätere Fahrten entfernt werden sollen.
- Dazu: Lange Songtitel laufen auch in der App als Lauftext durch, auf der Navi-Karte liegen die Spuren bei ungleicher Spurzahl wieder auf der richtigen Seite, und der Kartenbau für ATS schlägt nicht mehr bei der Prüfung fehl.

## 1.15.1 (04.11.2026)

- **Kartenbau sichtbar**: Läuft nach dem Spielende noch der Kartenbau, zeigt CabPlay das im Infobereich von Windows an – mit Meldung, Fortschritt im Tooltip und „Jetzt beenden“.
- **Weniger Abstürze**: Kaputte Anfragen an die Handy-Fernbedienung oder die Spotify-Anmeldung und eine volle Platte beim Update bringen die App nicht mehr zum Absturz.
- **Fahrtenbuch**: Die laufende Fahrt bleibt in der Liste aktuell, freie Fahrten mit Truckwechsel gehen nicht mehr verloren.
- **Einstellungen**: Laden und Zurücksetzen wirken jetzt vollständig, zum Beispiel auf die Sprache im Ingame-Menü. Beim Ändern werden keine Hintergrundbilder mehr mitgeschickt, und eigene Bilder dürfen Leerzeichen im Namen haben.
- **Spotify und Radio**: Die Spotify-Anmeldung geht bei mehreren gleichzeitigen Abrufen nicht mehr verloren. Radiosender ohne Titelanzeige halten keine zweite Verbindung mehr offen.
- **Update-Hinweise**: „Neu in …“ erscheint vollständig und auf Englisch. Alte Update-Pakete werden entfernt.
- Dazu: Der Editor zeigt nach einem Kartenbau oder Spielwechsel wieder Route und Verbindung, Radiosender und Spur-Lerndaten überstehen einen Absturz beim Speichern, und die App heißt in Windows-Meldungen und im Task-Manager CabPlay.

## 1.15.0 (03.11.2026)

- **Spiegelkamera beim Blinken**: In Trucks mit Kameraspiegeln zeigt das Display beim Blinken den Weitwinkelspiegel dieser Seite – wie eine Totwinkel-Kamera, unverzerrt im 16:9-Format. Läuft gerade ein Video als Bild im Bild, erscheint die Kamera auf Wunsch an seiner Stelle. Einstellbar unter Einstellungen › Video: Weitwinkel oder Hauptspiegel, 20, 30 oder 60 Bilder pro Sekunde, Blinkerpfeil im Bild. Geht im Volvo FH, DAF 2021/XD/XF Electric, Iveco S-Way und Renault T, in ATS im Volvo VNL, Kenworth T680 und Freightliner Cascadia; im MAN TGX noch ungetestet.
- **Video als Bild im Bild**: Wechselst du in eine andere App, läuft das Video klein in einer Ecke weiter. Ziehen schiebt es in eine andere Ecke, drei Größen, die Knöpfe erscheinen, wenn du darüber fährst. Im Dashboard zeigt das Musik-Widget dann das Video mit seinen Knöpfen.
- **Bessere Video-App**: Zeitleiste zum Antippen und Ziehen, Spulen mit Halten (immer schneller), Geschwindigkeit 0,75× bis 2×, Videos machen dort weiter, wo du aufgehört hast, und halten bei Anrufen an.
- **TikTok** – auch Kurzlinks aus der TikTok-App. Auf Wunsch auch **andere Webseiten** mit eingebautem Player (Einstellungen › Video, ab Werk aus): Antippen im Video wirkt wie ein Klick in der Seite, Pop-ups sind gesperrt. Neu dort auch „Verlauf löschen“ und „Cookies löschen“.
- **Fahrtenbuch mit Karte** (Einstellungen › Apps › Fahrtenbuch, ab Werk aus): jede Fahrt mit Strecke – von, nach, Ladung, Kilometer, Lohn, Maut und Strafen, Gewinn und Mini-Karte –, Kilometer je Land und alle gefahrenen Strecken als lila Ebene auf der Karte. Gespeichert nur auf deinem PC.
- **Kartenerneuerung nach Spiel-Updates wird fertig**: Sie dauerte länger als eine kurze Fahrt und begann bei jedem Start von vorn. Jetzt baut die App die Karte nach dem Spielende fertig (höchstens 10 Minuten).
- Die Handy-Fernbedienung spricht die Sprache der App, Video-Player auch. Dazu viele Fehlerbehebungen und vollständigere Übersetzungen (Englisch, Polnisch, Türkisch).

## 1.14.10 (31.10.2026)

- **Viel mehr Flüsse und Seen auf der Karte**: Viele Gewässer fehlten bisher ganz oder waren unterbrochen – zum Beispiel der Rhein an der Brücke bei Duisburg. Das Spiel zeichnet sie mit älteren Wassermaterialien, die die Karte nicht als Wasser erkannt hat. Jetzt liest die App alle Wassermaterialien direkt aus den Spieldaten. In ETS2 kommt dadurch gut doppelt so viel Wasser aus dem Spiel auf die Karte (u. a. Rhein bei Köln, Garonne, Loire, Douro, Albufera bei Valencia), in ATS etwa dreimal so viel (u. a. Columbia River, Missouri bei Great Falls, Spokane River, Rio Grande).
- **Saubere Ufer und Orte**: Straßen und Häuser auf Höhe des Wasserspiegels liegen nicht mehr im Wasser (Kaimauern, Piers, Uferstraßen), und Orte über einer Wasserebene des Spiels – etwa Málaga, Villa San Giovanni oder Newport (ATS) – stehen auf festem Boden.
- **Kartenerneuerung auch mit weniger DLCs**: Wer nicht alle Karten-DLCs besitzt, bekam bisher keine eigene, aktuelle Karte – die Prüfung verglich mit der mitgelieferten Karte aller DLCs und hielt die kleinere Karte für fehlerhaft. Jetzt erkennt die Prüfung fehlende DLCs.
- Die Karte wird dafür nach dem Update einmal im Hintergrund neu erzeugt (ein paar Minuten, die bisherige Karte bleibt bis dahin).

## 1.14.9 (31.10.2026)

- **Falsche Richtung nach dem Laden**: Fuhr man nach dem Spielstart auf der Autobahn in die falsche Richtung, zeigte das Navi „Der Route folgen“ und die Entfernung wurde immer größer, statt der neuen Route zu folgen. Die App hatte den Lkw auf den Rückweg der Route auf der Gegenfahrbahn gesetzt. Jetzt zählen in Fahrt nur noch Routenstücke in Fahrtrichtung – das Navi zeigt die neue Route des Spiels mit der nächsten Wendemöglichkeit.

## 1.14.8 (30.10.2026)

- **Rückfahrkamera unter ETS2/ATS 1.62**: Wenn CabPlay die Navi-Textur nachladen musste (siehe 1.14.7), sprang das Display der Road-Trip-Autos im Rückwärtsgang nicht mehr auf die Parkkamera. Behoben – die Kamera erscheint wieder wie gewohnt.

## 1.14.7 (30.10.2026)

- **ETS2 1.62 (Beta)**: Das Navi im Cockpit zeigte manchmal nur den roten „GPS“-Platzhalter statt CabPlay. ETS2 1.62 lädt die Navi-Textur teils schon beim Spielstart, bevor das Plugin läuft. CabPlay erkennt das jetzt und lässt das Spiel die Textur kurz nach dem Einsteigen neu laden – nach etwa 2 Sekunden ist CabPlay im Navi. Danke an KamsatoAyaka für die ausführliche Meldung (#2).

## 1.14.6 (29.10.2026)

- **Rückfahrkamera der Road-Trip-Autos**: Im Ford F-150 2023 und im Ford Bronco 2024 (ATS) zeigt der Navi-Bildschirm im Rückwärtsgang wieder die Parkkamera des Spiels – mit Hilfslinien und 360°-Ansicht. Beim Vorwärtsfahren ist CabPlay sofort wieder da. In Lkw bleibt CabPlay auch im Rückwärtsgang. Abschaltbar im Ingame-Menü (Strg+F8) unter „Rückfahrkamera des Spiels“.

## 1.14.5 (27.10.2026)

- **Karten ohne laufendes Spiel erneuern**: Startest du die App ohne Spiel (z. B. nach einem Update), erneuert sie veraltete Karten aller installierten Spiele im Hintergrund – die ATS-Karte ist dann schon fertig, bevor du ATS startest. Startest du währenddessen ein Spiel, wird der Bau für das andere Spiel abgebrochen (damit nichts ruckelt) und später nachgeholt. Die bisherige Karte bleibt dabei immer unberührt.
- **Einstellungen › Kartendaten** zeigen beide Spiele mit Stand und Datum, mit je einem Knopf „Karte jetzt neu erzeugen“.
- **Lange Aufträge**: Die Route im Navi reicht jetzt bis etwa 3.000 km (bisher endete sie nach rund 650 km). Lange Routen werden etwa zehnmal schneller berechnet – die Oberfläche hängt nicht mehr und die Karte bleibt flüssig.
- **Stabiler**: drei mögliche Spielabstürze im Plugin behoben (Bildübertragung, leere Fahrzeugdaten); im Touch-Modus können Tastatur und Lenkrad nicht mehr versehentlich blockiert werden. Einstellungen, Tastenkürzel und Spotify-Anmeldung gehen bei einem Absturz während des Speicherns nicht mehr verloren; eine beschädigte Konfigurations- oder Orte-Datei verhindert nicht mehr den Start bzw. die Karte.

## 1.14.4 (26.10.2026)

- **Abbiegungen genauer**: kein „Wenden“ oder „Scharf abbiegen“ mehr mitten in Rampen-Schleifen, keine Abbiegung mehr bei bloßen Straßenkurven neben einer Kreuzung, keine doppelten Ansagen für dieselbe Ausfahrt. Blinkt die KI des Spiels zur anderen Seite als ein kurzer Schlenker der Spur, gilt der Blinker.
- **Fähren**: eigene Ansage „Fähre nehmen“ mit Schiff-Symbol statt falscher Abbiegungen am Anleger.
- **Richtung vom Wegweiser**: Schilder der Gegenrichtung zählen nicht mehr (es hieß z. B. „Richtung München“ statt „Richtung Nürnberg“). In ATS sind Schilderwörter wie MAXIMUM, EXIT, SOUTH und Schilder auf Firmengeländen kein Ziel mehr, ebenso Bundesstaaten und Höhenangaben.
- **Spurempfehlung**: Eine Abbiegespur, die erst kurz vor der Ausfahrt dazukommt, erscheint erst dort – nicht schon 1,5 km vorher über Tankstellen und andere Ausfahrten hinweg. An Kreuzungen mit Straßenbahngleisen oder gesperrten Spuren stimmen Spurzahl und markierte Spur jetzt (ETS2 und ATS).
- **Karte**: Häuser über Tunneln und Gebäude, deren Hof oder Parkplatz eine Straße abdeckte, stehen nicht mehr auf der Straße. In ATS sind Interstate-Rampen als Autobahn gezeichnet.
- **Kartenprüfung**: Jeder Neubau der Karte wird jetzt zusätzlich auf Spurdaten, Kreuzungen, Gebäude und Wegweiser geprüft und mit der bisherigen Karte verglichen – fällt etwas durch, bleibt die alte Karte.
- **Dashboard**: Ob der Stapel bei Strafen, Maut und Aufträgen zum Mitteilungen-Widget springt, lässt sich abschalten (Einstellungen › Dashboard).

## 1.14.3 (25.10.2026)

- **Keine neue Desktop-Verknüpfung bei jedem Update**: Updates legen die Verknüpfung nicht mehr neu an – eine gelöschte bleibt weg. Ob es eine gibt, entscheidest du unter Einstellungen › Softwareupdate › „Verknüpfung auf dem Desktop“. (Das Update auf 1.14.3 läuft noch über den alten Weg und legt sie ein letztes Mal an.)

## 1.14.2 (25.10.2026)

- **Road Trip: Kurieraufträge werden angezeigt**: ATS meldet Aufträge mit dem Auto anders als Lkw-Aufträge – CabPlay zeigte deshalb „Kein Auftrag“. Jetzt erscheinen Ladung, Start, Ziel, Lohn und Lieferfrist in der Auftrags-App, im Navi und beim Disponenten; die Ablieferung zählt wie bei Lkw-Aufträgen
- **Direkt-Touch je Fahrzeug**: Die Kalibrierung „Direkt am Display“ wird für jeden Lkw und jedes Auto einzeln gespeichert – gemeinsam für ETS2 und ATS (`%APPDATA%\CabPlay\touch-vehicles.ini`). Beim Einsteigen gilt automatisch die passende; ein Fahrzeug ohne eigene Kalibrierung öffnet den Touch im Fenster. Deine bisherige Kalibrierung gehört ab jetzt zu dem Fahrzeug, in dem du beim ersten Start mit 1.14.2 sitzt
- **Meilen**: Die Tempo-Warnung („Ab +5“) gilt bei mph jetzt in mph und heißt auch so (vorher wurde in km/h gerechnet); die Sprachauskunft „Hier gilt Tempo …“ nennt das Limit in mph statt in km/h
- Zeitangaben wie „1 Std. 60 Min.“ gibt es nicht mehr – richtig gerundet heißt es „2 Std. 0 Min.“

## 1.14.1 (25.10.2026)

- **Ingame-Menü wieder mit Strg+F8**: Das CabPlay-Menü im Spiel öffnet mit Strg+F8 (vorher F8 allein). Die bisherige Belegung F8 stellt das Plugin selbst um; eine andere Taste lässt sich weiter im Menü unter „Tastenkürzel“ wählen
- **Kleine Kreisverkehre auf der Karte**: Schmale Kreisverkehre (z. B. in Rijeka) wurden wie normale Kreuzungen gezeichnet – jetzt haben sie ihre grüne Insel, in ETS2 an fast 1.000 Stellen. Bei zweispurigen Kreisverkehren reicht die Insel nicht mehr über die innere Spur. Eine selbst erneuerte Karte wird dafür einmal neu gebaut
- Tastenkürzel heißen auf Englisch, Polnisch und Türkisch jetzt „Ctrl“ statt „Strg“ (App und Ingame-Menü)

## 1.14.0 (25.10.2026)

- CabPlay läuft jetzt auch in **American Truck Simulator**. Die App erkennt von selbst, welches Spiel läuft – es gibt nichts auszuwählen. Das Plugin kommt automatisch in jedes Spiel, das über Steam installiert ist
- Eigene **Karte der USA**: Beim ersten Start mit ATS baut CabPlay sie aus deinen Spieldateien (dauert etwa fünf Minuten, läuft im Hintergrund)
- **US-Schilder**: Tempolimit als weißes „SPEED LIMIT“-Schild, Straßennummern als Interstate-, US-Highway- und State-Route-Schilder auf der Karte
- **Bundesstaaten** statt Länder: „Willkommen in Nevada“ mit den Lkw-Tempolimits des Staates, Hinweis vor der Staatsgrenze
- **Einheiten und Uhr wie im Spiel** (neue Einstellung „Wie im Spiel“, jetzt Standard): Meilen oder Kilometer, 12 oder 24 Stunden – so, wie du es in den Spieloptionen eingestellt hast. Geld in Dollar
- In ATS statt Blitzern (gibt es dort nicht) Warnungen vor **Waagen** und Mautstellen
- **Radio**: neue Liste **USA** mit 26 Sendern (viel Country, dazu Rock, Pop, Hip-Hop, NPR) und die Sender aus dem Online-Radio von ATS
- **Breite Displays unverzerrt**: Im Freightliner Cascadia, Western Star 57X, MAN TGX 2020 (ETS2) und weiteren Lkw mit breiterem oder schmalerem Navi-Bildschirm war das Bild verzogen – CabPlay zeichnet jetzt im richtigen Format
- **Road Trip**: Kurieraufträge mit dem Auto werden richtig angezeigt (Ladung in kg, kein Anhänger, an Staatsgrenzen keine Lkw-Tempolimits); Bronco und F-150 haben ein eigenes Display-Format, das CabPlay berücksichtigt; Ford-Logo als Fahrzeug-Icon
- **Kartenfehler und Spurdaten je Spiel getrennt**: Meldungen aus ATS verbessern die ATS-Karte, Meldungen aus ETS2 die ETS2-Karte – nichts wird vermischt
- Deinstallieren entfernt das Plugin aus beiden Spielen
- **Einheiten bei Steam-Cloud-Profilen**: Die Einstellungen werden jetzt aus dem Cloud-Profil bei Steam bzw. dem laufenden Spiel gelesen (vorher kam bei Cloud-Profilen eine veraltete Kopie zum Zug – auch beim automatischen Licht in ETS2)
- **Touch direkt am Display**: Klicks landen bei breiten Displays jetzt an der richtigen Stelle (vorher z. B. Home statt Einstellungen)
- **Radio**: Bei US-Sendern (KISS FM, Z100 …) erscheinen keine Zeichen wie text="…" song_spot=… mehr im Titel; Titel mit Apostroph („Don't Stop“) werden nicht mehr abgeschnitten; auf breiten Displays bleibt die Bedienung sichtbar
- **Ampeln auf der Karte**: ein Symbol je Kreuzung in deren Mitte (in ATS lagen sie neben bzw. hinter der Kreuzung)
- Die Fahne an der Abgabestelle (seit 1.13.4) ist wieder entfernt – am Ziel steht wie früher die rote Nadel, Firmennamen wie gewohnt
- **Keine falschen Kreisverkehre mehr**: Große Kreuzungen, Tankstellen und Mautstellen bekamen auf der Karte eine grüne Insel wie ein Kreisverkehr – in ATS an vielen Kreuzungen, in ETS2 an rund 100 Stellen. Erkannt werden jetzt nur noch echte Kreisverkehre. Eine schon erstellte ATS-Karte baut CabPlay dafür einmal neu
- **Kein falsches Wasser in ATS**: Fels- und Kiesboden galt als Wasser (große Seen z. B. bei Las Cruces, North Platte und Emporia), und europäische Küstenlinien lagen als „Meer“ mitten in Texas und Kansas. Beides ist behoben, dazu stimmen Geländeformen und Bodenarten jetzt für ATS
- **Karte aufgeräumt**: kleine Orte ohne Schild-Formatierung im Namen und ohne Kreuzungen oder Staatsgrenzen als Ort („Jct I-25“, „State Line“); Nationalstraßen (z. B. französische N-, kroatische D-Straßen) nicht mehr als Autobahn; Mautstellen zählen zum richtigen Land; Grenzhinweise auf der Route werden zuverlässiger erkannt

## 1.13.6 (25.10.2026)

- Softwareupdate repariert: „Jetzt aktualisieren“ schloss CabPlay, ohne etwas zu installieren. Windows beendete das Update-Programm sofort wieder, bevor es anfing – das Update aus der App lief deshalb bisher nie. Jetzt startet es über einen anderen Weg, zeigt das Fenster „CabPlay wird aktualisiert …“ und installiert die neue Version
- Deinstallieren aus der App (Einstellungen › Allgemein) hatte denselben Fehler und funktioniert jetzt auch; bei einer Installation „für alle Benutzer“ fragt Windows dabei nach Administratorrechten

## 1.13.5 (25.10.2026)

- CabPlay aus Versehen geschlossen? Im Ingame-Menü (F8) steht bei „CabPlay-App“ dann ein Knopf „Starten“: Er startet CabPlay im Hintergrund wie beim Spielstart, ohne Fenster – nach ein, zwei Sekunden ist das Display wieder da
- Plugin 1.9.2

## 1.13.4 (25.10.2026)

- Karte: Die Abgabestelle deines Auftrags steht jetzt als rote Fahne mit dem Firmennamen auf der CabPlay-Karte – wie die Fahne auf der Karte im Spiel. Mit Navi-Route sitzt sie am Routenende, nach dem Ankommen bleibt sie stehen. Ohne Auftrag zeigt die Nadel wie bisher das Ziel der Route

## 1.13.3 (24.10.2026)

- Softwareupdate sichtbar: Beim Aktualisieren zeigt ein kleines Fenster „CabPlay wird aktualisiert …“ mit Laufbalken, was gerade passiert (App wird beendet, neue Version wird installiert, Plugin wird aktualisiert). Am Ende steht „CabPlay ist aktualisiert“ – oder, falls etwas nicht geklappt hat, ein Hinweis. Vorher schloss sich die App und man sah eine halbe Minute lang nichts

## 1.13.2 (24.10.2026)

- Softwareupdate: Wer CabPlay „für alle Benutzer“ installiert hat, bekam beim Aktualisieren aus der App heraus kein Update – die App schloss sich nur. Jetzt fragt Windows einmal nach Administratorrechten, und das Update läuft durch. Klappt etwas nicht, startet die App trotzdem wieder, und ein Protokoll (`update\einspielen.log`) zeigt, woran es lag
- „Was ist neu“ zeigt **Hervorhebungen** und `Dateinamen` jetzt richtig statt mit Sternchen und Strichen

## 1.13.1 (24.10.2026)

- Der Ordner mit den Platzhalter-Texturen fürs Navi-Display heißt jetzt `Dokumente\Euro Truck Simulator 2\CabPlay-Display` (vorher `ETS2CarPlay`). Das Plugin legt ihn beim Spielstart selbst an, stellt deine Einstellungen darauf um und räumt den alten Ordner weg
- Plugin 1.9.1: Die nicht mehr gebrauchten Dashboard-Platzhalter fallen weg
- Deinstallieren entfernt beide Ordnernamen

## 1.13.0 (24.10.2026)

- Neuer Name: Aus „ETS2 CarPlay“ wird **CabPlay** – App, Desktop-Symbol, Installer, Plugin und Menü im Spiel. Die Oberfläche im Truck bleibt, wie sie ist
- Deine Einstellungen, Kartendaten, KI-Modelle, Logos und Spotify-Anmeldung ziehen beim ersten Start automatisch mit um (von `%APPDATA%\ETS2 CarPlay` nach `%APPDATA%\CabPlay`)
- Das Plugin heißt jetzt `cabplay.dll` (Version 1.9.0). Die App ersetzt das alte `ets2_carplay.dll` selbst, sobald das Spiel beendet ist, und übernimmt Tastenkürzel, Bildschirm- und Touch-Einstellungen
- Der Installer heißt jetzt `CabPlay-Setup-<Version>.exe`, die ZIP `CabPlay-<Version>.zip`. Die Programmdatei heißt `CabPlay.exe`
- Gesicherte Einstellungen (Einstellungen › Allgemein › Einstellungen sichern) aus älteren Versionen lassen sich weiter laden

## 1.12.3 (24.10.2026)

- Sprachassistent: Die App lädt die lokale KI erst, wenn das Spiel fertig geladen ist und läuft – nicht mehr mitten im Ladebildschirm, wo Spiel und Sprachmodell gleichzeitig auf die Grafikkarte luden
- Beim Beenden stürzte die App ab, wenn die KI-Stimme gerade geladen war (für dich unsichtbar, hinterließ aber jedes Mal einen großen Absturzbericht) – die Stimme wird jetzt vorher sauber freigegeben
- Neues Protokoll `app.log` im Datenordner (`%APPDATA%\ETS2 CarPlay`): Start, Verbindung zum Spiel, Fehler und Abstürze von Teilprozessen. Bei Problemen hilft es beim Melden. Absturzberichte bleiben auf dem PC und werden nirgends hochgeladen

## 1.12.2 (21.10.2026)

- Licht: Die App erkennt bei Lichtautomatik wieder richtig, ob es dunkel ist. Die Armaturenbeleuchtung wird im Spiel nachts nur gedimmt (tagsüber 1,0, nachts etwa 0,8) und galt deshalb immer als „Licht an“ – „Nach Scheinwerfer“, die Licht-Kontrollleuchte und „Nachts dunkler“ waren dadurch auch tagsüber im Nachtmodus
- „Nachts dunkler“ dimmt jetzt in jedem Farbschema (mit „Hell“ tat der Schalter nichts), bei „Hell“ etwas stärker, und ist auch im Fenster am PC zu sehen
- Formel 1: Ist der bisherige Datendienst (Jolpica) nicht erreichbar, kommen Kalender, Ergebnisse und WM-Stand automatisch von OpenF1 – statt „Keine Verbindung zum Sportdienst“
- Navi-Einstellungen und README: Hinweis, dass Entfernungen bei Abbiegungen, Spuren und Ampeln die echte Strecke sind – das Navi des Spiels rechnet in gestauchten Spielkilometern (auf dem Land etwa 1:19)
- Weniger Last bei Monitoren mit hoher Bildwiederholrate: Das Fenster am PC fragt nur noch so oft nach einem Bild, wie die Karte zeichnet (vorher bei 540 Hz über 500-mal pro Sekunde)
- Plugin 1.8.1: Reste der entfernten Dashboard- und eigenen Bildschirme ausgebaut (keine Warnung „Custom-Render-Patch nicht gefunden“ mehr im Spiel-Log)

## 1.12.1 (21.10.2026)

- Symbol-Set „Apple“: neues Musik-Icon im Stil von iOS 27.2 – schwarze Note auf Weiß, im Symbolstil „Dunkel“ weiße Note auf Schwarz. Die Note ist nach Apples Vorbild gezeichnet (geneigte ovale Notenköpfe, schlanke Hälse, kräftiger Balken)

## 1.12.0 (21.10.2026)

- Neues Plugin-Menü im Spiel im CarPlay-Stil: Status, GPS-Display (Auflösung und Bilder pro Sekunde zum Antippen), Touch, Tastenkürzel und Start auf einen Blick. Änderungen gelten und speichern sofort
- Das Menü öffnet jetzt mit F8 (die einzige F-Taste, die das Spiel nicht belegt). Strg+F8 geht weiterhin
- Plugin aufgeräumt: Dashboard- und eigene Bildschirme, Fenster als Quelle und die Fingerprint-Suche aus dem Vorgänger-Plugin sind entfernt – CarPlay läuft wie bisher auf dem GPS-Display
- Neues App-Symbol im Stil des Startbilds, das Startbild selbst mit größerem Zeichen
- Sport: Der Live-Ticker meldet Anpfiff und Tore schneller – während des Spiels wird alle 15 Sekunden nachgeschaut (vorher bis zu 5 Minuten)
- Neue Einstellung „Logos“ (Allgemein): Vereinswappen und Lkw-Marken auf dem PC speichern (nach 30 Tagen ohne Anzeige gelöscht, höchstens 40 MB) oder nur laden. Der Zwischenspeicher der App wächst nicht mehr auf Hunderte MB
- ZIP-Version: „Deinstallieren.exe“ statt der .cmd-Datei, mit Rückfragen in normalen Fenstern
- Übersetzungen: „Geradeaus“ im Navi-Banner, „Autobahn“ am Tempolimit-Schild, „Tor“ im Sport-Widget, „Pannenhilfe“ und „An der Route“ in den Karteneinstellungen sind jetzt auch auf Englisch, Polnisch und Türkisch übersetzt; „Euro Truck Simulator“ wird nicht mehr zu „euros Truck Simulator“

## 1.11.1 (20.10.2026)

- Grenzübertritt: „Willkommen in …“ kommt jetzt erst an der echten Grenze – nicht mehr zu früh, mit dem falschen Land oder zwischendurch zufällig. Die App nimmt das Land der Straße, auf der du fährst, statt das der nächsten Stadt (die liegt in Grenznähe oft im Nachbarland)
- Tanken & Rasten: Der Dieselpreis zeigt dadurch auch in Grenznähe das richtige Land

## 1.11.0 (20.10.2026)

- Neue Sprachen: Polnisch und Türkisch (Einstellungen › Allgemein › Sprache) – Oberfläche, Disponent, Navi-Ansagen und AI-Sprachassistent. Olivia und die anderen AI-Stimmen sprechen auch Polnisch und Türkisch
- Installer auf Deutsch, Englisch, Polnisch und Türkisch; die App startet in der Sprache, die im Setup gewählt wurde
- Bei einer anderen Sprache als Deutsch ist das Plugin-Menü im Spiel englisch
- Englisch: Abbiege-Ansagen und Auftragsmeldungen werden jetzt vollständig auf Englisch vorgelesen, Ländernamen auf Englisch, fehlende Texte ergänzt
- Home bearbeiten: Icons lassen sich über den Rand auf eine andere Seite ziehen und auf freie Stellen ablegen
- Sport-Einstellungen: Lieblingsteams mit Name und Wappen, verfolgte Spiele lassen sich dort entfernen
- Radio: neue Sender KIIS FM, Power 105.1, Q104.3, YOU FM, Antenne Bayern Top 40 und Radio Bollerwagen; I LOVE-Sender mit lesbaren Namen
- Weniger Arbeitsspeicher: Sprachmodell auf der Grafikkarte braucht etwa 0,8 statt 2,9 GB, die AI-Stimme wird nach 10 Minuten ohne Sprechen entladen
- Das Spiel schließt sich über Steam wieder ohne Verzögerung
- App-Icons: das Dashboard steht nicht mehr in der Liste

## 1.10.2 (20.10.2026)

- Karte: Firmengelände, Häfen, Autohäuser und Tankstellen zeigen ihre Hallen und Gebäude (vorher oft leere Flächen), mit passender Höhe für die 3D-Ansicht
- Karte: Bahnlinien als Option (Einstellungen › Karten › Karteninhalt)
- Karte: „Straßen nach Art einfärben“ als Schalter, Standard aus – im Google-Stil sind dann alle Straßen einheitlich. Wer die weißen Stadtstraßen mag, schaltet ihn ein
- Karte: Straßenbreite mit dem echten Mittelstreifen (vorher teils zu breit oder zu schmal), Hafenanlagen und Schiffe an der richtigen Stelle (bessere Wasserlinie in Häfen)
- Spurempfehlung: noch genauer auf Straßen ohne gemessene Kreuzung
- Einstellungen übersichtlicher: Karten aufgeteilt in „Karteninhalt“ und „Navigation & Hinweise“, eigene Seite „Fahrdaten & Kartenfehler“
- Die GitHub-Knöpfe sagen jetzt dazu, dass ein GitHub-Konto nötig ist

## 1.10.1 (19.10.2026)

- Spurempfehlung: Der Punkt unter der aktuellen Spur stimmt jetzt. Die App hat die Breite des Mittelstreifens bisher aus dem Straßentyp geschätzt und lag damit oft einen halben Fahrstreifen daneben, so stand der Punkt links, obwohl du rechts gefahren bist. Jetzt wird der Mittelstreifen beim Kartenbau an den Kreuzungen gemessen. Auch die Routenlinie liegt dadurch genauer auf der Spur
- Radio: Die Lautstärke folgt jetzt dem Gehör. Kleine Werte sind wirklich leise (1 % ist praktisch stumm), der Regler lässt sich über den ganzen Weg fein einstellen. Wer bisher eher leise gehört hat, muss etwas höher drehen
- Beenden: Nach dem Spielende schließt sich die App sofort. Steam zeigt ETS2 dadurch nicht mehr fast eine Minute lang als „wird ausgeführt“ an
- Sprachbefehl „Nächste Tankstelle“: nennt die Entfernung jetzt in Spiel-Kilometern, wie die Tank-App

## 1.10.0 (19.10.2026)

- Nacht: Die App lernt Sonnenauf- und -untergang vom Spiel. Mit Lichtautomatik merkt sie sich, wann das Licht morgens aus- und abends angeht, und nutzt diese Zeiten statt fester Uhrzeiten. Passt sich damit auch an Mods mit anderen Sonnenzeiten an
- Musik: Der Lautstärkeregler für Spotify (Windows-Mixer) ist wieder entfernt. Falls du ihn benutzt hast: im Windows-Lautstärkemixer Spotify wieder auf 100 % stellen

## 1.9.9 (19.10.2026)

- Karte: Gebäude haben ihre echte Grundfläche aus den Modellen des Spiels (Anbauten, Ecken, runde Silos) statt eines Rechtecks und stehen an der richtigen Stelle. Vorher lagen manche bis zu 40 m daneben, etwa quer über einer Straße. Auch die 3D-Gebäude nutzen die echten Umrisse
- Karte: Gebäude sind im dunklen Google-Stil klar zu erkennen, Firmengelände wirken nicht mehr wie ein grauer Schleier, 3D-Gebäude bleiben ruhig (Silos und Türme keine Riesenklötze)
- Tanken & Rasten: Entfernungen in Spiel-Kilometern wie im Navi und bei der Reichweite (ETS2 staucht die Welt, der Maßstab wird live gemessen). Auch Uhrzeiten an Tankstellen und Rastplätzen stimmen besser
- Navi: Wegweiser zeigen keine Spielkennungen mehr („traffic_rule…“)
- Licht: Mit Lichtautomatik im Spiel erkennt die App, ob die Scheinwerfer wirklich brennen (über die Armaturenbeleuchtung). Wichtig für „Nach Scheinwerfer“, „Nachts dunkler“ und die Kontrollleuchte. Nacht nach Uhrzeit jetzt 20:30–5:00
- Musik: Spotify-Lautstärke direkt in der Musik-App (Lautsprecher-Symbol antippen). Geht über den Windows-Mixer, ohne Spotify-Konto
- Telefon und Nachrichten zeigen einen roten Zähler auf dem Symbol. Verpasste Anrufe zählen nur neue, bis du die Anrufliste öffnest
- Bildkorrektur „Ausgewogen“ dimmt Weiß stärker, damit das Display im Cockpit nicht überstrahlt
- Das Plugin wird nach Spielende jetzt sicher aktualisiert (vorher blieb manchmal das alte liegen)

## 1.9.8 (19.10.2026)

- Direkt-Touch: Die Maus gehört wieder dem Spiel, solange es pausiert (Esc-Menü, Vollbildkarte, Frachtmarkt) oder eine Außenkamera aktiv ist. Danach ist Touch von selbst wieder da. Abschaltbar in der Leiste des Direkt-Touch-Modus („Maus frei“)
- Optional: Spotify und Radio halten an, solange das Spiel pausiert, und laufen danach weiter (Einstellungen › Musik › „Bei Spielpause anhalten“)
- Optional: Das Display im Truck wird nachts gedimmt wie in einem echten Auto (Einstellungen › Anzeige & Helligkeit › „Nachts dunkler“)

## 1.9.7 (19.10.2026)

- Karte im Google-Stil: Straßenfarben je Art wie Google Maps in CarPlay. Stadtstraßen weiß mit grauem Rand, Landstraßen, mehrspurige Straßen und Autobahnen graublau
- Karte: Autobahnkreuze sehen herausgezoomt ruhiger aus. Eng nebeneinander liegende Fahrbahnen verschmelzen zu einem Band statt dünner Streifen
- Karte: Firmengelände, Tankstellen, Rastplätze und Kreuzungsinseln zeigen ihre Teilflächen wie die Spielkarte (Hof, Parkflächen, Grün)
- Optional: 3D-Gebäude in der geneigten Ansicht (Einstellungen › Karten)
- Optional: Aussichtspunkte des Spiels und kleine Orte auf der Karte (Einstellungen › Karten)
- Navi: Kleine Orte helfen beim Abgleich mit den Wegweisern, die Richtung stimmt öfter mit dem Schild überein
- Navi: Abbiegepfeile auf der Fahrbahn nur noch dort, wo jeder Pfeil sicher auf einer eigenen Spur liegt
- Navi: Blinkst du schon zur richtigen Spur, kommt kein „Bitte einordnen“ mehr
- Fahrzeug-App: Kontrollleuchten wie im Cockpit (Blinker, Warnblinker, Licht, Fernlicht, Rundumleuchte, Wischer, Retarder) und Warnlampen mit Messwert (Bremsdruck, Öldruck, Motor heiß, Batterie, AdBlue). Bei echten Problemen während der Fahrt kommt eine Mitteilung
- Neues Widget „Live-Ticker“: das verfolgte Spiel oder ein Spiel deiner Lieblingsteams direkt auf dem Dashboard
- Sport: Anstoßzeit mit Datum („Heute 18:30“, „Di 21.10. 18:45“)
- Musik: Ein Tipp aufs Cover im Dashboard öffnet immer „Läuft gerade“
- Softwareupdate zeigt jetzt alle Neuerungen der installierten Version und frühere Versionen. Nach Updates wird bei jedem Start gesucht (höchstens alle drei Stunden)
- Schneller: Das Farbschema wird nicht mehr 20-mal pro Sekunde komplett neu berechnet. Dazu kleinere Aufräumarbeiten

## 1.9.6 (18.10.2026)

- Karte: Felder, Fels, Sand und Schnee aus dem Gelände des Spiels, mit runden, ruhigen Kanten. Im Google-Stil dezent wie bei Google Maps. Abschaltbar unter Einstellungen › Karten („Felder, Fels & Sand“)
- Karte: Wälder entstehen jetzt auch aus dicht stehenden Baumgruppen. Einzelne Bäume an Straßen und in Gärten bleiben weg
- Karte: Rastplätze und Parkreihen an der Autobahn werden gezeichnet
- Nah herangezoomt: Richtungspfeile auf den Spuren vor Kreuzungen, wie aufgemalt. Vor Kreuzungen und Ausfahrten sind die Spurlinien durchgezogen statt gestrichelt
- Navi: Kleeblatt- und Überflieger-Ausfahrten heißen jetzt „Ausfahrt rechts“ statt „Scharf rechts“. Die Spuranzeige ordnet Abzweige nach der Lage der Spuren (keine falschen Pfeile mehr bei Gabelungen)
- Navi: Ansage „Bitte rechts/links einordnen“, die Zielanzeige ist zweizeilig wie die Abbiegungen
- Optional: Kurvenwarnung bei zu hohem Tempo vor engen Kurven (Einstellungen › Karten)
- Straßenbahngleise zählen nicht mehr als Fahrspur
- Sport: 12 weitere Ligen: Frauen-Bundesliga, Europa League, Conference League, Championship, Serie A, Ligue 1, Eredivisie, Liga Portugal, Österreich, Schweiz, Süper Lig und die NFL. Premier League und LaLiga kommen jetzt aus aktuelleren Daten. Mit Live-Uhr, Torschützen und Tabellen
- Sport: Ein Spiel antippen = Live-Ticker nur für dieses Spiel, nochmal antippen schaltet ihn aus
- Sport: Ligen sortieren per Ziehen (in der App eine Liga kurz halten, in den Einstellungen am Griff ≡) und einzeln ausblenden
- „Navi verbessern“ sammelt auf Wunsch Fahrdaten (Route, Spurwahl, Abbiegungen) als Grundlage für bessere Spurempfehlungen

## 1.9.5 (18.10.2026)

- Abbiegungen kommen jetzt aus den Kreuzungsdaten des Spiels (Richtung der Fahrspuren und Blinker der KI). Stadtabbiegungen, dicht aufeinanderfolgende Kreuzungen und die letzte Abbiegung vor dem Ziel fehlen nicht mehr
- Wegweiser: Ausfahrten zeigen die Straßennummer als Schild und das Ziel von den echten Schildern, z. B. „Ausfahrt rechts · A1 Richtung Linz“. Die Ansage sagt es genauso
- Einfahrt aufs Firmengelände: „Links abbiegen · aufs Gelände: Firma“, das Ziel zeigt den Firmennamen
- Spurhinweise erscheinen nur noch, wenn die Spuren bis zu dir reichen. Auf Rastplatz, Rampe oder Beschleunigungsstreifen siehst du nicht mehr die Spuren der Autobahn dahinter
- Die Linie wechselt früher auf die Spur, die du brauchst. Die übrigen Spuren zeigen ihre echte Richtung (Hauptfahrbahn geradeaus statt schräg)
- Marker unter der Spur, auf der du gerade fährst: blau = richtig, orange = wechseln. Abschaltbar unter Einstellungen › Karten
- Neue App „Sport“: Bundesliga, 2. und 3. Liga, DFB-Pokal, Champions League, Premier League, LaLiga und Formel 1, mit Live-Spielständen, Tabellen und WM-Stand. Lieblingsteams bekommen einen Live-Ticker als Mitteilung
- Das Fahrzeug-Icon zeigt das Logo der Marke, die du fährst (in Farbe, Dunkel und Klar). Abschaltbar unter Einstellungen › App-Icons
- Optional: Spurempfehlung verbessern. Die App merkt sich Stellen, an denen die Empfehlung nicht passt, und du kannst sie auf GitHub teilen
- Behoben: Mitteilungen im Symbolstil „Klar“ hatten ein unsichtbares App-Icon

## 1.9.4 (18.10.2026)

- Routenlinie folgt in Kreisverkehren und an Auf- und Abfahrten der echten Fahrspur und liegt auf der Spur, die du brauchst
- Spurempfehlung schaut wie das Spiel über mehrere Kreuzungen voraus. Spuren werden jetzt auch angezeigt, wo es geradeaus weitergeht und sich die Spuren teilen, die anderen Spuren zeigen ihre eigene Richtung
- Ist die nächste Abbiegung weiter als 2 km weg, zeigt das Navi „Geradeaus“, die Abbiegung steht klein daneben
- Hinweis vor Grenzen: Lkw-Tempolimits, Maut, Dieselpreis und Zeitzone des nächsten Landes
- Hinweis vor Steigungen und Gefällen mit Höhenprofil und Rat je nach Gewicht
- Beides erscheint im Navi und im Dashboard und lässt sich unter Einstellungen › Karten abschalten, auch mit oder ohne Ansage
- Abbiegungen auf Wunsch selbst ansagen (Einstellungen › Karten), auf der Autobahn früher, in der Stadt später
- Route verlassen: „Route wird neu berechnet“, bis das Spiel die neue Route schickt
- Blitzer, Waagen und Mautstellen kommen als normale Mitteilung
- Einrichtung beim ersten Start: Spiel und Plugin, Bedienung, Stimme, Karte
- Aussprache: Kilometer, Kommazahlen und große Zahlen klingen natürlicher, dazu eine Liste für die englische Stimme. Olivia ist als empfohlene Stimme gekennzeichnet
- Mehr Abwechslung bei Anrufen, dazu ein paar neue geheime Nummern
- Schneller: Die Sprachausgabe rechnet in einem eigenen Thread, das Display ruckelt beim Sprechen nicht mehr. Kartendaten laden beim Start deutlich schneller
- Behoben: Einstellungen und Listen sprangen nach Änderungen nach oben, Hell/Dunkel brauchte zwei Klicks, Video-Lautstärke und Twitch, Zurück im Karten-Menü

## 1.9.3 (18.10.2026)

- Twitch-Streams starten jetzt von selbst. Pause und Lautstärke funktionieren auch bei Twitch
- Video-Lautstärke: Die Prozentanzeige war nach dem Tippen leer, und neue Videos starteten mit voller Lautstärke statt mit der eingestellten
- Handy-Steuerung: Das Bild kommt jetzt deutlich flüssiger an (vorher teils nur 2 Bilder pro Sekunde)
- Kreisverkehr: Die Anzeige bleibt nach der Einfahrt stehen und zählt bis zur Ausfahrt herunter
- Tempo im Navi wird orange, sobald du über deiner eingestellten Tempo-Warnung fährst. Im Google-Stil blieb es vorher immer weiß
- „Nach Scheinwerfer“ funktioniert jetzt auch mit dem automatischen Licht im Spiel
- Kartenstil und Symbole gehören zusammen: Apple Karten bringt die Apple-Symbole mit, Google die von Google Maps und Spotify
- Behoben: Hell/Dunkel brauchte zwei Klicks
- Behoben: Im Karten-Menü führte Zurück nach „Mehr …“ in die Einstellungen statt zur Karte
- Behoben: Einstellungen und Listen (Radio, Mitteilungen, Orte, Kalender, Video) sprangen nach jeder Änderung und während eines Downloads nach oben
- Die Karte zeichnet nach dem Umstellen einer Einstellung nicht mehr alles neu und braucht dabei weniger Speicher

## 1.9.2 (18.10.2026)

- Behoben: Nach dem Antippen eines Treffers in der Einstellungs-Suche war das ganze Bild verschoben. Das konnte auch passieren, wenn man in einer langen Liste weit unten etwas umgeschaltet hat
- Behoben: Version 1.9.1 startete nur mit leerem Bildschirm (1.9.1 wurde zurückgezogen)

## 1.9.0 (18.10.2026)

**Stimme**
- Olivia und die anderen AI-Stimmen sprechen sauberer (mehr Rechenschritte, trotzdem unter einer halben Sekunde je Navi-Satz)
- Aussprache-Liste: Zahlen, Uhrzeiten und Geldbeträge werden richtig gesprochen („ein Euro neunundsechzig“, „vierzehn Uhr dreißig“, „die zweite Ausfahrt“), Abkürzungen wie z. B., ca., GmbH oder ADR ausgeschrieben, Straßennummern als „A zehn“
- Orte heißen wie in einem deutschen Navi (München, Köln, Kopenhagen, Danzig …), ausländische Orte und die Firmen aus dem Spiel klingen verständlicher. Geprüft wurden alle Städte und Firmen des Spiels
- Stimmenauswahl aufgeräumt: die alte Stimme Kerstin ist raus (wer sie hatte, bekommt Olivia), die Windows-Stimmen heißen jetzt „Katja (Windows)“ usw.

**Einstellungen**
- Neue Suche oben in den Einstellungen: findet jede Option, auch in Unterseiten. Ein Treffer öffnet die Seite und markiert die Zeile
- Auf dem Truck-Bildschirm gibt es dafür eine Bildschirmtastatur, unten angedockt wie bei CarPlay, mit Umlauten, Ziffern und Zeichen

## 1.8.0 (17.10.2026)

**Navi**
- Kreisverkehre werden mit der Ausfahrt angesagt („Im Kreisverkehr 2. Ausfahrt“)
- Weniger falsche Abbiegehinweise: Kurven und Auffahrtschleifen gelten nicht mehr als Abbiegen. Die App nutzt dafür die Blinker-Angaben der Kreuzungen aus den Spieldaten
- Autobahnausfahrten heißen jetzt „Ausfahrt rechts/links“, Gabelungen weiter „Rechts/Links halten“
- Die Routenlinie liegt auf der eigenen Fahrbahn und ist glatter, ohne Sprünge zur Straßenmitte
- Ein abgekuppelter Anhänger wird auf der Karte angezeigt

**Karte**
- Wasser stimmt an vielen Stellen besser, unter anderem in Amsterdam. Die Bodendaten des Spiels wurden bisher falsch gelesen
- Neu: „Beim Fahren dazulernen“. Fährst du irgendwo, wo die Karte Wasser zeigt (Hafen, Firmengelände), wird es beim nächsten Erneuern der Karte zu Land. Die Daten bleiben auf deinem PC
- Kartenmenü: „Zurück“ springt nicht mehr zum Dashboard, klarere Auswahl bei „Fehler auf der Karte melden“, Ankunftszeit im selben Glas wie die Seitenleiste

**Stimme**
- Zehn neue Stimmen für Ansagen, Disponent und Assistent, zum Beispiel Olivia. Sie laufen direkt in der App auf dem Prozessor, auch auf mittleren PCs ohne starke Grafikkarte. Laden unter Einstellungen › Sprachassistent › Stimme (etwa 400 MB)

**Sonstiges**
- Video: Twitch-Links funktionieren, eigene Knöpfe für Pause, Spulen und Lautstärke
- Touch-Modus: Der Mauszeiger verschwindet nach 3 Sekunden ohne Bewegung (Plugin 1.6.0, wird von der App selbst eingespielt)

## 1.7.1 (17.10.2026)

- Google-Kartenstil: Der Positionspfeil ist größer, und die weiße Scheibe darum ist leicht durchsichtig wie bei Google Maps, damit man die Straße darunter noch sieht

## 1.7.0 (17.10.2026)

- Radio-App mit über 90 Sendern: deutsche, englische, I LOVE RADIO, die Sender aus deinem Spiel und eigene. Zum laufenden Song gibt es Titel und Cover, die Lautstärke geht in kleinen Schritten (gedrückt halten für große), und die Lenkrad-Tasten wechseln den Sender. Radio und Spotify stoppen sich gegenseitig
- Songtexte in der Musik-App, sie laufen mit dem Song mit
- Spotify zeigt auch ohne laufendes Spiel, was gerade spielt, und lässt sich steuern
- Karte: Brücken liegen sichtbar über den Straßen darunter, Straßen sind so breit wie ihre Spuren, Einbahnstraßen und Auffahrten haben Pfeile, und ganz nah gibt es Fahrbahnmarkierungen
- Versteckte Straßen und geheime Abkürzungen kannst du einzeln einblenden. Beides ist ab Werk aus, Gleise und Gehwege werden nie als Straße gezeichnet
- Neues dunkles Design für den Apple-Kartenstil
- Die App braucht deutlich weniger Prozessor. Die GPU-Übertragung ist jetzt ab Werk an, und der Editor rechnet nicht mehr, wenn er minimiert oder hinter dem Spiel liegt
- Einstellungen aufgeräumt, die Karten-Einstellungen sind jetzt in Gruppen sortiert
- Behoben: Anrufe brachen sofort ab, die Tempo-Anzeige sprang, das Wetter lud manchmal nicht, Senderlogos wurden mitten im Wort umbrochen

## 1.6.0 (17.10.2026)

- AI-Sprachassistent (optional): Halte den Home-Knopf gedrückt und sprich einfach frei, zum Beispiel „Schaffe ich die Lieferung noch?“, „Spiel was von AC/DC“ oder „Ruf die Pannenhilfe an“. Die Antworten kommen aus deinen Spieldaten (Auftrag, Route, Tank, Pause, Wetter), dazu kann der Assistent Apps öffnen, Musik steuern und anrufen. Er versteht Deutsch und Englisch und antwortet in der App-Sprache
- Telefonate mit AI: Disponent, Verkehrsfunk, Pannenhilfe & Co. reden mit dir. Tippe nach der Ansage auf das Mikrofon und frag einfach nach
- Alles läuft auf deinem PC: kostenlos, ohne Konto und nach dem Download ohne Internet. Geladen wird nur, wenn du es willst (Einstellungen › Sprachassistent): Standard etwa 3 GB, Kompakt für schwächere PCs etwa 1,5 GB. Du kannst es jederzeit wieder entfernen
- Natürliche Stimme „Kerstin“ (optional, etwa 150 MB): liest Disponent, Navi-Hinweise und Antworten vor und klingt natürlicher als die Windows-Stimmen. Sie funktioniert auch ohne das Sprachmodell und ist jederzeit wieder entfernbar
- Neuer Anrufbildschirm wie bei CarPlay: großes Bild, Gesprächsdauer, Ton aus, Auflegen und bei AI-Gesprächen die Mitschrift. Ein eingehender Anruf erscheint als Pille unten und öffnet sich per Tipp, der Home-Knopf macht ihn wieder klein
- Feste Sprachbefehle erweitert: mehr Formulierungen, dazu Uhrzeit, Tankinhalt, Lieferfrist, Kontakte anrufen und „Wiederholen“
- Home-Bildschirm bearbeiten: Halte die Seitenpunkte unten gedrückt, dann wackeln die Icons wie auf dem iPhone. Das geht jetzt auch im Spiel und im Touch-Fenster

## 1.5.1 (17.10.2026)

- Karte: „Meer“ und „Flüsse & Seen“ getrennt schaltbar, mit eigenen Symbolen. „Flüsse & Seen“ ist als experimentell markiert, weil die Wasserdaten des Spiels lückenhaft sind
- Karte: deutlich weniger falsches Wasser. Bäume, Gebäude, Tankstellen, Parkplätze, Firmen, Bushaltestellen, höher liegende Kais und Uferwege sowie Kaimauern, Piers und Hafenanlagen aus den Spielmodellen gelten jetzt als Land. Vlorë, Heraklion und Rotterdam stehen nicht mehr im Wasser, die Häfen von Göteborg, Frederikshavn und Palermo zeigen ihre Kais
- Kartenfehler melden: Beim Melden wählst du, was falsch ist: „Hier ist Wasser, im Spiel aber Land“, „Hier ist Land, im Spiel aber Wasser“ oder „Etwas anderes“. Beim nächsten Kartenneubau werden die Meldungen mit den Spieldaten abgeglichen und eingearbeitet
- Einstellungen > Kartenfehler: zeigt, wie viele Meldungen eingearbeitet sind. Dort kannst du die Karte mit den Meldungen neu erzeugen, den Ordner öffnen oder die letzte Meldung auf GitHub melden
- Kartenprüfung nach Spiel-Updates: zusätzlich feste Prüfpunkte an früher fehlerhaften Stellen
- Telefon: Es gibt ein paar geheime Nummern. Einfach mal wählen 😉

## 1.5.0 (17.10.2026)

- Karte: Bushaltestellen aus dem Spiel (abschaltbar)
- Bus-Modus (Coach-DLC): Fahrzeug- und Auftrag-App erkennen Reisebusse – ohne Anhänger, „Fahrt“ statt Fracht, Ankunftsfrist, passende Disponenten-Nachrichten
- Karte: Firmen- und Städtenamen aus aktiven Mods (z. B. echte Firmennamen) – abschaltbar
- Karte deutlich flüssiger: Straßen und Flächen werden im Hintergrund gezeichnet, die Oberfläche blendet nur fertige Kacheln ein; Kartendatei kleiner (46 statt 49 MB), lädt schneller und braucht weniger Speicher
- Karte: Wasserfehler behoben – keine falsche Wasserfläche mehr über Florenz, der Ort Borlänge steht nicht mehr im Fluss
- Karte: „Fehler auf der Karte melden“ im Karten-Menü speichert Position und Bild – so lassen sich falsche Stellen gezielt korrigieren
- Nach Spiel-Updates wird die neu erzeugte Karte automatisch geprüft; fällt sie durch, bleibt die bisherige Karte
- Touch-Fenster (Strg+Alt+M): zeigt das Bild ohne die Cockpit-Bildkorrektur – nicht mehr zu dunkel, das Display im Cockpit bleibt korrigiert
- Behoben: leeres Abbiege-Banner im Google-Kartenstil, wenn keine Route aktiv ist
- Unter der Haube: Programmcode aufgeteilt und mit automatischen Tests für die Kartendaten abgesichert

## 1.4.0 (17.10.2026)

- Karte: Firmen-, Werkstatt- und Händlergelände sowie Steinbrüche, Firmennamen beim Heranzoomen (beides abschaltbar)
- Karte: Flüsse, Seen, Kanäle, Häfen und Meeresflächen direkt aus dem Spiel; Küsten aus den Geländehöhen des Spiels – deutlich genauer
- Karte: befahrbare Straßen, die das Spiel auf seiner eigenen Karte versteckt (Wohngebiete, Zufahrten), werden jetzt gezeichnet; reine Kulissenstraßen optional gestrichelt
- Karte: Grünflächen zusammenhängender, Gebäude ohne sich kreuzende Ränder, Google-Farben (hell und dunkel) wie in CarPlay, schmalere graue Straßen
- Navi: keine „abbiegen“-Ansage mehr in normalen Kurven; Richtung im Navi-Widget gut lesbar in eigener Zeile
- Blitzer-Warnung als kräftige Warnkarte
- Direkt-Touch: genauer in Kurven (Neigung der Kabine wird ausgeglichen), Leiste oben immer/klein/unsichtbar, Messung schaltbar
- Behoben: Empfangsbalken im Spiel blieben leer; leeres Abbiege-Banner beim Öffnen der Karte
- Kartendatei kompakter

## 1.3.0 (17.10.2026)

- Karte: Gebäude-Umrisse, Meer und Seen, Wälder, Wiesen & Büsche (einzeln abschaltbar), Kreisverkehre als Ring, Fähr- und Zuglinien
- Ampeln wie bei Google Maps: Symbol an Kreuzungen entlang der Route, Ampel-Hinweis mit Restzeit im Navi
- Kartensymbole als Piktogramme (Werkstatt, Händler, Waage, Fähre, Zug, Tankstelle)
- Navi: richtiger Pfeil direkt nach dem Routenstart, Navi-Widget mit Abbiegen und Richtung in eigenen Zeilen, lange Texte werden kleiner statt abgeschnitten
- Updates laden automatisch und werden beim Beenden installiert (Plugin gleich mit), „Was ist neu“ in den Einstellungen, Prüfsumme (SHA-256)
- Mitteilungen je Art als Banner abschaltbar, Handy-Steuerung mit QR-Code
- Ingame-Menü neu gestaltet und auf Englisch
- Direkt-Touch: ruhiger in Kurven, Leiste oben immer / klein / unsichtbar, Messung zum Testen ein- und ausschaltbar
- Statusleiste: Ladeblitz wie in iOS, kräftigere Empfangsbalken
- Neues App-Logo

## 1.2.0 (16.10.2026)

- Installer (Setup): Programmordner frei wählbar, Deutsch/Englisch, Deinstallation über Windows „Apps“
- App auf Englisch (Einstellungen › Allgemein › Sprache), inkl. englischer Ansagen
- Einheiten metrisch / US / UK (mph, mi, °F, gal, lb) und 12-/24-Stunden-Uhr
- Google-Maps-Stil wie in CarPlay: Abbiegekarte oben links, Ankunft unten links, Tempo oben rechts; neue Farben hell/dunkel
- Apple Karten dunkel überarbeitet, Mitteilungen wie in CarPlay (breiter, unten, mit Häkchen)
- Deinstallieren aus der App, aufgeräumte Einstellungen

## 1.1.0 (16.10.2026)

Erste veröffentlichte Version.
