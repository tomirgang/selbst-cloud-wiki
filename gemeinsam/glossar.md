# Glossar

In Klammern steht, wo ein Begriff im Bild des Hauses vorkommt.

## A bis D

- **ACME:** das Protokoll, mit dem Traefik und cert-manager Zertifikate bei Let's Encrypt beantragen und erneuern.
- **Argo CD:** ein Werkzeug für GitOps mit Weboberfläche, Option B in Kapitel 3 (der Verwalter).
- **Authentik:** Identity Provider des Kurses: Konten, Gruppen, Passkeys, OIDC und Forward-Auth ([[Gemeinsam/Authentik-Konzept]], Steckbrief: [[Dienste/Authentik]]) (der Hausausweis).
- **Auth-Proxy:** Ein Dienst übernimmt den Namen des angemeldeten Benutzers aus einem Header, den der Pförtner setzt. Nur sicher, wenn niemand außer dem Pförtner den Dienst erreicht.
- **AVV:** Vertrag zur Auftragsverarbeitung nach Art. 28 DSGVO, etwa mit dem Anbieter des Servers ([[Gemeinsam/Recht und Datenschutz]]).
- **Bind Mount:** ein Verzeichnis des Servers, das in einen Container eingebunden wird, damit Daten Neustarts und Updates überleben.
- **cert-manager:** besorgt in Kapitel 3 die Zertifikate und legt sie als Secret ab, aus dem Traefik sie liest.
- **Certificate Transparency:** öffentliche Protokolle aller ausgestellten Zertifikate. Jede Subdomain mit eigenem Zertifikat ist darin sichtbar.
- **CI (Continuous Integration):** automatische Prüfungen bei jeder Änderung im Repository (die Bauaufsicht).
- **CNAME:** DNS-Eintrag, der einen Namen auf einen anderen Namen zeigt, etwa `www.example.org` auf `beispielverein.github.io` ([[Kapitel 0/Die eigene Domain]]).
- **CNPG (CloudNativePG):** Operator, der PostgreSQL in Kapitel 3 betreibt, sichert und wiederherstellt.
- **Container:** ein laufendes Programm mit eigenem Dateisystem und eigenen Prozessen, das sich den Kernel mit dem Server teilt (das Zimmer mit Schloss).
- **CrowdSec:** erkennt Angriffsmuster in Protokollen und sperrt die Absender, teilt Erkenntnisse mit anderen Installationen (der Wachdienst).
- **Discourse:** Forensoftware mit Antworten per Mail. Steckbrief: [[Dienste/Discourse]].
- **DKIM:** Signatur ausgehender Mails; der öffentliche Schlüssel steht im DNS ([[Gemeinsam/Domain und DNS]]).
- **DMARC:** DNS-Eintrag, der Empfängern sagt, was mit Mails geschehen soll, die SPF und DKIM nicht bestehen.
- **DNAT:** Weiterleitung von Anfragen an eine andere Adresse. In Kapitel 2 leitet der Host die Ports 80 und 443 an die Loge weiter.
- **DNS:** das Adressbuch des Internets; übersetzt Namen in IP-Adressen ([[Gemeinsam/Domain und DNS]]).
- **Docker:** Werkzeug, das Container aus Images startet und ihre Netze und Daten verwaltet.
- **Docker Compose:** beschreibt mehrere Container, ihre Netze und Daten in einer Datei `compose.yml`.
- **Docker-Falle:** Docker veröffentlicht Ports an der Firewall vorbei ([[Kapitel 1/Docker und die Docker-Falle]]).
- **Docker-Socket:** die Steuerdatei `/var/run/docker.sock`. Wer sie erreicht, kann beliebige Container mit vollen Rechten starten, hat also einen Generalschlüssel für den Server.
- **DSGVO:** Datenschutz-Grundverordnung der EU.
- **Dump:** eine Datenbank, sauber in eine Datei geschrieben, damit sie sich wiederherstellen lässt.

## E bis K

- **Entrypoint:** ein Port, an dem Traefik lauscht, im Kurs `web` (80) und `websecure` (443).
- **Falco:** beobachtet in Kapitel 3 Systemaufrufe im Cluster und meldet auffälliges Verhalten, etwa eine Shell in einem Container (der Wachdienst).
- **Flux:** ein Werkzeug für GitOps ohne Weboberfläche, Option A in Kapitel 3 (der Verwalter).
- **Forgejo:** Plattform für Git-Repositories mit Issues, Pull Requests, Registry und CI. Steckbrief: [[Dienste/Forgejo]].
- **Forward-Auth:** Der Pförtner fragt bei jeder Anfrage den Identity Provider, ob der Besucher hinein darf. Im Kurs der Baustein `hausausweis`.
- **Front Matter:** Block zwischen zwei Zeilen `---` am Anfang einer Markdown-Datei mit Angaben wie dem Titel; ausgewertet von Jekyll und Hugo.
- **GitHub Actions:** führt bei Änderungen im Repository Workflows auf Rechnern von GitHub aus, in Kapitel 0 zum Bauen der Seite.
- **GitHub Pages:** veröffentlicht die Dateien eines Repositorys als statische Webseite ([[Kapitel 0/Übersicht]]) (der Schaukasten).
- **GitOps:** Der gewünschte Zustand steht in einem Git-Repository; ein Werkzeug im Cluster gleicht ständig ab (das Haus nach Bauplan).
- **Hugo:** Static Site Generator in Go, ein einzelnes Programm ([[Kapitel 0/Anhang B Hugo]]).
- **Healthcheck:** eine regelmäßige Prüfung, ob ein Container nicht nur läuft, sondern auch antwortet.
- **Helm:** Paketformat für Kubernetes; ein Chart ist eine Vorlage mit Einstellungen.
- **Identity Provider:** der Dienst, der Konten verwaltet und Anmeldungen bestätigt. Hier Authentik.
- **Image:** die Vorlage, aus der ein Container entsteht. Enthält das Programm und alles, was es braucht.
- **IngressRoute:** Objekt von Traefik in Kubernetes, das eine Adresse einem Service zuordnet. Entspricht einem Router in Kapitel 1 und 2.
- **Jekyll:** Static Site Generator in Ruby, in GitHub Pages eingebaut ([[Kapitel 0/Anhang A Jekyll]]).
- **K3s:** eine schlanke Kubernetes-Distribution mit Traefik, CoreDNS und Speicher-Anbieter in einem Paket.
- **Kubernetes:** System, das Container auf einem oder mehreren Rechnern nach Beschreibungen betreibt (die Hausverwaltung in Kapitel 3).
- **kured:** startet Knoten in Kapitel 3 in einem festen Zeitfenster neu, wenn ein Update es verlangt.
- **Kustomize:** passt Manifeste für Kubernetes an, ohne Vorlagensprache; Teil von `kubectl`.

## L bis R

- **Let's Encrypt:** kostenlose Zertifizierungsstelle, die Zertifikate automatisch über ACME ausstellt.
- **Linkding:** schlichte Sammlung von Lesezeichen. Steckbrief: [[Dienste/Linkding]].
- **LXC:** Container für ein ganzes Betriebssystem, in Kapitel 2 die Wohnungen. Teilt den Kernel mit dem Host.
- **Mailserver:** empfängt, speichert und versendet Mails für die eigene Domain; im Kurs nicht betrieben. Steckbrief: [[Dienste/Mailserver]].
- **Markdown:** einfache Schreibweise für Text mit Überschriften, Listen und Links.
- **Matrix:** offenes, föderiertes Protokoll für Chat; Synapse ist der Referenz-Server. Steckbrief: [[Dienste/Matrix]].
- **Middleware:** ein Schritt in Traefik zwischen Router und Service, etwa Header setzen, umleiten oder den Hausausweis prüfen.
- **MX:** DNS-Eintrag, der angibt, welcher Server Mails für eine Domain annimmt.
- **NetworkPolicy:** Regel in Kubernetes, welcher Pod mit welchem sprechen darf (die Hausordnung).
- **Nextcloud:** Plattform für Dateien, Kalender und Kontakte. Steckbrief: [[Dienste/Nextcloud]].
- **OIDC (OpenID Connect):** Standard, mit dem ein Dienst die Anmeldung an einen Identity Provider abgibt.
- **Otterwiki:** Wiki mit Markdown, Seiten in einem Git-Repository. Steckbrief: [[Dienste/Otterwiki]].
- **Outpost:** der Teil von Authentik, der Forward-Auth beantwortet. Im Kurs der eingebaute (Embedded Outpost).
- **Passkey:** Anmeldung mit Fingerabdruck, Gesichtserkennung oder PIN eines Geräts, ohne Passwort, geschützt gegen gefälschte Anmeldeseiten.
- **PBS (Proxmox Backup Server):** sichert in Kapitel 2 ganze Wohnungen und VMs, mit Deduplikation.
- **PeerTube:** föderierte Videoplattform. Steckbrief: [[Dienste/PeerTube]].
- **Proxmox VE:** Plattform für virtuelle Maschinen und LXC auf einem eigenen Server (das Mehrfamilienhaus).
- **Renovate:** schlägt neue Versionen von Images, Charts und Werkzeugen als Pull Requests vor (der Einkäufer).
- **Restic:** Backup-Programm mit Verschlüsselung und Deduplikation.
- **Reverse Proxy:** nimmt Anfragen aus dem Internet an und leitet sie an den passenden Dienst weiter (der Pförtner).
- **Root Server:** ein ganzer gemieteter Rechner im Rechenzentrum, im Gegensatz zum VPS.
- **Registrar:** Anbieter, bei dem eine Domain gemietet wird; verwaltet meist auch das DNS.
- **Router (Traefik):** Regel, welche Anfragen (etwa für `vault.example.org`) zu welchem Service gehen.
- **RustDesk:** Fernwartung mit eigenem Vermittlungsserver. Steckbrief: [[Dienste/RustDesk]].

## S bis Z

- **Service (Traefik):** das Ziel hinter einem Router, etwa `http://vaultwarden:8080`. In Kubernetes heißt ein ähnliches Objekt ebenfalls Service (die Klingel).
- **Snapshot:** ein eingefrorener Stand eines Systems oder Speichers. Zum Zurückdrehen nützlich, ersetzt aber kein Backup ([[Gemeinsam/Backup-Grundsätze]]).
- **SOPS und age:** verschlüsseln in Kapitel 3 Geheimnisse, damit sie im Repository liegen dürfen.
- **Spiegel (Mirror):** Repository, das sich regelmäßig selbst vom Original aktualisiert; in Kapitel 0 die Kopie außer Haus bei Codeberg.
- **SPF:** DNS-Eintrag, der aufzählt, welche Server Mails für eine Domain verschicken dürfen.
- **SSH:** verschlüsselte Anmeldung an der Kommandozeile eines Servers, im Kurs nur mit Schlüssel.
- **SSO (Single Sign-on):** ein Konto für alle Dienste, einmal anmelden genügt.
- **Static Site Generator:** Programm, das aus Markdown und Vorlagen fertige HTML-Dateien erzeugt, etwa Jekyll oder Hugo.
- **Statische Seite:** Webseite aus fertigen Dateien, ohne Programm auf dem Server.
- **Storage Box:** gemieteter Speicher mit SFTP-Zugang, im Kurs Ziel der Kopie außer Haus (das Bankschließfach).
- **Tag:** die Versionsangabe eines Images, etwa `traefik:v3`. Legt fest, welche Updates der Hausmeister einspielen darf.
- **TLS:** Verschlüsselung der Verbindung zwischen Browser und Server, erkennbar an `https://`.
- **Traefik:** der Reverse Proxy des Kurses in allen drei Kapiteln ([[Kapitel 1/Der Pförtner]]) (der Pförtner).
- **UFW:** einfache Oberfläche für die Firewall von Linux.
- **unattended-upgrades:** spielt Sicherheitsupdates von Debian automatisch ein (der Hausmeister für das System).
- **Uptime Kuma:** prüft Dienste und Zertifikate und meldet Ausfälle. Steckbrief: [[Dienste/Uptime Kuma]].
- **Vaultwarden:** Server für Passwortsafes, kompatibel mit den Apps von Bitwarden. Steckbrief: [[Dienste/Vaultwarden]].
- **VM (virtuelle Maschine):** ein vollständiger Rechner mit eigenem Kernel, simuliert auf dem Host. Trennt stärker als LXC.
- **VPS (Virtual Private Server):** ein Teil eines großen Servers mit eigener IP und eigenem Betriebssystem (die Wohnung in Kapitel 1).
- **WAL-Archiv:** fortlaufende Sicherung der Änderungen von PostgreSQL; erlaubt die Wiederherstellung auf einen beliebigen Zeitpunkt.
- **Watchtower:** aktualisiert Container, wenn es für ihr Tag ein neues Image gibt (der Hausmeister für Container).
- **Wildcard:** ein DNS-Eintrag `*.example.org`, der für jede Subdomain gilt.
- **WireGuard:** schlankes VPN, im Kurs für den Admin-Zugang.

***

Zurück zur [[Home]]
