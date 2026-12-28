# Nextcloud



Nextcloud ist eine Plattform für Dateien, Kalender und Kontakte mit Apps für alle Geräte. Über Erweiterungen kommen Office, Videokonferenzen, Notizen und vieles mehr dazu.

## Links

- **Homepage:** https://nextcloud.com
- **Quellcode:** https://github.com/nextcloud/server
- **Lizenz:** AGPL-3.0

## Im Kurs

Großer Dienst in einer eigenen VM in [[Kapitel 2/Große Dienste in VMs]], Anmeldung später über OIDC.

## Pro

- Dateien, Kalender und Kontakte in einem Dienst, mit Apps für Rechner und Handy
- Sehr viele Erweiterungen
- Große Gemeinschaft, viele Anleitungen
- Anbindung an Authentik ([[Dienste/Authentik]]) per OIDC möglich

## Contra

- Hoher Pflegeaufwand: Hauptversionen von Hand und der Reihe nach, Erweiterungen mit eigenem Rhythmus
- Braucht spürbar Ressourcen und wird bei vielen Dateien langsam ohne Feinabstimmung
- Dateien liegen ohne Zusatz unverschlüsselt auf dem Server
- Nextcloud AIO bringt eine eigene Docker-Verwaltung mit und passt nicht in einen Compose-Stack

## Alternativen

- **Seafile:** schneller Abgleich großer Dateimengen, weniger Erweiterungen
- **OpenCloud:** Neuentwicklung in Go ohne Datenbank, Weiterführung von ownCloud Infinite Scale
- **Syncthing:** Abgleich zwischen Geräten ohne Server, keine Weboberfläche zum Teilen
- **Radicale oder Baïkal:** nur Kalender und Kontakte, sehr schlank
- **Gemietet:** [Hetzner Storage Share](https://www.hetzner.com/storage/storage-share/), eine Nextcloud in Falkenstein; Updates und Backups übernimmt Hetzner, eigene Subdomain und weitere Apps möglich, dafür kein Einfluss auf den Zeitpunkt der Updates, `occ` nur eingeschränkt und Collabora nur über einen eigenen Server (siehe [[Kapitel 3/Dienste mieten statt betreiben]])

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
