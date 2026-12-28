# Authentik



Authentik ist ein Identity Provider: Er verwaltet Konten und Gruppen und meldet Personen bei anderen Diensten an, per OIDC, SAML, LDAP oder Forward-Auth über den Reverse Proxy. Anmeldung mit Passkeys, Abläufe (Flows) für Anmeldung, Registrierung und Wiederherstellung lassen sich in der Oberfläche anpassen.

## Links

- **Homepage:** https://goauthentik.io
- **Quellcode:** https://github.com/goauthentik/authentik
- **Lizenz:** überwiegend MIT; Funktionen der Enterprise-Ausgabe unter eigener Lizenz

## Im Kurs

Hausausweis in allen drei Kapiteln: [[Kapitel 1/Der Hausausweis]], [[Kapitel 2/Der Hausausweis]], [[Kapitel 3/Authentik im Cluster]]. Grundsätze in [[Gemeinsam/Authentik-Konzept]].

## Pro

- Alle gängigen Verfahren in einem Dienst: OIDC, SAML, LDAP, Forward-Auth für Traefik
- Passkeys, Gruppen und Bindungen in einer verständlichen Oberfläche
- Konfiguration als Blueprints (YAML) möglich, passt zu Kapitel 3

## Contra

- Braucht etwa 1 bis 1,5 GB Arbeitsspeicher mit PostgreSQL, mehr als schlanke Alternativen
- Hauptversionen müssen der Reihe nach eingespielt werden, deshalb keine automatischen Updates
- Ausfallrisiko: Fällt Authentik aus, sind alle Dienste hinter dem Hausausweis gesperrt

## Alternativen

- **Keycloak:** sehr verbreitet und ausgereift, Java, mehr Speicher, komplexere Oberfläche
- **Authelia:** schlank, Konfiguration als Datei, Benutzer in Datei oder LDAP, OIDC-Anbieter eingebaut
- **Zitadel:** mandantenfähig, für größere Organisationen
- **Kanidm:** schlank, in Rust, mit eigenem LDAP und Unix-Anmeldung
- **Pocket ID:** sehr einfach, nur OIDC mit Passkeys

***

Zurück zum [[Gemeinsam/Dienstkatalog]]
