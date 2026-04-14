# AGENTS.md — Mokkavadder Projekt-Regeln für AI-Agenten

> Diese Datei wird von AI-Agenten (Claude Code) beim Start automatisch eingelesen.  
> Sie definiert verbindliche Regeln für die Arbeit in Mokkavadder-Projekten.

---

## Jira-Pflicht

Jeder Task, an dem du arbeitest, **muss** im Jira-Board `ULI` auf `mokkavadder.atlassian.net` nachvollziehbar sein.

### Cloud-ID
```
d79f0c18-4f4e-4fdc-a89e-8b87023d8c15
```

### Pflichtschritte bei jeder Arbeit

1. **Vor Beginn**: Ticket auf **In Progress** setzen (Transition-ID: `21`) + Label `agent` hinzufügen
2. **Während der Arbeit**: Auf einem Feature-Branch arbeiten (nie direkt auf `main`)
3. **Nach Abschluss**:
   - Feld "Agent-Notizen" im Ticket befüllen:
     - Branch-Name
     - Kurze Zusammenfassung was geändert wurde
     - Offene Punkte / Fragen an Uli
     - Speicherort der Ergebnisse (Dateipfade, Repo-Pfade, Links)
   - **Uli als Assignee setzen** (Account-ID: `712020:53a3e33a-f9b5-4f5a-942c-7330b80e7031`)
   - Ticket auf **In Review** setzen (Transition-ID: `2`)
4. **Niemals**: Ticket auf **Done** setzen — das ist Ulis Aufgabe nach dem Review

---

## Status-Transition-IDs (Jira ULI)

| Ziel | ID |
|---|---|
| In Progress | `21` |
| In Review | `2` |
| To Do | `11` |
| Done | `31` ← **nur Uli** |

---

## Branch-Konvention

```
feature/ULI-{ticket-nummer}-{kurze-beschreibung}
```

Beispiele:
- `feature/ULI-12-barista-care-translations`
- `feature/ULI-6-picktheshot-monetarisierung`

---

## Labels

Setze immer das Label `agent` wenn du ein Ticket bearbeitest oder erstellst.

---

## Neue Tickets anlegen

Wenn du im Verlauf deiner Arbeit neue Tasks identifizierst:
- Lege sie als **Sub-task** oder **Task** im Projekt `ULI` an
- Weise sie dem passenden Epic zu
- Verwende das Standard-Template:

```
## Ziel
Was soll erreicht werden?

## Kontext / Hintergrund
Warum ist das nötig?

## Akzeptanzkriterien
- [ ] ...

## Agent-Notizen
Branch: 
Änderungen: 
Offene Fragen: 
```

---

## Epics (Referenz)

| Key | Epic |
|---|---|
| ULI-1 | pickTHEShot App |
| ULI-2 | Barista Care App |
| ULI-3 | Garden Workout App |
| ULI-4 | Mokkavadder Homepage |
| ULI-5 | tr.ai.ner App |

---

## Stack-Konventionen

- **iOS Apps**: SwiftUI, MVVM
- **Website**: Astro, gehostet auf netcup
- **Sprache im Code**: Englisch
- **Sprache in Tickets / Kommentaren**: Deutsch

---

*Mokkavadder — Kick out the Chairs.*
