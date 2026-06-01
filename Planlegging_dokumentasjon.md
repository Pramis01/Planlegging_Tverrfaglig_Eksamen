# Planleggingsdokument – Tverrfaglig Praktisk Eksamen

## Prosjekt

Linux-basert hjemmeserver med Ubuntu Server 24 LTS.

Serveren skal kjøre følgende tjenester:

* Apache Web Server
* Samba File Server
* Jellyfin Media Server
* SSH
* UFW Firewall

Dokumentasjonen er allerede utarbeidet før eksamen og vil bli brukt som støtte under gjennomføringen. En enkel nettside er allerede utarbeidet som fungerer som en portal for serveren som viser de tilgjengelige tjenestene og inneholder lenker til de ulike ressursene. Fokus under eksamen vil derfor være på installasjon, konfigurasjon, testing og demonstrasjon av tjenestene.

---
 
# Mål

Målet med eksamensprosjektet er å bygge opp servermiljøet fra bunnen av og demonstrere praktiske ferdigheter innen:

* Linux-administrasjon
* Nettverk
* IT-drift
* Sikkerhet
* Feilsøking
* Automatisering

---

# Gjennomføringsplan

## Fase 1 – Klargjøring av server

* Installere Ubuntu Server 24 LTS
* Kontrollere nettverkstilkobling
* Oppdatere systemet
* Installere nødvendige pakker

Forventet resultat:

* Fungerende Ubuntu-server med nettverkstilgang

---

## Fase 2 – Konfigurering av sikkerhet

* Installere og konfigurere UFW
* Åpne nødvendige porter
* Installere og konfigurere SSH
* Teste SSH-tilkobling

Forventet resultat:

* Serveren kan administreres eksternt
* Kun nødvendige porter er åpne

---

## Fase 3 – Installere tjenester

### Apache

* Installere Apache
* Starte tjenesten
* Teste tilgang via nettleser

### Samba

* Installere Samba
* Opprette delt mappe
* Konfigurere tilgang
* Teste filoverføring

### Jellyfin

* Installere Jellyfin
* Opprette mediebiblioteker
* Konfigurere tilgang
* Teste avspilling av media

Forventet resultat:

* Alle tjenester fungerer korrekt

---

## Fase 4 – Testing og feilsøking

* Kontrollere status på alle tjenester
* Teste Samba
* Teste Jellyfin
* Teste Apache
* Teste SSH
* Kontrollere UFW-regler

Forventet resultat:

* Stabil og fungerende server

---

## Fase 5 – Automatisering

* Implementere Restart_Services.sh
* Teste scriptet
* Demonstrere hvordan scriptet brukes

Forventet resultat:

* Effektiv administrasjon av tjenestene

---

## Fase 6 – Presentasjon

* Demonstrere serveren
* Forklare nettverksdiagram
* Forklare sikkerhetsvalg
* Forklare dokumentasjonen
* Demonstrere tjenestene i drift

Forventet resultat:

* Fullført og dokumentert hjemmeserverprosjekt
