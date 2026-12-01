# Plenum-Umfrage

Teilnehmende bringen 15 Fragen per Drag-and-drop in eine Reihenfolge. Die Stimmen werden summiert, und du siehst live die Gesamtrangfolge.

## In 4 Schritten online

1. **Supabase-Projekt anlegen** (supabase.com, Free Tier). Dann *SQL Editor → New query*, den Inhalt von `setup.sql` einfügen, vorher `HIER-DEIN-ADMIN-PASSWORT` ersetzen, *Run*.
2. **Zugangsdaten eintragen.** In Supabase unter *Project Settings → API* die *Project URL* und den *anon / publishable key* kopieren. In `index.html` ganz oben bei `CONFIG` eintragen (`SUPABASE_URL`, `SUPABASE_ANON_KEY`). Der Key darf öffentlich sein, die Daten sind über die SQL-Funktionen geschützt.
3. **Fragen eintragen.** In `index.html` die Liste `QUESTIONS` austauschen.
4. **GitHub Pages.** Neues Repo (z. B. `umfrage`), `index.html` hochladen, *Settings → Pages → Branch: main / root*. Die App liegt dann unter `https://rosaldinio.github.io/umfrage/`.

## Benutzung

- **Teilnehmende:** Link oder QR-Code öffnen, ranken, abschicken. Pro Gerät einmal pro Runde.
- **Admin:** `…/umfrage/#admin`, Passwort eingeben. Dort: Live-Ergebnis, QR-Code, CSV-Export, **Umfrage zurücksetzen**.
- **Reset:** löscht alle Stimmen und startet eine neue Runde, danach kann jede Person wieder abstimmen.

## Wertung

Platz 1 einer Person = 1 Punkt, Platz 15 = 15 Punkte. Die Punkte aller Teilnehmenden werden pro Frage addiert. **Niedrigste Summe = Platz 1** der Gesamtrangfolge.

## Demo-Modus

Solange in `CONFIG` keine Supabase-Daten stehen, läuft alles lokal im Browser (Admin-Passwort: `admin`, mit Button für Testdaten). Ideal zum Ausprobieren, aber nicht fürs Plenum.
