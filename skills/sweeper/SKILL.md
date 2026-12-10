---
name: sweeper
description: Kommentare im aktuellen Diff oder in genannten Dateien nach den Kommentar-Regeln des Plugins aufräumen — Agent comment-sweeper löscht, was die Regeln nicht erlauben, und markiert Code, der statt eines Kommentars umgebaut werden muss; danach werden die Markierungen behoben. Aufruf mit /no-comments:sweeper, optional mit Dateien oder Pfaden.
argument-hint: "[Dateien oder Pfade; leer = Diff gegen den Basis-Branch]"
disable-model-invocation: true
---

# Kommentare aufräumen

Grundlage sind allein die Plugin-Regeln von `no-comments` („Comments and Doc Comments“). Sie stehen in jeder Session und
in jedem Subagent im Kontext. Kommentar-Regeln des Projekts haben Vorrang. Dieser Skill wiederholt die Regeln nicht.

## Umfang

$ARGUMENTS, sonst der aktuelle Diff gegen den Basis-Branch inklusive Arbeitsbaum
(`origin/HEAD`, sonst `main`, sonst `master`).

## Ablauf

1. **Agent starten:** `subagent_type: no-comments:comment-sweeper` mit dem Umfang. Die Regeln nicht im Prompt
   wiederholen.
2. **Bericht prüfen,** gegen den Diff des Agents:
   - Zurückweisen: Änderungen an Anwendungscode, Dateien außerhalb des Umfangs, gelöschte Kommentare,
     die eine Projekt-Regel verlangt, falsch begründete `MUST KILL`.
   - Einen Kommentar nur wiederherstellen, wenn eine Ausnahme der Regeln exakt greift und das belegt ist.
     Ist ein Fall unklar, bleibt er gelöscht.
   - Behalten eines `IMPORTANT`- oder `do not remove`-Kommentars nur nach eigener Prüfung des Symbols
     und seiner Historie.
   - Bei zurückgewiesenem Ergebnis: Änderungen des Agents verwerfen, einmal mit benanntem Fehler neu
     starten. Scheitert auch der zweite Lauf, abbrechen und offen berichten.
3. **`MUST KILL` beheben:** Einfache Fälle direkt (toten Pfad löschen, Parameter entfernen, echte API
   nutzen, umbenennen, Methode extrahieren). Braucht ein Fall einen echten Umbau, zuerst eine kurze
   Skizze für alle betroffenen Stellen, dann die kleinste Behebung an der Ursache im Umfang. Keine
   Symptom-Guards. Liegt die Ursache außerhalb des Umfangs, die kleinste Behebung im Umfang machen und
   den Rest offen berichten.
4. **Einschränkungs-Kommentare** (`do not remove`, `Wortlaut nicht ändern`, `vorher mit X sprechen`):
   Die günstigste Absicherung im Umfang anbieten — Typ, Laufzeitprüfung, Test oder Analyzer-Regel —
   und auf Freigabe warten. Freigegeben: absichern, dann Kommentar löschen. Sonst löschen und die
   Einschränkung als offen berichten.
5. **Prüfen:** Build und betroffene Tests laufen grün.
6. **Bericht:** Anzahl gelöschter Kommentare, wiederhergestellte Kommentare, Neustarts des Agents,
   behobene `MUST KILL`, Absicherungs-Angebote und umgesetzte Absicherungen, offene Einschränkungen
   und sonstige offene Arbeit.
