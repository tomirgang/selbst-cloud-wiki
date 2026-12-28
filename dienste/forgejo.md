# Forgejo



Forgejo ist eine Plattform für Git-Repositories mit Issues, Pull Requests, Paket-Registry und CI (Forgejo Actions). Es ist eine gemeinschaftlich geführte Weiterentwicklung von Gitea und betreibt auch Codeberg.

## Links

- **Homepage:** https://forgejo.org
- **Quellcode:** https://codeberg.org/forgejo/forgejo
- **Lizenz:** GPL-3.0 oder neuer (ältere Versionen MIT)

## Im Kurs

Git-Dienst für das Repository in [[Kapitel 2/Infrastruktur als Code mit Ansible]] und Kapitel 3 (CI, Renovate, Registry).

## Pro

- Leichtgewichtig: ein Programm, SQLite oder PostgreSQL, wenige hundert MB
- Actions weitgehend kompatibel mit GitHub Actions
- Registry für Images und Pakete eingebaut
- Gemeinschaftlich geführt, ohne Firma als Eigentümer

## Contra

- Der Runner für Actions führt Code aus und braucht eine eigene, abgeschottete Umgebung
- Weniger Integrationen als GitHub oder GitLab
- Nicht jede Aktion von GitHub läuft ohne Anpassung

## Alternativen

- **Gitea:** gemeinsamer Ursprung, von einer Firma geführt
- **GitLab CE:** sehr umfangreich, braucht mehrere GB Arbeitsspeicher
- **OneDev:** Git mit eingebauter CI und Suche
- **Gemietet:** Codeberg (Verein, für freie Software), GitHub, GitLab.com

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
