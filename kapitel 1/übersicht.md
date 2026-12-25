# Kapitel 1: Die eigene Cloud auf einem kleinen VPS

## Worum es geht

In diesem Kapitel baust du auf einem kleinen gemieteten Server (VPS) eine eigene Cloud für deinen Verein, deine Familie oder dein Team. Am Ende hast du:

- einen gehärteten Server, der sich nachts selbst aktualisiert und bei Bedarf neu startet,
- einen Pförtner (Traefik), der als einziger von außen erreichbar ist und automatisch TLS-Zertifikate holt,
- einen Hausausweis (Authentik): ein Konto mit Passkey für alle Dienste,
- einen Passwortsafe (Vaultwarden), eine Lesezeichensammlung (Linkding) und eine Überwachung (Uptime Kuma),
- verschlüsselte Backups außer Haus, deren Wiederherstellung du ausprobiert hast,
- Benachrichtigungen per Mail, wenn etwas klemmt.

## Das Bild: eine Wohngemeinschaft

Dein VPS ist eine Wohnung. Jeder Dienst bekommt ein eigenes Zimmer mit Schloss (einen Container). Alle Zimmer teilen sich aber Flur, Küche und Haustür: den Linux-Kernel und den Docker-Dienst. An der Haustür sitzt ein Pförtner (Traefik). Er lässt Besuch nur zu den Zimmern, die Besuch empfangen dürfen, und bei manchen Zimmern verlangt er vorher einen Hausausweis (Authentik). Nachts kommt der Hausmeister (automatische Updates), und eine Kopie aller wichtigen Unterlagen liegt im Bankschließfach (Backup außer Haus).

Das Bild hat Grenzen, und die gehören dazu: Wer in einer WG die Küche anzündet, trifft alle. Wie man daraus ein Mehrfamilienhaus mit getrennten Wohnungen macht, zeigt Kapitel 2.

## Aufbau

![Selbst-Cloud_Kapitel_1.png](./Selbst-Cloud_Kapitel_1.png)
[Selbst-Cloud_Kapitel_1.excalidraw](./Selbst-Cloud_Kapitel_1.excalidraw)

Jeder Dienst hat sein eigenes Docker-Netz, das er nur mit Traefik teilt. Datenbanken hängen in internen Netzen ohne Weg nach draußen. Dienste sehen sich gegenseitig nicht.

## Lektionen

Die Lektionen bauen aufeinander auf. Arbeite sie in dieser Reihenfolge durch.

1. [[Kapitel 1/VPS mieten]]: Server und Domain besorgen, SSH-Schlüssel anlegen
2. [[Kapitel 1/Die ersten fünf Minuten]]: Benutzer, SSH mit Schlüssel, Firewall, automatische Updates, Mail
3. [[Kapitel 1/Den Server härten]]: SSH, fail2ban, Update-Zeitplan, Kernel und Dateisystem, Messung mit Lynis
4. [[Kapitel 1/Docker und die Docker-Falle]]: Docker installieren und verstehen, warum die Firewall nicht alles sieht
5. [[Kapitel 1/Das Compose-Projekt]]: Verzeichnisse, Netze, Härtung der Container, erster Testcontainer
6. [[Kapitel 1/Der Pförtner]]: Traefik mit automatischem TLS
7. [[Kapitel 1/Backups]]: Restic, Datenbank-Sicherungen, Kopie außer Haus, erste Wiederherstellung
8. [[Kapitel 1/Der Hausausweis]]: Authentik mit Passkeys und Forward-Auth
9. [[Kapitel 1/Der Hausmeister]]: Watchtower, Autoheal und der Zeitplan der Nacht
10. [[Kapitel 1/Was der Hausmeister nicht darf]]: Versionen festhalten, große Updates von Hand
11. [[Kapitel 1/Der erste Dienst]]: Vaultwarden von Anfang bis Ende
12. [[Kapitel 1/Weitere Dienste]]: Linkding nach demselben Muster
13. [[Kapitel 1/Hinschauen]]: Uptime Kuma, tägliche Mails, Betriebskalender, dritte Kopie
14. [[Kapitel 1/Der Ernstfall]]: einzelnen Dienst und ganzen Server wiederherstellen, Verdacht auf Einbruch
15. [[Kapitel 1/Abschlussprüfung]]: Checkliste und Übungen
16. [[Kapitel 1/Wann diese Stufe nicht mehr reicht]]

### Anhang (optional)

Für die vier Eigenschaften nicht nötig. Sinnvoll, wenn die Grundausstattung läuft und die Abschlussprüfung bestanden ist. Beide Anhänge sind unabhängig voneinander.

- [[Kapitel 1/Anhang A CrowdSec]]: Angriffsmuster erkennen, Sperrliste der Gemeinschaft, Bouncer in Traefik und in der Firewall
- [[Kapitel 1/Anhang B Geo-Blocking]]: SSH und HTTPS nur aus dem eigenen Land, Länderliste monatlich aktualisiert

Nachschlagen: [[Kapitel 1/Referenz]] enthält alle Dateien des fertigen Kapitels an einem Stück.

## Was du brauchst

- Einen Rechner mit Terminal (Linux, macOS oder Windows mit PowerShell). SSH ist überall schon dabei.
- Etwas Geduld beim Kopieren und Einfügen. Jeder Schritt hat eine Prüfung; geh erst weiter, wenn sie passt.
- Ein Konto bei einem Mail-Anbieter, über das der Server Benachrichtigungen verschicken darf.
- Einen Passwortmanager außerhalb des Servers für die wenigen Geheimnisse, ohne die keine Wiederherstellung möglich ist.
- Zeit: rechne mit zwei bis drei Abenden für die Einrichtung. Danach etwa eine Stunde im Monat.

## Was du nicht brauchst

Du musst nicht wissen, wie Netzwerke, TLS, Linux-Namespaces oder Docker intern funktionieren. Wo es für eine Entscheidung wichtig ist, steht das Nötige in der Lektion. Jede Entscheidung ist begründet, damit du sie später selbst ändern kannst.

## Verantwortung

Wenn andere Menschen deine Dienste nutzen, bist du für ihre Daten verantwortlich: für den Betrieb, für Backups und für den Datenschutz. Das ist machbar, aber es ist eine Aufgabe. Die Seite [[Gemeinsam/Recht und Datenschutz]] gibt einen Überblick.

## Platzhalter in allen Lektionen

Ersetze überall:

- `example.org` durch deine Domain
- `203.0.113.10` durch die IPv4-Adresse deines Servers
- `alex` durch deinen Benutzernamen auf dem Server
- `admin@example.org` durch die Mailadresse, an die Benachrichtigungen gehen sollen

***

Texte: CC BY-SA 4.0. Code: MIT.
