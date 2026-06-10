# Enterprise Middleware: ERP & CRM Data Synchronization

Dieses Projekt ist eine maßgeschneiderte Middleware-Lösung (entwickelt in TypeScript), die eine nahtlose, automatisierte Datenkommunikation zwischen verschiedenen Unternehmensplattformen sicherstellt. Das System verbindet E-Commerce/ERP (Billbee), CRM (Monday.com), Kommunikation (Webex) und Marketing (Brevo) in einer strikten, sequenziellen Pipeline.

## Projekt-Historie & Meine Rolle

Dieses System wurde ursprünglich als reine ERP-Marketing-Schnittstelle (Billbee & Brevo) im Team initiiert. Nach meinem Onboarding in das Projekt habe ich die Architektur maßgeblich erweitert und skaliert.

**Mein Verantwortungsbereich (Feature & Architecture Expansion):**
* **Legacy-Integration & Refactoring:** Übernahme, Wartung und Optimierung der bestehenden Billbee- und Brevo-Codebasis.
* **Core Feature Development:** Eigenständige Konzeption und Entwicklung der **Webex VoIP Integration** sowie der bidirektionalen **Monday.com CRM-Logik**.
* **Pipeline-Orchestrierung:** Strukturierung aller asynchronen Tasks (bestehende und neue) in eine sequenzielle Pipeline, um "Race Conditions" und Dateninkonsistenzen in der gewachsenen Systemlandschaft zu eliminieren.

## Architektur & Tech Stack
Aus den Architektur-Anforderungen geht hervor, dass die Datenkonsistenz höchste Priorität hat. Daher wurde das System in **TypeScript (Node.js)** entwickelt und nutzt eine relationale **PostgreSQL**-Datenbank zur Zwischenspeicherung und Abgleichung der Datensätze.

* **Language:** TypeScript / Node.js
* **Package Manager:** Yarn
* **Database:** PostgreSQL
* **Integrations (REST/OAuth):** Monday.com API, Webex API, Billbee API, Brevo API, DHL Tracking

### 1. ERP to CRM Sync (Billbee ➔ Monday.com)
* Abruf aller neuen Kundenstämme, Adressdaten und Bestellungen aus Billbee.
* **Upsert-Logik Monday:** Prüfung, ob der Kunde in Monday.com existiert. Falls nicht, erfolgt eine automatisierte Neuanlage.
* Anlage der Bestellung und automatisierte Übergabe an das **DHL Tracking-System**.
* Aktualisierung der Umsatzdaten (Revenue) und Kundenhistorie im CRM.

### 2. CRM to ERP Sync (Monday.com ➔ Billbee)
* Bidirektionaler Abgleich: Prüfung, ob CRM-Kunden bereits im Billbee-System erfasst sind (automatisierte Neuanlage bei Bedarf).
* Trigger-basierte Erstellung der Erstbestellung, sobald ein definierter Status in Monday.com erreicht wird.

### 3. Marketing & Communication Sync
* **Brevo Integration:** Synchronisation der bereinigten Kontaktdaten für das E-Mail-Marketing.
* **Webex VoIP Routing (Monday ➔ Webex):** Die Middleware durchsucht Webex anhand eindeutiger E-Mail-Identifikatoren.
  * *Update:* Bestehende Kontakte werden mit neuen CRM-Daten angereichert.
  * *Insert:* Neue CRM-Kontakte werden direkt als Webex-Kontakt angelegt, um die Caller-ID bei eingehenden Anrufen sofort bereitzustellen.
 
    **Sie benötigen eine ähnliche Integrationslösung für Ihre Systemlandschaft?**  
Lassen Sie uns über Ihre Architektur sprechen: [Mein LinkedIn Profil](https://www.linkedin.com/in/richard-spengler)
