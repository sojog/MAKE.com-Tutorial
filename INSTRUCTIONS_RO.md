# Ghid Complet Make.com

Un ghid cuprinzător pentru a începe cu platforma de automatizare Make.com.

## Cuprins

1. [Introducere](#introducere)
2. [Crearea Contului](#crearea-contului)
3. [Înțelegerea Interfeței](#înțelegerea-interfeței)
4. [Primul Tău Scenariu](#primul-tău-scenariu)
5. [Lucrul cu Module](#lucrul-cu-module)
6. [Maparea Datelor](#maparea-datelor)
7. [Funcții Avansate](#funcții-avansate)
8. [Best Practices](#best-practices)
9. [Depanare](#depanare)

## Introducere

### Ce este Make.com?

Make.com (fostul Integromat) este o platformă vizuală de automatizare care permite conectarea aplicațiilor și serviciilor fără a scrie cod. Este ca și cum ai avea un asistent digital care lucrează 24/7.

### Beneficii Cheie

- 🎯 **Constructor Vizual**: Vezi automatizările ca diagrame de flux
- ⚡ **Execuție în Timp Real**: Trigger-uri instant și webhooks
- 🔗 **1,500+ Aplicații**: Conectează aproape orice
- 💰 **Plan Gratuit**: 1,000 operații/lună gratis
- 🛠️ **Instrumente Puternice**: Router-e, filtre, iteratori, agregatori

## Crearea Contului

### Pasul 1: Înregistrare

1. Vizitează [make.com](https://www.make.com)
2. Click pe **"Get started free"**
3. Înregistrează-te cu:
   - Email & Parolă
   - Cont Google
   - Cont GitHub

### Pasul 2: Verificare Email

Verifică email-ul pentru linkul de verificare și dă click pe el.

### Pasul 3: Completează Profilul

- Alege cazul tău de utilizare
- Selectează rolul tău
- Configurează organizația (opțional)

### Pasul 4: Explorează Dashboard-ul

Vei ajunge pe dashboard-ul principal cu:
- **Scenarios**: Automatizările tale
- **Organizations**: Management echipă
- **Connections**: Credențiale salvate pentru aplicații
- **Data Stores**: Stocare persistentă de date

## Înțelegerea Interfeței

### Componente Principale

#### 1. Lista de Scenarii
- Toate automatizările într-un singur loc
- Indicator status (ON/OFF)
- Informații despre ultima rulare
- Operații consumate

#### 2. Editor Scenarii
- Canvas vizual pentru construirea flow-urilor
- Paletă module în dreapta
- Setări și instrumente sus

#### 3. Istoric Execuții
- Vezi toate rulările trecute
- Debug-uiește erori
- Vezi datele trecute între module

### Navigare

```
Dashboard
├── Scenarios          # Toate automatizările
├── Connections        # Credențiale aplicații
├── Webhooks          # URL-uri webhook personalizate
├── Data structures   # Scheme de date refolosibile
├── Data stores       # Tabele bază de date
└── API tokens        # Pentru acces API Make
```

## Primul Tău Scenariu

Să creăm o automatizare simplă: **Gmail către notificare Slack**

### Pasul 1: Creează Scenariu Nou

1. Click pe **"Create a new scenario"**
2. Denumește-l: "Gmail către Notificări Slack"
3. Click pe **"Continue"**

### Pasul 2: Adaugă Trigger Gmail

1. Click pe butonul **"+"** din centru
2. Caută **"Gmail"**
3. Selectează **"Watch emails"**
4. Click pe **"Create a connection"**
5. Autorizează contul Gmail
6. Configurează:
   - Folder: INBOX
   - Criteria: All emails
   - Maximum results: 10

### Pasul 3: Adaugă Acțiune Slack

1. Click pe **"+"** după modulul Gmail
2. Caută **"Slack"**
3. Selectează **"Create a Message"**
4. Click pe **"Create a connection"**
5. Autorizează workspace-ul Slack
6. Configurează:
   - Channel: #general
   - Text: "Email nou de la {{1.from}}: {{1.subject}}"

### Pasul 4: Testează Scenariul

1. Click pe **"Run once"** jos
2. Trimite-ți un email de test
3. Urmărește execuția în timp real
4. Verifică Slack pentru notificare

### Pasul 5: Activează

1. Click pe switch-ul **"ON"** jos în stânga
2. Setează programarea: La fiecare 15 minute (plan gratuit)
3. Click pe **"OK"**

🎉 **Felicitări!** Prima ta automatizare este activă!

## Lucrul cu Module

### Tipuri de Module

#### Triggers (Punct de Start)

**Module Watch**
- Monitorizează schimbări în aplicații
- Exemplu: Watch new emails, new files, new rows

**Webhooks**
- Primește cereri HTTP instant
- Exemplu: Trimiteri formular, callback-uri API

**Schedule**
- Rulează la ore specifice
- Exemplu: Zilnic la 9 AM, în fiecare oră

#### Acțiuni (Fă Ceva)

**Module Create**
- Adaugă înregistrări noi
- Exemplu: Create contact, send email, add row

**Module Update**
- Modifică înregistrări existente
- Exemplu: Update status, change value

**Module Search**
- Găsește date specifice
- Exemplu: Search by email, find file

**Module Delete**
- Elimină înregistrări
- Exemplu: Delete old files, remove contacts

#### Control Flux

**Router**
```
Input → Router → Ruta A (Condiție 1)
              → Ruta B (Condiție 2)
              → Ruta C (Default)
```

**Filter**
```
Modul A → Filter (Doar dacă status = "paid") → Modul B
```

**Iterator**
```
Array [1,2,3] → Iterator → Procesează fiecare element separat
```

**Aggregator**
```
Multiple elemente → Aggregator → Un singur rezultat combinat
```

### Configurarea Modulelor

Fiecare modul are trei tipuri de setări:

#### 1. Conexiune
- Ce cont să folosească
- Credențiale API
- Token-uri de autorizare

#### 2. Parametri
- Ce date să proceseze
- Criterii de filtrare
- Opțiuni output

#### 3. Setări Avansate
- Gestionare erori
- Setări timeout
- Logică retry

## Maparea Datelor

### Înțelegerea Variabilelor

Fiecare modul produce date care pot fi folosite în modulele următoare.

#### Sintaxă

```
{{NumărModul.NumeCamp}}
```

#### Exemple

```javascript
{{1.email}}              // Email din modulul 1
{{2.total_price}}        // Preț din modulul 2
{{3.items[].name}}       // Array de nume din modulul 3
{{4.address.city}}       // Câmp obiect imbricat
```

### Variabile Sistem

```javascript
{{now}}                  // Timestamp curent
{{timestamp}}            // Unix timestamp
{{timezone}}             // Fusul orar utilizator
```

### Funcții

#### Funcții Text

```javascript
{{upper(1.name)}}                    // JOHN DOE
{{lower(1.email)}}                   // john@example.com
{{substring(1.text; 0; 10)}}        // Primele 10 caractere
{{replace(1.text; "old"; "new")}}   // Înlocuiește text
{{trim(1.text)}}                     // Elimină spații
{{length(1.text)}}                   // Lungime text
```

#### Funcții Numerice

```javascript
{{1.price + 2.tax}}                  // Adunare
{{1.total * 0.19}}                   // Înmulțire (TVA 19%)
{{round(1.value; 2)}}                // Rotunjire la 2 zecimale
{{max(1.a; 1.b; 1.c)}}              // Valoare maximă
{{min(1.a; 1.b; 1.c)}}              // Valoare minimă
```

#### Funcții Dată

```javascript
{{formatDate(now; "DD/MM/YYYY")}}              // 25/12/2023
{{formatDate(now; "YYYY-MM-DD HH:mm:ss")}}    // 2023-12-25 14:30:00
{{addDays(now; 7)}}                            // Peste 7 zile
{{addHours(now; 2)}}                           // Peste 2 ore
{{parseDate("2023-12-25"; "YYYY-MM-DD")}}     // Parse string la dată
```

#### Funcții Condiționale

```javascript
{{if(1.status = "paid"; "Procesează"; "Așteaptă")}}
{{if(1.total > 100; "Mare"; if(1.total > 50; "Mediu"; "Mic"))}}
```

#### Funcții Array

```javascript
{{length(1.items)}}                  // Număr de elemente
{{first(1.items)}}                   // Primul element
{{last(1.items)}}                    // Ultimul element
{{join(1.items; ", ")}}             // Join array la string
{{sort(1.items)}}                    // Sortează array
```

### Panoul de Mapare

Când configurezi un modul, panoul din dreapta arată datele disponibile:

1. **Output-uri module**: Date din modulele anterioare
2. **Variabile sistem**: Variabile integrate
3. **Funcții**: Transformări disponibile

**Pro Tip**: Click pe orice câmp pentru a vedea mapările disponibile!

## Funcții Avansate

### 1. Webhooks

Primește date din surse externe instant.

#### Crearea unui Webhook

1. Adaugă modulul **"Webhooks: Custom webhook"**
2. Click pe **"Create a webhook"**
3. Denumește-l: "Webhook-ul Meu Formular"
4. Copiază URL-ul generat
5. Folosește acest URL în formularul/aplicația ta

#### Testarea Webhook-ului

```bash
curl -X POST https://hook.eu1.make.com/abc123xyz \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "email": "john@example.com"}'
```

### 2. Data Stores

Bază de date persistentă pentru stocarea datelor.

#### Crearea unui Data Store

1. Mergi la **Data stores** în meniu
2. Click pe **"Add data store"**
3. Definește structura:
   ```json
   {
     "email": "text",
     "name": "text",
     "score": "number",
     "created_at": "date"
   }
   ```

#### Folosirea Data Store

**Adaugă Înregistrare**
```
Modul: Data stores → Add a record
Data: {
  "email": {{1.email}},
  "name": {{1.name}},
  "score": 0,
  "created_at": {{now}}
}
```

**Caută Înregistrări**
```
Modul: Data stores → Search records
Filter: email = {{1.email}}
```

**Actualizează Înregistrare**
```
Modul: Data stores → Update a record
Key: {{2.id}}
Data: {
  "score": {{2.score + 10}}
}
```

### 3. Gestionarea Erorilor

Adaugă error handlers pentru scenarii robuste.

#### Adăugarea Error Handler

1. Click dreapta pe orice modul
2. Selectează **"Add error handler"**
3. Alege acțiunea:
   - **Ignore**: Continuă execuția
   - **Retry**: Încearcă din nou (max 5 ori)
   - **Commit**: Marchează ca reușit
   - **Rollback**: Anulează toate schimbările

#### Rutarea Error Handler

```
Modul A → (la eroare) → Trimite Alertă Slack
        → (la succes) → Continuă la Modul B
```

### 4. Router-e & Filtre

#### Exemplu Router

```
Webhook → Router → [Filter: Type = "order"] → Procesează Comandă
                → [Filter: Type = "refund"] → Procesează Rambursare
                → [Filter: Type = "inquiry"] → Trimite la Support
                → [Default] → Logare Tip Necunoscut
```

#### Condiții Filter

```javascript
// Comparație simplă
{{1.status}} = "active"

// Comparație numerică
{{1.price}} > 100

// Condiții multiple (AND)
{{1.status}} = "paid" AND {{1.total}} > 50

// Condiții multiple (OR)
{{1.status}} = "paid" OR {{1.status}} = "pending"

// Contains
{{contains(1.email; "@gmail.com")}}

// Verificare gol
{{1.phone}} != ""
```

### 5. Iteratori & Agregatori

#### Exemplu Iterator

Procesează fiecare element dintr-un array separat:

```
Obține Comenzi → Iterator → [Procesează fiecare comandă individual]
(returnează 5 comenzi)      (rulează de 5 ori)
```

#### Exemplu Aggregator

Combină multiple elemente într-unul singur:

```
Iterator → Procesează Elemente → Aggregator → Trimite Email Unic
(10 elemente)  (10 bundle-uri)   (1 bundle)    (cu toate datele)
```

## Best Practices

### 1. Convenții de Denumire

```javascript
// ❌ Rău
"Untitled scenario 1"
"HTTP module"

// ✅ Bine
"Procesare Comenzi - Shopify către ShipStation"
"Shopify: Watch New Orders"
```

### 2. Prevenirea Erorilor

- ✅ Adaugă filtre înainte de operații scumpe
- ✅ Validează datele înainte de procesare
- ✅ Folosește error handlers pe module critice
- ✅ Setează limite rezonabile pe module "Watch"

### 3. Strategie de Testare

1. **Testează module individuale**: Folosește "Run this module only"
2. **Testează cu date reale**: Nu te baza pe date dummy
3. **Testează scenarii de eroare**: Ce se întâmplă dacă API-ul eșuează?
4. **Testează cazuri limită**: Array-uri goale, valori null

### 4. Optimizarea Performanței

```javascript
// ❌ Ineficient (300 operații)
Caută 100 rânduri → Filtrează → Procesează fiecare → Actualizează fiecare

// ✅ Optimizat (30 operații)
Caută 10 rânduri specifice → Procesează batch → Actualizare bulk
```

### 5. Securitate

- 🔒 Folosește credențiale de conexiune (niciodată API keys hardcoded)
- 🔒 Activează 2FA pe contul Make
- 🔒 Auditează regulat scenariile active
- 🔒 Folosește validare webhook când este posibil

### 6. Documentație

Adaugă note la scenarii complexe:

1. Click dreapta pe modul
2. Selectează **"Add a note"**
3. Explică ce face și de ce

## Depanare

### Probleme Comune

#### 1. Eroare "Connection refused"

**Problema**: Nu se poate conecta la API

**Soluții**:
- Verifică dacă serviciul API este down
- Verifică credențialele API
- Reconectează conexiunea
- Verifică firewall/restricții IP

#### 2. Eroare "Invalid data structure"

**Problema**: Datele nu se potrivesc cu formatul așteptat

**Soluții**:
- Folosește panoul de mapare pentru a vedea datele reale
- Adaugă funcții de transformare date
- Verifică dacă câmpul există: `{{if(exists(1.email); 1.email; "N/A")}}`

#### 3. Scenariul Nu Se Declanșează

**Problema**: Automatizarea nu rulează

**Soluții**:
- Verifică dacă scenariul este ON
- Verifică setările trigger
- Uită-te în istoric execuții
- Pentru webhooks: testează cu curl/Postman

#### 4. Consum Mare de Operații

**Problema**: Folosești prea multe operații

**Soluții**:
- Reduce "Maximum results" în module Watch
- Folosește filtre devreme în flux
- Batch-uiește operații când este posibil
- Verifică bucle infinite

#### 5. Erori Timeout

**Problema**: Modulul durează prea mult

**Soluții**:
- Crește timeout în setări avansate
- Procesează batch-uri mai mici
- Folosește paginare
- Împarte scenariul în multiple scenarii

### Instrumente de Debug

#### 1. Istoric Execuții

```
Dashboard → Scenario → History
```

Vezi:
- Toate bundle-urile procesate
- Date trecute între module
- Mesaje de eroare
- Timp de execuție

#### 2. Run Once

Testează scenariul manual:
```
Scenario Editor → Run once (jos)
```

#### 3. Run This Module Only

Testează un singur modul:
```
Click dreapta pe modul → Run this module only
```

#### 4. Execuții Incomplete

Vezi rulări eșuate:
```
Dashboard → Incomplete executions
```

Poți:
- Vedea detalii eroare
- Rezolva manual
- Re-rula din punctul eșuat

## Pași Următori

### Nivel 1: Începător
- ✅ Creează 3-5 scenarii simple
- ✅ Stăpânește module de bază (Email, Slack, Sheets)
- ✅ Înțelege maparea datelor
- ✅ Folosește filtre și condiții

### Nivel 2: Intermediar
- ✅ Folosește router-e și iteratori
- ✅ Implementează gestionare erori
- ✅ Lucrează cu API-uri (modul HTTP)
- ✅ Creează data stores
- ✅ Folosește webhooks

### Nivel 3: Avansat
- ✅ Construiește scenarii complexe multi-rută
- ✅ Optimizează pentru eficiență operații
- ✅ Creează template-uri refolosibile
- ✅ Integrează API-uri custom
- ✅ Folosește agregatori și funcții array

## Resurse

### Resurse Oficiale
- [Make Academy](https://www.make.com/en/academy) - Cursuri gratuite
- [Help Center](https://www.make.com/en/help) - Documentație
- [API Docs](https://www.make.com/en/api-documentation) - Referință tehnică
- [Template Library](https://www.make.com/en/templates) - Scenarii pre-construite

### Comunitate
- [Make Community Forum](https://community.make.com) - Pune întrebări
- [YouTube Channel](https://www.youtube.com/c/Makecom) - Tutorial-uri video
- [Blog](https://www.make.com/en/blog) - Tips și cazuri de utilizare

### Instrumente
- [Webhook.site](https://webhook.site) - Testează webhooks
- [JSONLint](https://jsonlint.com) - Validează JSON
- [Regex101](https://regex101.com) - Testează regex
- [Postman](https://www.postman.com) - Testează APIs

## Suport

Ai nevoie de ajutor?

- 📧 **Email**: support@make.com
- 💬 **Comunitate**: community.make.com
- 📚 **Docs**: make.com/en/help
- 🎥 **Academy**: make.com/en/academy

---

**Automatizare Fericită! 🚀**

*Construit cu ❤️ pentru pasionații de automatizare*

