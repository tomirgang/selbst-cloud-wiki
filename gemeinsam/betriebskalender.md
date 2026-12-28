# Betriebskalender



## Worum es geht

Die Automatik nimmt fast alles ab, aber nicht das Hinschauen. Dieser Kalender sammelt, was wann zu tun ist. Trag die Termine in einen echten Kalender ein, mit Erinnerung, und teile ihn mit der zweiten Person, die Zugang hat.

Alles, was nachts automatisch läuft, steht im Abschnitt "Die Nacht". Alles andere ist Handarbeit.

## Für alle Stufen

- **Täglich:** Mails überfliegen. Fehlermeldungen von Backup, Updates und Überwachung haben Vorrang. Mehr nicht.
- **Wöchentlich:** nichts, solange keine Fehlermeldung kam.
- **Monatlich:**
    - dritte Kopie des Backups auf eine Platte zu Hause holen,
    - Authentik-Update prüfen und einspielen ([[Gemeinsam/Authentik-Konzept]]),
    - Rundgang: Speicherplatz, Arbeitsspeicher, Auslastung,
    - eine einzelne Datei aus dem Backup wiederherstellen.
- **Vierteljährlich:**
    - einen ganzen Dienst aus dem Backup wiederherstellen und die Zeit messen,
    - Lynis laufen lassen und mit dem letzten Wert vergleichen.
- **Jährlich:**
    - Werden alle Werkzeuge noch gepflegt (letzte Version, Aktivität im Repository)?
    - Wer hat noch Zugang? Gruppen in Authentik ([[Dienste/Authentik]]), Organisation in Vaultwarden ([[Dienste/Vaultwarden]]), SSH-Schlüssel, Registrar, Anbieter des Servers, Speicher für das Backup.
    - Liegen Passwort des Backups und Notfallzugänge noch dort, wo sie liegen sollen, und kennt die zweite Person den Ort?
    - Neue Hauptversion von Debian erschienen? Der Wechsel ist ein eigenes Projekt mit Sicherung davor.
    - Domain: Verlängerung und Zahlungsart prüfen ([[Gemeinsam/Domain und DNS]]).
    - Datenschutzerklärung, Verzeichnis der Verarbeitungstätigkeiten und Verträge zur Auftragsverarbeitung noch aktuell ([[Gemeinsam/Recht und Datenschutz]])?
    - Bedrohungsmodell und Dienstliste noch passend ([[Gemeinsam/Planung und Bedrohungsmodell]])? Wird jeder Dienst noch genutzt?

## Zusätzlich in Kapitel 2

- **Wöchentlich:** Abend am Host: Proxmox-Updates, Prüfung, bei Bedarf Neustart des Hosts ([[Kapitel 2/Der Hausmeister]]).
- **Monatlich:** Rundgang auf dem Host (Thin-Pool, Platz für Sicherungen, Deduplikation in PBS, belegter Platz auf der Storage Box), Wiederherstellung einer Datei aus PBS.
- **Halbjährlich:** eine Wohnung vollständig aus der Kopie auf der Storage Box zurückholen ([[Kapitel 2/Der Ernstfall]]).
- **Jährlich:** neue Hauptversion von Proxmox prüfen. Eigenes Projekt nach der Anleitung von Proxmox, ein halber Tag, Sicherung davor.

## Zusätzlich in Kapitel 3

- **Laufend:** Pull Requests von Renovate lesen und freigeben, sofern sie nicht automatisch zusammengeführt werden ([[Kapitel 3/Automerge und Reifezeit]]). Etwa eine bis zwei Stunden pro Woche.
- **Wöchentlich:** Bericht über Schwachstellen in den Images lesen ([[Kapitel 3/Lieferkette]]), Ergebnis von kube-bench ansehen ([[Kapitel 3/CIS-Benchmark mit kube-bench]]).
- **Monatlich:** Ergebnis der automatischen Restore-Probe prüfen ([[Kapitel 3/Restore-Probe]]), Ablauf der Linien von Versionen prüfen ([[Kapitel 3/Versionspolitik]]).
- **Bei jeder neuen Nebenversion von K3s:** Upgrade planen ([[Kapitel 3/K3s-Upgrade]]).

## Die Nacht

Was automatisch läuft, damit klar ist, woher eine Mail kommt. Die Reihenfolge ist Absicht: Kein Update ohne frische Sicherung davor.

**Kapitel 1:**

- 01:00 bis 01:30: Debian-Updates, needrestart
- 03:00: Backup
- 03:30: Watchtower
- 04:00: Neustart, falls nötig
- morgens: Logwatch
- sonntags: `restic check`

**Kapitel 2:**

- 01:00 bis 01:30: Debian-Updates auf Host und in allen Wohnungen
- 02:30: Dumps der Datenbanken in den Wohnungen
- 03:00: Sicherung aller Wohnungen und VMs durch PBS
- 03:30: Watchtower in jeder Docker-Wohnung, `traefik-aktualisieren` in der Loge
- 04:00: Neustart der VM `nextcloud`, falls nötig
- 05:30: Kopie der Sicherungen auf die Storage Box
- 06:30: Aufräumen in PBS, sonntags 07:00 Prüfung
- stündlich: `platz-pruefen` auf dem Host

**Kapitel 3:** vollständig in [[Kapitel 3/Referenz]], unter anderem:

- laufend: WAL-Archiv von PostgreSQL nach S3
- nachts: Basissicherung von CNPG, Restic auf dem Host, Fenster für Neustarts durch kured
- zweimal täglich: Renovate
- samstags: kube-bench, sonntags: `restic check`, montags: Bericht über Schwachstellen

## Wenn ein Termin ausfällt

Ein verpasster Monat ist kein Drama. Zwei verpasste Wiederherstellungsproben hintereinander sind ein Zeichen, dass die Stufe mehr Zeit kostet, als zur Verfügung steht. Dann lohnt ein Blick auf "Wann diese Stufe nicht mehr reicht" im jeweiligen Kapitel, auch in die Richtung zurück zu einer einfacheren Stufe oder zu gemieteten Diensten.

***

Zurück zur [[Home]]
