## Wie man ein starkes Passwort mit 20-seitigen Würfeln und zufallsgesteuerten Wortlisten würfelt

Hier ist das nicht ganz geheime Rezept für starke Passphrasen: ein zufälliges Element wie Würfel, eine lange Liste von Wörtern und Mathe. Und solange man die ersten beiden hat, kümmert sich die dritte um sich selbst. Alles zusammengenommen ergibt das Diceware, eine einfache, aber leistungsstarke Methode zur Erstellung einer Passphrase, deren Erraten selbst der anspruchsvollste Computer mindestens Tausende von Jahren dauern könnte. 

Kurz gesagt, bei der Dikeware wird eine Reihe von Würfeln geworfen, um eine Zahl zu erhalten, und diese Zahl dann mit einem entsprechenden Wort auf einer Wortliste verglichen. Man wiederholt den Vorgang dann einige Male, um eine Passphrase zu erstellen, die aus mehreren Wörtern besteht. 

Im Jahr 2016 brachte die EFF eine Reihe von Wortlisten auf den Markt, die mit fünf sechsseitigen Würfeln verwendet werden können, um starke Passphrasen zu erzeugen. In diesem Jahr erhöhen wir unser Spiel. Auf der Dragon Con 2018 in Atlanta wird die EFF am Labor Day-Wochenende neue Wortlisten testen, die für drei 20-seitige Würfel optimiert sind. Da es sich bei der Dragon Con größtenteils um eine Fantasy- und Science-Fiction-Konvention handelt, haben wir außerdem vier neue Wortlisten erstellt, die aus von Fans erstellten Wikia-Seiten für Star Trek, Star Wars, Game of Thrones und Harry Potter stammen.

Wenn Sie auf der Dragon Con sind, besuchen Sie unseren Tisch im zweiten Stock des Hilton Atlanta. EFF und Access Now arbeiten zusammen, um den Leuten beizubringen, wie man Passwörter mit riesigen 20-seitigen Würfeln erstellt. Die Teilnehmer werden auch dazu ermutigt, Sätze oder kleine Geschichten zu schreiben, in denen die Wörter verwendet werden, um sich an ihre Passphrasen zu erinnern. Teilnehmer, die erfolgreich eine starke Passphrase erstellen, erhalten ein Geschenk (solange der Vorrat reicht).

## Wir geben auch die Wortlisten und das Passwort-Tabellenblatt online frei, damit die Leute zu Hause mitspielen können:

- Game of Thrones [[PDF](https://www.eff.org/files/2018/08/29/gameofthrones_8k_3column.pdf)] [[TXT](https://www.eff.org/files/2018/08/29/gameofthrones_8k-2018.txt)]
- Star Trek [[PDF](https://www.eff.org/files/2018/08/29/memory-alpha_8k_3column.pdf)] [[TXT](https://www.eff.org/files/2018/08/29/memory-alpha_8k_2018.txt)]
- Star Wars [[PDF](https://www.eff.org/files/2018/08/29/starwars_8k_3columns.pdf)] [[TXT](https://www.eff.org/files/2018/08/29/starwars_8k_2018.txt)]
- Harry Potter [[PDF](https://www.eff.org/files/2018/08/29/harrypotter_8k_3column.pdf)] [[TXT](https://www.eff.org/files/2018/08/29/harrypotter_8k_3column-txt.txt)]
- Fandom Passphrase Worksheet [[PDF](https://www.eff.org/files/2018/08/29/fandom_diceware_worksheet.pdf)]
> (Hinweis: Alle Marken innerhalb der Wortliste sind Eigentum der jeweiligen Markeninhaber, die nicht mit der Electronic Frontier Foundation verbunden sind und diese Passwörter weder unterstützen noch billigen).

## Wie Wir die Wortlisten erstellt haben
Eine Diceware-Passphrase ist nur eine Reihe seltener und ungewöhnlicher Wörter, die sich Menschen leicht merken können, aber für Computer schwer zu erraten sind. Als wir uns daran machten, Fandom-spezifische Wortlisten zu erstellen, waren wir nicht sicher, wo wir einzigartige, aber relevante Wörter sammeln sollten. Offizielle Enzyklopädien für Star Trek und Star Wars hatten nur Hunderte von Einträgen - nicht annähernd so viele wie die Tausende von möglichen Würfeln mit drei 20-seitigen Würfeln.

Also begannen wir, uns die FANDOM-Wikia-Seiten für verschiedene Science-Fiction- und Fantasy-Universen anzusehen. Zuerst versuchten wir, die einzigartigen Seitentitel für Abschnitte wie Memory Alpha und Wookieepedia zu verwenden. Wir konnten zwar leicht genug Wörter für Wortlisten sammeln, aber zu viele der Wörter waren komplizierte, obskure Namen oder Wörter aus fiktiven Sprachen. Sie wären für die meisten Fans zu schwer zu merken gewesen - und die Einprägsamkeit ist eines der Hauptmerkmale der Diceware-Technik.

Stattdessen beschränkten wir uns auf einige der beliebtesten Seiten für verschiedene Fandoms, wie z.B. die Beschränkung auf die wichtigsten Star Wars-Filme, eine Auswahl von Star Trek-Folgen aus der Originalserie und Discovery, die Harry Potter-Bücher und einige wenige Episoden aus jeder Staffel von Game of Thrones. Dann filterten wir den Text jeder Seite auf die einzelnen Wörter. Das Ergebnis ist, dass unsere Wortlisten zumeist aus normalen englischen Wörtern bestehen, die einen deutlichen Geschmack des entsprechenden Fandoms haben.

Jede Wortliste besteht aus 4.000 eindeutigen Wörtern, die einmal wiederholt werden, um den möglichen 8.000 Ergebnissen der drei 20-seitigen Würfel zu entsprechen.

## Die Mathematik
Für diese Methode ist es wichtig, sorgfältig erstellte Wortlisten zu verwenden. Es ist auch wichtig, dass der Benutzer die Wörter nach der Auswahl nicht mehr ändert oder neue Wörter einführt, weil ihm die ursprünglichen Wörter nicht gefallen. Dieser Prozess beruht auf Zufälligkeit - sobald also einige Wörter auf der Liste über andere priorisiert oder während des Generierungsprozesses geändert werden, beginnt die mathematische Analyse zu zerfallen.

Um zu sehen, warum, müssen wir verstehen, wie man die Sicherheit einer Passphrase analysiert.

Nehmen wir an, ein Angreifer, der versucht, unsere Passphrase zu knacken, kennt die von uns verwendete Methode (in diesem Fall eine bestimmte Fandom-Wortliste und drei 20-seitige Würfel). Wir nehmen auch an, dass der Angreifer den effektivsten Angriff für diese bestimmte Methode verwenden wird. Für unsere Methode bedeutet das, dass er alle Wortkombinationen der Wortliste ausprobiert, anstatt beispielsweise jede einzelne Buchstabenkombination auszuprobieren.

Angenommen, der Angreifer weiß, dass sich unsere Passphrase aus Wörtern einer bestimmten Liste zusammensetzt, dann wird die Sicherheit einer Passphrase davon bestimmt, wie viele Möglichkeiten es gibt. In unseren Wortlisten gibt es 4000 Wörter, und wir wählen fünf davon aus, so dass die Anzahl der Möglichkeiten 4000 mal 4000 mal 4000 mal 4000 mal 4000 ist, was etwa 1018 Möglichkeiten entspricht. Etwa 1018 bis 1024 ist für die meisten Menschen eine gute Zahl, die man anstreben sollte. Die einfachste Möglichkeit, diese Zahl zu erhöhen, ist das Hinzufügen eines weiteren Wortes zur Passphrase mit der gleichen Würfelmethode.

Wie lange wird es in der Praxis dauern, bis ein Angreifer dieses Passwort knacken kann? Diese Zahl hängt davon ab, wie schnell der Computer ist. Bei Verwendung eines Desktop-Computers können Computer heute etwa 15 Millionen Passwörter pro Sekunde ausprobieren. Der schnellste Supercomputer der Welt kann etwa 92 Billionen Passwörter pro Sekunde ausprobieren.

Wenn man davon ausgeht, dass der Angreifer eine Kopie der von Ihnen verwendeten Wortliste hat und über einen Computer verfügt, der 15 Millionen Passwörter pro Sekunde ausprobieren kann, würde er über zweitausend Jahre brauchen, um jede mögliche Kombination auszuprobieren, wobei er das Passwort im Durchschnitt in etwas mehr als tausend Jahren knacken würde.

Der schnellste Supercomputer der Welt könnte dasselbe Passwort in durchschnittlich anderthalb Stunden knacken, aber keine Sorge: Wenn man dem Passwort zwei weitere Wörter hinzufügt, erhöht sich diese Zeit selbst für den schnellsten Supercomputer auf fast dreitausend Jahre.

Die vollständige Liste der EFF-Panels auf der Dragon Con finden Sie hier. 

Quelle: https://www.eff.org/deeplinks/2018/08/dragon-con-diceware & https://ssd.eff.org/en/blog/how-roll-strong-password-20-sided-dice-and-fandom-inspired-wordlists



