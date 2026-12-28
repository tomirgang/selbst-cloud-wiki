# Mailserver



Ein eigener Mailserver empfängt, speichert und versendet Mails für die eigene Domain. Fertige Pakete bündeln die nötigen Teile (SMTP, IMAP, Spamfilter, Webmail). Der Kurs betreibt keinen und rät für kleine Gruppen davon ab ([[Gemeinsam/Dienstkatalog]]).

## Links

- **Homepage:** https://stalw.art (Stalwart), https://mailcow.email (Mailcow), https://mailu.io (Mailu)
- **Quellcode:** https://github.com/stalwartlabs/stalwart, https://github.com/mailcow/mailcow-dockerized, https://github.com/Mailu/Mailu
- **Lizenz:** Stalwart: AGPL-3.0 und eigene Enterprise-Lizenz; Mailcow: GPL-3.0; Mailu: MIT

## Im Kurs

Nicht im Kurs. Der Kurs verschickt Benachrichtigungen über einen Mailanbieter; die nötigen DNS-Einträge stehen in [[Gemeinsam/Domain und DNS]].

## Pro

- Volle Kontrolle über Postfächer und Daten
- Keine Kosten pro Postfach
- Stalwart: ein Programm in Rust für SMTP, IMAP, JMAP und Spamfilter

## Contra

- Zustellbarkeit: Mails kleiner Server landen oft im Spam, IPs aus Rechenzentren stehen häufig auf Sperrlisten
- Ein Ausfall kann Mails kosten
- Zusätzliche offene Ports und ständige Angriffe
- Dauerhaft hoher Pflegeaufwand; Mailcow bringt eine eigene Docker-Verwaltung mit

## Alternativen

- **Gemieteter Mailanbieter mit eigener Domain** (empfohlen), etwa mailbox.org ([[Kapitel 0/Anhang D Mail mit mailbox.org]])
- **docker-mailserver:** Mailserver in einem Container, Konfiguration als Dateien
- **Mail-in-a-Box:** vollständiger Mailserver auf einem eigenen Server

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
