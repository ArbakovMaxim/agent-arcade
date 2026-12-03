<img src="docs/brand/arcade-logo-2-512.png" width="96" alt="Arcade-Logo" align="right">

# Arcade for Claude Code — Boards, die Claude Karte für Karte abarbeitet

Arcade auf [Product Hunt](https://www.producthunt.com/posts/arcade-for-claude-code) · Über Arcade berichteten: [dev.ua](https://dev.ua/news/nes-1793778510), [DOU](https://dou.ua/forums/topic/63822/) (auf Ukrainisch), [WebsCraft](https://webscraft.org/en/blog/arcade-dlya-claude-code-scho-robiti-poki-agent-pratsyuye) (auf Englisch)

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [中文](README.zh.md) · [한국어](README.ko.md)

> **Beta.** Alles, was hier beschrieben ist, funktioniert und ist täglich im Einsatz. Fehlerberichte sind sehr willkommen — siehe [Feedback](#feedback).

Leg deine Aufgaben auf ein Board und drück *Warteschlange für Claude*: Claude nimmt sich die Karten nacheinander vor, hakt die Checkliste ab und schreibt das Ergebnis auf die Karte — in einer Sitzung oder in mehreren gleichzeitig, und zwei Sitzungen nehmen nie dieselbe Karte. *Agenten* zeigt jede Claude-Code-Sitzung mit Arcade auf deinem Computer: ob sie arbeitet, auf Erlaubnis wartet oder fertig ist. Dazu kommen ein Notizbuch und ein Kalender, die Claude mit dir führt, geteilte Boards und Chats für dein Team und für die Wartezeit Spiele, Bücher und Videos. Kostenlos und Open Source.

Alles im Katalog ist kostenlos: Die Spiele stehen unter offenen Lizenzen, die Bücher und Hörbücher sind gemeinfrei. Du kannst auch online mit anderen spielen, die ebenfalls auf ihre Agenten warten, und mit deinen Freunden chatten.

![Demo: ein Projektboard in Claude Desktop; eine Karte öffnet sich als Seite mit Checkliste, „An Claude geben“ übergibt sie, und Claude hakt jeden Punkt ab, schreibt das Ergebnis auf die Karte und schiebt sie nach „Erledigt“](https://github.com/user-attachments/assets/c6519d8f-2bb5-4af2-9ebf-c4bfa5c144c6)

*Dein Board: Eine Karte geht mit einem Knopf an Claude, Oberfläche auf Englisch. [31-Sekunden-Video ansehen](https://github.com/user-attachments/assets/c9076e68-2db6-4f68-9d88-8a132ce96f6a).*

**Installation** — im Terminal:

```
claude plugin marketplace add ArbakovMaxim/agent-arcade
claude plugin install arcade@agent-arcade
```

Oder in Claude Code: `/plugin marketplace add ArbakovMaxim/agent-arcade`, dann `/plugin install arcade@agent-arcade`. Erfordert Claude Code 2.1.275 oder neuer. [Mehr zu Installation und Updates](#installation)

![Demo: Claude Code bekommt eine Aufgabe, über dem Prompt erscheint „spielen?“, neben dem Chat läuft ein NES-Spiel, und wenn der Agent fertig ist, holt Arcade dich zurück; Bücher, Hörbücher und Artikel gibt es auch](https://github.com/user-attachments/assets/3d8f79ac-966f-4872-84d5-7aa91534330d)

*Während der Agent arbeitet: 31 Sekunden in Claude Desktop, Oberfläche auf Englisch. [Video in 720p ansehen](https://github.com/user-attachments/assets/bbb14c28-2813-40c0-82e6-d7375ddc2253).*

## Funktionen

- **Notizbuch und Projektboards.** Seiten, Unterseiten und Checklisten, die auch Claude führt, und Boards mit Spalten und Karten. *An Claude geben* übergibt Claude eine Seite oder Karte: Claude hakt Erledigtes ab und schreibt das Ergebnis dazu. Markiere eine Seite oder Karte als Notizen eines Projektordners, und jede neue Claude-Code-Sitzung dort beginnt mit ihrem Text. Eine Seite oder Karte zeigt ihren Text formatiert, mit den Knöpfen *Bearbeiten* und *Kopieren*. Alle offenen Claude-Code-Sitzungen teilen sich das Notizbuch, so kann jede ihre eigene Karte vom selben Board nehmen. Teile ein Board mit Freunden, und alle arbeiten am selben. Schick eine Seite über Claudes Connectors an Notion oder eine andere App oder hol eine von dort; diktiere in Claudes Eingabefeld und übertrag den Text auf eine Seite.
- **Claude arbeitet dein Board ab.** *Warteschlange für Claude* gibt Claude die Karten der ersten Spalte nacheinander: Die nächste geht los, sobald die vorige in *Erledigt* ist, und eine Frage von Claude oder eine unfertige Karte stoppt die Warteschlange. Bei einer erledigten Karte siehst du die Dateien, die Claude geändert hat, und ihren Diff — dann nimmst du sie an oder gibst sie mit einem Kommentar zurück. Karten haben Fälligkeitsdaten, die im Kalender erscheinen, und auf einem geteilten Board sieht jeder, wer welche Karte genommen hat. Hol Issues aus GitHub, Linear, Jira oder einem anderen Tracker als Karten auf ein Board und schick das Ergebnis als Kommentar zurück — über Claudes Connectors. *Tageszusammenfassung* erstellt eine Seite fürs Standup — was an Claude ging, was erledigt ist, was in Arbeit ist — zum Senden in den Chat deines Teams.
- **Prompts.** Anfragen, die du immer wieder tippst, werden zu Vorlagen auf Knopfdruck: Ein Druck schickt eine an Claude, wie *An Claude geben*, und mit *Ins Eingabefeld* ergänzt du sie vorher noch. Teile eine Sammlung mit Freunden, und das ganze Team hat dieselben Prompts. Auch Claude speichert Vorlagen: „speichere das als Prompt in Arcade“.
- **Heute.** Die erste Kachel in *Arbeit* zeigt auf einem Bildschirm, was auf dich wartet: Sitzungen, die auf eine Erlaubnis oder eine Antwort warten (eine Frage mit Optionen beantwortest du gleich dort), die Termine von heute, Karten, die heute fällig oder überfällig sind, deine Karten auf geteilten Boards, ungelesene Chats und eine Zeile mit Claudes Limits. Sitzungen, die ihren Zug beendet haben, während du weg warst, bekommen einen eigenen Block mit dem Anfang von Claudes Antwort.
- **Agenten.** *Agenten* im Bereich *Arbeit* zeigt jede Claude-Code-Sitzung mit Arcade auf diesem Computer, nach Ordner: ob sie arbeitet, im Hintergrund arbeitet (Claudes Subagenten laufen noch), auf Erlaubnis wartet, ihren Zug beendet hat oder frei ist, und wie lange schon, mit ihrer Karte und ihrem Platz in der Warteschlange. Stellt Claude in einer anderen Sitzung eine Frage mit Optionen, antwortest du per Knopf direkt in ihrer Karte. Bittet eine andere Sitzung um Erlaubnis oder stellt eine Frage, sagt dir das eine Einblendung in deinem eigenen Panel, und eine Systembenachrichtigung mit Ton erreicht dich auch dann, wenn Claude Code minimiert ist. Die Warteschlange eines Boards kann in mehreren Sitzungen gleichzeitig laufen, und zwei Sitzungen bekommen nicht dieselbe Karte. Jede Karte zeigt auch den git-Branch und die nicht committeten Dateien der Sitzung und warnt, wenn zwei Sitzungen dieselbe Datei bearbeiten. Bei einer Sitzung, die ihren Zug beendet hat, siehst du die ersten Worte von Claudes Antwort, wann sie fertig war und wie viele Dateien sie geändert hat.
- **Limits.** Die Kachel *Limits* im Bereich *Arbeit* zeigt Claudes Limit-Fenster — 5 Stunden, die Woche und das Ausgabenlimit — mit Prozentwert, Balken und dem Zeitpunkt, zu dem jedes zurückgesetzt wird, dazu Kontext und Kosten dieser und deiner anderen Sitzungen. Die Zahlen stammen von Claude Code selbst. Läuft ein Limit mitten in der Warteschlange eines Boards ab, setzt ein Knopf sie nach dem Reset fort. Unter dem 5-Stunden- und dem Wochenfenster steht ungefähr, wann das Fenster im aktuellen Tempo aufgebraucht ist.
- **Kalender.** In Desktop ein Monat aus gleich großen Tageskacheln mit einem Punkt in der Farbe jedes Termins, im Terminal und in VS Code die Liste der nächsten Termine. Ein Termin entsteht mit einer Zeile, etwa „fri 9:30 standup“, und kann sich täglich, werktags, wöchentlich, monatlich oder jährlich wiederholen. Wähle seine Farbe und wann du erinnert wirst, aus einer Liste oder in eigenen Worten (etwa „45 min before“ oder „the day before at 20:00“); die Erinnerung kommt als Systembenachrichtigung. Die Fälligkeitsdaten von Boardkarten stehen ebenfalls dort. Auch Claude trägt Termine ein und ändert sie: „trag für Freitag um 15:00 ein Telefonat ein“. Zur Zeit eines Termins kann Arcade Claude eine Aufgabe geben: die Warteschlange eines Boards, eine Karte, eine Vorlage oder deinen eigenen Text.
- **Freunde und Chats.** Eine optionale Anmeldung mit GitHub hält deine Einstellungen auf allen deinen Computern gleich und gibt dir einen @Namen; füge Freunde über ihren genauen Namen hinzu, sieh, wer online ist, teile Boards, lade sie zu einem Spiel ein und chatte zu zweit oder in Gruppen.
- **Weiß, was der Agent tut.** Wenn der Agent fertig ist oder um Erlaubnis bittet, erscheint ein Banner über dem Spiel — weiterspielen, pausieren oder direkt zurück zum Agenten (das Verhalten legst du in den Einstellungen fest). In Claude Desktop kann es auch den Tab schließen, in dem du gerade etwas ansiehst, sodass die Unterhaltung wieder vor dir ist.
- **Erscheint von selbst.** Nach 10 Sekunden Agentenarbeit bietet Arcade über dem Prompt ein Spiel an — oder später, oder nie, wie du es in den Einstellungen wählst; den Fokus nimmt es nie, außer du willst es.
- **Folgt dir von Sitzung zu Sitzung.** Lass das Arcade-Panel offen, und jede neue Claude-Code-Sitzung öffnet es von selbst; schließ es von Hand, und es bleibt zu.
- **Ein Menü, sechs Bereiche.** *Spielen*, *Lesen & hören*, *Ansehen*, *Soziales*, *Arbeit* und *Mehr* — klapp zu, was du nicht brauchst. Oben: *Fortsetzen* des letzten Spiels, *Suchen* und *Favoriten*. Beim ersten Öffnen von Arcade wählst du, welche Bereiche erscheinen.
- **61 kostenlose Spiele** für NES (Dendy), Sega Mega Drive, Master System, PlayStation und ein Tab *Spiele* mit Arcade-Spielen, Shootern, Rennspielen, Strategie, Adventures und Brettspielen.
- **Lesen und hören.** Klassiker und LibriVox-Hörbücher in 30 Sprachen, direkt von Project Gutenberg, Wikisource und LibriVox, dazu aktuelle Artikel und Podcastfolgen zum Thema der Agentenarbeit.
- **Ansehen.** Aktuelle YouTube-Videos zum Thema der Agentenarbeit, Twitch: deine eigenen Kanäle und Livestreams über Programmierung, Technik, Wissenschaft und Retro-Spiele, und TikTok: der Feed *Für dich* und die Suche direkt auf der TikTok-Website, wo du dich selbst anmeldest.
- **NES und Flappy Arcade direkt in Claude Code** — im Terminal, in VS Code und in Claude Desktop. Alles andere öffnet sich in einem Browserfenster — in Claude Desktop standardmäßig im integrierten Browser von Claude (Shooter öffnen sich trotzdem in einem Browserfenster: Der integrierte Browser kann die Maus nicht einfangen).
- **Online spielen.** Konsolenspiele zu zweit über das Netz, Deathmatch und Koop in Doom, Schach, Go, Dame und Reversi gegen Menschen oder den Computer.
- **„Wer wartet online“.** Arcade zeigt in Claude Code, wenn jemand auf einen Mitspieler wartet — mit einer Schaltfläche *Mitspielen*.
- **Suche und Favoriten.** Eine Suche über Spiele und Twitch-Kanäle, gruppiert nach Bereich und Genre; markiere ein Spiel mit ☆, um es in *★ Favoriten* zu behalten.
- **Eigene Spiele.** Füge ROMs hinzu, die du besitzt; sie bleiben auf deinem Rechner.
- **13 Sprachen für die Oberfläche:** English, Русский, Українська, Español, Français, Deutsch, Português, Italiano, Polski, Türkçe, 日本語, 中文, 한국어 — nach System- oder Browsersprache, standardmäßig Englisch.

## Installation

Erfordert **Claude Code 2.1.275 oder neuer**. *Limits* braucht ein Claude Code, das Plugins die Limits meldet (geprüft mit 2.1.302 und 2.1.316); in einem älteren sagt dieser Bildschirm das, und der Rest von Arcade funktioniert wie gewohnt.

Im Terminal — zwei Befehle: Füge den Marketplace von Arcade (dieses Repository) hinzu und installiere dann das Plugin daraus:

```
claude plugin marketplace add ArbakovMaxim/agent-arcade
claude plugin install arcade@agent-arcade
```

Oder innerhalb einer Claude-Code-Sitzung:

```
/plugin marketplace add ArbakovMaxim/agent-arcade
/plugin install arcade@agent-arcade
```

Oder in einem Schritt, der den Marketplace dabei gleich hinzufügt — im Terminal oder innerhalb einer Sitzung:

```
claude plugin install arcade --marketplace ArbakovMaxim/agent-arcade
```

```
/plugin install arcade --marketplace ArbakovMaxim/agent-arcade
```

Das Plugin wird für alle Sitzungen und Apps installiert. Die VS-Code-Erweiterung hat keinen Befehl `/plugin` — installiere es im Terminal, und die Erweiterung übernimmt das Plugin in einer neuen Unterhaltung.

**Aktualisieren:**

```
/plugin marketplace update agent-arcade
/plugin update arcade@agent-arcade
```

Starte danach Claude Code neu. Der Marketplace lädt nur das Plugin herunter — ein paar MiB, ohne die Website —, deshalb dauert ein Update nur Sekunden. Ist Arcade schon installiert, musst du nichts tun: Der Marketplace stellt beim nächsten Update von selbst um.

Meldet `/plugin update` *already at the latest version*, obwohl eine neuere Arcade-Version erschienen ist, wurde der Marketplace nicht aktualisiert. Warum, zeigt `claude plugin marketplace update agent-arcade` im Terminal. Steht dort *timed out*, gib dem Klonen 10 Minuten:

```
CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS=600000 claude plugin marketplace update agent-arcade
```

In PowerShell: `$env:CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS=600000; claude plugin marketplace update agent-arcade`. Führe danach `/plugin update arcade@agent-arcade` noch einmal aus.

**Deinstallieren:** `/plugin uninstall arcade@agent-arcade`

## Bedienung

- **`/arcade`** öffnet das Menü jederzeit.
- Lass das Panel offen, und neue Sitzungen öffnen es von selbst: im Terminal beim Start, in Desktop und VS Code, sobald sie sich mit der Sitzung verbinden; die Tastatur bleibt beim Prompt. Schließ es von Hand (mit dem Schließen-Kreuz oder Esc), und es öffnet sich nicht mehr von selbst, bis du es wieder öffnest.
- Arbeitet der Agent länger als 10 Sekunden, erscheint über dem Prompt *„spielen?“*: **`1`** — hier im Panel spielen; **`2`** — in einem Browserfenster (wo verfügbar); **`3`** — jetzt nicht; danach wählst du, wie lange nicht gefragt wird: 5 oder 10 Minuten, bis Claude neu startet (in allen Sitzungen auf diesem Computer) oder nur dieses Mal. Unter Einstellungen → Benachrichtigungen wählst du, wann es erscheint – von 10 Sekunden bis 5 Minuten –, oder schaltest es ganz aus.
- Pfeiltasten oder Tab zum Auswählen, Enter zum Öffnen; die Maus funktioniert auch. Die Steuerung steht unter jedem Spiel.
- Wenn der Agent fertig ist oder auf Erlaubnis wartet, erscheint ein Banner über dem Spiel: **Zurück zum Agenten** oder **Weiterspielen**.

### Das Menü

| Bereich | Inhalt |
|---|---|
| *(oben)* | **▶ Fortsetzen** des letzten Spiels, **🔍 Suchen**, **★ Favoriten** |
| **Spielen** | NES, Sega, Master System, PlayStation, Spiele; *Mitspielen*, wenn jemand online wartet; **Meine Spiele** |
| **Lesen & hören** | Bücher, Hörbücher, Artikel, Podcasts |
| **Ansehen** | YouTube, Twitch, TikTok |
| **Soziales** | Freunde, Chats, **Mit GitHub anmelden** (oder **Konto** nach der Anmeldung) |
| **Arbeit** | Heute, Notizbuch, Projektboard, Prompts, Kalender, Agenten, Limits |
| **Mehr** | Arcade-Fenster, Einstellungen, 🌐 Sprache, 🐞 Fehler melden, ☕ Projekt unterstützen |

Ein Klick auf den Titel eines Bereichs klappt ihn zu oder auf. Ein zugeklappter Bereich zeigt `▸` und wie viele Kacheln er enthält, *Soziales* zusätzlich neue Nachrichten 💬 und Freundschaftsanfragen 👥. Arcade merkt sich, welche Bereiche zugeklappt sind. Einen Bereich, den du nicht brauchst, kannst du in den **Einstellungen** ausblenden: Dann fehlt er im Menü ganz, samt Titel und Kacheln; *Mehr* mit den Einstellungen bleibt immer. Nach der Anmeldung zeigt der Menükopf deinen @Namen mit denselben Zählern.

Die **Suche** startet ab zwei Buchstaben und findet Titel oder Genres, ohne auf Groß-/Kleinschreibung und Akzente zu achten. Die Ergebnisse sind nach Bereich und Genre gruppiert, etwa *Spiele · Shooter*. Der Stern ☆ neben einem Spiel fügt es zu **★ Favoriten** hinzu (bis zu 100), geordnet nach Bereich und Genre, das Neueste zuerst. Bücher und Hörbücher haben ihre eigene Suche nach Titel oder Autor.

### Wo sich was öffnet

| | NES (Dendy), Flappy Arcade | Sega, Master System, PlayStation, andere Spiele; Bücher, Hörbücher, Artikel, Podcasts, Videos |
|---|---|---|
| **Terminal** | im Panel (Pixelgrafik, wo das Terminal sie unterstützt, sonst Textblöcke) | Browserfenster |
| **VS Code** | im Panel | Browserfenster |
| **Claude Desktop** | im Panel | integrierter Browser von Claude oder Browserfenster (Auswahl in den Einstellungen); Shooter — immer ein Browserfenster |

Das Browserfenster ist ein eigenes Arcade-Fenster (in deinem Standardbrowser oder dem in den Einstellungen gewählten), kein Tab zwischen deinen üblichen. Chats funktionieren direkt im Panel — im Terminal und in Desktop; *Als Seite öffnen* öffnet sie genauso auf der Website. Notizbuch, Projektboards, Kalender und Agenten laufen im Panel. TikTok öffnet sich in Desktop im integrierten Browser von Claude und anderswo in deinem Standardbrowser, wo du wahrscheinlich schon angemeldet bist.

## Notizbuch und Projektboards

Beides findest du im Bereich *Arbeit* des Menüs.

- **Notizbuch.** Seiten und Unterseiten; eine Zeile, die mit `# ` beginnt, ist eine Überschrift, mit `- ` ein Punkt, mit `- [ ] ` ein Checklistenpunkt, den du per Druck abhakst. Es wird auf diesem Computer gespeichert — bis zu 200 Seiten, 20.000 Zeichen pro Seite.
- **Bearbeiten und Kopieren.** Eine Seite oder Karte zeigt ihren Text formatiert — Überschriften, Listen, Checkliste — in Desktop und VS Code, im Terminal als Zeilen. *Bearbeiten* öffnet an ihrer Stelle das Textfeld: Enter speichert, *Abbrechen* verwirft die Änderung, und was Claude oder eine andere Sitzung inzwischen ändert, erscheint im Feld. *Kopieren* legt die ganze Seite in die Zwischenablage — im Panel von Desktop lässt sich Text nur in Eingabefeldern markieren, deshalb kopierst du eine Seite so.
- **Auch Claude führt es.** *An Claude geben* übergibt Claude eine Seite, oder bitte Claude einfach, etwas in Arcade zu notieren. Claude nutzt dafür das Werkzeug `mcp__arcade__notes`, das nur das Notizbuch ändert und nichts löscht. Gefällt dir Claudes Änderung nicht: *Text vor Claudes Änderung wiederherstellen*.
- **Projektnotizen.** Auf einer Seite oder einer Board-Karte macht *Kontext für den Ordner: api* sie zu den Notizen des Ordners, in dem diese Sitzung arbeitet — eine Seite pro Ordner, und eine Seite kann mehreren Ordnern dienen. Jede neue Claude-Code-Sitzung in diesem Ordner bekommt den Text der Seite zu Beginn, als eigenen Abschnitt ihres Prompts, „Project notes from the Arcade notebook“. Mitten in der Sitzung ändert sich der Abschnitt nicht: Eine Änderung gilt ab der nächsten Sitzung oder nach `/clear`. Eine Seite mit mehr als 8.000 Zeichen geht gekürzt hinein, und die Seite weist darauf hin. *Agenten* zeigt, welche Seite eine Sitzung bekommen hat. Claude kann mit `mcp__arcade__notes` Projektentscheidungen an die Seite anhängen; der Abschnitt bittet Claude, nur anzuhängen und den Text nie zu ersetzen. Markieren kannst nur du, und nur für den Ordner der Sitzung, in der du gerade bist; ohne Markierung geht nichts in den Prompt, und Arcade schreibt nie in `CLAUDE.md`. Ändert jemand anderes eine markierte Karte eines geteilten Boards, bleibt im Kontext die vorherige Version: Die Karte zeigt *Geändert von @Namen*, bis du *Diese Version als Kontext nehmen* drückst.
- **Notion und andere Apps** — über Claudes Connectors, Arcade braucht also keine Schlüssel oder Passwörter: *An Notion senden*, *In eine andere App*, *Aus Notion oder einer anderen App importieren*. Eine verknüpfte Seite lässt sich in der App aktualisieren oder erneut von dort importieren.
- **Per Stimme.** Diktiere mit der Diktierfunktion des Systems in Claudes Eingabefeld (Win+H unter Windows, zweimal Fn unter macOS) und drück dann *Aus Claudes Eingabefeld übernehmen* — der Text wandert ans Ende der Seite.
- **Projektboard.** Spalten — *Zu erledigen*, *In Arbeit*, *Erledigt* oder eigene, bis zu 8 — und Karten; eine Karte ist eine Notizbuchseite mit Text und Checkliste. Drück auf eine Karte, um sie zu wählen und mit den Pfeilen zu verschieben, noch einmal, um sie zu öffnen. Auch Claude kann ein Board führen: *An Claude geben*, oder bitte ihn, Aufgaben auf einem Board in Arcade zu verteilen.
- **Geteilte Boards.** Bist du mit einem @Namen angemeldet, hak Freunde an und drück *Teilen*: Alle haben dieselben Karten, Spalten und denselben Namen, und Änderungen kommen innerhalb von Sekunden an. Der Besitzer lädt weitere Freunde ein, entfernt Leute und löscht das Board von der Website; verlassen kann es jeder; was auch passiert, jeder behält seine eigene Kopie. Bis zu 3 eigene geteilte Boards, 20 Leute und 200 Karten pro Board.
- **Mehrere Sitzungen gleichzeitig.** Alle offenen Claude-Code-Sitzungen auf diesem Computer teilen sich ein Notizbuch und seine Boards: Was eine Sitzung hinzufügt, ändert oder abhakt, sehen die anderen nach wenigen Sekunden — so kann jede Sitzung ihre eigene Karte desselben Boards bearbeiten.
- **Warteschlange für Claude.** Auf einem Board gibt *Warteschlange für Claude* Claude die erste Karte der ersten Spalte und verschiebt sie in die zweite Spalte, wenn das Board mehr als zwei hat. Beendet Claude seinen Zug mit dieser Karte in der letzten Spalte, geht die nächste Karte von selbst los, bis zu 10 Karten pro Durchlauf. Die Warteschlange stoppt, wenn Claude eine Frage stellt, sein Zug unterbrochen wird oder mit einem Fehler endet, die Karte nicht in der letzten Spalte ist oder du Claude etwas anderes schickst — ab dann entscheidest du. Eine Bitte um Erlaubnis stoppt sie nicht: Ist sie erteilt — von dir oder vom Auto-Modus — und liegt die Karte in der letzten Spalte, geht die nächste los. *Warteschlange stoppen* lässt Claude die aktuelle Karte fertig machen, ohne ihm die nächste zu geben. Auf einem geteilten Board werden Karten übersprungen, die jemand anderes genommen hat. Eine Warteschlange kann in mehreren Sitzungen gleichzeitig laufen — siehe [Agenten](#agenten). Läuft Claudes Limit mitten in einer Warteschlange ab, kann sie nach dem Reset weitergehen — siehe [Limits](#limits).
- **Prüfung zwischen Karten.** Auf dem Bildschirm eines Boards nimmt *Prüfung zwischen Karten* einen Befehl wie `npm test` auf; eine Karte kann unter *Eigene Prüfung* ihren eigenen haben. Beendet Claude einen Zug mit der Karte in der letzten Spalte, führt die Warteschlange den Befehl im Ordner der Sitzung aus (höchstens 10 Minuten), bevor sie die nächste Karte gibt. Exit-Code 0 — die nächste Karte geht los. Sonst stoppt die Warteschlange, die Karte kommt mit dem Vermerk *Prüfung fehlgeschlagen* zurück in die zweite Spalte, und Claude bekommt das Ende der Ausgabe, um es zu beheben und die Karte erneut zu verschieben; startest du die Warteschlange wieder, prüft Arcade zuerst diese Karte. Direkt darunter stellt *Korrekturversuche nach fehlgeschlagener Prüfung* 0 (Standard: die Warteschlange stoppt wie oben), 1 oder 2 ein. Mit 1 oder 2 stoppt eine fehlgeschlagene Prüfung die laufende Warteschlange nicht: Claude bekommt die Ausgabe mit „Korrekturversuch 1 von 2“, behebt die Ursache und verschiebt die Karte erneut, und Arcade führt die Prüfung selbst noch einmal aus — besteht sie, geht die nächste Karte los. Claude wird gebeten, Prüfungen und Tests nicht abzuschwächen oder abzuschalten. Sind die Versuche einer Karte aufgebraucht, stoppt die Warteschlange und wartet auf dich (*Keine Korrekturversuche mehr übrig.*); die Versuche zählen bei jedem Start der Warteschlange neu. Eine Karte, die nach einer Korrektur besteht, bekommt den Vermerk *Prüfung beim 2. Versuch bestanden* mit den Dateien, die Claude geändert hat; sind Tests darunter, bittet Arcade dich nachzusehen, ob sie nicht abgeschwächt wurden. Das Ergebnis steht auf dem Board und in der *Tageszusammenfassung*. Läuft die Warteschlange in mehreren Sitzungen, startet die Sitzung, die die Karte bearbeitet hat, ihre Prüfung. Der Befehl läuft ohne Berechtigungsabfrage, wie ein Claude-Code-Hook, und wird nur auf diesem Computer gespeichert — nicht im Notizbuch und nicht auf einem geteilten Board —, und weder Claude noch die Mitglieder des Boards können ihn ändern. Kein Befehl — die Warteschlange arbeitet wie bisher.
- **Review einer Karte.** Verschiebt Claude eine übergebene Karte — über *An Claude geben* oder durch die Warteschlange — in die letzte Spalte, merkt sich Arcade, was sich seit der Übergabe im git-Ordner der Sitzung geändert hat, und das Board zeigt unter der Karte *Dateien: 4 · +120 −15*. Ein Druck darauf öffnet die *Review* der Karte: die Dateien mit hinzugefügten und entfernten Zeilen, den Diff jeder Datei (ein langer wird gekürzt) und die Commits. *Annehmen* markiert die Karte nur als *✓ angenommen* — Arcade committet und pusht nichts. *Mit Kommentar zurückgeben* schiebt die Karte mit dem Vermerk *↩ zurückgegeben* zurück in die zweite Spalte und hängt deinen Kommentar an die Karte; Claude bekommt sie wie bei *Prüfung fehlgeschlagen* — als Erste in einer laufenden Warteschlange, sofort, wenn Claude in dieser Sitzung frei ist, oder wenn Claude den Zug beendet. Hat im selben Ordner eine andere Sitzung gearbeitet, sagt die Review, dass sich nicht sagen lässt, wessen Änderungen es sind. Dateien und Diffs bleiben auf diesem Computer: Auf einem geteilten Board sehen andere nur ✓ oder ↩ und den Kommentar. Die *Tageszusammenfassung* zählt angenommene und zurückgegebene Karten.
- **Fälligkeitsdaten.** Das Feld *Fällig* einer Karte nimmt „fri“, „tomorrow“, „20.11“ oder „2026-11-20“. Das Datum steht auf dem Board unter der Karte — in einer Warnfarbe, sobald es vorbei und die Karte nicht erledigt ist — und im Kalender, der dich an dem Tag um 9:00 erinnert, außer die Karte ist schon in der letzten Spalte. Auch Claude setzt Fälligkeitsdaten.
- **Wer eine Karte genommen hat.** Auf einem geteilten Board markiert *An Claude geben* die Karte als deine, und alle sehen darunter „in Arbeit bei @Name“. Hat jemand anderes sie genommen, sagt Arcade das zuerst; drück noch einmal, um sie trotzdem deinem Claude zu geben. *Karte freigeben* gibt sie wieder frei.
- **Issues aus einem Tracker.** Wähl auf einem Board den Tracker — GitHub, Linear, Jira oder *Anderer Tracker* — und gib an, woher die Issues kommen: `owner/repo`, ein Team- oder Projektschlüssel oder ein Link. Claude liest über den Connector dieses Trackers bis zu 20 offene Issues und legt die, die noch nicht auf dem Board sind, als Karten an. Auf so einer Karte lässt *Ergebnis an* mit dem Namen des Trackers Claude einen kurzen Kommentar ins Issue schreiben, was erledigt wurde; das Issue schließt er nicht und ändert auch seinen Status nicht. Arcade selbst spricht nie mit Trackern und speichert keine Schlüssel: Alles läuft über die Connectors, die du in Claude hinzugefügt hast — GitHub, Linear, Atlassian für Jira, Asana, ClickUp, monday.com und andere. Fehlt der Connector, sagt Claude das und erklärt, wo man ihn hinzufügt.
- **Tageszusammenfassung.** Der Knopf unter den Boards und im Notizbuch erstellt eine Seite „Zusammenfassung TT.MM“: was heute an Claude ging, was erledigt ist — in die letzte Spalte verschobene Karten, abgehakte Punkte — und was noch in Arbeit ist. Gib sie an Claude, bearbeite sie oder schick sie in einen Chat.
- **In einen Chat senden.** Bist du angemeldet, schickt *In einen Chat senden* jede Seite als Text in einen deiner letzten Chats; Überschriften und Checklisten-Häkchen bleiben erhalten.

## Prompts

Eine Kachel im Bereich *Arbeit* des Menüs: deine eigenen Prompt-Vorlagen, jede mit einem Druck an Claude geschickt.

- **Vorlagen.** Eine Vorlage ist ein Name auf einem Knopf und der Text, der an Claude geht. Gib einen Namen in *Neue Vorlage* ein, dann den Text; Enter speichert. Vorlagen liegen in Sammlungen: Die erste kommt in *Meine Prompts*, und *Neue Sammlung* legt eine weitere an. Eine Vorlage lässt sich umbenennen, bearbeiten, mit *↑ Hoch* und *↓ Runter* verschieben und mit einem zweiten Druck löschen.
- **Ein Druck.** Ein Druck auf eine Vorlage schickt ihren Text unverändert an Claude, wie *An Claude geben*: sofort, wenn Claude frei ist; ist Claude beschäftigt, wartet die Vorlage im Eingabefeld, bis du sie sendest. *Ins Eingabefeld* fügt sie an das an, was du dort schon getippt hast, ohne zu senden, damit du sie ergänzen kannst. Unter jeder Vorlage steht die erste Zeile ihres Textes; ✎ öffnet sie zum Bearbeiten.
- **Auch Claude speichert sie.** Sag „speichere das als Prompt in Arcade“, und Claude legt mit dem Werkzeug `mcp__arcade__notes` eine Vorlage an.
- **Geteilte Sammlungen.** Bist du mit einem @Namen angemeldet, öffne *Einstellungen der Sammlung*, hak Freunde an und drück *Teilen*: Alle haben dieselben Vorlagen und denselben Namen, und Änderungen kommen innerhalb von Sekunden an. Geteilte Sammlungen deiner Freunde erscheinen von selbst in deinen *Prompts*. Wie bei [geteilten Boards](#notizbuch-und-projektboards) lädt der Besitzer Leute ein und entfernt sie, verlassen kann sie jeder, und jeder behält seine eigene Kopie. Geteilte Sammlungen zählen zu deinen 3 eigenen geteilten Boards.
- **Keine Befehle.** Vorlagen sind Knöpfe im Arcade-Panel, keine Befehle von Claude Code: Slash-Befehle und Skills funktionieren wie bisher. Vorlagen werden mit dem Notizbuch auf diesem Computer gespeichert und zählen zu seinen 200 Seiten.

## Kalender

Er liegt im Bereich *Arbeit* des Menüs. Wie das Notizbuch wird der Kalender auf diesem Computer im Plugin-Speicher von Claude Code gehalten, und alle offenen Sitzungen teilen ihn.

- **Monat und Tag.** In Desktop ein Monatsraster aus gleich großen Tageskacheln mit Pfeilen und *Heute*: oben das Datum, darunter ein Punkt in der Farbe jedes Termins (bis zu drei, danach „+N“). Der gewählte Tag hat einen hervorgehobenen Rahmen, heute einen getönten Hintergrund. Unter dem Raster stehen die Termine des gewählten Tages, dann *Demnächst* für die nächsten 30 Tage, als Karten in der Farbe des Termins. Im Terminal und in VS Code ist es die Liste *Demnächst*.
- **Eine Zeile legt einen Termin an:** „fri 9:30 standup“, „tomorrow 15:00 call“, „12.11 review“, „2026-11-20 10:00 demo“. Ohne Tag — der im Raster gewählte Tag (im Terminal heute); ohne Uhrzeit — ganztägig. Wörter für Tage werden auf Englisch und Russisch verstanden.
- **Wiederholung.** Einmalig, täglich, werktags, wöchentlich, monatlich oder jährlich; der Tag des Termins ist der Beginn der Serie. Auch eine Zeile kann das sagen: „every friday 10:00 retro“, „on weekdays 9:30 standup“.
- **Farbe.** Blau, Grün, Gelb, Orange, Rot, Lila, Rosa oder Grau; standardmäßig Blau.
- **Erinnerung.** Wähle sie aus einer Liste: zu Beginn, 5, 10, 15 oder 30 Minuten, 1 oder 2 Stunden, einen Tag, zwei Tage oder eine Woche vorher; bei einem ganztägigen Termin um 9:00, 8:00 oder 7:00 an dem Tag, am Vortag um 21:00, 18:00 oder 9:00, zwei Tage oder eine Woche vorher um 9:00. Oder schreib deine eigene Zeit, auf Englisch oder Russisch: „45 min before“, „at 14:30“, „the day before at 20:00“ — nicht später als der Beginn und nicht früher als eine Woche vorher. In der Claude-App auf dem Handy, die keine Liste hat, schaltet eine Schaltfläche der Reihe nach durch.
- **Benachrichtigungen.** Eine Erinnerung kommt als Systembenachrichtigung und als kurze Einblendung, solange irgendeine Claude-Code-Sitzung offen ist; sie zeigt eine Sitzung, nicht alle. Eine, die verpasst wurde, während Claude Code geschlossen war, erscheint beim nächsten Start als *Verpasst*, wenn der Termin weniger als einen Tag zurückliegt.
- **Claude führt ihn auch**, mit dem Werkzeug `mcp__arcade__calendar`, das nur den Kalender ändert: „trag für Freitag um 15:00 ein Telefonat ein“, „was habe ich morgen?“, „mach die Demo rot“.
- **Fälligkeitsdaten von Karten.** Boardkarten mit Fälligkeitsdatum erscheinen an ihrem Tag als ganztägige Einträge, *erledigt*, sobald die Karte in der letzten Spalte ist; ändern lässt du sie auf der Karte.
- **Geplant: eine Aufgabe für Claude.** In einem Termin wählt *An Claude geben*, was Claude zur Zeit des Termins bekommt: die Warteschlange eines Boards, eine Karte, eine Vorlage aus [Prompts](#prompts) oder deinen eigenen Text; bei einem ganztägigen Termin um 9:00. Wiederholungen funktionieren wie gewohnt. Auch Claude kann das einrichten: „gib Claude werktags um 9:00 die Warteschlange des Boards Release“.
- **Wo sie läuft.** Der Termin merkt sich den Ordner, in dem er eingerichtet wurde; die Aufgabe geht an eine laufende Claude-Code-Sitzung in diesem Ordner, nur an eine. Ist Claude beschäftigt, wartet die Aufgabe, bis sein Zug endet. *In diesem Ordner starten* verlegt sie in den Ordner der aktuellen Sitzung.
- **Verpasste Aufgaben.** Lief in diesem Ordner keine Sitzung — Claude Code war geschlossen, der Computer schlief oder nach einem Neustart von Desktop war die Sitzung noch nicht wieder geöffnet —, startet die Aufgabe nicht nachträglich von selbst und geht nie an eine Sitzung in einem anderen Ordner. Eine beliebige laufende Sitzung mit Arcade meldet es per Systembenachrichtigung — eine einzige, nicht alle. Startet die Sitzung dieses Ordners, kommt eine kurze Einblendung, und oben im Kalender steht *Verpasst* mit *Jetzt starten* und *Nicht starten*. Eine Aufgabe, die vor mehr als einem Tag verpasst wurde, wird stillschweigend übersprungen.
- **Was nicht versprochen wird.** Das funktioniert nur, solange Claude Code offen ist und der Computer nicht schläft; Arcade weckt den Computer nicht und startet Claude Code nicht. Nach einem Neustart von Desktop ruhen die Sitzungen, bis du sie öffnest — öffne die Sitzung im Ordner der Aufgabe. Die Aufgabe läuft im aktuellen Erlaubnismodus der Sitzung, und Arcade gibt keine neuen Rechte: Außerhalb von Auto kann Claude auf deine Erlaubnis warten.
- **Neben anderen Zeitplanern.** Claude Code hat eigene: `/loop` wiederholt einen Prompt in der aktuellen Sitzung, geplante Aufgaben in Desktop starten eine Sitzung per Timer, und geplante Aufgaben in der Cloud laufen sogar, wenn dein Computer aus ist. Der Zeitplan von Arcade dreht sich um deine Boards und deinen Kalender: Aufgaben stehen im Monatsraster neben deinen Terminen, gehen an eine schon laufende Sitzung im Ordner des Projekts und funktionieren im Terminal, in VS Code und in Desktop gleich.
- Mit Google- oder Apple-Kalendern synchronisiert er sich noch nicht.

## Agenten

Du findest sie im Bereich *Arbeit* des Menüs: die Claude-Code-Sitzungen mit Arcade auf diesem Computer, jede nach ihrem Ordner benannt, deine als *diese Sitzung* markiert.

- **Was jede gerade tut.** *Wartet auf Erlaubnis*, *wartet auf Antwort*, *hat den Zug beendet*, *arbeitet*, *arbeitet im Hintergrund · Agenten: 2* oder *frei* und wie lange schon, mit der Karte, an der sie sitzt, und ihrem Platz in der Warteschlange, etwa *Warteschlange: Karte 3 von 10*. *Arbeitet im Hintergrund* heißt: Claudes Zug ist vorbei, aber die Subagenten, die Claude gestartet hat, laufen noch. *Hat den Zug beendet*, die Einblendung dazu und die nächste Karte der Warteschlange warten, bis sie fertig sind. Sitzungen, die auf Erlaubnis warten, kommen zuerst. In Desktop ist jede Sitzung eine Karte, im Terminal und in VS Code eine Zeile. Eine geschlossene Sitzung verschwindet in weniger als einer Minute.
- **Am Ordner erkennen.** Arcade kann keine andere Sitzung für dich öffnen; am Ordnernamen erkennst du, welches Fenster oder welcher Tab es ist.
- **Von hier antworten.** Stellt Claude in einer anderen Sitzung eine Frage mit Optionen, zeigt ihre Karte die Frage und die Optionen als Knöpfe. Eine einzelne Frage geht beim ersten Druck raus; bei mehreren wählst du die Optionen und drückst *Antworten*. Innerhalb einer Sekunde bekommt Claude in jener Sitzung die Antwort, als hättest du sie dort gegeben. Auch eine Bitte um Erlaubnis ist zu sehen, mit Werkzeug und Befehl, etwa *Bash: npm test* — erlauben kannst du aber nur in der Sitzung selbst.
- **Eine Warteschlange, mehrere Sitzungen.** Drück in jeder Sitzung auf demselben Board *Warteschlange für Claude*, und die nächste Karte nimmt die Sitzung, die gerade frei ist; zwei Sitzungen bekommen nicht dieselbe Karte. Eine Sitzung, die dazukommt, sagt das: *Auf diesem Board läuft schon eine Warteschlange in der Sitzung „api“*. Jede Sitzung stoppt ihre eigene Warteschlange nach denselben Regeln — eine Frage von Claude, eine unfertige Karte, ein unterbrochener Zug, eine andere Nachricht an Claude — und gibt Claude bis zu 10 Karten pro Durchlauf. *Warteschlange stoppen* stoppt nur diese Sitzung, *Überall stoppen* stoppt alle, und jede macht ihre aktuelle Karte fertig. Unter einer Karte zeigt das Board, wer sie hat: *in der Sitzung „api“*.
- **Derselbe Ordner.** Arbeitet eine Sitzung, die schon in der Warteschlange ist, im selben Ordner, warnt Arcade, dass beide dieselben Dateien bearbeiten können, und nimmt diese Sitzung erst dazu, wenn du noch einmal *Warteschlange für Claude* drückst. Sicherer ist ein eigener Ordner oder ein git worktree.
- **Was sich geändert hat.** In einem git-Ordner hat die Karte einer Sitzung eine Zeile wie *Branch landing · geänderte Dateien: 4 · nicht committet*, dazu *nicht gepushte Commits: 2*, wenn es welche gibt; drück darauf, und die Dateien erscheinen mit hinzugefügten und entfernten Zeilen. Ändern zwei Sitzungen dieselbe Datei, sagen es beide Karten — *app.js wird auch in der Sitzung „api“ bearbeitet*; Sitzungen im selben Ordner teilen sich ihre Änderungen, und Arcade sagt, dass sich nicht unterscheiden lässt, wessen sie sind. Deine eigene Karte hat *An Claude geben: Änderungen prüfen*: Claude sieht die nicht committeten Änderungen durch und sagt dir, was sich zu korrigieren lohnt — ohne etwas zu committen, zurückzusetzen oder in den Stash zu legen. Änderungen anderer Sitzungen werden nur angezeigt. Jede Sitzung liest git in ihrem eigenen Ordner beim Start und am Ende jedes Zugs — nur lesend, ohne Timer und ohne Netzwerk.
- **Was Claude geantwortet hat.** Wenn eine Sitzung ihren Zug beendet, zeigt ihre Karte den Anfang von Claudes letzter Antwort — ein, zwei Zeilen ohne Markdown, etwa *Anmeldung repariert: Das Token erneuert sich jetzt selbst.* — mit *fertig um 14:05* und, in einem git-Ordner, *in diesem Zug geänderte Dateien: 2* (nicht committete Dateien, die sich während des Zugs geändert haben). Das sind die ersten Worte der Antwort selbst, gekürzt auf etwa 160 Zeichen: Dafür wird kein Modell aufgerufen. Sobald die Sitzung wieder arbeitet, verschwindet die Zeile bis zum Ende des Zugs.
- **Einblendungen und Benachrichtigungen.** Bittet eine andere Sitzung um Erlaubnis oder stellt eine Frage, zeigt eine Einblendung in deinem eigenen Arcade-Panel *Sitzung „api“ wartet auf Erlaubnis* oder *…wartet auf eine Antwort auf eine Frage*. Eine Systembenachrichtigung mit Ton sagt dasselbe über jede Sitzung, auch wenn Claude Code minimiert ist oder eine andere App vorn liegt: eine für mehrere Sitzungen zugleich, etwa *Wartet auf dich: api, web*, höchstens einmal in 30 Sekunden und von einer Sitzung auf diesem Computer, nicht von jeder. Ein beendeter Zug hat seinen eigenen Ton und ist standardmäßig aus, wie seine Einblendung. Unter Windows ist es eine Karte über allen Fenstern, und ein Klick holt Claude Code nach vorn und öffnet *Agenten*; solange Claude Code vorn ist, lässt die Karte die Sitzung weg, in der du zuletzt geschrieben oder das Arcade-Panel benutzt hast. macOS und Linux verraten nicht, welches Fenster vorn ist, deshalb werden dort alle Sitzungen genannt. Jede davon ausschalten oder den beendeten Zug einschalten kannst du unter *Einstellungen → Benachrichtigungen*.
- **Eine ausblenden.** Das × neben einer anderen Sitzung blendet sie samt ihren Einblendungen und Benachrichtigungen aus, bis du sie unten unter *Ausgeblendete Sitzungen* zurückholst; eine ausgeblendete Sitzung, die auf Erlaubnis oder eine Antwort wartet, zeigt das dort an. Ausgeblendete Sitzungen gelten in allen Sitzungen.
- **Bleibt auf diesem Computer.** Jede Sitzung hat eine kleine Datei in `~/.claude/arcade/agents` mit ihrem Ordner, ihrem Zustand und ihrer Karte, der Frage oder Bitte um Erlaubnis, auf die sie wartet, sowie ihrem Kontext, ihren Kosten und ihren Limit-Fenstern für [Limits](#limits); eine Antwort aus *Agenten* geht als kleine Datei daneben an die Sitzung. In einem git-Ordner stehen darin auch der Branch und die Namen geänderter Dateien mit ihrer Zeilenzahl. Am Ende eines Zugs kommen dort auch der Anfang von Claudes Antwort und die Uhrzeit dazu. An Arcades Website geht nichts.

## Limits

Du findest sie im Bereich *Arbeit* des Menüs. Die Zahlen stammen von Claude Code selbst, es sind dieselben, die die Statuszeile zeigt: Arcade zählt nichts selbst.

- **Limit-Fenster.** 5 Stunden, die Woche und das Ausgabenlimit — Prozentwert, Balken und Zeitpunkt des Resets: *wird um 14:30 zurückgesetzt (in 1 Std. 20 Min.)*. Der Balken ist blau, ab 80 % gelb und rot, sobald das Limit aufgebraucht ist. Limit-Fenster gehören zum Konto und gelten für alle seine Sitzungen, deshalb zeigt der Bildschirm den frischesten Messwert aller Sitzungen auf diesem Computer und vor wie vielen Minuten er gemessen wurde.
- **Wann es aufgebraucht ist.** Unter dem 5-Stunden- und dem Wochenfenster sagt eine Zeile, wann das Fenster im aktuellen Tempo aufgebraucht ist: *Ungefähr: in diesem Tempo ist es gegen 14:40 aufgebraucht* oder *Ungefähr: in diesem Tempo reicht es bis zum Reset*. Das Tempo ergibt sich daraus, wie der Prozentwert des Fensters in der letzten Stunde der Messwerte gestiegen ist; solange die Messwerte weniger als 10 Minuten abdecken oder der Wert in weniger als einer halben Stunde um weniger als 2 % gestiegen ist, gibt es lieber keine Zeile als eine zufällige Uhrzeit. Bleibt weniger als eine halbe Stunde, ist die Zeile gelb. Das ist eine Schätzung aus den Prozentwerten von Claude Code selbst: Arcade zählt keine Tokens.
- **Wenn es keine Fenster gibt.** Vor Claudes erster Antwort sagt der Bildschirm das: *Erscheint nach Claudes erster Antwort.* Mit einem API-Schlüssel oder über ein Gateway gibt es gar keine Fenster — nur Kontext und Kosten: Das 5-Stunden- und das Wochenfenster gibt es bei Claude-Abos (Pro, Max, Team, Enterprise).
- **Diese Sitzung und die anderen.** Wie voll der Kontext ist, in Prozent und in Tokens, und die Kosten seit Sitzungsbeginn; darunter Kontext und Kosten der anderen Sitzungen auf diesem Computer. Dieselben Zahlen stehen in ihren Karten unter [Agenten](#agenten).
- **Die Warteschlange nach einem Reset.** Bricht Claudes Zug mitten in der [Warteschlange eines Boards](#notizbuch-und-projektboards) ab und zeigt Claude Code ein Fenster bei 100 %, hält die Warteschlange an und sagt, wann das Limit zurückgesetzt wird. *Warteschlange nach dem Reset um 14:31 fortsetzen* setzt sie eine Minute nach dem Reset bei derselben Karte fort; solange sie wartet, stehen dort *Die Warteschlange „Release“ geht um 14:31 weiter.* und *Nicht fortsetzen*. Du kannst ein Board vorab markieren, dann geht seine Warteschlange von selbst weiter, ohne Knopf. Ist ein Fenster laut dieser Schätzung in weniger als einer halben Stunde aufgebraucht, fragt *Warteschlange für Claude* zuerst: *Das Limit ist wahrscheinlich gegen 14:40 aufgebraucht. Trotzdem starten?* — mit *Starten* und *Abbrechen*; bei einem vorab markierten Board kommt *Nach dem Reset geht die Warteschlange von selbst weiter.* dazu.
- **Nur solange Claude Code offen ist.** Nur eine offene Sitzung auf einem Computer, der nicht schläft, kann die Warteschlange fortsetzen. War Claude Code geschlossen oder schlief der Computer, sagt *Limits* das: *Die Warteschlange „Release“ ist nach dem Limit-Reset nicht weitergegangen: Claude Code war geschlossen oder der Computer schlief.*; wurde die wartende Sitzung geschlossen: *…ist nach dem Limit-Reset nicht gestartet: Die Sitzung war geschlossen.* Das × entfernt den Hinweis.
- **Eine Einblendung bei 80 und 90 %.** Erreicht ein Fenster 80 % und dann 90 %, erscheint im Arcade-Panel eine Einblendung — pro Schwelle einmal für alle Sitzungen. Ausschalten kannst du sie unter *Einstellungen → Benachrichtigungen*. Derselbe Schalter gilt für eine weitere Einblendung, einmal pro Fenster: wenn ein Fenster im aktuellen Tempo in weniger als 20 Minuten aufgebraucht ist.
- **Welches Claude Code.** Nicht jede Version von Claude Code meldet Plugins die Limits — geprüft mit 2.1.302 und 2.1.316. Meldet deine sie nicht, sagt der Bildschirm das, und der Rest von Arcade funktioniert wie gewohnt.

## Heute

Die erste Kachel im Bereich *Arbeit* des Menüs: was auf dich wartet, aus ganz Arcade, auf einem Bildschirm. Sie speichert nichts Eigenes — alles stammt aus dem, was Arcade ohnehin weiß.

- **Wartet auf dich.** Sitzungen auf diesem Computer, die auf eine Erlaubnis oder eine Antwort warten, die am längsten wartende oben, wie in [Agenten](#agenten). Eine Frage mit Optionen beantwortest du gleich hier mit einem Knopf; eine Erlaubnis gibt es nur in der Sitzung selbst.
- **Während du weg warst.** Sitzungen, die seit deinem letzten Öffnen von *Heute* oder *Agenten* ihren Zug beendet haben, die neuesten oben: *fertig um 14:05 · vor 12 Min.*, der Anfang von Claudes Antwort und wie viele Dateien sich geändert haben. Was du hier, in *Agenten* oder in einer anderen Sitzung auf diesem Computer gesehen hast, erscheint nicht noch einmal; ebenso wenig ausgeblendete Sitzungen und solche, in denen du nach dem Ende des Zugs etwas geschrieben oder im Arcade-Panel gedrückt hast.
- **Im Kalender.** Die Termine von heute; vergangene sind blasser. Ein Druck öffnet den Termin im [Kalender](#kalender).
- **Fällig.** Board-Karten, die heute fällig oder überfällig sind und noch nicht in der letzten Spalte stehen, mit dem Namen des Boards; ein Druck öffnet die Karte.
- **Meine Karten.** Karten auf geteilten Boards, die du genommen hast und die noch nicht erledigt sind.
- **Chats.** Ungelesene Chats, wenn du angemeldet bist; ein Druck öffnet den Chat.
- **Limits.** Eine Zeile aus [Limits](#limits), etwa *5 Stunden: 62%, wird um 14:30 zurückgesetzt*; ab 80 % gelb.

Leere Blöcke sind ausgeblendet; wartet nichts, sagt der Bildschirm *Für heute ist alles erledigt.* In Desktop sind die Sitzungen Karten, im Terminal und in VS Code ist alles Zeilen.

## Für Teams

Ein kleines Team kann seine Aufgaben in Arcade führen: ein geteiltes Board, und wer eine Karte nimmt, gibt sie an seinen eigenen Claude.

1. Alle installieren Arcade (Claude Code 2.1.275 oder neuer) — siehe [Installation](#installation).
2. `/arcade` → **Soziales** → **Mit GitHub anmelden**: Die GitHub-Seite öffnet sich in deinem Browser — bestätige dort und klicke dann auf der Arcade-Seite auf *Sign in* (ihr Code sollte derselbe sein wie im Panel). Klappt das nicht, nimm *Mit einem Code anmelden*.
3. Nimm einen @Namen — deinen GitHub-Namen mit einem Klick oder einen eigenen.
4. Fügt euch gegenseitig über den genauen @Namen als Freunde hinzu; die andere Person nimmt an.
5. **Arbeit** → Board anlegen → Teammitglieder anhaken → **Teilen**.
6. Nur wegen Boards und Chats hier? Behalte beim ersten Öffnen von Arcade nur **Arbeit** und **Soziales**. Drück dann unter **Einstellungen → Benachrichtigungen** auf **Zeile „Spielen?“**, bis dort *aus* steht: Während der Agent arbeitet, erscheint über dem Prompt nichts mehr.

Ab dann: Öffne das Board, wähle eine Karte, **An Claude geben**. Ist Claude frei, geht die Karte sofort an ihn; ist er beschäftigt, wartet sie im Eingabefeld, bis du sie abschickst. Claude hakt Erledigtes ab und schreibt das Ergebnis auf die Karte, und alle am Board sehen es innerhalb von Sekunden — und auch, wer welche Karte genommen hat. Gib jeder Karte ein Fälligkeitsdatum, dann erscheint sie in deinem Kalender. Am Ende des Tages bringt *Tageszusammenfassung* → *In einen Chat senden* dein Standup in den Team-Chat. Chats findest du unter **Soziales**.

Arbeitest du selbst mit mehreren Claude-Code-Sitzungen? Drück in jeder auf demselben Board *Warteschlange für Claude*: Eine freie Sitzung nimmt die nächste Karte, und **Arbeit** → **Agenten** zeigt, was jede Sitzung gerade tut.

Gut zu wissen: Geteilte Boards und Chats werden auf Arcades Website gespeichert und sind nicht verschlüsselt — halte also Passwörter und Schlüssel davon fern. Arcade erfährt nur den Namen und das Bild deines GitHub-Profils. Bis zu 3 eigene geteilte Boards, 20 Leute und 200 Karten pro Board. *Konto löschen* (zweimal drücken) lässt die Website dich und deine Einstellungen vergessen.

## Konto, Freunde und Chats

Die Anmeldung ist optional — ohne sie funktioniert alles andere wie bisher.

- **Mit GitHub anmelden** (unter *Soziales*): Die Anmeldeseite von GitHub öffnet sich in deinem normalen Browser — bestätige dort und klicke dann auf der Arcade-Seite auf *Sign in*; ihr Code sollte derselbe sein wie im Panel. Klappt es über den Browser nicht, nimm *Mit einem Code anmelden*: Arcade zeigt einen Code, den du auf der GitHub-Seite eingibst. Arcade erfährt nur den Namen und das Bild deines GitHub-Profils — keine E-Mail, kein Zugriff auf Repositories.
- **Synchronisierung.** Sprache, Tasten, Benachrichtigungen, Panelgröße, was beim Signal des Agenten mit dem Spiel passiert, die Browseroptionen in Desktop, deine Themen, Twitch-Kanäle, Favoriten, zugeklappte und ausgeblendete Bereiche und dein Flappy-Arcade-Rekord werden auf allen deinen Computern gleich. Eigene Spiele, Browser und Grafikmodus bleiben pro Computer.
- **@Name.** Übernimm deinen GitHub-Namen mit einem Klick oder denk dir einen aus: 4 bis 32 Zeichen — lateinische Buchstaben, Ziffern und `_`. Du kannst ihn bis zu 5-mal am Tag ändern.
- **Freunde.** Füge Freunde über ihren genauen @Namen hinzu: Die Anfrage wird auf der anderen Seite angenommen, und ihr erscheint gegenseitig in euren Listen. Beim Tippen gibt es keine Vorschläge, also kann niemand durchstöbern, wer Arcade nutzt. Ablehnen und Entfernen passieren still.
- **Online und Einladungen zum Spielen.** Solange das Arcade-Menü offen ist, sehen deine Freunde dich *online* und du sie; willst du unsichtbar bleiben, schalte auf dem Bildschirm *Freunde* die Option *Freunden zeigen, dass ich online bin* aus. *Einladen* neben einem Freund bietet die Netzwerkspiele an: Ein Brettspiel öffnet einen eigenen Raum für zwei, ein Doom-Spiel seine Lobby. Das Spiel öffnet sich bei dir sofort; dein Freund bekommt eine Benachrichtigung und oben im Menü *Annehmen*, und die Einladung gilt 10 Minuten. Einladen kannst du dort, wo Netzwerkspiele im Browser öffnen — im eingebauten Browser von Desktop oder in einem Browserfenster.
- **Chats.** Zu zweit mit einem Freund, Gruppen aus Freunden oder eine Gruppe mit allen deinen Freunden auf einen Klick. Schreib direkt im Arcade-Panel oder öffne die Chat-Seite auf der Website. Eigene Nachrichten kannst du über das ⋮-Menü daneben bearbeiten oder löschen; auf der Website öffnet ein Rechtsklick dasselbe Menü. Nachrichten werden auf Arcades Website gespeichert und sind nicht verschlüsselt — schreib dort keine Passwörter oder Schlüssel.
- **Avatare und Benachrichtigungen bei Nachrichten.** Wähle unter *Konto* einen von 24 fertigen Avataren — die Chats zeigen ihn nur an; ohne Avatar steht dort der erste Buchstabe deines @Namens. Das Bild einer Gruppe wählt ihr Besitzer aus denselben 24. Dein GitHub-Bild sehen andere nie. Schreibt dir ein Freund, erscheint unten links über allen Fenstern eine Karte (Windows) oder eine Systembenachrichtigung (macOS, Linux); ein Klick auf die Karte öffnet diesen Chat.
- **Abmelden** beendet die Synchronisierung auf diesem Computer; **Konto löschen** (zweimal drücken) lässt die Website dich und deine Einstellungen vergessen.

## Der Katalog

| Tab | Inhalt |
|---|---|
| **NES (Dendy)** | 28 Homebrew-Spiele — Plattformer, Puzzles, Shooter, Rennspiele: Thwaite, Nova the Squirrel, Super Uwol, Lala the Magical und mehr |
| **Sega** | 11 Mega-Drive-Spiele: Miniplanets, Tank Battle, Battle 4Tris, Pong und mehr |
| **Master System** | 4 Spiele: Balloon Master, SkyHaul, Food Fighter, Escape from Monster Dimension |
| **PlayStation** | Hello Pong |
| **Spiele → Arcade-Spiele** | Flappy Arcade — Arcades eigenes Ein-Knopf-Spiel: läuft direkt im Panel und im Arcade-Fenster; die Strecke des Tages ist für alle gleich, dein Rekord wird gespeichert |
| **Spiele → Shooter** | Freedoom Phase 1 und 2 (freier Doom-Ersatz), FreeDM-Deathmatch, Blasphemer (freier Heretic-Ersatz), BlasphDM-Deathmatch, OpenArena — Arena-Shooter auf der Quake-III-Engine gegen Bots (GPL-2.0) |
| **Spiele → Rennspiele** | HexGL — futuristisches Antigravitationsrennen |
| **Spiele → Strategie** | OpenTTD — Transport-Tycoon (GPL-2.0); Micropolis — der offene Quellcode des klassischen Städtebauspiels von 1989, deine Stadt wird im Browser gespeichert (micropolisJS, GPL-3.0 mit zusätzlichen Bedingungen und der Micropolis Public Name License); Warzone 2100 — Echtzeitstrategie mit Kampagne und Gefecht gegen den Computer, deine Einheiten entwirfst du selbst, Spielstände bleiben im Browser (GPL-2.0-or-later) |
| **Spiele → Adventures** | Vier kostenlose klassische Adventures der 90er in ScummVM (GPL-3.0-or-later): Beneath a Steel Sky, Flight of the Amazon Queen, Lure of the Temptress und Nippon Safes, Inc. — Freeware-Spieldaten mit Erlaubnis zur Weitergabe; speichern jederzeit mit F5 |
| **Spiele → Brettspiele** | Schach — gegen Menschen oder den Computer (Stockfish, Stufen 1–10), online mit Uhr; Go auf 9×9-, 13×13- und 19×19-Brettern; russische Dame, Reversi; *Aufgeben* überall |
| **Bücher** | Gemeinfreie Klassiker in 30 Sprachen — die Sprache wählst du selbst (zuerst die Sprache der Oberfläche). Die Bereiche sind in jeder Sprache gleich: Beliebt, Belletristik, Lyrik, Dramen, Abenteuer, Krimis und weitere; gesucht wird nach Titel oder Autor. Die Liste kommt bei Bedarf von Project Gutenberg und Wikisource — Arcade speichert selbst keine Bücher; ein geöffnetes Buch bleibt unter *Meine Bücher* in deinem Browser. Das Lesezeichen setzt sich von selbst: Öffne ein Buch erneut, und du bist wieder an der Stelle, an der du aufgehört hast. Eigene EPUB-, FB2- und TXT-Dateien öffnen sich ebenfalls im Arcade-Fenster |
| **Hörbücher** | LibriVox-Aufnahmen in denselben Sprachen und Bereichen, mit Suche: online direkt von archive.org hören oder ein Buch in den Browser laden und offline hören. Der Player im Arcade-Fenster merkt sich Kapitel, Stelle und Tempo; deine eigenen MP3-, M4A-, M4B-, OGG- und Opus-Dateien öffnen sich dort ebenfalls und bleiben in deinem Browser |
| **Artikel** | Aktuelle Artikel aus 106 ausgewählten englischsprachigen Blogs und Publikationen — Simon Willison, InfoQ, The Cloudflare Blog, Ars Technica, Krebs on Security und mehr |
| **Podcasts** | Aktuelle Folgen von 65 englischsprachigen Podcasts — Software Engineering Daily, Security Now, Talk Python To Me, Darknet Diaries und mehr; jede Folge merkt sich, wo du aufgehört hast |
| **YouTube** | Aktuelle Videos aus 153 ausgewählten Kanälen in 24 Richtungen, von KI, Web und DevOps bis Wissenschaft, Raumfahrt und Retro-Computing |
| **Twitch** | *Meine Kanäle* — jeder Twitch-Kanal per Name oder Link, Live-Kanäle zuerst; *Jetzt live* und *Gesamter Katalog* — 26 ausgewählte englischsprachige Kanäle, keine 18+-Kanäle; keine Registrierung nötig |

Die Karte jedes Spiels verlinkt seine Lizenz und seinen Quellcode.

**Themen.** Artikel, Podcasts und YouTube beginnen mit Themen: Haiku schlägt drei zu dem vor, woran der Agent arbeitet, dazu *Neuheiten und Präsentationen*. Unter *Eigenes Thema* kannst du in jeder Sprache eingeben, was du sehen, lesen oder hören willst; deine letzten fünf Themen bleiben als Kacheln unter *Meine Themen*.

## Online spielen

- **Konsolen.** Zwei-Spieler-Spiele für NES, Sega, Master System und PlayStation haben eine Schaltfläche **Online**: Erstelle einen Raum oder tritt dem eines anderen bei. Die Eingaben werden Bild für Bild über Arcades Server synchronisiert.
- **Doom.** **FreeDM** und **BlasphDM** sind Deathmatch-Lobbys mit 5-Minuten-Runden für bis zu vier Spieler; **Freedoom** und **Blasphemer** bieten Koop über **Online**. Neue Spieler warten auf die nächste Runde — die Engine erlaubt keinen Einstieg in ein laufendes Match.
- **Brettspiele.** *Gegner finden*, *Freund einladen* per Link oder *Gegen den Computer*. Die Partie wird auf dem Server gespeichert: Zieh, geh zurück zu deinem Agenten, öffne den Link später — das Brett ist, wie du es verlassen hast. Bist du mit einem @Namen angemeldet, sieht dein Gegner ihn neben deiner Farbe.
- **Wer wartet.** Einmal pro Minute prüft Arcade, ob jemand auf einen Mitspieler wartet, und zeigt es in Claude Code — zum Beispiel *„spielen? Mitspieler warten online: FreeDM (1)“* — mit einer Schaltfläche **Mitspielen** im Menü.

## Eigene Spiele

- **`/arcade-add <Datei>`** fügt ein NES-, Mega-Drive- oder Master-System-ROM hinzu (bis 4 MB). Das Plugin legt eine Kopie in `~/.claude/arcade` ab und lädt sie nie hoch.
- **PlayStation-Discs und Doom-WADs** (zum Beispiel eine eigene `doom.wad`) — im Arcade-Fenster: **Eigene Datei öffnen**. Sie bleiben nur in diesem Browser.

Füge nur Dateien hinzu, an denen du die Rechte hast.

## Einstellungen

Öffne **Einstellungen** im Bereich *Mehr* des Menüs `/arcade`:

- **Bereiche des Hauptmenüs** — jeden Bereich außer *Mehr* zeigen oder ausblenden; ein ausgeblendeter Bereich fehlt im Menü ganz, bis du ihn hier zurückholst. Dieselbe Wahl bietet Arcade beim ersten Öffnen an.
- **Sprache** — eine von 13 (auch direkt im Menü: 🌐).
- **Spiele öffnen** — hier im Panel, in einem Browserfenster oder in einem bestimmten Browser; in Claude Desktop — im integrierten Browser von Claude oder in einem Browserfenster.
- **Grafik** (Terminal) — Pixel in Terminals, die Bilder anzeigen (kitty, Ghostty, Rio), sonst überall Textblöcke.
- **Panelgröße** — normal oder volle Breite.
- **Wenn der Agent fertig ist** — Banner und weiterspielen, Pause mit Banner oder direkt zurück zum Agenten.
- **Wenn der Agent um Erlaubnis bittet** — dieselben drei Optionen.
- **Wenn der Browser aufgeht** (Claude Desktop) — das Arcade-Menü schließen, damit der Browser die volle Höhe bekommt, oder das Menü darüber behalten.
- **Agent fertig, während du schaust** (Claude Desktop) — den Tab schließen, den Arcade für ein Video, einen Stream, TikTok, einen Artikel oder eine Folge geöffnet hat, damit der Chat mit Claude wieder vor dir ist, oder nur Bescheid geben.
- **Benachrichtigungen beim Spielen im Fenster.**
- **Benachrichtigungen bei Nachrichten** — eine Karte unten links, wenn ein Freund im Chat schreibt (unter macOS und Linux eine Systembenachrichtigung).
- **Sitzung wartet auf Erlaubnis oder Antwort** und **Sitzung hat ihren Zug beendet** — eine Einblendung im Arcade-Panel über die anderen Sitzungen auf diesem Computer und eine Systembenachrichtigung über jede davon (siehe [Agenten](#agenten)); die erste ist standardmäßig an, die zweite aus.
- **Systembenachrichtigung zu Sitzungen** — diese Benachrichtigung selbst, sichtbar auch bei minimiertem Claude Code; standardmäßig an.
- **Ton für Sitzungsbenachrichtigungen** — „wartet auf dich“ und „fertig“ klingen unterschiedlich; standardmäßig an.
- **Lautstärke und Töne** — wie laut diese Töne sind, von 10 bis 100 %, und welcher Ton bei „wartet auf dich“ und bei „Zug beendet“ spielt: der Standardton, einer von fünf eigens für Arcade gemachten, ein Systemton oder eine `.wav`- oder `.mp3`-Datei bis 5 MB, die du in `~/.claude/arcade/sounds` legst (unter macOS auch `.aiff` und `.m4a`); *Ordner öffnen* öffnet diesen Ordner. Mit *Anhören* hörst du deine Auswahl. Ein Ton spielt höchstens 10 Sekunden; fehlt eine Datei oder spielt sie nicht, kommt stattdessen der Standardton. *„wartet auf dich“ wiederholen* (standardmäßig aus) spielt den Ton alle 5, 10, 30 oder 60 Sekunden erneut, solange die Sitzung wartet, höchstens 10-mal, und verstummt, wenn du antwortest oder die Sitzung ausblendest; unter Windows kommt außerdem die Karte zurück, wenn sie von selbst verschwunden ist, und das Schließen der Karte beendet die Wiederholung. *Ton für Sitzungsbenachrichtigungen* schaltet weiterhin alle aus.
- **Claude-Limit bei 80 und 90 %** — eine Einblendung im Arcade-Panel, wenn ein Limit-Fenster 80 % und 90 % erreicht (siehe [Limits](#limits)); standardmäßig an. Derselbe Schalter gilt für die Einblendung, wenn ein Fenster im aktuellen Tempo in weniger als 20 Minuten aufgebraucht ist.
- **Benachrichtigungen aufs Handy** — wartet eine Claude-Code-Sitzung länger als 2 Minuten auf deine Antwort, schickt Arcades Website eine Benachrichtigung auf dein Handy: *Sitzung „api“ wartet auf dich*. Ebenso, wenn eine Board-Warteschlange abgeschlossen ist oder anhält und du 2 Minuten nicht da bist: *Warteschlange auf Board „Sprint“ abgeschlossen, Karten: 2* oder *Warteschlange auf Board „Sprint“ angehalten: Claude-Limit bis 14:30*; hältst du sie selbst an, kommt nichts. Sie enthält nur den Sitzungs- oder Boardnamen, wie viele Karten erledigt sind oder warum die Warteschlange angehalten hat — ohne Fragetext, Kartentitel und Code —, kommt höchstens einmal alle 5 Minuten und 30-mal am Tag, und nur eine Sitzung auf dem Computer verschickt sie. *Handy verbinden* zeigt einen Einmalcode: Öffne im Browser des Handys die Seite `/push` der Website und gib ihn dort ein, ohne Anmeldung auf dem Handy. Android Chrome funktioniert ohne Weiteres; auf dem iPhone füge die Seite zuerst zum Home-Bildschirm hinzu und gib den Code dort ein (iOS 16.4 oder neuer). Ein Tippen auf die Benachrichtigung öffnet diese Seite; vom Handy aus antworten kannst du nicht. Nötig ist die Anmeldung mit GitHub auf dem Computer; standardmäßig aus. *Von diesem Computer senden* schaltet sie für einen Computer an oder aus, *Auf allen Handys ausschalten* vergisst alle Handys, und die Seite `/push` schaltet sie auf dem jeweiligen Handy aus.
- **Tastentest und Tastenbelegung** (Terminal).
- **Bedingungen und Datenschutz** — Nutzungsbedingungen und Datenschutzerklärung der Website, im gewohnten Browser geöffnet.

## Was das Plugin auf deinem Computer tut

Arcade läuft in Claude Code mit dem Zugriff, den Claude Code Plugins gibt. Sein gesamter Code liegt in diesem Repository, und `claude plugin validate ./mod` listet jedes Ereignis, in das es sich einhängt, und jeden Aufruf, den es macht. Kurz gesagt:

- **Die Werkzeuge des Agenten.** Arcade sieht, wann ein Werkzeug startet und endet und wann der Agent um Erlaubnis bittet — so weiß es, wann es sein Banner zeigt. Um eine Erlaubnisanfrage zu bemerken, fragt es Claude Code, wie es über den Aufruf des Agenten entscheiden würde: Diese Prüfung führt nichts aus und öffnet keinen Dialog. Die Werkzeugaufrufe des Agenten ändert oder blockiert Arcade nie, und selbst erlaubt es keinen. Seine eigenen Werkzeuge — `mcp__arcade__notes` (ändert nur das Notizbuch und löscht nichts) und `mcp__arcade__calendar` (ändert nur den Kalender) — und das Öffnen eines Spiels im integrierten Browser von Desktop durchlaufen wie jeder andere Aufruf die übliche Berechtigungsprüfung von Claude Code, daher kann Claude Code dich fragen, bevor Claude sie benutzt. Deine Regeln zum Erlauben und Verbieten gelten unverändert. Damit Claude Notizbuch und Kalender ohne Nachfrage benutzen darf, trage `mcp__arcade__notes` und `mcp__arcade__calendar` in `permissions.allow` in `~/.claude/settings.json` ein; Arcade schreibt diese Einstellung nie selbst.
- **Den Agenten unterbrechen.** Nur in Claude Desktop, wenn du etwas im integrierten Browser öffnest, während der Agent arbeitet: Desktop lässt ein Plugin den Browser nicht selbst öffnen. Arcade wartet, bis das laufende Werkzeug fertig ist (nach 10 Sekunden bricht es es ab, wartet aber, solange eine Erlaubnisfrage zu sehen ist), unterbricht den Agenten und bittet Claude, die Seite zu öffnen und weiterzuarbeiten. Um das zu vermeiden, wähle in *Einstellungen → Spiele öffnen* ein Browserfenster.
- **Deine Unterhaltung.** Für Themen bekommt Haiku in deiner eigenen Sitzung das Ende der Unterhaltung, ein paar tausend Zeichen; das zählt zu deiner Claude-Nutzung. Arcades Website sieht die Unterhaltung nie. In Claudes Eingabefeld schreibt Arcade oder schickt es ab nur, wenn du darum bittest — etwa mit *An Claude geben* im Notizbuch, für die nächste Karte einer von dir gestarteten *Warteschlange für Claude* oder für die Aufgabe eines mit *An Claude geben* eingerichteten Termins zu seiner Zeit — oder um eine Seite wie oben beschrieben zu öffnen. Am Ende eines Zugs kommt der Anfang von Claudes Antwort, bis etwa 160 Zeichen, in die kleine Datei der Sitzung in `~/.claude/arcade/agents` — für *Agenten* und *Heute*, nur auf diesem Computer; dafür wird kein Modell aufgerufen.
- **Limits.** Nach jedem Zug und jede halbe Minute fragt Arcade bei Claude Code dessen eigenen Messwert für Limits, Kontext und Kosten ab — das, was die Statuszeile zeigt. Das kostet nichts und zählt nicht zu deiner Claude-Nutzung.
- **Programme.** Dein Browser für das Arcade-Fenster (unter Windows mit eigenem Profil in `%LOCALAPPDATA%\claude-arcade`); dein gewohnter Browser für einen Link — TikTok außerhalb von Desktop, die Anmeldung mit GitHub, die Seite einer App, die im Notizbuch verknüpft ist, *Projekt unterstützen*, *Bedingungen und Datenschutz* (PowerShell `Start-Process` unter Windows, `open` unter macOS, `xdg-open` unter Linux, nur für Webadressen über https); Benachrichtigungen, darunter Kalendererinnerungen, Sitzungsbenachrichtigungen und die Karte für eine neue Chatnachricht — PowerShell unter Windows, `osascript` unter macOS, `notify-send` unter Linux; die Zwischenablage des Systems für *Kopieren* in Desktop — PowerShell `Set-Clipboard` unter Windows, `pbcopy` unter macOS, `wl-copy`, `xclip` oder `xsel` unter Linux, mit dem Text über die Standardeingabe; eine Prüfung, welche Browser installiert sind (Windows) oder welches System es ist (`uname`). Außerdem `git`, nur lesend (`rev-parse`, `status` und `diff --numstat`), im Ordner jeder Sitzung, beim Start und am Ende jedes Zugs, für *Agenten*. Für die *Review* einer Karte ebenfalls `git`, nur lesend (`rev-parse`, `status`, `diff` und `log`), im Ordner der Sitzung, wenn die Karte an Claude geht und wenn sie die letzte Spalte erreicht. Und der Befehl aus *Prüfung zwischen Karten* eines Boards, falls es einen gibt, im Ordner der Sitzung, wenn eine Karte der Warteschlange die letzte Spalte erreicht. Für die Töne der Sitzungsbenachrichtigungen und *Anhören* in *Lautstärke und Töne*: PowerShell unter Windows, `afplay` unter macOS, `paplay` unter Linux (nach 10 Sekunden von `timeout` beendet), die Tondatei als Argument oder in einer Umgebungsvariable; für *Ordner öffnen* dort: `explorer.exe` unter Windows, `open` unter macOS, `xdg-open` unter Linux.
- **Dateien.** Es schreibt nur nach `~/.claude/arcade`: die ROMs, die du mit `/arcade-add` hinzufügst, als `roms/<sha256>.b64`; die kleine Markierung jeder Sitzung für *Agenten* und *Limits*, `agents/s<N>.json`, und die aus *Agenten* gesendeten Antworten, `agents/a<N>.json`; den Aufschub *Nicht jetzt* der Zeile „spielen?“, `ask-later.json`, und welcher Start von Claude Code der aktuelle ist, `ask-later-run.json`. Für die *Review* einer Karte schreibt es außerdem die Details — Dateinamen, Diffs und Commit-Betreffs — in `review/r<N>.json`, für die letzten 40 Karten. Keine dieser Dateien ist eine Build-, Start-, Einstellungs- oder Anweisungsdatei, und nichts führt sie aus. Es liest nur die Datei, die du `/arcade-add` nennst, diese Dateien und seine eigenen. Für die *Review* einer Karte liest es außerdem die Dateien im Ordner der Sitzung, die schon geändert waren, als die Karte an Claude ging (bis 256 KB je Datei), damit nur spätere Änderungen zählen. Einstellungen, Notizbuch, Kalender und Favoriten liegen im Plugin-Speicher von Claude Code. Außerdem liest es die Tondateien, die du in `~/.claude/arcade/sounds` legst, und unter Windows die Liste der Töne in `C:\Windows\Media`; gibt es `~/.claude/arcade/sounds` noch nicht, legt *Ordner öffnen* den Ordner mit einer `README.txt` darin an — einem Hinweis, welche Dateien hineingehören.
- **Umgebungsvariablen.** Es liest `HOME` oder `USERPROFILE`, `LANG`, `LC_ALL`, `LC_MESSAGES`, `LOCALAPPDATA`, `OS` und `WINDIR` und ändert keine davon.
- **Netzwerk.** Das Plugin selbst spricht nur mit Arcades Website (`agent-arcade.fefaodessa.workers.dev`), den RSS-Feeds von YouTube-Kanälen und den Feeds der Blogs und Podcasts, die es zeigt — ihre Liste kommt von Arcades Website, mit einer Kopie im Plugin. Bilder im Desktop-Panel, etwa Twitch-Avatare, laden direkt von diesen Diensten. Spiele, Bücher und Videos lädt die Seite, die du im Browser öffnest.

## Datenschutz

Details stehen in der [Datenschutzerklärung](https://agent-arcade.fefaodessa.workers.dev/privacy) und den [Nutzungsbedingungen](https://agent-arcade.fefaodessa.workers.dev/terms) der Website; im Plugin findest du sie unter *Einstellungen → Bedingungen und Datenschutz*. Kurz gesagt:

- Keine Werbung, keine Analyse, kein Tracking. Spiele, die mit Analyse-Code kamen, wurden davon befreit (siehe die `NOTICE` jedes Spiels).
- Deine eigenen ROMs, WADs, Bücher und Hörbuchdateien verlassen nie deinen Rechner oder Browser.
- Listen von Büchern und Hörbüchern sowie Bücher von Project Gutenberg kommen über die Arcade-Website, die sie bei Project Gutenberg, Wikisource und archive.org abruft und nur im Cache von Cloudflare hält — Listen sechs Stunden, ein Buch eine Woche. Wikisource-Seiten und LibriVox-Aufnahmen lädt das Fenster direkt von diesen Websites.
- Online-Spiele laufen über Arcades Server auf Cloudflare: Nachrichten werden zwischen den Spielern eines Raums weitergeleitet und nicht gespeichert — außer Zügen in Brettspielen, die aufbewahrt werden, damit du zurückkommen kannst; eine Partie, die einen Monat unberührt bleibt, wird gelöscht.
- Themen schlägt Haiku in deiner eigenen Claude-Code-Sitzung vor; Arcades Website sieht deine Unterhaltung nie — nur eine kurze englische Suchanfrage, wenn du *Eigenes Thema* nutzt. Die Adresse eines Artikels steht hinter `#` und erreicht deshalb nie Arcades Server.
- Eine Suche über *Eigenes Thema* läuft über die YouTube API Services, und Videos werden im eigenen Player von YouTube abgespielt, deshalb gelten auch die [Nutzungsbedingungen von YouTube](https://www.youtube.com/t/terms) und die [Datenschutzerklärung von Google](https://policies.google.com/privacy). Bis zu sechs Videos wählt Haiku in deiner eigenen Sitzung anhand ihrer Titel und kurzen Beschreibungen aus; Arcades Website hält Suchergebnisse einen Tag lang in einem gemeinsamen Cache.
- Bist du angemeldet, speichert die Website deine synchronisierten Einstellungen, Favoriten, deinen @Namen, Freunde, Chats und geteilte Boards, dazu Einladungen zum Spielen für 10 Minuten. Wer online ist, hält sie nur im Arbeitsspeicher, anderthalb Minuten lang. Der Sitzungsschlüssel geht nur an Arcades Website.
- Schaltest du Benachrichtigungen aufs Handy ein, enthalten sie nur den Namen der wartenden Sitzung oder des Boards, dessen Warteschlange abgeschlossen ist oder angehalten hat, mit der Zahl der Karten oder einem Grund aus einer kurzen festen Liste (Limit, Fehler, Prüfung fehlgeschlagen, Karte nicht in der letzten Spalte, Board gelöscht) — nie den Fragetext, Kartentitel, Code oder Dateinamen. Arcades Website schickt sie verschlüsselt über den Push-Dienst des Browsers auf deinem Handy (Google, Apple, Mozilla oder Microsoft), der die Uhrzeit sieht, aber nicht den Text. Für jedes Handy (höchstens 5) speichert die Website das Push-Abonnement, das sein Browser angelegt hat, und wann es verbunden wurde, dazu für die Limits die heutige Anzahl und den letzten Zeitpunkt, bis du sie ausschaltest.
- Notizbuch und Kalender bleiben auf deinem Computer. Geteilte Boards werden wie Chats auf Arcades Website gespeichert und sind nicht verschlüsselt. Seiten gehen nur auf deinen Wunsch an Notion oder eine andere App, und zwar über deine eigenen Claude-Connectors; Issues und Kommentare in Trackern ebenso — Arcade selbst spricht nie mit GitHub, Linear, Jira oder anderen Trackern.
- Eine als Projektnotizen markierte Seite geht nur in den Prompt neuer Claude-Code-Sitzungen in ihrem Ordner — an Claude, wie alles, was du dort schreibst. Welcher Ordner welche Seite hat und die Kopie, die jede Sitzung bekommen hat, liegen im Plugin-Speicher von Claude Code auf diesem Computer; sie werden nicht synchronisiert und gehen nie an Arcades Website. Der Titel der Seite kommt außerdem in die Datei der Sitzung für *Agenten*.
- *Agenten* sieht deine anderen Sitzungen über kleine Dateien in `~/.claude/arcade/agents` — Ordner, Zustand und Karte jeder Sitzung, den Text der Frage oder Bitte um Erlaubnis, auf die sie wartet, mit dem Befehl, sowie ihren Kontext, ihre Kosten und ihre Limit-Fenster. Antworten aus *Agenten* liegen daneben. Sie bleiben auf diesem Computer und gehen nie an Arcades Website; auf einem geteilten Board sehen deine Freunde nur „in Arbeit bei @Name“, wie bisher. In einem git-Ordner enthält die Datei einer Sitzung auch ihren Branch und die Namen geänderter Dateien mit Zeilenzahl — gelesen von git im Ordner dieser Sitzung selbst und nirgendwohin gesendet; Arcade committet nie etwas, setzt nichts zurück und legt nichts in den Stash. Dieselben Dateien enthalten den Anfang von Claudes letzter Antwort in jeder Sitzung, unverändert und ohne Modell übernommen; auch er bleibt auf diesem Computer.
- Die *Review* einer Karte — Namen geänderter Dateien, Zeilenzahlen, Diffs und Commit-Betreffs — bleibt auf diesem Computer: die Zahlen im Plugin-Speicher von Claude Code, die Diffs in `~/.claude/arcade/review` für die letzten 40 Karten. Nichts davon geht an Arcades Website; auf einem geteilten Board sehen andere nur ✓ oder ↩ und den Kommentar, den du geschrieben hast.
- Ein Fehlerbericht enthält deinen Text, die Arcade-Version, wo Arcade geöffnet ist, die Oberflächensprache und das Betriebssystem — sonst nichts; ohne Anmeldung geht er unsigniert raus, und die Website speichert keine Adresse.
- Manche Spiele gehen nur ins Internet, wenn du es willst — zum Beispiel die optionale Umfrage von OpenTTD und seine Schaltfläche *Online Content*.

## Plattformen und Status

Arcade ist in der **Beta**: Die Funktionen stehen, die Arbeit geht an den Details weiter — siehe das [Änderungsprotokoll](CHANGELOG.md).

- Live getestet unter Windows, macOS und Linux.
- Läuft im Terminal, in VS Code und in Claude Desktop.

## Lizenzen

- **Spiele:** Jedes Spiel hat seine eigene freie Lizenz (MIT, GPL, BSD, Apache, Creative Commons und andere) — Lizenztext und Quellcode liegen neben dem Spiel und sind von seiner Karte aus verlinkt.
- **Bücher und Hörbücher:** gemeinfrei; Arcade speichert sie nicht — Bücher kommen von Project Gutenberg und Wikisource, Aufnahmen von LibriVox (archive.org), und zwar in dem Moment, in dem du sie öffnest.
- **Emulatoren und Engines:** JSNES (Apache-2.0), EmulatorJS (GPL-3.0) mit seinen Cores, PrBoom (GPL-2.0), doom-wasm von Cloudflare und Chocolate Doom/Heretic (GPL-2.0), OpenTTD (GPL-2.0), micropolisJS (GPL-3.0 mit zusätzlichen Bedingungen), ScummVM (GPL-3.0-or-later), Stockfish (GPL-3.0) — der Schachcomputer. Der für Sega und Master System genutzte Core Genesis Plus GX ist nur für nichtkommerzielle Nutzung.
- **Im Plugin selbst:** der Emulator JSNES 2.1.0 (Apache-2.0) und drei NES-Homebrew-Spiele zum Offline-Spielen — *Thwaite* und *Concentration Room* von Damian Yerrick (GPL-3.0-or-later) sowie *robotfindskitten* von Damian Yerrick nach dem Spiel von Leonard Richardson (zlib). Die Spiele liegen als Daten in `mod/hooks/roms/`, ihr Quellcode (`.tar.gz`) und die Lizenztexte in `mod/third_party/`.
- **Arcades eigener Code** (Plugin und Website) — **GNU AGPL-3.0** ([LICENSE](LICENSE)), © 2026 Max Arbakov. Du darfst ihn frei nutzen, studieren und ändern. Wenn du eine geänderte Version verbreitest — oder sie als Online-Dienst für andere betreibst —, musst du deinen gesamten Quellcode unter derselben Lizenz veröffentlichen und die Urheberrechtshinweise beibehalten. Komponenten Dritter behalten ihre eigenen Lizenzen. Das Arcade-Logo, zugleich das Symbol des Plugins, fällt nicht unter diese Lizenz: Es darf nur verwendet werden, um auf das Projekt Arcade zu verweisen.

## Projekt unterstützen

Arcade ist kostenlos. Wenn es deine Wartezeiten unterhaltsamer macht, kannst du dem Projekt einen Kaffee spendieren — ganz freiwillig: **[ko-fi.com/agentarcade](https://ko-fi.com/agentarcade)**. Derselbe Link steht unten im Menü `/arcade` (*☕ Projekt unterstützen*) und im Arcade-Fenster. Nichts in Arcade hängt davon ab, und es unterbricht nie ein Spiel.

## Feedback

Einen Fehler gefunden? Am schnellsten geht es direkt in Arcade: **Mehr → 🐞 Fehler melden**. Beschreib, was kaputtgegangen ist, und der Bericht geht direkt an den Autor von Arcade — mit Version, Umgebung, Sprache und Betriebssystem.

Du kannst auch ein [Issue](https://github.com/ArbakovMaxim/agent-arcade/issues) eröffnen — für Fehler und für Ideen. Nenn bitte dein Betriebssystem, deine Claude-Code-Umgebung (Terminal, VS Code oder Desktop) und das Spiel.

Pull Requests sind willkommen. Mit dem Einreichen stimmst du zu, dass dein Beitrag unter AGPL-3.0 lizenziert wird und dass der Autor Arcade auch unter anderen Bedingungen anbieten darf (zum Beispiel unter einer kommerziellen Lizenz).

## Autor

Arcade wird von Max Arbakov entwickelt — [Webstudio Luar](https://www.luar.it.com/en): Websites, mobile Apps und CRM-Systeme.

## Für Entwickler

```
mod/     das Claude-Code-Plugin (Hooks, Panel-Oberfläche, Tests)
site/    die Website auf Cloudflare Workers: Katalog, Arcade-Fenster, Netzwerkräume, Konten, Freunde, Chats, Fehlerberichte
tools/   Build-Helfer: Übersetzungen, heretic-wasm
.github/ GitHub Actions, die doom-wasm, heretic-wasm, OpenTTD und ScummVM für den Browser bauen
```

- Plugin aus dem Repository starten: `claude --plugin-dir ./mod`
- Plugin-Tests: `claude plugin validate ./mod`, dann `claude plugin test` in `mod/`
- Website-Tests: `npm test` in `site/`; Build: `node build.mjs`; das Deployment läuft automatisch aus `main` über Cloudflare Workers Builds.
- Gearbeitet wird in `main`, Pull Requests bitte auch dorthin. Der Standard-Branch `plugin` ist eine Kopie von `main` ohne `site/`, die eine GitHub Action bei jedem Push aktualisiert: Der Plugin-Marketplace lädt ihn statt des ganzen Repositorys.
- Übersetzungen: `node tools/i18n/collect.mjs`, dann `node tools/i18n/check.mjs` — siehe [tools/i18n/README.md](tools/i18n/README.md).

Ausführliche Dokumentation (auf Russisch): [mod/docs/README.ru.md](mod/docs/README.ru.md) — das Plugin, [site/README.md](https://github.com/ArbakovMaxim/agent-arcade/tree/main/site/README.md) — die Website, Spiele hinzufügen und Netzwerkspiel.
