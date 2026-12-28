# Vaultwarden



Vaultwarden ist ein Server für Passwortsafes, der mit den offiziellen Apps und Browser-Erweiterungen von Bitwarden zusammenarbeitet. Er ist eine unabhängige Neuentwicklung in Rust und braucht deutlich weniger Ressourcen als der offizielle Server. Die Einträge werden auf den Geräten verschlüsselt; der Server sieht nur verschlüsselte Daten.

## Links

- **Homepage:** https://github.com/dani-garcia/vaultwarden/wiki (das Projekt hat keine eigene Website)
- **Quellcode:** https://github.com/dani-garcia/vaultwarden
- **Lizenz:** AGPL-3.0

## Im Kurs

Erster Dienst in [[Kapitel 1/Der erste Dienst]] und [[Kapitel 2/Der erste Dienst]], eigene Anmeldung (keine Anbindung an Authentik ([[Dienste/Authentik]])).

## Pro

- Ausgereifte Apps für alle Plattformen (die von Bitwarden)
- Unter 100 MB Arbeitsspeicher, SQLite, ein Container
- Ende-zu-Ende-verschlüsselt: Ein Einbruch in den Server gibt die Passwörter nicht im Klartext preis
- Organisationen für gemeinsame Einträge im Verein

## Contra

- Kein offizielles Produkt von Bitwarden; Änderungen an den Apps können vorübergehend Fehler verursachen
- Keine Anbindung an Authentik für die Entschlüsselung: das Master-Passwort bleibt nötig
- Wer das Master-Passwort verliert, verliert seine Einträge; der Server kann es nicht zurücksetzen
- Unabhängige Sicherheitsprüfungen wie beim offiziellen Server gibt es nicht

## Alternativen

- **Bitwarden (selbst gehostet):** der offizielle Server, mehr Ressourcen, manche Funktionen nur mit Lizenz
- **Passbolt:** für Teams, auf OpenPGP aufgebaut
- **Psono:** für Teams, selbst hostbar
- **KeePassXC:** Datei statt Server, Abgleich über Syncthing oder Nextcloud ([[Dienste/Nextcloud]]); kein Server nötig, aber Konflikte bei gleichzeitigen Änderungen

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
