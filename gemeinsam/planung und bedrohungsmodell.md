# Planung und Bedrohungsmodell



Bevor der erste Server läuft, lohnt eine Stunde mit Papier: Welche Dienste braucht ihr wirklich, wer nutzt sie, und wovor sollen sie geschützt sein? Die Antworten entscheiden über die Stufe, den Aufwand und die Grenzen, die du bewusst in Kauf nimmst.

## Die Planung

### Welche Dienste?

Fang klein an. Jeder Dienst kostet dauerhaft Zeit: Updates, Backups, Fragen der Nutzer. Für jeden Kandidaten:

- **Welches Problem löst er?** Gibt es heute schon eine Lösung, die gut genug ist?
- **Wer kümmert sich?** Ein Dienst ohne zuständige Person verwaist.
- **Was passiert, wenn er einen Tag ausfällt?** Eine Woche? Daraus folgt, wie viel Aufwand Verfügbarkeit und Wiederherstellung wert sind.
- **Welche Daten liegen darin?** Passwörter und Gesundheitsdaten verlangen mehr Schutz als Lesezeichen.

Anhaltspunkte zu Ressourcen und Aufwand je Dienst stehen im [[Gemeinsam/Dienstkatalog]].

### Wer nutzt sie?

- **Wie viele Personen**, heute und in zwei Jahren?
- **Welche Geräte?** Dienste mit eigenen Apps (Vaultwarden ([[Dienste/Vaultwarden]]), Nextcloud ([[Dienste/Nextcloud]]), Matrix ([[Dienste/Matrix]])) brauchen eine Anmeldung, die die Apps verstehen ([[Gemeinsam/Authentik-Konzept]]).
- **Wie technisch sind die Nutzer?** Passkeys sind für viele einfacher als Passwörter, aber die Einrichtung braucht einmal Begleitung.
- **Wer verlässt die Gruppe wieder?** Plane das Ausscheiden von Anfang an mit: ein Konto in Authentik ([[Dienste/Authentik]]) sperren statt zehn Konten suchen.

### Wer betreibt sie?

- **Mindestens zwei Personen** sollten den Zugang zum Server, zum Backup und zur Domain haben. Fällt die einzige betreuende Person aus, kommt sonst niemand mehr an die Daten. Die Zugangsdaten für den Notfall gehören versiegelt an einen zweiten Ort.
- **Zeit:** etwa eine Stunde im Monat für Kapitel 1, eher eine bis zwei Stunden pro Woche für Kapitel 3. Der [[Gemeinsam/Betriebskalender]] zeigt, wofür.
- **Rechtliche Pflichten:** Wer Daten anderer Menschen hostet, ist dafür verantwortlich ([[Gemeinsam/Recht und Datenschutz]]).

### Welche Stufe?

Die Kurzfassung steht auf der Startseite unter "Welche Stufe passt?". Als Faustregel:

- **Kapitel 1:** eine Handvoll kleiner Dienste, eine betreuende Person, kleines Budget.
- **Kapitel 2:** schützenswerte Daten, große Dienste wie Nextcloud, ganze Systeme sichern und zurückdrehen.
- **Kapitel 3:** mehrere betreuende Personen, nachvollziehbare und geprüfte Änderungen, mehr Lernzeit.

Jedes Kapitel endet mit einer Seite "Wann diese Stufe nicht mehr reicht".

## Die Schutzziele

Sicherheit heißt hier drei Dinge, in Alltagssprache:

- **Vertraulichkeit:** Nur wer darf, liest mit. Mittel im Kurs: TLS, Hausausweis, getrennte Netze und Wohnungen, verschlüsselte Backups.
- **Integrität:** Niemand ändert Daten oder Programme unbemerkt. Mittel: gepinnte Images, Updates aus vertrauenswürdigen Quellen, in Kapitel 3 jede Änderung über das Repository.
- **Verfügbarkeit:** Die Dienste laufen, und nach einem Fehler sind sie bald wieder da. Mittel: Healthchecks, Überwachung, getestete Backups.

Nicht jeder Dienst braucht alle drei gleich stark. Für Lesezeichen ist Verfügbarkeit wichtiger als Vertraulichkeit, für den Passwortsafe ist es umgekehrt.

## Das Bedrohungsmodell

### Wogegen der Kurs schützt

- **Automatisierte Angriffe:** Bots, die das ganze Internet nach offenen Ports, Standardpasswörtern und bekannten Lücken absuchen. Ein neuer Server sieht die ersten Versuche nach wenigen Minuten.
- **Gelegenheitsangreifer:** Personen mit fertigen Werkzeugen, die nehmen, was leicht zu haben ist.
- **Eigene Fehler:** vergessene Updates, ein versehentlich veröffentlichter Port, ein Backup, das nie funktioniert hat, ein gelöschter Ordner.
- **Ausfälle:** eine kaputte Platte, ein Update, das einen Dienst zerlegt, ein gesperrtes Konto beim Anbieter.

### Wogegen der Kurs nicht schützt

- **Gezielte Angriffe mit viel Aufwand:** Wer genau deine Dienste übernehmen will und dafür Wochen investiert, findet wahrscheinlich einen Weg.
- **Staatliche Angreifer** und unbekannte Lücken, die gezielt eingesetzt werden.
- **Der Anbieter des Servers:** Er kann Arbeitsspeicher und Platten lesen. Dagegen hilft nur Vertrauen, ein Vertrag und ein Standort mit passendem Recht.
- **Personen mit Admin-Rechten,** die ihre Rechte missbrauchen. Kapitel 3 macht Änderungen nachvollziehbar, verhindert sie aber nicht.
- **Überlastungsangriffe (DDoS):** Dagegen hilft nur der Anbieter oder ein vorgeschaltetes CDN, das TLS bei einem Dritten beendet. Das ist eine eigene Abwägung mit Folgen für den Datenschutz.

Für die meisten Vereine, Familien und kleinen Teams ist dieses Modell passend. Wichtig ist, dass du es bewusst wählst.

## Wenn mehr Schutz nötig ist

Steigt der Schutzbedarf, helfen diese Maßnahmen, grob nach Nutzen und Aufwand geordnet. Die Reihenfolge ist eine Einschätzung, keine Messung.

1. **Unveränderliche Backups:** Der Server darf Sicherungen schreiben, aber nicht löschen (`rest-server --append-only`, Snapshots am Ziel, die der Server nicht verwalten kann, oder ein zweites System, das die Sicherungen abholt). Sonst kann ein Angreifer mit root-Rechten erst die Backups löschen und dann die Daten verschlüsseln. Nachteil: Aufräumen alter Sicherungen läuft getrennt und mit anderen Zugangsdaten.
2. **Verwaltung nur über VPN:** Oberflächen von Authentik, Uptime Kuma ([[Dienste/Uptime Kuma]]) und Proxmox nur über WireGuard erreichbar, nicht nur hinter Forward-Auth. Kapitel 3 zeigt das in [[Kapitel 3/Admin-Zugang per WireGuard]] und [[Kapitel 3/Verwaltung und Öffentlichkeit trennen]].
3. **Nur Passkeys und getrennte Admin-Konten** in Authentik, dazu Benachrichtigungen bei neuen Admins und Anbietern ([[Gemeinsam/Authentik-Konzept]]).
4. **Protokolle außer Haus:** Wer root hat, löscht lokale Logs. Journal und Zugriffsprotokolle von Traefik gehen an ein zweites System, auf das der Server nur schreiben kann.
5. **Ausgehende Verbindungen beschränken:** Dienste dürfen nur zu bekannten Zielen ins Internet. Das erschwert das Nachladen von Werkzeugen und den Abfluss von Daten. Nachteil: Jede Ausnahme für Updates, Mail und Föderation muss gepflegt werden.
6. **Signaturen, Web Application Firewall, Sandbox-Runtimes** (gVisor, Kata Containers): Sie lohnen erst, wenn die Punkte davor stehen, und brauchen deutlich mehr Pflege.

Ab einem bestimmten Schutzbedarf ist es ehrlicher, Dienste zu mieten statt selbst zu betreiben ([[Kapitel 3/Dienste mieten statt betreiben]]).

***

Zurück zur [[Home]]
