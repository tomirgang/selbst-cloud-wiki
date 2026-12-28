# Otterwiki



Otterwiki ist ein schlichtes Wiki mit Markdown. Alle Seiten liegen in einem Git-Repository, jede Änderung ist ein Commit. Dieses Wiki läuft damit.

## Links

- **Homepage:** https://otterwiki.com
- **Quellcode:** https://github.com/redimp/otterwiki
- **Lizenz:** MIT

## Im Kurs

Nicht als Lektion im Kurs; Betrieb des Kurswikis in Kapitel 3 als Beispiel (Dienst als Manifest, Traefik, cert-manager).

## Pro

- Seiten als Markdown-Dateien in Git: lesbar, versioniert, leicht zu sichern
- Klein, ein Container
- Lesen ohne Anmeldung möglich, Schreiben nur für freigegebene Konten
- Mermaid-Diagramme und Unterseiten über Pfade (zu prüfen je Version)

## Contra

- Kleines Projekt mit wenigen Entwicklern
- Wenige Funktionen für Rechte je Seite oder Bereich
- Anbindung an Authentik ([[Dienste/Authentik]]) nur über Auth-Proxy (zu prüfen)

## Alternativen

- **BookStack:** Bücher, Kapitel, Seiten; Editor für Menschen ohne Markdown, OIDC eingebaut
- **Wiki.js:** viele Funktionen, Git-Abgleich möglich, Entwicklung zuletzt langsam
- **DokuWiki:** Dateien statt Datenbank, sehr ausgereift, eigene Syntax
- **Outline:** Wissensdatenbank im Stil von Notion, braucht PostgreSQL, Redis und S3

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
