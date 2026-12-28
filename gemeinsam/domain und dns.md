# Domain und DNS



## Worum es geht

Die Domain ist die Adresse des Hauses. Das DNS ist das Adressbuch, das aus `vault.example.org` die IP-Adresse des Servers macht. Wer die Domain kontrolliert, kontrolliert, wohin Besucher und Mails gehen. Das Konto beim Registrar ist deshalb genauso wertvoll wie der Zugang zum Server.

## Die Domain wählen

- **Endung:** `.de`, `.org`, `.eu` und ähnliche sind günstig und bekannt. Exotische Endungen werden von manchen Mailfiltern schlechter bewertet.
- **Registrar:** ein Anbieter mit Sitz in der EU, Zwei-Faktor-Anmeldung und einer API für DNS, falls du später Kapitel 3 machst ([[Kapitel 3/DNS als Code]]) oder Zertifikate per DNS-01 holst.
- **Automatische Verlängerung** einschalten und eine Zahlungsart hinterlegen, die nicht abläuft. Eine verfallene Domain kann ein Fremder registrieren und dann Mails an eure Adressen empfangen.
- **Inhaber:** Bei einem Verein der Verein, nicht die Privatperson, die gerade die Technik macht. Sonst hängt die Domain an einer Person, die den Verein vielleicht verlässt.
- **Zugang:** mindestens zwei Personen, Zwei-Faktor-Anmeldung, Notfallzugang wie beim Server ([[Gemeinsam/Planung und Bedrohungsmodell]]).

## Eine Subdomain pro Dienst

Im Kurs bekommt jeder Dienst eine eigene Subdomain: `auth.example.org`, `vault.example.org`, `links.example.org`.

- **Vorteil:** Viele Dienste funktionieren nur auf einer eigenen Domain richtig. Browser trennen Cookies und Rechte nach Domain, ein Fehler in einem Dienst erreicht die Cookies eines anderen schwerer.
- **Alternative Unterpfade** (`example.org/vault`): eine Adresse weniger, aber viele Dienste unterstützen sie nicht oder nur mit Zusatzeinstellungen.

## Die Einträge

- **`A`** zeigt einen Namen auf eine IPv4-Adresse, **`AAAA`** auf eine IPv6-Adresse.
- **Wildcard `*.example.org`:** jede Subdomain landet beim Server, ohne eigenen Eintrag. Bequem, weil ein neuer Dienst keinen DNS-Eintrag braucht. Nachteil: Auch Tippfehler und erfundene Namen landen beim Pförtner; er antwortet dann mit `404`. Einzelne Einträge je Dienst sind übersichtlicher, aber ein Schritt mehr bei jedem Dienst.
- **TTL** (Time to Live): wie lange andere sich einen Eintrag merken. Eine Stunde ist ein guter Wert. Vor einem Umzug auf fünf Minuten senken, damit die Umstellung schnell überall ankommt, danach wieder erhöhen.
- **`CAA`:** legt fest, welche Zertifizierungsstellen Zertifikate für die Domain ausstellen dürfen. `example.org. CAA 0 issue "letsencrypt.org"` verhindert, dass eine andere Stelle sich täuschen lässt. Wenig Aufwand, empfohlen.

## Zertifikate und DNS

Let's Encrypt prüft vor jedem Zertifikat, dass du die Domain wirklich kontrollierst:

- **HTTP-01:** Let's Encrypt ruft eine Adresse unter `http://NAME/.well-known/acme-challenge/` auf, der Pförtner antwortet. Braucht nur Port 80, keine API. Ein Zertifikat je Name, nur für Namen, die aus dem Internet erreichbar sind. So in allen drei Kapiteln.
- **DNS-01:** Der Pförtner legt einen Eintrag `_acme-challenge` im DNS an. Braucht eine API des DNS-Anbieters und ein Token dafür, erlaubt aber Wildcard-Zertifikate und funktioniert auch für Dienste, die nicht aus dem Internet erreichbar sind. In Kapitel 3 optional mit cert-manager, nötig für Namen, die nur im VPN erreichbar sind ([[Kapitel 3/Traefik und cert-manager]]).

**Zertifikate sind öffentlich:** Jedes Zertifikat landet in öffentlichen Protokollen (Certificate Transparency). Wer sucht, findet alle Subdomains, für die du ein Zertifikat hast, auch `pve.example.org`. Ein Name ist also kein Versteck. Ein Wildcard-Zertifikat verrät die einzelnen Namen nicht, setzt aber DNS-01 voraus.

## Mail-Einträge

Verschickt der Server Mails unter deiner Domain (Benachrichtigungen, Einladungen), prüfen Empfänger, ob er das darf:

- **SPF:** ein `TXT`-Eintrag, der sagt, welche Server für die Domain Mails senden dürfen. Beim Versand über einen Mailanbieter steht dessen Angabe darin.
- **DKIM:** eine Signatur, deren öffentlicher Schlüssel im DNS steht. Den Eintrag liefert der Mailanbieter.
- **DMARC:** sagt Empfängern, was mit Mails passieren soll, die SPF und DKIM nicht bestehen, und wohin Berichte gehen. Für den Anfang `p=none` mit Berichten, später `p=quarantine`.

Ohne diese Einträge landen Mails des Servers oft im Spam. Einen eigenen Mailserver ([[Dienste/Mailserver]]) betreibt der Kurs nicht ([[Gemeinsam/Dienstkatalog]]).

## Weitere Hinweise

- **Eine zweite Domain für die Überwachung:** Ein Wächter, der unter derselben Domain läuft, schweigt, wenn genau diese Domain ein Problem hat. Kapitel 3 nutzt dafür `example.net` ([[Kapitel 3/Uptime Kuma außerhalb des Clusters]]).
- **DNSSEC** schützt Antworten des DNS gegen Fälschung. Viele Registrare schalten es mit einem Klick ein. Ein Fehler bei der Einrichtung oder beim Wechsel des Anbieters macht die Domain allerdings ganz unerreichbar; beim Umzug der Domain zuerst DNSSEC abschalten.
- **Einträge aufschreiben:** Wer DNS in der Oberfläche des Anbieters pflegt, notiert alle Einträge an einer Stelle, damit ein Neuaufbau sie kennt.

***

Zurück zur [[Home]]
