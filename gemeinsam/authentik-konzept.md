# Authentik-Konzept



## Worum es geht

Statt für jedes Zimmer einen eigenen Schlüssel zu verteilen, bekommt jede Person einen Hausausweis. Der Pförtner prüft ihn, und manche Zimmer fragen ihn selbst ab. Verlässt jemand die Gruppe, sperrst du einen Ausweis statt zehn Konten.

Authentik ist damit der wertvollste Dienst im Haus. Wer ihn übernimmt, kommt überall hin. Diese Seite beschreibt die Grundsätze, die in allen drei Kapiteln gelten.

## Drei Wege, einen Dienst anzubinden

- **OIDC (OpenID Connect):** Der Dienst gibt die Anmeldung an Authentik ab und bekommt Name, E-Mail und Gruppen zurück. Der sauberste Weg, weil der Dienst selbst weiß, wer angemeldet ist, und Apps auf Handy und Rechner damit umgehen können. Voraussetzung: Der Dienst muss OIDC können. Beispiele: Nextcloud ([[Dienste/Nextcloud]]), Forgejo ([[Dienste/Forgejo]]), Grafana, Argo CD, Matrix ([[Dienste/Matrix]]).
- **Forward-Auth:** Der Pförtner fragt bei jeder Anfrage Authentik, ob der Ausweis gilt, und lässt nur dann durch. Funktioniert mit jedem Webdienst, auch ohne eigene Anmeldung. Im Kurs ist das der Baustein `hausausweis`, in Traefik eine Middleware. Nachteile: Apps, die direkt mit dem Server sprechen, kommen nicht durch, und ein Dienst, der den Namen aus einem Header übernimmt (Auth-Proxy wie bei Linkding ([[Dienste/Linkding]])), ist nur so sicher wie das Netz zwischen Pförtner und Dienst.
- **Eigene Anmeldung des Dienstes:** für Dienste, deren Apps weder OIDC noch Forward-Auth vertragen. Beispiel: Vaultwarden ([[Dienste/Vaultwarden]]), dessen Master-Passwort ohnehin nur auf den Geräten der Nutzer bleibt.

Reihenfolge der Wahl: OIDC, wo der Dienst es kann; Forward-Auth für Dienste ohne eigene Anmeldung und für Admin-Oberflächen; eigene Anmeldung nur, wo beides nicht geht. Forward-Auth zusätzlich vor einen Dienst mit OIDC zu stellen ist möglich und verkleinert die Angriffsfläche, wenn keine Apps auf ihn zugreifen. Linkding weicht im Kurs von dieser Reihenfolge ab: Es kann OIDC, dient aber als Beispiel für den Auth-Proxy ([[Kapitel 1/Weitere Dienste]]).

## Anbieter in Authentik

- **Forward Auth, Domain-Ebene:** ein Anbieter für alle Subdomains, im Kurs `hausausweis` mit Bindung an die Gruppe `mitglieder`. Die Cookie-Domain ist `example.org`, damit eine Anmeldung für alle Dienste gilt.
- **Forward Auth, einzelne Anwendung:** ein eigener Anbieter für eine Adresse, etwa `status.example.org` oder `pve.example.org` mit Bindung an `admin`. Authentik erkennt an der Adresse, welcher Anbieter gilt.
- **OAuth2/OpenID-Anbieter:** einer je Dienst mit OIDC, mit eigener Client-ID und eigenem Geheimnis.

Alle Proxy-Anbieter müssen dem Outpost zugeordnet sein; im Kurs ist das der eingebaute (Embedded Outpost).

## Gruppen

Zwei Gruppen reichen für den Anfang:

- **`mitglieder`:** alle, die die gemeinsamen Dienste nutzen.
- **`admin`:** wer Überwachung, Proxmox und Verwaltungsoberflächen sehen darf.

Weitere Gruppen erst, wenn es einen konkreten Bedarf gibt, etwa `vorstand` für einen Ordner in Nextcloud. Jede Gruppe ist eine Regel, die gepflegt werden will.

## Anmeldung mit Passkey

- **Passkeys** melden mit Fingerabdruck, Gesichtserkennung oder PIN des Geräts an. Kein Passwort, das gestohlen, erraten oder auf einer gefälschten Seite eingegeben werden kann.
- **Mindestens zwei Passkeys je Person**, etwa Handy und Laptop oder ein Hardware-Schlüssel als Reserve. Wer sein einziges Gerät verliert, braucht sonst einen Admin.
- **Für höheren Schutzbedarf:** Passwort-Anmeldung für normale Konten ganz abschalten.

## Admin-Konten und Notfallzugang

- **Getrennte Konten:** Das Alltagskonto hat keine Admin-Rechte in Authentik. Ein eigenes Admin-Konto mit Passkey wird nur zur Verwaltung benutzt. Nachteil: zwei Anmeldungen; Vorteil: Eine übernommene Sitzung im Alltag reicht nicht für die Verwaltung.
- **`akadmin`:** das erste Konto nach der Installation. Zwei vertretbare Wege:
    - Kapitel 1 und 2: Es bleibt mit starkem Passwort im Passwortmanager als Notfallzugang. Vorteil: Zugang, wenn alle Passkeys weg sind. Nachteil: ein Konto mit Passwort und vollen Rechten.
    - Kapitel 3: Es wird nach dem Anlegen eines eigenen Admin-Kontos deaktiviert. Der Notfallzugang führt dann über den Server selbst (`ak create_recovery_key` im Container), was Zugang zum Server voraussetzt.
- **Benachrichtigungen:** Authentik kann bei Ereignissen Mails schicken. Sinnvoll für neue Admins, neue Anbieter und fehlgeschlagene Anmeldungen in größerer Zahl.

## Wenn Authentik ausfällt

Ohne Authentik kommt niemand an die Dienste hinter dem Hausausweis, auch nicht an die Oberfläche von Proxmox. Darum:

- Der Notzugang zum Server (SSH, in Kapitel 2 der SSH-Tunnel zur Proxmox-Oberfläche) hängt nie an Authentik.
- Authentik wird gesichert wie jeder Dienst; ohne seine Datenbank und `AUTHENTIK_SECRET_KEY` sind alle Konten weg ([[Gemeinsam/Backup-Grundsätze]]).
- Dienste mit eigener Anmeldung (Vaultwarden) laufen weiter.

## Updates

Authentik verlangt, dass Hauptversionen der Reihe nach eingespielt werden, und ändert dabei die Datenbank. Deshalb aktualisiert der Hausmeister Authentik in keinem Kapitel selbst:

- Kapitel 1 und 2: von Hand, einmal im Monat ([[Kapitel 1/Was der Hausmeister nicht darf]]).
- Kapitel 3: Renovate schlägt das Update vor, ein Dump läuft davor ([[Kapitel 3/Dump vor jedem Update]]).

## Ausscheiden einer Person

1. Konto in Authentik deaktivieren (nicht sofort löschen, damit Zuordnungen nachvollziehbar bleiben).
2. Sitzungen beenden: im Konto unter Sitzungen alle widerrufen.
3. Dienste mit eigener Anmeldung oder eigenen Token prüfen: Vaultwarden-Organisation; Konto in Linkding deaktivieren, weil dessen API-Token unabhängig von Authentik gelten.
4. Gemeinsam genutzte Geheimnisse ändern, die die Person kannte.
5. Nach der vereinbarten Frist Konto und persönliche Daten löschen ([[Gemeinsam/Recht und Datenschutz]]).

***

Zurück zur [[Home]]
