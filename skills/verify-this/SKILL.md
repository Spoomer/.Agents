---
name: verify-this
description: Eine Behauptung über eine Änderung mit frischen, wiederholbaren Belegen prüfen — falsifizierbar formulieren, Baseline und neuen Stand unter gleichen Bedingungen messen, Rohdaten vergleichen und genau ein Urteil fällen (VERIFIED, NOT VERIFIED, INCONCLUSIVE). Nutze sie bei "prüf das", "beweis, dass es geht", "hat das den Fehler behoben", "ist das schneller", "zeig mir den Beleg" und wenn ein grüner Test das sichtbare Verhalten noch nicht belegt.
---

# Behauptung prüfen

Prüfen heißt nicht zusammenfassen. Eine konkrete Behauptung wird mit wiederholbaren Belegen bestätigt
oder widerlegt. Vage Behauptungen („der Code ist sauberer“) erst in eine messbare umformulieren lassen.

## Ablauf

1. **Behauptung falsifizierbar formulieren:** Bedingung, Messgröße, Schwelle. Beispiel: „Nach dem Fix
   liefert `GET /api/basket/{id}` für einen leeren Warenkorb 200 statt 500.“
2. **Kleinste Oberfläche wählen,** die die Behauptung widerlegen kann:
   - Code-Verhalten: gezielter Unit- oder Integrationstest, kleines Repro-Skript.
   - API: HTTP-Request gegen den lokalen Dienst, Response-Diff.
   - UI: claude-in-chrome oder Playwright-MCP, Screenshot, Accessibility-Snapshot, Console- und
     Netzwerk-Log.
   - Performance: Zeitmessung auf derselben Maschine mit Warmup und mehreren Läufen (BenchmarkDotNet,
     Lighthouse, Ausführungsplan bei SQL).
   - Build und Tests als Beleg: Agent `build-test`.
3. **Baseline vom alten Stand:** Merge-Base, Parent-Commit oder der vorhandene Fehler-Repro. Den alten
   Stand als eigenen Worktree unter `%TEMP%` auschecken, nie den Arbeitsbaum umschalten. Lässt sich
   die Baseline nicht bauen oder starten, ist das Urteil `INCONCLUSIVE`, nicht geraten.
4. **Neuen Stand messen** mit demselben Befehl, denselben Daten, demselben Warmup, derselben Umgebung.
5. **Rohdaten vergleichen:** Zahlen, Responses, Screenshots, Testausgaben. Nicht die eigene
   Beschreibung davon.
6. **Genau ein Urteil.**

## Ablage

Artefakte nach `%TEMP%\verify-this\<kurzname>\` (`claim.md`, `baseline\`, `treatment\`,
`verdict.md`). Enthalten sie Kundendaten, Secrets oder Request-Bodies mit personenbezogenen Daten, nur
den minimalen Beleg inline zeigen und nichts auf Platte schreiben. Worktrees und gestartete Prozesse
danach entfernen.

## Urteil

- `VERIFIED`: Baseline und neuer Stand unterscheiden sich in der vorhergesagten Richtung, um die
  Schwelle, ohne erkennbare Störgröße.
- `NOT VERIFIED`: Verhalten unverändert, in die falsche Richtung oder unter der Schwelle.
- `INCONCLUSIVE`: keine gültige Baseline, verrauschtes Signal, fehlgeschlagene Messung oder ein
  Umgebungsunterschied, der den Vergleich entwertet.

## Antwort

```text
VERIFIED | NOT VERIFIED | INCONCLUSIVE
Behauptung: <falsifizierbare Behauptung>

Belege:
<Messgröße/Artefakt>: baseline=<…>, neu=<…>, delta=<…>, schwelle=<…>

Begründung:
<ein Absatz: welche Belege, welche Störgrößen>
```

Ein negatives Ergebnis nicht weichzeichnen. Ein klares `NOT VERIFIED` ist wertvoll.
