# Labyrinth-Rennen

Ein Labyrinth-Spiel für vier Figuren, das komplett in **einer einzigen HTML-Datei** steckt. Es braucht keine Installation und keinen Server: Datei im Browser öffnen, fertig.

Aktuelle Version: **12.12.26.1.4**

## Spielidee

Vier Figuren starten an vier Eingängen eines Labyrinths: **Blau, Rot, Grün und Gelb**. Jede hat einen eigenen Charakter und handelt selbst. Du kannst zuschauen, eingreifen oder eine Figur selbst steuern.

1. **Ziel und Schlüssel:** Niemand kennt den Ort des Ziels. Die Figuren lesen Hinweistafeln, sehen das Ziel in geraden Gängen oder erfahren es von anderen. Am Ziel liegt ein Schlüssel, den jede Figur für sich holen muss.
2. **Ausgang:** Mit dem Schlüssel sucht die Figur die goldene Ausgangstür am Rand. Sie erfährt nur, an welcher Seite die Tür liegt.
3. **Fünf Labyrinthe:** Wer das erste Labyrinth geschafft hat, betritt sofort Labyrinth 2 und sucht dort wieder Schlüssel und Ausgang. Wer als Nächstes fertig ist, kommt ins selbe Labyrinth 2, und so weiter bis Labyrinth 5. Wer schon weiter ist, kann den Nachkommenden begegnen.
4. **Wertung:** Wer mit allen fünf Labyrinthen als Erster fertig ist, bekommt die meisten Punkte. Die Punkte pro Platz stellst du in den Einstellungen ein (Standard 5 · 3 · 2 · 1). Nach jedem fertigen Level werden sie gespeichert und in der Gesamtstatistik gezählt.
5. **Endszene:** Der Erste sieht eine schöne Welt, der Letzte eine schlechte, die beiden dazwischen eine Mischwelt.

## Die Figuren

- **Blau** ist zielstrebig und sehr intelligent: Er meidet Sackgassen, sieht weiter und durchschaut Täuschungen.
- **Rot** ist manchmal unbeholfen, aber hinterhältig: Sie stolpert und verläuft sich, schmeichelt anderen aber so, dass sie ihr helfen.
- **Grün** hilft gern. Ob Grün ehrlich ist, hängt davon ab, wie die anderen ihn behandelt haben.
- **Gelb** ist listig und nachtragend: Er täuscht öfter und legt mehr Sperren.

Die Figuren schließen Bündnisse, verlieben sich, werden zu Feinden, täuschen und helfen einander. Sie merken sich, wie andere sie behandelt haben.

## Bedienung

- **Ansichten:** 2D-Karte, 3D-Ansicht aus Sicht jeder Figur und Aufzeichnungen ansehen.
- **Labyrinth wechseln:** Mit den Reitern 1 bis 5 und den Farb-Chips schaltest du zwischen den Labyrinthen hin und her.
- **Du greifst ein:** Du kannst einer Figur zum Beispiel das Ziel verraten, Energie geben, Sperren räumen, andere rufen, Helfer holen oder Wissen teilen. Diese Hilfen wirken nur im ersten Labyrinth.
- **Selbst steuern:** Du kannst Blau und/oder Rot selbst steuern (Steuerkreuz unten rechts oder Tastatur). Mit „📍 Wegpunkt“ (Taste E für Blau, M für Rot) setzt du Markierungen, die nur diese Figur sieht.
- **Einstellungen:** Größe des Labyrinths, Jahreszeit, Tempo, Level nacheinander (1, 3, 5, 10 oder unendlich), Punkte pro Platz, Sprache.
- **Sprachen:** Deutsch, Englisch und Chinesisch.
- **Statistik:** Gesamtstatistik mit Punkten, Plätzen und den letzten Leveln. Sie bleibt im Browser gespeichert.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Das ganze Spiel (HTML, CSS, JavaScript und eingebettete Sprachausgabe) |
| `README.md` | Diese Beschreibung |

Tipp für GitHub Pages: Benenne die Spieldatei in `index.html` um, dann wird sie unter der Pages-Adresse direkt als Spiel angezeigt.

## Mitmachen

Das Spiel ist bewusst eine einzige Datei, damit jeder es leicht ändern kann. Ideen für Weiterentwicklungen:

- weitere Charaktere oder andere Eigenschaften der vier Figuren
- weitere Sprachen (die Übersetzung steckt in einer Liste `I18N_RAW` in der Datei)
- neue Hilfen unter „Du greifst ein“
- Hilfen und Aufzeichnung auch in den Folge-Labyrinthen

Wer etwas verbessert hat, kann es als Pull Request vorschlagen.

## Lizenz

© 2026 Megal37, Lizenz [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de)

Nutzen, teilen und weiterentwickeln ist erlaubt, wenn „Megal37“ als Urheber genannt wird. Ohne Gewähr und ohne Haftung.
