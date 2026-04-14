# Mokkavadder — Jira Workflow Regelwerk

> Referenzdokument für die Organisation aller Mokkavadder-Projekte im Jira-Board (`ULI`).  
> Gilt für manuelle Arbeit **und** für AI-Agenten (Claude Code).

---

## Projektstruktur

| Ebene | Typ | Beschreibung |
|---|---|---|
| Projekt | Epic | Ein App-Projekt oder eine Website (z.B. pickTHEShot, Barista Care) |
| Feature / Thema | Story | Ein größeres Thema innerhalb eines Epics (z.B. Monetarisierung, Marketing) |
| Konkrete Arbeit | Task | Eine einzelne, umsetzbare Aufgabe |
| Teilaufgabe | Sub-task | Unteraufgabe eines Tasks |
| Fehler | Bug | Gemeldeter oder entdeckter Fehler |

---

## Status-Definitionen

| Status | Bedeutung |
|---|---|
| **To Do** | Ticket angelegt, noch nicht angegangen |
| **In Progress** | Wird aktiv bearbeitet — manuell oder durch einen AI-Agenten |
| **In Review** | Umsetzung abgeschlossen — wartet auf Uli's Review und Go |
| **Done** | Von Uli abgenommen, ggf. gemergt und abgeschlossen |

### Wichtig: Nur Uli setzt Tickets auf **Done**.
Agenten setzen maximal auf **In Review** — nie auf Done.

---

## Labels

| Label | Bedeutung |
|---|---|
| `agent` | Task wurde durch einen AI-Agenten (Claude Code) bearbeitet |
| `manual` | Task wurde manuell von Uli bearbeitet |
| `concept` | Konzept wurde in Claude.ai erarbeitet, noch keine Implementierung |

---

## Ticket-Beschreibungs-Template

```
## Ziel
Was soll erreicht werden?

## Kontext / Hintergrund
Was ist der Stand? Warum jetzt?

## Akzeptanzkriterien
- [ ] Kriterium 1
- [ ] Kriterium 2

## Agent-Notizen
(Wird vom Agenten befüllt: Branch-Name, Zusammenfassung der Änderungen, offene Fragen)
```

---

## Agent-Workflow (Claude Code)

Wenn ein AI-Agent einen Task übernimmt, gilt folgender Ablauf:

1. **Ticket auf In Progress setzen** + Label `agent` hinzufügen
2. **Auf Feature-Branch arbeiten** — Branch-Name in Agent-Notizen eintragen
3. **Nach Abschluss**: Agent-Notizen befüllen (Branch, Was wurde gemacht, Offene Punkte)
4. **Ticket auf In Review setzen** — nie auf Done
5. **Uli reviewt**: Code + Ticket → gibt Go
6. **Uli setzt auf Done** nach Merge / Abnahme

### Transition-IDs (Jira `ULI`)

| Ziel-Status | Transition-ID |
|---|---|
| In Progress | `21` |
| In Review | `2` |
| To Do | `11` |
| Done | `31` |

---

## Konzept-Tickets (Claude.ai)

Manche Tickets werden zunächst nur als Platzhalter angelegt und erst ausgearbeitet, wenn das Thema dran ist. Erkennbar an:

- Status: **To Do**
- Beschreibung enthält: *„Noch nicht ausdetailliert"*
- Label: `concept` (nach Konzept-Session)

Nach einer Konzept-Session mit Claude.ai:
- Status → **In Progress**
- Konzept-Dokument wird als MD-Datei erstellt und verlinkt
- Konkrete Sub-tasks oder neue Tasks werden abgespalten

---

## Epics im Projekt ULI

| Key | Epic |
|---|---|
| ULI-1 | pickTHEShot App |
| ULI-2 | Barista Care App |
| ULI-3 | Garden Workout App |
| ULI-4 | Mokkavadder Homepage |
| ULI-5 | tr.ai.ner App |

---

*Zuletzt aktualisiert: April 2026*
