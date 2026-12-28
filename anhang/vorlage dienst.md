# Vorlage: einen Dienst einrichten

Vorlage für Seiten unter `Anhang/Dienste/`. Den Block kopieren und die Wörter in Großbuchstaben ersetzen. Abschnitte, die nicht zutreffen, entfallen; bei Backup, Updates und Wiederherstellung steht stattdessen der Grund.

Allgemeines zum Dienst (Nutzen, Alternativen, Pro und Contra) gehört in den Steckbrief unter `Dienste/`, nicht in die Anleitung.

````markdown
# DIENST einrichten

> **Entwurf.** Testlauf steht aus. Prüfen: OFFENE PUNKTE.

- **Gilt für:** Kapitel 1, Kapitel 2 (Abweichungen am Ende)
- **Geprüft mit:** DIENST VERSION am JJJJ-MM-TT
- **Steckbrief:** [[Dienste/DIENST]]

## Worum es geht

Zwei bis drei Sätze: was danach läuft und für wen es sich lohnt.

## Warum so

- **ENTSCHEIDUNG:** Begründung, Nachteil und mindestens eine verworfene Alternative.

## Voraussetzungen

- [[Kapitel 1/Der erste Dienst]]
- Freier Arbeitsspeicher und Speicherplatz: WERTE
- DNS-Eintrag für `DIENST.example.org`

## Schritte

### 1. Image und Tag

### 2. Geheimnisse und Einstellungen

Datei `env/DIENST.env`, Rechte `600`.

### 3. Datenverzeichnis

### 4. compose.yml

Vorlage `basis`, Härtung so streng wie möglich, eigenes Netz, kein `ports:`. Begründen, welche Härtung nicht geht.

### 5. Traefik

### 6. Anmeldung

OIDC, Forward-Auth oder eigene Anmeldung ([[Gemeinsam/Authentik-Konzept]]). Wie entsteht das erste Admin-Konto? Funktionieren Apps und Erweiterungen?

### 7. Backup

Was wird gesichert, und wie entsteht eine konsistente Kopie der Datenbank?

### 8. Überwachung

### 9. Updates

Darf der Hausmeister? Bis zu welcher Grenze?

### 10. Wiederherstellung ausprobieren

## So sieht es aus, wenn es funktioniert

- Prüfung mit erwarteter Ausgabe

## Wenn es nicht funktioniert

- **FEHLERBILD:** Ursache und Abhilfe.

## Abweichungen in Kapitel 2 und 3

Eigene Wohnung oder `apps`? Was ändert sich an Netz, Backup und Updates?

## Dienst wieder entfernen

Container, Daten, DNS-Eintrag, Anwendung in Authentik, Eintrag in der Überwachung und im Backup.

## Zeitaufwand

Etwa ZEIT. Schwierigkeit: einfach, mittel oder schwer.

***

Zurück zur [[Anhang/Übersicht]]
````

***

Zurück zur [[Anhang/Übersicht]]
