# Recht und Datenschutz

## Worum es geht

Wer Dienste für andere Menschen betreibt, verarbeitet deren Daten: Namen, E-Mail-Adressen, Passwörter, Dateien, Nachrichten, IP-Adressen in Protokollen. Damit übernimmst du Pflichten. Die meisten sind mit einigen Seiten Text und ein paar Gewohnheiten erfüllt.

## Wer ist betroffen?

- **Nur für die eigene Familie:** Die DSGVO gilt nicht für ausschließlich persönliche oder familiäre Tätigkeiten (Art. 2 Abs. 2 lit. c DSGVO). Die technischen Grundsätze dieser Seite sind trotzdem sinnvoll.
- **Für einen Verein, ein Team, einen Freundeskreis über die Familie hinaus:** Die DSGVO gilt. Verantwortlich ist bei einem Verein der Verein, vertreten durch den Vorstand, nicht die Person, die die Technik betreut.
- **Öffentlich erreichbare Inhalte** (Website, Wiki, öffentliche Statusseite): zusätzlich Impressum und Datenschutzerklärung für die Besucher.

Wo die Grenze im Einzelfall liegt, ist nicht immer eindeutig. Im Zweifel die Pflichten erfüllen: Der Aufwand ist gering.

## Die Checkliste

### Impressum

- Pflicht für geschäftsmäßige digitale Dienste nach § 5 Digitale-Dienste-Gesetz (DDG). Eine öffentliche Website eines Vereins fällt in aller Regel darunter.
- Ob Dienste, die nur nach Anmeldung für Mitglieder erreichbar sind, ein Impressum brauchen, ist umstritten (Annahme: eher nein). Ein Link auf das Impressum der Vereinswebsite auf der Anmeldeseite von Authentik ([[Dienste/Authentik]]) kostet nichts und beseitigt die Frage.
- Inhalt: Name und Anschrift des Vereins, vertretungsberechtigte Personen, Kontakt, Registergericht und Registernummer.

### Datenschutzerklärung

Informationspflicht nach Art. 13 DSGVO. Für jeden Dienst:

- welche Daten verarbeitet werden und wozu,
- auf welcher Rechtsgrundlage (bei Mitgliedern meist die Mitgliedschaft, Art. 6 Abs. 1 lit. b DSGVO; bei Protokollen das berechtigte Interesse an einem sicheren Betrieb, lit. f),
- wie lange die Daten gespeichert werden,
- wer sie außerdem erhält (Hosting-Anbieter, Mailanbieter, bei Matrix ([[Dienste/Matrix]]) andere Server),
- welche Rechte die Betroffenen haben und an wen sie sich wenden.

Erreichbar auf der Anmeldeseite von Authentik und in jedem öffentlichen Dienst.

### Verträge zur Auftragsverarbeitung (AVV)

Nach Art. 28 DSGVO mit jedem Anbieter, der Daten im Auftrag verarbeitet:

- Anbieter des Servers (VPS oder Root Server),
- Speicher für das Backup (Storage Box, S3),
- Mailanbieter für den Versand von Benachrichtigungen,
- Git-Dienst in Kapitel 3, wenn dort mehr als Konfiguration liegt.

Seriöse Anbieter stellen den Vertrag in ihrer Verwaltungsoberfläche bereit. Anbieter mit Sitz in der EU vereinfachen die Sache, weil keine Übermittlung in Drittländer zu prüfen ist ([[Kapitel 1/VPS mieten]]).

### Verzeichnis der Verarbeitungstätigkeiten

Nach Art. 30 DSGVO. Die Ausnahme für kleine Organisationen greift praktisch nie, weil die Verarbeitung regelmäßig stattfindet. Eine Tabelle oder Liste je Dienst reicht: Zweck, Kategorien von Daten und Personen, Empfänger, Löschfristen, Verweis auf die technischen Maßnahmen.

### Technische und organisatorische Maßnahmen (TOM)

Art. 32 DSGVO verlangt einen dem Risiko angemessenen Schutz. Der Kurs liefert die Bausteine; aufschreiben musst du sie selbst:

- Verschlüsselung der Verbindungen (TLS) und der Backups,
- Zugriffskontrolle über Authentik mit Passkeys, Rechte über Gruppen,
- Trennung der Dienste (Netze, Wohnungen, NetworkPolicies),
- automatische Updates und Überwachung,
- getestete Wiederherstellung ([[Gemeinsam/Backup-Grundsätze]]),
- wer Admin-Zugang hat und wie er vergeben und entzogen wird.

Die Abschnitte "Warum so" der Lektionen eignen sich als Begründung.

### Datenschutzbeauftragte Person

In Deutschland nach § 38 BDSG erst nötig, wenn in der Regel mindestens 20 Personen ständig mit der automatisierten Verarbeitung personenbezogener Daten beschäftigt sind, oder bei besonders sensiblen Daten. Für die meisten Vereine trifft das nicht zu. Eine benannte Ansprechperson für Datenschutzfragen ist trotzdem hilfreich.

### Meldung von Datenpannen

Wird eingebrochen oder gehen Daten verloren, ist die Datenschutzbehörde unter Umständen **innerhalb von 72 Stunden** zu informieren (Art. 33 DSGVO), bei hohem Risiko auch die Betroffenen (Art. 34). Was eine Datenpanne ist und wie der Ablauf aussieht, steht in [[Kapitel 1/Der Ernstfall]] und [[Kapitel 3/Ablauf eines Sicherheitsvorfalls]]. Die Frist beginnt mit dem Bekanntwerden, nicht mit dem Ende der Aufräumarbeiten. Auch eine Panne, die nicht gemeldet werden muss, wird intern dokumentiert.

### Rechte der Betroffenen

- **Auskunft** (Art. 15): Welche Daten liegen über eine Person vor? Hilfreich ist eine Liste aller Dienste mit eigenen Konten.
- **Löschung** (Art. 17): beim Ausscheiden und auf Wunsch, soweit keine Aufbewahrungspflicht entgegensteht.
- **Berichtigung, Einschränkung, Datenübertragbarkeit:** selten verlangt, aber zu beantworten, in der Regel innerhalb eines Monats.

## Was die Technik dazu beiträgt

### Protokolle und Speicherdauer

IP-Adressen in Protokollen sind personenbezogene Daten. Sie dürfen zur Sicherheit des Betriebs gespeichert werden, aber nicht unbegrenzt.

- **Zugriffsprotokolle von Traefik:** In Kapitel 1 begrenzt der Log-Treiber von Docker die Größe (10 MB, drei Dateien), nicht die Zeit. In Kapitel 2 liegen sie im Journal der Loge; `MaxRetentionSec=14day` in der Konfiguration von journald begrenzt die Zeit. Eine Frist von 7 bis 14 Tagen ist üblich (Annahme, keine feste Vorgabe).
- **Authentik** speichert Ereignisse mit IP-Adressen. Die Aufbewahrungsdauer lässt sich in den Systemeinstellungen festlegen und gehört in die Datenschutzerklärung.
- **Backups** enthalten dieselben Daten. Ihre Aufbewahrung (im Kurs bis zu sechs Monate) gehört ebenfalls in die Datenschutzerklärung. Gelöschte Daten verschwinden aus den Backups erst mit dem Ablauf der Frist.

### Cookies

Die Dienste im Kurs setzen nur Cookies, die für die Anmeldung technisch nötig sind. Dafür ist keine Einwilligung nötig (§ 25 Abs. 2 TDDDG), ein Banner entfällt. Wer Statistik- oder Analysewerkzeuge ergänzt, braucht dagegen eine Einwilligung.

### Dienste mit Besonderheiten

- **Vaultwarden ([[Dienste/Vaultwarden]]):** Die Daten sind auf den Geräten verschlüsselt, der Server kennt die Inhalte nicht.
- **Nextcloud ([[Dienste/Nextcloud]]):** Dateien liegen ohne Zusatz unverschlüsselt auf dem Server. Wer den Server betreut, kann sie lesen. Das gehört offen gesagt.
- **Matrix:** Bei Föderation gehen Nachrichten und Namen an andere Server, die du nicht kontrollierst. Verschlüsselte Räume schützen die Inhalte, nicht aber, wer mit wem in welchem Raum ist.
- **Mail:** Ein eigener Mailserver ([[Dienste/Mailserver]]) bringt zusätzliche Pflichten und Risiken. Der Kurs betreibt keinen ([[Gemeinsam/Dienstkatalog]]).

## Organisatorisches

- **Nutzungsordnung:** wer die Dienste nutzen darf, wofür, was nicht erlaubt ist (etwa fremde urheberrechtlich geschützte Inhalte öffentlich teilen), was beim Ausscheiden passiert. Bei einem Verein vom Vorstand beschlossen.
- **Ausscheiden:** Konto sperren, Daten nach einer Frist löschen, die Person vorher über Export informieren. Ablauf in [[Gemeinsam/Authentik-Konzept]].
- **Verpflichtung auf Vertraulichkeit** für alle mit Admin-Zugang, schriftlich.
- **Dokumentation an einem Ort:** Datenschutzerklärung, Verzeichnis, TOM, AVV, Notfallkontakte. Nicht nur auf dem Server, der gerade ausgefallen sein könnte.

***

Zurück zur [[Home]]
