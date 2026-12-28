# Backup-Grundsätze



## Worum es geht

Im Keller liegt die Sicherung im Haus, im Bankschließfach die Kopie außer Haus. Ein Backup ist erst dann eines, wenn du daraus wiederhergestellt hast. Alles andere ist eine Hoffnung.

## Die 3-2-1-Regel

- **3** Kopien der Daten: das Original und zwei Sicherungen,
- auf **2** verschiedenen Arten von Speicher,
- davon **1** außer Haus.

Umsetzung je Kapitel:

- **Kapitel 1:** Original auf dem VPS, Restic auf eine Storage Box, monatlich eine dritte Kopie auf eine Platte zu Hause.
- **Kapitel 2:** Proxmox Backup Server auf eigenem Speicher im Host, Kopie auf die Storage Box, dazu die monatliche Kopie zu Hause.
- **Kapitel 3:** Restic auf dem Host, PostgreSQL mit fortlaufender Sicherung nach S3, Dumps vor jedem Update.

## Was kein Backup ist

- **Ein Snapshot beim Anbieter:** liegt im selben Rechenzentrum und im selben Konto. Wird das Konto gesperrt oder übernommen, ist er weg.
- **RAID:** schützt vor einer kaputten Platte, nicht vor einem gelöschten Ordner oder verschlüsselten Daten.
- **Ein Snapshot auf demselben Server:** gut zum schnellen Zurückdrehen nach einem Update, aber er stirbt mit dem Server.
- **Synchronisation** (Nextcloud-Client, rsync ohne Versionen): Ein Fehler oder eine Verschlüsselung wird sofort überall hin kopiert.
- **Ein Backup, das nie wiederhergestellt wurde:** Niemand weiß, ob es funktioniert.

## Grundsätze

### Datenbanken sauber sichern

Die Dateien einer laufenden Datenbank zu kopieren ergibt oft eine Sicherung, die sich nicht starten lässt. Deshalb:

- **PostgreSQL:** vor der Sicherung ein Dump (`pg_dumpall`) in eine Datei, die Rohdaten werden ausgenommen. In Kapitel 3 übernimmt das CNPG mit Basissicherung und WAL-Archiv.
- **SQLite:** mit `sqlite3 ... .backup ...` eine konsistente Kopie ziehen.

### Verschlüsseln, und den Schlüssel nicht verlieren

Sicherungen außer Haus sind verschlüsselt. Das Passwort dazu liegt **nicht nur auf dem Server**: Brennt der Server ab, ist sonst auch das Passwort weg. Eine Kopie gehört in den Passwortmanager einer zweiten Person und auf Papier an einen sicheren Ort.

### Erst sichern, dann aktualisieren

Die Nacht hat eine Reihenfolge: Sicherung vor Updates. Geht ein Update schief, ist der Stand von vor einer halben Stunde da. In Kapitel 3 läuft vor jedem Update eines Dienstes mit Datenbank ein eigener Dump.

### Aufbewahren mit Plan

Im Kurs: 7 tägliche, 4 wöchentliche und 6 monatliche Stände. Damit lässt sich auch ein Fehler zurückholen, der erst nach Wochen auffällt. Längere Fristen kosten Speicher und können mit Löschpflichten kollidieren ([[Gemeinsam/Recht und Datenschutz]]).

### Melden, wenn es scheitert

Jede Sicherung schickt bei einem Fehler eine Mail. Eine Sicherung, die seit einer Woche scheitert, ohne dass es jemand merkt, ist der häufigste Grund für Datenverlust trotz Backup.

### Wiederherstellen üben

- **Klein und oft:** eine einzelne Datei, monatlich oder vierteljährlich.
- **Groß und selten:** einen ganzen Dienst oder eine Wohnung auf einem frischen System, mindestens halbjährlich.
- **Mit Zeitmessung:** Wie lange dauert es? Das ist die ehrliche Antwort auf die Frage, wie lange ein Ausfall höchstens dauert.

Termine stehen im [[Gemeinsam/Betriebskalender]].

### Das Backup gegen Angreifer schützen

In Kapitel 1 und 2 darf der Server seine Sicherungen auch löschen. Wer root auf dem Server hat, kann damit erst die Sicherungen und dann die Daten zerstören. Gegenmittel, je nach Schutzbedarf:

- **Nur anhängen:** Restic gegen einen `rest-server` mit `--append-only`. Der Server kann neue Stände schreiben, aber keine löschen. Aufräumen läuft von einem anderen Rechner mit eigenem Zugang.
- **Snapshots am Ziel**, die der Server nicht verwalten kann, etwa Snapshots der Storage Box, die nur über die Verwaltungsoberfläche des Anbieters gelöscht werden.
- **Abholen statt schicken:** Ein zweites System holt die Daten ab. Der Server kennt dann gar keinen Zugang zum Backup.
- **Die Kopie zu Hause** ist offline und damit ohnehin außer Reichweite.

Nachteil aller Varianten: mehr Teile, die gepflegt und überwacht werden wollen. Mehr dazu in [[Gemeinsam/Planung und Bedrohungsmodell]].

## Was gesichert wird

- **Daten der Dienste** und Dumps der Datenbanken.
- **Konfiguration:** Compose-Dateien, die Dateien von Traefik, `.env`-Dateien mit Geheimnissen. In Kapitel 2 und 3 liegt die Konfiguration zusätzlich im Repository; die Geheimnisse dort nur verschlüsselt.
- **Zertifikate** (`acme.json`): Traefik könnte sie neu holen, aber bei einem Neuaufbau mit vielen Namen stößt das an die Grenzen von Let's Encrypt.
- **Nicht gesichert:** Rohdateien laufender Datenbanken, Caches, Images (die kommen wieder aus der Registry).

## Was außerdem dokumentiert sein muss

Ein Backup nützt nur, wenn jemand weiß, wie man es zurückspielt:

- Wo liegen die Sicherungen, mit welchem Zugang?
- Wo liegt das Passwort?
- Welche Schritte führen zum laufenden Dienst? Im Kurs steht das in der Lektion "Der Ernstfall" jedes Kapitels.

***

Zurück zur [[Home]]
