# Enterprise Middleware: ERP & CRM Data Synchronization

This project is a custom-built middleware solution (developed in TypeScript) that ensures seamless, automated data communication across various enterprise platforms. The system connects E-Commerce/ERP (Billbee), CRM (Monday.com), Communication (Webex), and Marketing (Brevo) within a strict, sequential pipeline.

## Project History & My Role

This system was originally initiated by a team as a pure ERP-to-Marketing interface (Billbee & Brevo). After onboarding onto the project, I significantly expanded and scaled the architecture.

**My Responsibilities (Feature & Architecture Expansion):**
* **Legacy Integration & Refactoring:** Took over, maintained, and optimized the existing Billbee and Brevo codebase.
* **Core Feature Development:** Independently designed and developed the **Webex VoIP Integration** as well as the bidirectional **Monday.com CRM Logic**.
* **Pipeline Orchestration:** Structured all asynchronous tasks (both legacy and new) into a sequential pipeline to eliminate race conditions and data inconsistencies within the complex system landscape.

## Architecture & Tech Stack

Based on architectural requirements, data consistency is the highest priority. Therefore, the system was built using **TypeScript (Node.js)** and utilizes a relational **PostgreSQL** database to stage and synchronize data records.

* **Language:** TypeScript / Node.js
* **Package Manager:** Yarn
* **Database:** PostgreSQL
* **Integrations (REST/OAuth):** Monday.com API, Webex API, Billbee API, Brevo API, DHL Tracking

## Pipeline & Automation Workflow

To prevent race conditions, the engine executes all tasks in a strictly defined order (Sequential Execution):

### 1. ERP to CRM Sync (Billbee ➔ Monday.com)
* Fetches all new customer records, address data, and orders from Billbee.
* **Monday Upsert Logic:** Checks if the customer exists in Monday.com. If not, automatically creates a new profile.
* Creates the order and automatically forwards it to the **DHL Tracking System**.
* Updates revenue data and customer history within the CRM.

### 2. CRM to ERP Sync (Monday.com ➔ Billbee)
* Bidirectional alignment: Verifies if CRM customers are already registered in the Billbee system (triggers auto-creation if necessary).
* Automatically generates the initial order as soon as a defined status is reached in Monday.com.

### 3. Marketing & Communication Sync
* **Brevo Integration:** Synchronizes cleaned contact data for email marketing campaigns.
* **Webex VoIP Routing:** The middleware searches Webex using unique email identifiers.
* **Webex Update Protocol:** Existing contacts are enriched with the latest CRM data.
* **Webex Insert Protocol:** New CRM contacts are created directly in Webex to instantly provide Caller ID for incoming calls.

---

**Do you need a similar integration solution for your system architecture?**  
Let's discuss your technical requirements: [My LinkedIn Profile](https://www.linkedin.com/in/richard-spengler)
