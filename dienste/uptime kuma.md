# Uptime Kuma



Uptime Kuma prüft in festen Abständen Webseiten, Ports, DNS-Namen und Zertifikate und meldet Ausfälle über Mail und viele Messenger. Optional mit öffentlicher Statusseite.

## Links

- **Homepage:** https://uptime.kuma.pet
- **Quellcode:** https://github.com/louislam/uptime-kuma
- **Lizenz:** MIT

## Im Kurs

Überwachung in [[Kapitel 1/Hinschauen]] und [[Kapitel 2/Hinschauen]], nur für die Gruppe `admin`. In Kapitel 3 als Wächter außerhalb des Clusters ([[Kapitel 3/Uptime Kuma außerhalb des Clusters]]).

## Pro

- Einrichtung komplett in der Oberfläche, in wenigen Minuten
- Über 90 Benachrichtigungswege, darunter Mail, Matrix ([[Dienste/Matrix]]) und ntfy
- Warnt vor ablaufenden Zertifikaten
- Statusseite für Nutzer ohne Zusatzwerkzeug

## Contra

- Konfiguration liegt in der Datenbank, nicht als Datei; schlecht versionierbar
- Nur erreichbar oder nicht erreichbar, keine Messwerte über die Zeit wie bei Prometheus
- Auf demselben Server kann es den Ausfall des Servers nicht melden

## Alternativen

- **Gatus:** Konfiguration als YAML-Datei, gut für GitOps
- **Upptime:** läuft komplett in GitHub Actions, kein eigener Server
- **Prometheus mit Blackbox Exporter und Alertmanager:** Messwerte und Alarme, deutlich mehr Aufwand (Kapitel 3)
- **Healthchecks:** für Aufgaben, die sich melden sollen (Cron, Backups), statt für Webseiten

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
