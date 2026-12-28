# Selbst-Cloud: die eigene Cloud, sicher betrieben

Dieser Kurs zeigt, wie du für deinen Verein, deine Familie oder dein kleines Team eigene Dienste betreibst: einen Passwortsafe, eine Cloud für Dateien und Termine, eine Anmeldung für alles. Mit wenig Geld, mit automatischen Updates, mit Diensten, die sich gegenseitig nicht gefährden, und mit Backups, die du wirklich zurückspielen kannst.

Die Installation eines Dienstes ist an einem Abend erledigt. Schwierig wird der Betrieb danach: Updates, die vergessen werden, Backups, die nie getestet wurden, ein Dienst, der alle anderen mitreißt. Darum geht es hier.

## Die vier Eigenschaften

Jedes Kapitel baut ein vollständiges System mit diesen vier Eigenschaften:

1. **Wenig Geld:** gemietete Server, nur freie Software, keine Lizenzkosten.
2. **Automatische Updates:** Betriebssystem und Dienste aktualisieren sich nachts selbst. Du bekommst eine Mail, wenn etwas klemmt. Der kurzzeitige Ausfall von Diensten wird zu gunsten der höheren Sicherheit und des geringeren Wartungsaufwands akzeptiert.
3. **Isolation:** Wird ein Dienst übernommen, erreicht der Angreifer möglichst wenig von den anderen.
4. **Getestete Backups:** Sicherung außer Haus, und du hast die Wiederherstellung ausprobiert, bevor du sie brauchst.

## Das Bild: ein Haus, das mitwächst

Der Kurs erklärt alles mit einem Bild, das von Kapitel zu Kapitel wächst.

- **Kapitel 0, der Schaukasten:** Noch kein eigenes Haus. Eine statische Seite bei GitHub Pages ist ein gemieteter Schaukasten, um den sich der Vermieter kümmert. Die Adresse (eigene Domain) gehört dir und zieht später mit. Optional ein Postfach bei der Post (Mailanbieter) unter derselben Adresse.
- **Kapitel 1, die Wohngemeinschaft:** Ein kleiner Server ist eine Wohnung. Jeder Dienst hat ein Zimmer mit Schloss (einen Container), alle teilen sich Flur, Küche und Haustür.
- **Kapitel 2, das Mehrfamilienhaus:** Ein größerer Server mit Proxmox. Jeder wichtige Dienst bekommt eine eigene Wohnung mit eigenen Wänden (LXC-Container oder virtuelle Maschine). Die Hausverwaltung kann ganze Wohnungen sichern und zurückdrehen.
- **Kapitel 3, das Haus nach Bauplan:** Alles im Haus steht in einem Bauplan (Git-Repository). Ein Verwalter vergleicht Haus und Plan ständig, Änderungen werden vorher geprüft, Hausordnungen regeln, wer wen besuchen darf (Kubernetes mit K3s und GitOps).

In jedem Haus gleich:

- **Der Pförtner** (Traefik) ist als Einziger von außen erreichbar und holt die Zertifikate.
- **Der Hausausweis** (Authentik ([[Dienste/Authentik]])) ist ein Konto mit Passkey für alle Dienste.
- **Der Hausmeister** spielt nachts Updates ein und meldet sich nur, wenn etwas klemmt.
- **Keller und Bankschließfach** sind die Sicherung im Haus und die Kopie außer Haus.

## Welche Stufe passt?

- **Kapitel 0** passt, wenn du zuerst nur eine Seite mit Terminen, Kontakt und Impressum unter eigener Domain brauchst. Kein Server, keine Kosten außer der Domain, nur ein Browser. Die vier Eigenschaften gelten hier in kleinem Maßstab.
- **Kapitel 1** passt, wenn du anfängst, eine Handvoll Dienste betreiben willst und ein kleines Budget hast. Ein VPS mit 4 bis 8 GB Arbeitsspeicher reicht. Du brauchst kein Vorwissen über Linux, Netzwerke oder Docker.
- **Kapitel 2** passt, wenn einzelne Dienste besonders schützenswerte Daten halten, wenn große Dienste wie Nextcloud ([[Dienste/Nextcloud]]) dazukommen oder wenn du ganze Systeme sichern und zurückdrehen willst. Du brauchst einen eigenen Server (Root Server) und das Wissen aus Kapitel 1.
- **Kapitel 3** passt, wenn mehrere Personen die Technik betreuen, jede Änderung nachvollziehbar sein soll und Updates vor dem Einspielen geprüft werden sollen. Es braucht am meisten Lernzeit und setzt Kapitel 1 und 2 voraus.

Jede Stufe ist für sich vollständig. Du kannst nach jedem Kapitel aufhören. Wer weitermacht, zieht mit einer Umzugsanleitung Dienst für Dienst um und fängt nicht von vorn an.

## Wie der Kurs aufgebaut ist

Jede Lektion folgt demselben Muster:

- **Lernziele:** was du danach kannst
- **Worum es geht:** die Lektion im Bild des Hauses
- **Hintergrund:** das nötige Wissen, so knapp wie möglich
- **Warum so:** die Entscheidung und die Alternativen, die verworfen wurden
- **Schritte:** Befehle zum Kopieren, nach jedem Block eine Prüfung
- **So sieht es aus, wenn es funktioniert** und **wenn es nicht funktioniert**
- **Übung:** eine kleine Aufgabe zum Selbsttest
- **Zeitaufwand und Schwierigkeit**

Jedes Kapitel endet mit einer Abschlussprüfung als Checkliste und einer Seite, die beschreibt, wann die Stufe nicht mehr reicht.

Die Lektionen zeigen erst den Weg von Hand, damit du verstehst, was passiert. Wo es sich lohnt, folgt eine Abkürzung mit Ansible oder, in Kapitel 3, das Repository als Kern des Ganzen.

## Was du mitbringen solltest

- Ein Terminal öffnen, dich per SSH anmelden, Befehle kopieren und einfügen, eine Datei mit `nano` bearbeiten.
- Eine eigene Domain, oder die Bereitschaft, eine für wenige Euro im Jahr zu mieten.
- Ein paar Abende Zeit für die Einrichtung und danach etwa eine Stunde im Monat.
- Die Bereitschaft, Verantwortung zu übernehmen. Wer Daten anderer Menschen hostet, übernimmt Pflichten: Betrieb, Datenschutz, Erreichbarkeit. Der Kurs benennt sie offen. Rechtsberatung ersetzt er nicht.

## Die Kapitel

- **[[Kapitel 0/Übersicht]]:** Eine statische Seite mit GitHub Pages und eigener Domain, optional mit Jekyll oder Hugo und Mail mit Zoho oder mailbox.org. Entwurf.
- **[[Kapitel 1/Übersicht]]:** Die eigene Cloud auf einem kleinen VPS, mit Docker Compose. Entwurf.
- **[[Kapitel 2/Übersicht]]:** Das Mehrfamilienhaus mit Proxmox, LXC und VMs. Entwurf.
- **[[Kapitel 3/Übersicht]]:** Das Haus nach Bauplan mit K3s und GitOps, wahlweise mit Flux oder Argo CD. Entwurf.

## Für alle Kapitel

- [[Gemeinsam/Planung und Bedrohungsmodell]]: welche Dienste, wer sie nutzt, wogegen der Kurs schützt und wogegen nicht
- [[Gemeinsam/Domain und DNS]]: Domain wählen, Einträge, Zertifikate, Mail-Einträge
- [[Gemeinsam/Authentik-Konzept]]: OIDC, Forward-Auth, Gruppen, Passkeys, Notfallzugang
- [[Gemeinsam/Backup-Grundsätze]]: 3-2-1, was kein Backup ist, Wiederherstellung üben
- [[Gemeinsam/Recht und Datenschutz]]: Impressum, Datenschutzerklärung, Auftragsverarbeitung
- [[Gemeinsam/Dienstkatalog]]: welcher Dienst auf welche Stufe passt
- [[Gemeinsam/Betriebskalender]]: was täglich, monatlich und jährlich zu tun ist
- [[Gemeinsam/Glossar]]

## Anhang

- [[Anhang/Übersicht]]: Anleitungen für weitere Dienste und kurze Tutorials, unabhängig voneinander.

## Wogegen der Kurs schützt

Das Bedrohungsmodell ist ehrlich gewählt: automatisierte Angriffe durch Bots, Gelegenheitsangreifer und eigene Fehler bei der Einrichtung. Gegen gezielte Angriffe mit viel Aufwand oder staatliche Angreifer schützt keine der drei Stufen. Für die meisten Vereine, Familien und kleinen Teams ist das das passende Modell, aber du solltest wissen, dass es eines ist. Einzelheiten und Maßnahmen für höheren Schutzbedarf stehen in [[Gemeinsam/Planung und Bedrohungsmodell]].

## Mitmachen

Fehler gefunden, etwas unklar, eine Lektion auf deinem Server nachgebaut? Rückmeldungen sind willkommen, über das Repository des Kurses oder direkt:

- **Repository (Forgejo):** [code.do9ita.de/Tom/selbst-cloud-wiki](https://code.do9ita.de/Tom/selbst-cloud-wiki)
- **Repository (GitHub-Spiegel):** [github.com/tomirgang/selbst-cloud-wiki](https://github.com/tomirgang/selbst-cloud-wiki)
- **E-Mail:** tom@selbst-cloud.de
- **Mastodon:** @tom@chaos.social
- **Matrix:** @tom:do9ita.de

Die Beispiel-Repositories zu jedem Kapitel liegen im eigenen Forgejo ([[Dienste/Forgejo]]) und als Spiegel auf GitHub.

## Lizenz

Texte stehen unter [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.de), Code (Compose-Dateien, Skripte, Playbooks, Manifeste) unter der MIT-Lizenz. Du darfst alles nutzen, anpassen und weitergeben; bei den Texten mit Namensnennung und unter derselben Lizenz.

Begleitende Artikel zu jedem Kapitel erscheinen auf [tomirgang.de](https://tomirgang.de).
