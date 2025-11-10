# Make.com Templates - Ghid Rapid

Această colecție conține 8 template-uri gata de folosit pentru automatizări Make.com.

## Cum să Folosești Template-urile

### Metoda 1: Import Direct în Make.com

1. **Descarcă template-ul JSON** pe care îl vrei
2. Deschide [Make.com](https://www.make.com) și autentifică-te
3. Click pe **"Scenarios"** în meniul stânga
4. Click pe **"Create a new scenario"**
5. În editor, click pe meniul **"⋮"** (trei puncte) din colțul dreapta sus
6. Selectează **"Import Blueprint"**
7. Încarcă fișierul JSON descărcat
8. Configurează conexiunile pentru fiecare modul
9. Testează scenariul cu **"Run once"**
10. Activează scenariul cu switch-ul **"ON"**

### Metoda 2: Recreare Manuală

Dacă preferi să înveți prin construire:

1. Deschide fișierul JSON în orice editor text
2. Citește structura `flow` pentru a vedea modulele
3. Creează scenariul pas cu pas în Make.com
4. Adaugă fiecare modul în ordinea din JSON
5. Configurează parametrii conform descrierii

## Cataloagul de Template-uri

### 🟢 Nivel Începător

#### 01. Webhook to Email
**Fișier**: `01-webhook-to-email.json`

**Ce face**: Primește date printr-un webhook și trimite notificare prin email

**Module necesare**:
- Webhooks: Custom Webhook
- Email: Send an Email

**Configurare rapidă**:
```
1. Creează webhook → Obții URL
2. Configurează email-ul destinatar
3. Mapează {{1.email}} și {{1.message}}
4. Testează cu: curl -X POST [URL] -d '{"email":"test@example.com","message":"Test"}'
```

**Use Cases**:
- ✅ Notificări formular de contact
- ✅ Alerte sistem
- ✅ Confirmări automate

---

### 🟡 Nivel Intermediar

#### 02. Google Sheets Automation
**Fișier**: `02-google-sheets-automation.json`

**Ce face**: Monitorizează Google Sheets, procesează rândurile noi și actualizează rezultatele

**Module necesare**:
- Google Sheets: Watch Rows
- Filter
- HTTP: Make a Request
- Google Sheets: Update a Row

**Configurare necesară**:
- 📊 Google Sheets cu coloane: status, data, result
- 🔗 API endpoint pentru procesare
- ✅ Permisiuni Google Sheets

**Use Cases**:
- ✅ Procesare comenzi
- ✅ Actualizare inventory
- ✅ Workflow de aprobare
- ✅ Raportare automată

---

#### 03. Slack Notifications
**Fișier**: `03-slack-notifications.json`

**Ce face**: Agregă notificări din multiple surse și le centralizează pe Slack

**Module necesare**:
- Webhooks: Custom Webhook
- Router (3 rute)
- Text Parser
- Slack: Send a Message

**Configurare necesară**:
- 💬 Slack workspace cu bot instalat
- 📝 Canal #notifications creat
- 🔗 Webhook URL pentru fiecare sursă

**Use Cases**:
- ✅ Notificări echipă centralizate
- ✅ Alertă monitoring sistem
- ✅ Status updates în timp real

---

#### 08. Invoice Automation
**Fișier**: `08-invoice-automation.json`

**Ce face**: Automatizează crearea facturilor, trimiterea lor și reminder-uri pentru plăți

**Module necesare**:
- Google Sheets: Watch Rows
- Google Docs: Create from Template
- Google Drive: Export to PDF
- Email: Send an Email (x2)
- Schedule: Custom Schedule
- Slack: Send a Message

**Configurare necesară**:
- 📊 Google Sheets cu baza de date facturi
- 📄 Template Google Docs pentru facturi
- 📧 Email service configurat
- 💬 Slack (optional)

**Structura Google Sheets necesară**:
```
| invoice_number | client_name | client_email | total_amount | due_date | status | items_list |
|----------------|-------------|--------------|--------------|----------|--------|------------|
```

**Use Cases**:
- ✅ Facturare automată lunară
- ✅ Reminder-uri plăți restante
- ✅ Tracking facturi trimise
- ✅ Raportare financiară

---

### 🔴 Nivel Avansat

#### 04. AI Content Generator
**Fișier**: `04-ai-content-generator.json`

**Ce face**: Folosește OpenAI pentru a genera conținut și îl publică automat pe WordPress

**Module necesare**:
- Schedule: Every Day
- Google Sheets: Search Rows
- OpenAI: Create a Completion
- WordPress: Create a Post
- Google Sheets: Update a Row

**Configurare necesară**:
- 🤖 OpenAI API Key
- 📝 WordPress site cu REST API activat
- 📊 Google Sheets cu topicuri
- 💰 Credite OpenAI

**Structura Google Sheets**:
```
| topic | keywords | category | title | status | post_url | publish_date |
|-------|----------|----------|-------|--------|----------|--------------|
```

**Cost estimativ**: ~$0.02-0.10 per articol (GPT-4)

**Use Cases**:
- ✅ Content marketing automation
- ✅ Blog posting scheduler
- ✅ Newsletter generation
- ✅ Social media content

---

#### 05. E-commerce Order Processing
**Fișier**: `05-ecommerce-order-processing.json`

**Ce face**: Pipeline complet de procesare comenzi din Shopify

**Module necesare**:
- Shopify: Watch Orders
- Filter (financial_status = paid)
- Google Sheets: Add a Row
- Email: Send an Email
- HTTP: Make a Request (Shipping API)
- Slack: Send a Message

**Configurare necesară**:
- 🛒 Shopify store conectat
- 📧 Email service (Gmail/SendGrid)
- 📦 Shipping API (ex: ShipStation, EasyShip)
- 💬 Slack workspace

**Integrări API necesare**:
```
Shopify → [Filter Paid Orders] → Branch 1: Google Sheets (log)
                                → Branch 2: Customer Email
                                → Branch 3: Shipping API
                                → Branch 4: Slack Notification
```

**Use Cases**:
- ✅ Procesare automată comenzi
- ✅ Notificări instant pentru echipa sales
- ✅ Integrare automată cu curier
- ✅ Tracking comenzi centralizat

---

#### 06. Social Media Scheduler
**Fișier**: `06-social-media-scheduler.json`

**Ce face**: Publică conținut pe Facebook, Twitter, LinkedIn, Instagram dintr-o singură sursă

**Module necesare**:
- Google Sheets: Watch Rows
- Google Drive: Download a File
- Router (4 rute: FB, Twitter, LinkedIn, Instagram)
- Facebook: Create a Post
- Twitter: Create a Tweet
- LinkedIn: Create a Post
- Instagram: Create a Post
- Aggregator
- Google Sheets: Update a Row

**Configurare necesară**:
- 📊 Google Sheets cu calendar conținut
- 📸 Google Drive pentru imagini
- 🔗 Toate platformele social media conectate
- ✅ Business accounts pentru Instagram

**Structura Google Sheets**:
```
| content | image_url | scheduled_time | facebook | twitter | linkedin | instagram | status |
|---------|-----------|----------------|----------|---------|----------|-----------|--------|
```

**Limitări importante**:
- Instagram necesită Business Account
- Twitter: max 280 caractere
- LinkedIn: diferite formate pentru profile vs pages

**Use Cases**:
- ✅ Social media management multi-platformă
- ✅ Content distribution consistency
- ✅ Time-zone scheduling
- ✅ Brand consistency

---

#### 07. Lead Generation & CRM
**Fișier**: `07-lead-generation-crm.json`

**Ce face**: Capturează lead-uri, le enrichează cu date externe, calculează scoring și le adaugă în CRM

**Module necesare**:
- Webhooks: Custom Webhook
- Data Store: Search Records
- Router (new vs existing lead)
- HTTP: Make a Request (Clearbit API)
- Tools: Set Variables (lead scoring)
- HubSpot: Create a Contact
- Email: Send an Email (high priority)
- Data Store: Add/Update Record

**Configurare necesară**:
- 🎯 HubSpot sau alt CRM conectat
- 🔍 Clearbit API key (optional, pentru enrichment)
- 💾 Data Store creat în Make.com
- 📧 Email pentru notificări sales

**Lead Scoring Logic**:
```javascript
CEO → 100 puncte
CTO/CIO → 90 puncte
Director → 70 puncte
Manager → 50 puncte
Altele → 30 puncte

Priority:
>= 80: High
>= 50: Medium
< 50: Low
```

**Data Store Structure**:
```json
{
  "email": "text",
  "first_seen": "date",
  "last_interaction": "date",
  "interaction_count": "number",
  "hubspot_id": "text"
}
```

**Use Cases**:
- ✅ Lead qualification automată
- ✅ Data enrichment pentru contacte
- ✅ Lead scoring inteligent
- ✅ Notificări instant pentru sales team
- ✅ Tracking interacțiuni lead

---

## Cerințe Generale

### Toate Template-urile

- ✅ Cont Make.com (plan gratuit OK pentru testare)
- ✅ Conexiuni autorizate pentru fiecare serviciu
- ✅ Acces la internet stabil

### API Keys Necesare (după caz)

| Template | API Keys Necesare |
|----------|-------------------|
| 01-03 | Niciunul (doar conexiuni standard) |
| 04 | OpenAI API Key |
| 05 | Shopify API, Shipping API |
| 06 | Social Media API tokens (auto prin conexiuni) |
| 07 | HubSpot API, Clearbit API (optional) |
| 08 | Google Workspace APIs |

## Costuri Estimate Operații

Bazat pe planul gratuit Make.com (1,000 ops/lună):

| Template | Ops/Rulare | Frecvență Recomandată | Ops/Lună |
|----------|------------|------------------------|----------|
| 01 | 2 | La cerere | Variabil |
| 02 | 4-10 | Fiecare oră | ~2,880 |
| 03 | 3-6 | La cerere | Variabil |
| 04 | 5 | Zilnic | 150 |
| 05 | 6-8 | Continuu | ~14,400* |
| 06 | 8-12 | Conform schedule | ~360 |
| 07 | 8-12 | La cerere | Variabil |
| 08 | 4-6 | Zilnic + Event | ~600 |

*Template 05 necesită plan plătit pentru volum mare

## Troubleshooting Comun

### ❌ "Module returned an error"

**Cauze posibile**:
1. Conexiune expirată → Reconectează
2. API rate limit → Reduce frecvența
3. Date invalide → Verifică mapping-ul
4. Permisiuni insuficiente → Verifică scopes

### ❌ "Invalid data structure"

**Soluție**:
1. Click pe modul problemă
2. Verifică panoul de mapping
3. Asigură-te că toate câmpurile există
4. Folosește funcții `if(exists())` pentru câmpuri opționale

### ❌ "Connection timed out"

**Soluție**:
1. Crește timeout în Advanced settings
2. Verifică dacă API-ul extern este disponibil
3. Reduce cantitatea de date procesate

### ❌ "Too many operations"

**Soluție**:
1. Optimizează scenario-ul (vezi Best Practices)
2. Reduce frecvența de rulare
3. Upgrade la plan plătit
4. Folosește filtre mai restrictive

## Best Practices Template-uri

### ✅ Înainte de Import

1. **Citește documentația**: Înțelege ce face template-ul
2. **Verifică cerințele**: Ai toate API keys-urile?
3. **Pregătește datele**: Sheets-uri, template-uri Google Docs, etc.
4. **Backup**: Salvează scenarii existente

### ✅ După Import

1. **Redenumește**: Dă un nume relevant scenario-ului
2. **Notează modulele**: Adaugă note explicative
3. **Testează pe părți**: Run individual modules
4. **Testează cu date reale**: Nu doar dummy data
5. **Monitorizează prima zi**: Verifică executions history

### ✅ Optimizare

1. **Reduce operațiile**:
   - Folosește filtre devreme
   - Limitează "Maximum results"
   - Batch operations când posibil

2. **Error handling**:
   - Adaugă error handlers pe module critice
   - Set up notificări pentru erori
   - Log erori în Google Sheets

3. **Securitate**:
   - Nu împărtăși API keys
   - Folosește conexiuni Make, nu hardcode
   - Activează 2FA pe Make.com
   - Limitează webhook URLs

## Suport și Ajutor

### Resurse Oficiale
- 📚 [Make.com Help](https://www.make.com/en/help)
- 🎓 [Make Academy](https://www.make.com/en/academy)
- 💬 [Community Forum](https://community.make.com)

### Comunitate Română
- 💬 Facebook: Grupuri "Make.com România", "Automatizare Business"
- 📺 YouTube: Căutare "Make.com tutorial română"

### Ai Întrebări?

Dacă întâmpini probleme cu vreun template:

1. Verifică secțiunea Troubleshooting
2. Consultă INSTRUCTIONS_RO.md pentru ghid complet
3. Caută în Community Forum
4. Contactează support@make.com

---

**Template-urile sunt punctul de plecare, nu destinația finală!**

*Adaptează-le la nevoile tale specifice. Experimentează. Învață. Automatizează! 🚀*

