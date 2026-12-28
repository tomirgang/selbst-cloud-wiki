# RustDesk



RustDesk ist eine Fernwartung für Windows, macOS, Linux, Android und iOS. Der eigene Server vermittelt die Verbindungen (hbbs) und leitet sie weiter, wenn keine direkte Verbindung möglich ist (hbbr).

## Links

- **Homepage:** https://rustdesk.com
- **Quellcode:** https://github.com/rustdesk/rustdesk-server (Server), https://github.com/rustdesk/rustdesk (Apps)
- **Lizenz:** AGPL-3.0; die Pro-Version des Servers ist kostenpflichtig

## Im Kurs

Nicht als Lektion; empfohlen ab Kapitel 2 in eigener Wohnung, wegen eigener Ports.

## Pro

- Eigener Vermittlungsserver statt fremder Cloud
- Klein, unter 100 MB
- Apps für alle Plattformen, ohne Konto nutzbar
- Verbindungen Ende-zu-Ende-verschlüsselt

## Contra

- Eigene Ports (TCP und UDP 21115 bis 21119) an Traefik vorbei; verletzt die Regel "nur ein Eingang"
- Keine Anbindung an Authentik ([[Dienste/Authentik]]) in der freien Version
- Benutzerverwaltung und Adressbuch nur in der Pro-Version
- Fernwartung ist ein lohnendes Ziel: Wer den Server übernimmt, sieht, wer mit wem verbunden ist

## Alternativen

- **MeshCentral:** Fernwartung über den Browser, Agent auf den Rechnern, läuft über HTTPS
- **Apache Guacamole:** RDP, VNC und SSH im Browser, gut hinter Forward-Auth
- **SSH und VNC über WireGuard:** ohne zusätzlichen Dienst, für technisch erfahrene Nutzer
- **Gemietet:** TeamViewer, AnyDesk (proprietär)

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
