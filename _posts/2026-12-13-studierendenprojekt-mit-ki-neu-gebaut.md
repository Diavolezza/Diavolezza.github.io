---
layout: post
title: "Ein altes Studierendenprojekt mit KI neu gebaut"
description: "CreepSmash, ein Tower-Defense-Spiel aus dem Informatikprojekt 2 von 2008, als iOS-App mit Claude neu gebaut: was die KI gut gemacht hat, wo ich eingreifen musste und wo die Grenzen liegen."
lang: de
categories: [de]
tags: [ki, swift, ios, gamedev, creepsmash]
translation: /blog/2026/rebuilding-a-student-project-with-ai/
published: false
---

## Ausgangslage

Die KI hat bei diesem Projekt den ganzen Code geschrieben. Meine Arbeit waren Entscheidungen, Spielgefühl und Tests mit echten Menschen. Gehakt hat es vor allem an Stellen, die man nur auf echten Geräten, mit echten Mitspielern und im Umgang mit Apple sieht. Der Code selbst war selten das Problem.

Im Sommersemester 2008 haben zehn Studierende in meinem Kurs *Informatikprojekt 2* an der HFT Stuttgart ein Tower-Defense-Spiel für mehrere Spieler gebaut: CreepSmash. Es bestand aus einem Java-Client und einem eigenen Server. Beide tauschten Textnachrichten über TCP aus, gestartet wurde der Client per Java Web Start. Wer Creeps zum Gegner schickt, erhöht sein Einkommen. Wer zu viele durchlässt, scheidet aus.

Es war das erfolgreichste Spiel in 20 Jahren Informatikprojekt 2. Aus meiner Sicht macht es bis heute großen Spaß.

Im Herbst 2026 habe ich das Spiel mit Claude als App für iPhone, iPad und Mac neu gebaut, in Swift und ohne eigenen Server. Die wichtigsten Stationen zeigt die Tabelle.

| Datum | Stand |
| --- | --- |
| 5. Oktober 2026 | Erster Commit mit Spielkern samt Tests, Computergegner, 6 Karten, Tönen und Logo. Am Nachmittag spielten zwei Geräte im lokalen Netz gegeneinander |
| 13. Oktober 2026 | 3 bis 4 Spieler im lokalen Netz, mit Übergabe, wenn der Gastgeber geht |
| 22. Oktober 2026 | Version 1.0 bei Apple eingereicht |
| Anfang November 2026 | 1.0 im App Store, danach Bestenlisten und Erfolge in Game Center |
| 2. Dezember 2026 | Version 1.1: online spielen über Game Center, 2 bis 4 Spieler |

Das Projekt umfasst rund 70 Commits, etwa 16.500 Zeilen Swift, 129 automatische Tests und 2.700 Zeilen Python für Grafiken, Töne, Karten und die App-Store-Einrichtung. Bei allen 49 Commits im [öffentlichen Repository](https://github.com/Diavolezza/CreepSmashIOS) ist Claude als Co-Autor eingetragen.

Ich habe keine Zeile Code geschrieben und kaum welchen gelesen. Die Commits verteilen sich auf 26 Tage in gut neun Wochen. Meine eigene Zeit war deutlich geringer. Oft lief die Arbeit nebenher: Claude baute und testete, während ich an anderen Dingen saß.

## Claudes Stärken

### Neu gebaut statt übersetzt

Claude hat den Java-Code nicht Zeile für Zeile nach Swift übertragen. Es hat aus dem Original die Regeln und Werte herausgezogen und in einer Spezifikation festgehalten: was übernommen wird und wo die neue Version bewusst abweicht. Ein Beispiel sind 500 statt 200 Credits zum Start, weil die Eröffnung zu zäh war.

Die Architektur ist eine andere als 2008. Statt eines zentralen Servers läuft ein deterministischer Spielkern ohne Oberfläche auf jedem Gerät. Die Geräte tauschen nur Eingaben aus und rechnen im Gleichschritt (Lockstep). Abweichungen werden über Prüfsummen erkannt. Diese Entscheidung hat sich dreimal ausgezahlt: fürs Netzwerkspiel, für gespeicherte Spiele (gespeichert werden nur Startwerte und Eingaben, beim Fortsetzen wird nachgespielt) und für die Tests.

Den Vorschlag dazu hat Claude gemacht, nicht ich.

### Tempo am Anfang

Der erste Commit enthielt schon einen spielbaren Kern mit Tests, einen Computergegner, sechs Karten, Töne und ein Logo. Wenige Stunden später spielten zwei Geräte im lokalen Netz gegeneinander. Eine Woche danach ging es zu dritt und zu viert. Verschwindet der Gastgeber mitten im Spiel, übernimmt ein anderer Spieler.

### Auch das Drumherum

Das Original steht unter GPLv3. Diese Lizenz gilt als unvereinbar mit dem App Store. Deshalb sollte nichts aus dem Original in die App. Claude hat für alle Grafiken, Soundeffekte, die Musik, die Karten und das App-Icon Python-Skripte geschrieben, die sie erzeugen. Alles ist damit reproduzierbar und steht unter MIT-Lizenz.

Dazu kamen Dinge, die ich nicht erwartet hatte:

- Claude hat die Herkunft vom Original über eine Version von 2011 bis zum Nachfolger CreepTD nachverfolgt. Dessen Starter hat es ausdrücklich nicht dekompiliert, weil die Lizenz das verbietet.
- Ein Skript startet zwei bis vier Simulatoren, die gegeneinander spielen, auch mit einem Gastgeber, der nach 25 Sekunden geht. Die Store-Screenshots in Deutsch und Englisch entstehen ebenfalls per Skript.
- Die 9 Bestenlisten und 39 Erfolge in Game Center hat Claude zweisprachig und mit Bildern über die API von App Store Connect angelegt, nicht ich per Hand.
- Die App schreibt im Testbuild ein Netzwerkprotokoll. Claude hat daraus Rundlaufzeiten, Wartezeiten und Datenmengen je Runde ausgewertet. In allen Online-Runden ab Mitte November hat ein Gerät höchstens 0,2 Sekunden auf Pakete gewartet.

Am meisten überrascht hat mich, wie schnell das Spiel samt Grafiken entstand und wie schnell es stabil lief. Meine Zeit floss vor allem in die Optik. Daran habe ich viel gefeilt, allerdings nur über Claude. Außerdem habe ich Ideen weiterverfolgt.

## Meine Eingriffe

### Spielgefühl

Die ersten Computergegner schickten vor allem Massen kleiner Creeps. Das war regelkonform, aber langweilig. Nach meiner Rückmeldung sparen sie jetzt für starke Wellen, die zur Abwehr des Gegners passen. In der Stufe „Schwer“ greifen sie gezielt den Spieler mit der schwächsten Abwehr an.

Ähnlich beim Tempo. Im Original kam alle 15 Sekunden Einkommen. Bei 15, 10 und 8 Sekunden dauert ein Spiel zwischen gleich starken Gegnern etwa 19, 13 und 11 Minuten. Das konnte Claude simulieren. Ob sich 8 Sekunden gut anfühlen, musste ich selbst spielen.

Auch viele Regeln für das Netzwerkspiel stammen aus solchen Abwägungen. Wenn der Gastgeber weg ist, übernimmt ein anderer Spieler, statt die Runde für alle zu beenden. Wer pausiert, scheidet nach zwei Minuten aus.

### Fachliches Urteil

Nach jedem Spiel bewertet die App die Abwehr der Spieler mit Begriffen aus der Green IT. Eine frühe Kennzahl war „Kosten je 1.000 Abwehr“. Claude hatte sie korrekt umgesetzt, sie war aber fachlich unbrauchbar. Sie hing davon ab, wie stark der Gegner angriff. Überrannte Verlierer sahen dadurch besonders sparsam aus. Effizienz kann man nur bei gleichem Service-Level vergleichen. Das musste ich erkennen und begründen, bevor es eine bessere Kennzahl gab.

### Robustheit als Regel

In einer Testversion stürzte die App auf der Bestenlisten-Seite ab. Game Center lieferte Einträge ohne Datum, obwohl das Datum in der Swift-Schnittstelle nicht als optional deklariert ist. Danach habe ich eine feste Regel vorgegeben: Postels Gesetz. Alles, was von außen kommt (andere Geräte, Game Center, gespeicherte Dateien), wird geprüft und nie ungeprüft verwendet.

Lang erklären musste ich die Regel nicht. Postels Gesetz ist ein semantischer Anker: ein etablierter Begriff, hinter dem das Sprachmodell ein ganzes Konzept kennt. Statt ein gewünschtes Verhalten ausführlich zu beschreiben, nenne ich nur den Anker. Den Rest weiß die KI. Eine Sammlung solcher Anker, Postels Gesetz eingeschlossen, pflegt die LLM Coding Community unter [Semantic Anchors](https://llm-coding.github.io/Semantic-Anchors/de/).

Seitdem wendet Claude die Regel durchgängig an. Namen von anderen Geräten werden gekürzt, bei übergroßen Nachrichten wird die Verbindung getrennt, unplausible Spieleinstellungen werden abgelehnt. Die KI hält sich zuverlässig an eine Regel, wenn sie einmal ausgesprochen ist. Die Regel selbst kam aber von mir.

### Echte Geräte, echte Menschen

Game Center lässt sich nicht im Simulator testen. Man braucht echte Geräte mit zwei verschiedenen Konten, also eine zweite Person. Bei den ersten Versuchen traten Fehler auf, die kein automatischer Test gefunden hatte:

- Eine Runde wurde nie bereit, weil Game Center noch auf einen Spieler wartete.
- Ein Spiel stand 84 Sekunden bei Tick 1.
- Bei der eingeladenen Mitspielerin lief das Spiel, aber die Mehrspieler-Seite blieb davor stehen. Sie hatte sich geöffnet, während der Game-Center-Bildschirm noch schloss.

Den dritten Fehler sieht man nur auf dem zweiten Gerät. Claude hat ihn aus meiner Beschreibung und dem Protokoll schnell behoben, finden musste ihn ein Mensch. Bei einem späteren Test mit einem Bekannten in 600 km Entfernung verbanden sich alle fünf Runden: per Einladung, mit zufälligen Gegnern, per Code und als Revanche.

### Apple

Zwei Lehren kamen aus dem Umgang mit Apple selbst. Bei Version 1.0.4 waren die Game-Center-Einträge nicht Teil der Einreichung. Die App ging live und meldete „Game Center nicht erreichbar“. Seitdem prüfen wir vor jeder Einreichung den Entwurf. Außerdem hat Claude Anleitungen für Apples Spiele-App aus dem Gedächtnis beschrieben. Die stimmten nicht. Inzwischen holt Claude zuerst ein Bildschirmfoto vom Gerät und führt mich dann Schritt für Schritt.

### Entscheidungen, die mir keiner abnimmt

Ob alle Original-Assets ersetzt werden, ob der Name markenrechtlich frei ist, ob ich als Privatperson oder als Firma im App Store auftrete und wann eine Version erscheint: Claude hat recherchiert und Möglichkeiten vorgeschlagen. Entschieden habe ich.

### Ein Umweg

Ich wollte, dass die App möglichst wenig Energie verbraucht. Nach einer der Änderungen dafür ruckelte das Spiel ab und zu und war nicht mehr schön spielbar. Ich hätte mir gewünscht, dass wir diesen Weg früher aufgeben. Bei einem Spiel kommt es vor allem auf das Spielgefühl an.

## Grenzen

Die Grenzen lagen fast nie beim Programmieren. Sie lagen dort, wo Wissen aus Erfahrung, Zugang zur echten Welt oder Verantwortung gefragt war.

1. Claude kennt Apples Schnittstellen nur aus der Dokumentation. Was dort nicht steht, findet es erst durch Ausprobieren auf dem Gerät. Ein Beispiel: Bei Bestenlisten-Einträgen von Game Center leitet ein internes Objekt die Abfragen weiter. Deshalb liefert die übliche Prüfung, ob eine Eigenschaft vorhanden ist, „nein“. Gefunden haben wir das erst mit einem Entwickler-Build auf meinem iPhone.
2. Claude hat kein Gefühl fürs Spiel. Simulationen liefern Spieldauern und Gewinnquoten. Ob ein Spiel Spaß macht, lässt sich daraus nicht ablesen.
3. Claude hat keinen Zugang zur Welt. Ein zweites Game-Center-Konto, echte Verbindungen übers Internet und die Prüfung durch Apple lagen bei mir. Die KI kann Protokolle hervorragend auswerten, aber jemand muss spielen.
4. Lizenz, Markenrecht, Datenschutz und der Auftritt im App Store sind Fragen der Verantwortung. Hier kann die KI zuarbeiten, entscheiden muss ein Mensch.

Meine Rolle hat sich dadurch verschoben. Ich habe nicht programmiert. Ich habe entschieden, getestet und Regeln aufgestellt. Das ähnelt eher der Arbeit eines Product Owners mit einem sehr schnellen, sehr fleißigen Team als dem Programmieren, wie ich es kenne.

Für die Lehre ziehe ich daraus eine klare Folgerung. 2008 haben zehn Studierende ein Semester lang an CreepSmash gearbeitet. Code schreiben muss heute niemand mehr, Grafiken und Töne ebenso wenig. Lernen müssen Studierende, klar zu spezifizieren und die Ergebnisse genau und Abschnitt für Abschnitt zu prüfen.

Ich würde es wohl wieder so machen. Bewährt hat sich auch das Vorgehen in kleinen Schritten: eine Version ausprobieren, Rückmeldung geben, verbessern lassen.

CreepSmash ist kostenlos, ohne Werbung und ohne Tracking im [App Store](https://apps.apple.com/de/app/creepsmash/id6825708987). Der Quellcode liegt auf [GitHub](https://github.com/Diavolezza/CreepSmashIOS).
