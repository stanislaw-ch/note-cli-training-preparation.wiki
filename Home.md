# Aufbau von note-cli

`note-cli` ist ein kleines Python-Programm für Notizen. Der Code liegt
im Ordner `note_cli/`. Die Datei `__main__.py` startet das Programm und
verarbeitet die Befehle.

- `note add <text>` speichert eine Notiz.
- `note list` zeigt die gespeicherten Notizen mit ihrem Hash an.
- `note delete <hash>` löscht eine Notiz mit diesem Hash.

Jede Notiz liegt als Textdatei in `.notes/db/`. Der Dateiname ist
der SHA-256-Hash des Textes. Der Ordner `.notes/` steht in `.gitignore`,
damit persönliche Notizen nicht ins Repository kommen.

Auf `main` gibt es `note add` und `note list`. Der Branch
`feature/delete` startet beim Commit `Implement note add` und enthält
`note delete`. Die Website liegt auf dem Branch `gh-pages`.