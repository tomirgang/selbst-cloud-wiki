# Linkding



Linkding ist eine schlichte Sammlung von Lesezeichen mit Schlagworten, Suche und Browser-Erweiterung. Jede Person hat ihre eigene Sammlung und kann einzelne Lesezeichen für andere freigeben. Ein eigenes Image archiviert zusätzlich die Seiten.

## Links

- **Homepage:** https://linkding.link
- **Quellcode:** https://github.com/sissbruecker/linkding
- **Lizenz:** MIT

## Im Kurs

Zweiter Dienst in [[Kapitel 1/Weitere Dienste]] und [[Kapitel 2/Weitere Dienste]], Anmeldung über Forward-Auth mit Auth-Proxy.

## Pro

- Klein, ein Container, SQLite oder PostgreSQL
- Browser-Erweiterungen für Firefox und Chrome
- Auth-Proxy und OIDC möglich, Konten entstehen bei der ersten Anmeldung
- Aktualisiert seine Datenbank selbst, verträgt automatische Updates

## Contra

- Wenige Funktionen für gemeinsame Arbeit: keine gemeinsamen Sammlungen mit Rechten je Gruppe
- Auth-Proxy ist nur sicher, solange niemand außer dem Pförtner den Dienst erreicht
- Browser-Erweiterung und Apps brauchen hinter Forward-Auth eine Ausnahme für `/api/`
- API-Token gelten unabhängig von Authentik ([[Dienste/Authentik]]): Beim Ausscheiden das Konto auch in Linkding deaktivieren

## Alternativen

- **Linkwarden:** gemeinsame Sammlungen, speichert Seiten als Kopie, braucht PostgreSQL
- **Karakeep (früher Hoarder):** Lesezeichen, Notizen und Bilder, optional mit automatischen Schlagworten
- **Shaarli:** sehr schlicht, PHP ohne Datenbank
- **Wallabag:** zum späteren Lesen von Artikeln, weniger zum Sammeln

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
