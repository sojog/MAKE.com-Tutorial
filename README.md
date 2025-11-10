# Make.com Automation Templates

Colecție de template-uri și tutoriale pentru automatizări Make.com (fostul Integromat).

## Despre Make.com

Make.com este o platformă puternică de automatizare no-code care permite conectarea a peste 1,500+ aplicații și servicii pentru a crea workflow-uri automatizate complexe.

### De ce Make.com?

- 🎯 **Visual Workflow Builder**: Interfață drag-and-drop intuitivă
- 🔗 **1,500+ Integrări**: Conectează orice aplicație
- ⚡ **Execuție în Timp Real**: Trigger-uri instant și webhooks
- 🎨 **Flexibilitate Totală**: Router-e, filtre, iteratori, agregatori
- 💰 **Plan Gratuit Generos**: 1,000 operații/lună gratuit
- 🔒 **Securitate**: Date criptate, conformitate GDPR

## Structura Proiectului

```
MAKE.COM/
├── Templates/                      # Template-uri gata de folosit
│   ├── 01-webhook-to-email.json
│   ├── 02-google-sheets-automation.json
│   ├── 03-slack-notifications.json
│   ├── 04-ai-content-generator.json
│   ├── 05-ecommerce-order-processing.json
│   ├── 06-social-media-scheduler.json
│   ├── 07-lead-generation-crm.json
│   └── 08-invoice-automation.json
├── README.md                       # Acest fișier
├── INSTRUCTIONS_EN.md             # Ghid complet în engleză
└── INSTRUCTIONS_RO.md             # Ghid complet în română
```

## Template-uri Disponibile

### 1. 🎣 Webhook to Email (Începător)
Primește date prin webhook și trimite notificări prin email.
- **Use Cases**: Notificări formular, alerte sistem, confirmări comenzi
- **Module**: Webhook, Email

### 2. 📊 Google Sheets Automation (Intermediar)
Monitorizează și procesează date din Google Sheets automat.
- **Use Cases**: Procesare comenzi, actualizare inventory, workflow-uri de aprobare
- **Module**: Google Sheets, Filter, HTTP, Router

### 3. 💬 Slack Notifications (Intermediar)
Agregă notificări din multiple surse și le centralizează pe Slack.
- **Use Cases**: Notificări echipă, alertă monitoring, centralizare comunicare
- **Module**: Webhook, Router, Text Parser, Slack

### 4. 🤖 AI Content Generator (Avansat)
Generează conținut cu OpenAI și publică automat pe WordPress.
- **Use Cases**: Content marketing, blog automation, newsletter generation
- **Module**: Schedule, Google Sheets, OpenAI, WordPress

### 5. 🛒 E-commerce Order Processing (Avansat)
Pipeline complet pentru procesarea comenzilor online.
- **Use Cases**: Procesare comenzi, integrare shipping, notificări
- **Module**: Shopify, Filter, Email, HTTP, Slack

### 6. 📱 Social Media Scheduler (Avansat)
Publică conținut pe multiple platforme dintr-o singură sursă.
- **Use Cases**: Social media management, content distribution
- **Module**: Google Sheets, Router, Facebook, Twitter, LinkedIn, Instagram

### 7. 🎯 Lead Generation & CRM (Avansat)
Capturează lead-uri cu scoring automat și integrare CRM.
- **Use Cases**: Lead qualification, enrichment date, notificări sales
- **Module**: Webhook, Data Store, HTTP, HubSpot, Email

### 8. 💰 Invoice Automation (Intermediar)
Automatizează crearea, trimiterea și tracking-ul facturilor.
- **Use Cases**: Facturare automată, reminder-uri plăți, raportare
- **Module**: Google Sheets, Google Docs, Email, Schedule

## Quick Start

### 1. Creează un Cont Make.com

Vizitează [make.com](https://www.make.com) și creează un cont gratuit.

### 2. Importă un Template

1. Descarcă unul dintre fișierele JSON din folder-ul `Templates/`
2. În Make.com, apasă pe **"Create a new scenario"**
3. Click pe meniul **"⋮"** → **"Import Blueprint"**
4. Încarcă fișierul JSON

### 3. Configurează Conexiunile

Fiecare modul va avea nevoie de conexiuni la serviciile respective:
- Google Sheets: conectează contul Google
- Email: configurează SMTP sau Gmail
- Slack: autorizează workspace-ul
- APIs: adaugă API keys

### 4. Testează Scenario-ul

1. Click pe **"Run once"** pentru a testa
2. Verifică execuția fiecărui modul
3. Debug-uiește eventualele erori

### 5. Activează Scenario-ul

Când totul funcționează corect, apasă pe **"ON"** pentru a activa automația.

## Concepte Fundamentale

### Modulele Make.com

#### 🎯 Triggers (Porniri)
- **Webhook**: Primește date din surse externe
- **Watch**: Monitorizează schimbări (Google Sheets, emails, etc.)
- **Schedule**: Rulează la intervale regulate

#### ⚙️ Actions (Acțiuni)
- **Create**: Creează înregistrări noi
- **Update**: Modifică date existente
- **Search**: Caută informații
- **Delete**: Șterge date

#### 🔀 Flow Control (Control Flux)
- **Router**: Împarte flow-ul în multiple ramuri
- **Filter**: Blochează execuția bazat pe condiții
- **Iterator**: Procesează array-uri element cu element
- **Aggregator**: Combină multiple elemente într-unul singur

#### 🛠️ Tools (Instrumente)
- **Data Store**: Stochează date persistent
- **Text Parser**: Procesează text și regex
- **JSON**: Parse și generează JSON
- **HTTP**: Apelează orice API

### Variabile și Mapping

Make.com folosește un sistem de mapping vizual:

```
{{1.email}}        # Output-ul modulului 1, câmpul email
{{2.items[].name}} # Array de nume din modulul 2
{{now}}            # Data și ora curentă
{{formatDate(now; 'DD/MM/YYYY')}} # Formatare dată
```

### Funcții Utile

```javascript
// Condiții
{{if(1.status = 'paid'; 'Process'; 'Wait')}}

// Calcule matematice
{{1.price * 1.19}} # Adaugă TVA 19%

// Text
{{upper(1.name)}}           # MAJUSCULE
{{substring(1.email; 0; 5)}} # Primele 5 caractere

// Date
{{addDays(now; 7)}}         # Peste 7 zile
{{formatDate(1.date; 'DD.MM.YYYY')}}
```

## Best Practices

### 1. ✅ Nomenclatură și Organizare

```javascript
// ❌ Rău
Scenario: "Untitled scenario 1"
Modules: "HTTP module", "Email module"

// ✅ Bine
Scenario: "Order Processing - Shopify to Shipping"
Modules: "Shopify: Watch Orders", "ShipStation: Create Order"
```

### 2. 🛡️ Error Handling

Adaugă întotdeauna:
- **Error Handlers**: Catch și procesează erorile
- **Filters**: Validează datele înainte de procesare
- **Fallbacks**: Alternative când ceva nu merge

### 3. 🔄 Testing

- Testează fiecare modul individual
- Folosește date reale pentru testing
- Verifică toate ramurile router-ului
- Testează scenarii de eroare

### 4. 📊 Monitoring

- Activează notificări pentru erori
- Verifică periodic executions history
- Monitorizează consumul de operații
- Set up alerts pentru probleme critice

### 5. 💰 Optimizare Operații

```javascript
// ❌ Consumă multe operații
Search 100 rows → Process each → Update each (300 ops)

// ✅ Optimizat
Search 10 rows needed → Process batch → Update batch (30 ops)
```

## Cazuri de Utilizare Comune

### E-commerce
- Procesare comenzi automate
- Sincronizare inventory între platforme
- Email marketing bazat pe comportament
- Generare facturi automate

### Marketing
- Social media scheduling
- Lead scoring și routing
- Email nurture campaigns
- Content distribution

### Productivitate
- Backup automat documente
- Sincronizare calendar
- Task management automation
- Report generation

### Customer Support
- Ticket routing automat
- Răspunsuri automate FAQ
- Escalation workflows
- Customer satisfaction surveys

## Resurse

### Documentație Oficială
- [Make.com Help Center](https://www.make.com/en/help)
- [API Documentation](https://www.make.com/en/api-documentation)
- [Video Tutorials](https://www.make.com/en/academy)

### Community
- [Make.com Community Forum](https://community.make.com)
- [Template Library](https://www.make.com/en/templates)
- [YouTube Channel](https://www.youtube.com/c/Makecom)

### Tools
- [Webhook.site](https://webhook.site) - Test webhooks
- [JSONLint](https://jsonlint.com) - Validate JSON
- [Regex101](https://regex101.com) - Test regex patterns

## Pricing

### Free Plan
- ✅ 1,000 operații/lună
- ✅ 15 minute interval
- ✅ Toate integrările
- ✅ 2 active scenarios

### Core Plan ($9/lună)
- ✅ 10,000 operații/lună
- ✅ 1 minut interval
- ✅ Unlimited scenarios
- ✅ Premium apps

### Pro Plan ($16/lună)
- ✅ 10,000 operații/lună
- ✅ Instant execution
- ✅ Priority support
- ✅ Custom variables

### Teams & Enterprise
- Contactează sales pentru pricing custom

## Contribuții

Ai creat un template util? Contribuie!

1. Creează template-ul în Make.com
2. Exportă ca blueprint (JSON)
3. Adaugă documentație (use cases, module necesare)
4. Trimite pull request

## Licență

Acest proiect este creat cu scop educațional. Template-urile sunt gratuite de folosit și modificat.

---

**Automatizează tot ce se poate automatiza! 🚀**

*No-code. No limits. Just automation.*

