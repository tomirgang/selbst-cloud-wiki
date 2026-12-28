# Dienstkatalog



Für jeden Dienst: wofür er gut ist, was er braucht, wie viel Pflege er kostet, wie die Anmeldung angebunden wird ([[Gemeinsam/Authentik-Konzept]]) und ab welcher Stufe er sich empfiehlt. Wie ein Dienst nach Checkliste aufgenommen wird, zeigt [[Kapitel 1/Der erste Dienst]]. Jeder Dienst hat zusätzlich einen Steckbrief unter `Dienste/` mit Links zu Homepage und Quellcode, Alternativen sowie Pro und Contra. Anleitungen für Dienste, die nicht in den Kapiteln eingerichtet werden, sammelt der Anhang ([[Anhang/Übersicht]]).

Aufwand bedeutet hier:

- **gering:** läuft nach der Einrichtung mit automatischen Updates, Pflege selten nötig.
- **mittel:** gelegentliche Updates von Hand, Einstellungen, die Nutzer nachfragen.
- **hoch:** eigene Update-Abläufe, viele Daten, viele Nutzerfragen, eigene Fehlerquellen.

## Im Kurs aufgebaut

### Authentik (Hausausweis)

Steckbrief: [[Dienste/Authentik]]

- **Nutzen:** ein Konto mit Passkey für alle Dienste, Gruppen, Ausscheiden an einer Stelle.
- **Ressourcen:** etwa 1 bis 1,5 GB für Server, Worker und PostgreSQL.
- **Aufwand:** mittel. Updates der Reihe nach und von Hand.
- **Stufe:** ab Kapitel 1, in Kapitel 2 in eigener Wohnung.

### Vaultwarden (Passwortsafe)

Steckbrief: [[Dienste/Vaultwarden]]

- **Nutzen:** gemeinsame und persönliche Passwörter, kompatibel mit den Apps von Bitwarden.
- **Ressourcen:** unter 100 MB, SQLite.
- **Aufwand:** gering.
- **Anmeldung:** eigene; die Daten sind auf den Geräten verschlüsselt.
- **Stufe:** ab Kapitel 1. Wegen des Werts der Daten in Kapitel 2 in eigener Wohnung.

### Linkding (Lesezeichen)

Steckbrief: [[Dienste/Linkding]]

- **Nutzen:** Sammlung von Lesezeichen mit Schlagworten je Person, einzelne Lesezeichen lassen sich freigeben.
- **Ressourcen:** etwa 150 bis 250 MB, SQLite oder PostgreSQL; mit Archivierung der Seiten (`latest-plus`) mindestens 1 GB.
- **Aufwand:** gering.
- **Anmeldung:** Forward-Auth mit Auth-Proxy (im Kurs) oder OIDC. Konten entstehen bei der ersten Anmeldung. Die Browser-Erweiterung braucht bei Forward-Auth eine Ausnahme für `/api/`.
- **Stufe:** ab Kapitel 1.

### Uptime Kuma (Überwachung)

Steckbrief: [[Dienste/Uptime Kuma]]

- **Nutzen:** prüft Dienste und Zertifikate, schickt Meldungen, optional Statusseite.
- **Ressourcen:** etwa 150 bis 250 MB, SQLite.
- **Aufwand:** gering.
- **Anmeldung:** Forward-Auth nur für `admin`, dazu eigene Anmeldung.
- **Stufe:** ab Kapitel 1. Eine zweite Instanz außerhalb des Servers prüft den Server selbst ([[Kapitel 3/Uptime Kuma außerhalb des Clusters]]).

### Nextcloud (Dateien, Kalender, Kontakte)

Steckbrief: [[Dienste/Nextcloud]]

- **Nutzen:** Dateien synchronisieren und teilen, Kalender und Kontakte, viele Erweiterungen.
- **Ressourcen:** 1 bis 2 GB mit PostgreSQL und Redis, mehr mit Office-Erweiterungen; Speicher nach Datenmenge.
- **Aufwand:** hoch. Hauptversionen von Hand und der Reihe nach, Erweiterungen mit eigenem Update-Rhythmus, große Datenmengen im Backup.
- **Anmeldung:** OIDC (App "OpenID Connect user backend"); Apps sprechen direkt mit dem Server.
- **Stufe:** ab Kapitel 2, in einer eigenen VM ([[Kapitel 2/Große Dienste in VMs]]). Nextcloud AIO bringt eine eigene Docker-Verwaltung mit und passt nicht in den Compose-Stack von Kapitel 1.

### Otterwiki (Wiki)

Steckbrief: [[Dienste/Otterwiki]]

- **Nutzen:** Wiki mit Markdown, Seiten in einem Git-Repository. Dieses Wiki läuft damit.
- **Ressourcen:** etwa 100 MB.
- **Aufwand:** gering.
- **Anmeldung:** eigene Konten oder Auth-Proxy über einen Header hinter Forward-Auth (zu prüfen: `AUTH_METHOD=PROXY_HEADER`); Lesen ohne Anmeldung möglich.
- **Stufe:** ab Kapitel 1.

## Weitere Dienste

### Forgejo (Git und CI)

Steckbrief: [[Dienste/Forgejo]]

- **Nutzen:** Repositories, Issues, Pull Requests, Registry für Images, CI mit eigenem Runner. Grundlage für Kapitel 3.
- **Ressourcen:** etwa 200 bis 500 MB ohne Runner; der Runner braucht je nach Aufgabe deutlich mehr und eigenen Docker.
- **Aufwand:** mittel. Der Runner führt fremden Code aus und gehört in eine eigene Wohnung oder VM.
- **Anmeldung:** OIDC.
- **Stufe:** ab Kapitel 1 für Git allein, ab Kapitel 2 mit Runner.

### Matrix (Chat)

Steckbrief: [[Dienste/Matrix]]

- **Nutzen:** Chat mit Ende-zu-Ende-Verschlüsselung, Föderation mit anderen Servern, Apps für alle Geräte.
- **Ressourcen:** Synapse mit PostgreSQL 1 bis 2 GB, mit Föderation in großen Räumen schnell mehr. Schlankere Server (etwa Tuwunel) brauchen deutlich weniger, haben aber weniger Funktionen und kleinere Gemeinschaften.
- **Aufwand:** hoch. Datenbank wächst mit der Föderation, Sprach- und Videoanrufe brauchen einen TURN-Server mit eigenen Ports (die nicht über den Pförtner laufen), Bridges zu anderen Messengern sind eigene Projekte.
- **Anmeldung:** OIDC (Matrix Authentication Service oder eingebaut in Synapse).
- **Stufe:** ab Kapitel 2 in eigener Wohnung. Datenschutz bei Föderation beachten ([[Gemeinsam/Recht und Datenschutz]]).

### Discourse (Forum)

Steckbrief: [[Dienste/Discourse]]

- **Nutzen:** Forum mit Kategorien, Benachrichtigungen per Mail, Antworten per Mail.
- **Ressourcen:** mindestens 2 GB, besser 4 GB.
- **Aufwand:** hoch. Eigener Installations- und Update-Weg (`launcher rebuild`) mit eigener Docker-Verwaltung, braucht zuverlässigen Mailversand.
- **Anmeldung:** OIDC über ein Plugin.
- **Stufe:** ab Kapitel 2, in einer eigenen VM.

### PeerTube (Videos)

Steckbrief: [[Dienste/PeerTube]]

- **Nutzen:** Videoplattform mit Föderation.
- **Ressourcen:** 2 GB und mehr, viel Speicher, viel Rechenzeit für das Umwandeln von Videos.
- **Aufwand:** hoch. Speicher und Bandbreite wachsen mit jedem Video, Moderation bei öffentlichen Inhalten.
- **Stufe:** ab Kapitel 2 in einer VM, besser mit Objektspeicher. Für die meisten kleinen Gruppen ist ein gemietetes Angebot sinnvoller.

### RustDesk (Fernwartung)

Steckbrief: [[Dienste/RustDesk]]

- **Nutzen:** Fernzugriff auf die Rechner von Mitgliedern, etwa für Hilfe am Telefon.
- **Ressourcen:** unter 100 MB für Vermittlungs- und Relay-Server.
- **Aufwand:** gering bis mittel.
- **Einschränkung:** braucht eigene Ports (TCP und UDP im Bereich 21115 bis 21119), die nicht über den Pförtner laufen. Das verletzt die Regel "nur ein Eingang" bewusst; die Ports müssen in Firewall und Docker-Falle eigens bedacht werden.
- **Stufe:** ab Kapitel 2 in eigener Wohnung.

## Mit Warnung: Mail

Steckbrief: [[Dienste/Mailserver]]

Ein eigener Mailserver (Mailcow, Mailu, Stalwart) ist technisch machbar, für kleine Gruppen aber selten eine gute Idee:

- **Zustellbarkeit:** Große Anbieter stufen Mails von kleinen Servern schnell als Spam ein. Eine IP-Adresse aus einem Rechenzentrum steht oft schon auf Sperrlisten.
- **Verfügbarkeit:** Ein Mailserver, der einen Tag ausfällt, verliert unter Umständen Mails oder schickt sie zurück.
- **Angriffsfläche:** zusätzliche offene Ports (25, 465, 587, 993) und ein Dienst, der ständig angegriffen wird.
- **Aufwand:** hoch, dauerhaft.

Der Kurs verschickt Mails nur über einen Mailanbieter (Relay) und empfiehlt für Postfächer ein gemietetes Angebot mit eigener Domain. Die nötigen DNS-Einträge stehen in [[Gemeinsam/Domain und DNS]].

***

Zurück zur [[Home]]
