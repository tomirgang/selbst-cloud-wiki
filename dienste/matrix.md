# Matrix



Matrix ist ein offenes Protokoll für Chat mit Föderation: Server verschiedener Betreiber tauschen Nachrichten aus, ähnlich wie bei Mail. Synapse ist der Referenz-Server, Element die bekannteste App. Räume können Ende-zu-Ende-verschlüsselt sein.

## Links

- **Homepage:** https://matrix.org (Protokoll), https://element-hq.github.io/synapse (Synapse)
- **Quellcode:** https://github.com/element-hq/synapse
- **Lizenz:** AGPL-3.0 (Synapse)

## Im Kurs

Nicht als Lektion; Empfehlung ab Kapitel 2 in eigener Wohnung ([[Gemeinsam/Dienstkatalog]]).

## Pro

- Föderation: Austausch mit Nutzern anderer Server, ohne zentrale Plattform
- Ende-zu-Ende-Verschlüsselung
- Apps für alle Plattformen, Bridges zu anderen Messengern
- Anmeldung über OIDC an Authentik ([[Dienste/Authentik]]) möglich

## Contra

- Synapse braucht viel Speicher, die Datenbank wächst mit der Föderation
- Sprach- und Videoanrufe brauchen einen TURN-Server mit eigenen Ports
- Metadaten (wer in welchem Raum) gehen bei Föderation an fremde Server
- Verschlüsselung und Geräteprüfung verwirren manche Nutzer

## Alternativen

- **Tuwunel, Conduit:** schlankere Matrix-Server in Rust, weniger Funktionen
- **XMPP (Prosody, ejabberd):** älteres föderiertes Protokoll, sehr schlank
- **Zulip:** Chat mit Themen, gut für Diskussionen, keine Föderation
- **Mattermost, Rocket.Chat:** Team-Chat, teils Funktionen nur mit Lizenz
- **Gemietet:** Signal-Gruppen, ein Matrix-Server eines Anbieters

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
