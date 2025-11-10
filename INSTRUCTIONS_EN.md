# Make.com Complete Setup Guide

A comprehensive guide to getting started with Make.com automation platform.

## Table of Contents

1. [Introduction](#introduction)
2. [Creating Your Account](#creating-your-account)
3. [Understanding the Interface](#understanding-the-interface)
4. [Your First Scenario](#your-first-scenario)
5. [Working with Modules](#working-with-modules)
6. [Data Mapping](#data-mapping)
7. [Advanced Features](#advanced-features)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)

## Introduction

### What is Make.com?

Make.com (formerly Integromat) is a visual automation platform that allows you to connect apps and services without writing code. It's like having a digital assistant that works 24/7.

### Key Benefits

- 🎯 **Visual Builder**: See your automations as flowcharts
- ⚡ **Real-time Execution**: Instant triggers and webhooks
- 🔗 **1,500+ Apps**: Connect almost anything
- 💰 **Free Tier**: 1,000 operations/month free
- 🛠️ **Powerful Tools**: Routers, filters, iterators, aggregators

## Creating Your Account

### Step 1: Sign Up

1. Visit [make.com](https://www.make.com)
2. Click **"Get started free"**
3. Sign up with:
   - Email & Password
   - Google Account
   - GitHub Account

### Step 2: Verify Email

Check your email for verification link and click it.

### Step 3: Complete Profile

- Choose your use case
- Select your role
- Set up your organization (optional)

### Step 4: Explore Dashboard

You'll land on the main dashboard with:
- **Scenarios**: Your automations
- **Organizations**: Team management
- **Connections**: Saved app credentials
- **Data Stores**: Persistent data storage

## Understanding the Interface

### Main Components

#### 1. Scenarios List
- All your automations in one place
- Status indicator (ON/OFF)
- Last run information
- Operations consumed

#### 2. Scenario Editor
- Visual canvas for building flows
- Module palette on the right
- Settings and tools at the top

#### 3. Execution History
- See all past runs
- Debug errors
- View data passed between modules

### Navigation

```
Dashboard
├── Scenarios          # All automations
├── Connections        # App credentials
├── Webhooks          # Custom webhook URLs
├── Data structures   # Reusable data schemas
├── Data stores       # Database tables
└── API tokens        # For Make API access
```

## Your First Scenario

Let's create a simple automation: **Gmail to Slack notification**

### Step 1: Create New Scenario

1. Click **"Create a new scenario"**
2. Name it: "Gmail to Slack Notifications"
3. Click **"Continue"**

### Step 2: Add Gmail Trigger

1. Click the **"+"** button in the center
2. Search for **"Gmail"**
3. Select **"Watch emails"**
4. Click **"Create a connection"**
5. Authorize your Gmail account
6. Configure:
   - Folder: INBOX
   - Criteria: All emails
   - Maximum results: 10

### Step 3: Add Slack Action

1. Click the **"+"** after Gmail module
2. Search for **"Slack"**
3. Select **"Create a Message"**
4. Click **"Create a connection"**
5. Authorize your Slack workspace
6. Configure:
   - Channel: #general
   - Text: "New email from {{1.from}}: {{1.subject}}"

### Step 4: Test Your Scenario

1. Click **"Run once"** at the bottom
2. Send yourself a test email
3. Watch the execution in real-time
4. Check Slack for the notification

### Step 5: Activate

1. Click **"ON"** switch at the bottom left
2. Set scheduling: Every 15 minutes (free tier)
3. Click **"OK"**

🎉 **Congratulations!** Your first automation is live!

## Working with Modules

### Module Types

#### Triggers (Start Point)

**Watch Modules**
- Monitor changes in apps
- Example: Watch new emails, new files, new rows

**Webhooks**
- Receive instant HTTP requests
- Example: Form submissions, API callbacks

**Schedule**
- Run at specific times
- Example: Daily at 9 AM, every hour

#### Actions (Do Something)

**Create Modules**
- Add new records
- Example: Create contact, send email, add row

**Update Modules**
- Modify existing records
- Example: Update status, change value

**Search Modules**
- Find specific data
- Example: Search by email, find file

**Delete Modules**
- Remove records
- Example: Delete old files, remove contacts

#### Flow Control

**Router**
```
Input → Router → Route A (Condition 1)
              → Route B (Condition 2)
              → Route C (Default)
```

**Filter**
```
Module A → Filter (Only if status = "paid") → Module B
```

**Iterator**
```
Array [1,2,3] → Iterator → Process each item separately
```

**Aggregator**
```
Multiple items → Aggregator → Single combined result
```

### Configuring Modules

Each module has three types of settings:

#### 1. Connection
- Which account to use
- API credentials
- Authorization tokens

#### 2. Parameters
- What data to process
- Filter criteria
- Output options

#### 3. Advanced Settings
- Error handling
- Timeout settings
- Retry logic

## Data Mapping

### Understanding Variables

Every module produces data that can be used in subsequent modules.

#### Syntax

```
{{ModuleNumber.FieldName}}
```

#### Examples

```javascript
{{1.email}}              // Email from module 1
{{2.total_price}}        // Price from module 2
{{3.items[].name}}       // Array of names from module 3
{{4.address.city}}       // Nested object field
```

### System Variables

```javascript
{{now}}                  // Current timestamp
{{timestamp}}            // Unix timestamp
{{timezone}}             // User timezone
```

### Functions

#### Text Functions

```javascript
{{upper(1.name)}}                    // JOHN DOE
{{lower(1.email)}}                   // john@example.com
{{substring(1.text; 0; 10)}}        // First 10 chars
{{replace(1.text; "old"; "new")}}   // Replace text
{{trim(1.text)}}                     // Remove whitespace
{{length(1.text)}}                   // Text length
```

#### Number Functions

```javascript
{{1.price + 2.tax}}                  // Addition
{{1.total * 0.19}}                   // Multiply (19% VAT)
{{round(1.value; 2)}}                // Round to 2 decimals
{{max(1.a; 1.b; 1.c)}}              // Maximum value
{{min(1.a; 1.b; 1.c)}}              // Minimum value
```

#### Date Functions

```javascript
{{formatDate(now; "DD/MM/YYYY")}}              // 25/12/2023
{{formatDate(now; "YYYY-MM-DD HH:mm:ss")}}    // 2023-12-25 14:30:00
{{addDays(now; 7)}}                            // 7 days from now
{{addHours(now; 2)}}                           // 2 hours from now
{{parseDate("2023-12-25"; "YYYY-MM-DD")}}     // Parse string to date
```

#### Conditional Functions

```javascript
{{if(1.status = "paid"; "Process"; "Wait")}}
{{if(1.total > 100; "High"; if(1.total > 50; "Medium"; "Low"))}}
```

#### Array Functions

```javascript
{{length(1.items)}}                  // Number of items
{{first(1.items)}}                   // First element
{{last(1.items)}}                    // Last element
{{join(1.items; ", ")}}             // Join array to string
{{sort(1.items)}}                    // Sort array
```

### Mapping Panel

When configuring a module, the right panel shows available data:

1. **Module outputs**: Data from previous modules
2. **System variables**: Built-in variables
3. **Functions**: Available transformations

**Pro Tip**: Click on any field to see available mappings!

## Advanced Features

### 1. Webhooks

Receive data from external sources instantly.

#### Creating a Webhook

1. Add **"Webhooks: Custom webhook"** module
2. Click **"Create a webhook"**
3. Name it: "My Form Webhook"
4. Copy the generated URL
5. Use this URL in your form/app

#### Testing Webhook

```bash
curl -X POST https://hook.eu1.make.com/abc123xyz \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "email": "john@example.com"}'
```

### 2. Data Stores

Persistent database for storing data.

#### Creating a Data Store

1. Go to **Data stores** in menu
2. Click **"Add data store"**
3. Define structure:
   ```json
   {
     "email": "text",
     "name": "text",
     "score": "number",
     "created_at": "date"
   }
   ```

#### Using Data Store

**Add Record**
```
Module: Data stores → Add a record
Data: {
  "email": {{1.email}},
  "name": {{1.name}},
  "score": 0,
  "created_at": {{now}}
}
```

**Search Records**
```
Module: Data stores → Search records
Filter: email = {{1.email}}
```

**Update Record**
```
Module: Data stores → Update a record
Key: {{2.id}}
Data: {
  "score": {{2.score + 10}}
}
```

### 3. Error Handling

Add error handlers to make scenarios robust.

#### Adding Error Handler

1. Right-click on any module
2. Select **"Add error handler"**
3. Choose action:
   - **Ignore**: Continue execution
   - **Retry**: Try again (max 5 times)
   - **Commit**: Mark as successful
   - **Rollback**: Undo all changes

#### Error Handler Routing

```
Module A → (on error) → Send Slack Alert
        → (on success) → Continue to Module B
```

### 4. Routers & Filters

#### Router Example

```
Webhook → Router → [Filter: Type = "order"] → Process Order
                → [Filter: Type = "refund"] → Process Refund
                → [Filter: Type = "inquiry"] → Send to Support
                → [Default] → Log Unknown Type
```

#### Filter Conditions

```javascript
// Simple comparison
{{1.status}} = "active"

// Number comparison
{{1.price}} > 100

// Multiple conditions (AND)
{{1.status}} = "paid" AND {{1.total}} > 50

// Multiple conditions (OR)
{{1.status}} = "paid" OR {{1.status}} = "pending"

// Contains
{{contains(1.email; "@gmail.com")}}

// Empty check
{{1.phone}} != ""
```

### 5. Iterators & Aggregators

#### Iterator Example

Process each item in an array separately:

```
Get Orders → Iterator → [Process each order individually]
(returns 5 orders)      (runs 5 times)
```

#### Aggregator Example

Combine multiple items into one:

```
Iterator → Process Items → Aggregator → Send Single Email
(10 items)  (10 bundles)   (1 bundle)    (with all data)
```

## Best Practices

### 1. Naming Conventions

```javascript
// ❌ Bad
"Untitled scenario 1"
"HTTP module"

// ✅ Good
"Order Processing - Shopify to ShipStation"
"Shopify: Watch New Orders"
```

### 2. Error Prevention

- ✅ Add filters before expensive operations
- ✅ Validate data before processing
- ✅ Use error handlers on critical modules
- ✅ Set reasonable limits on "Watch" modules

### 3. Testing Strategy

1. **Test individual modules**: Use "Run this module only"
2. **Test with real data**: Don't rely on dummy data
3. **Test error scenarios**: What if API fails?
4. **Test edge cases**: Empty arrays, null values

### 4. Performance Optimization

```javascript
// ❌ Inefficient (300 operations)
Search 100 rows → Filter → Process each → Update each

// ✅ Optimized (30 operations)
Search 10 specific rows → Process batch → Bulk update
```

### 5. Security

- 🔒 Use connection credentials (never hardcode API keys)
- 🔒 Enable 2FA on your Make account
- 🔒 Regularly audit active scenarios
- 🔒 Use webhook validation when possible

### 6. Documentation

Add notes to complex scenarios:

1. Right-click on module
2. Select **"Add a note"**
3. Explain what it does and why

## Troubleshooting

### Common Issues

#### 1. "Connection refused" Error

**Problem**: Can't connect to API

**Solutions**:
- Check if API service is down
- Verify API credentials
- Reconnect the connection
- Check firewall/IP restrictions

#### 2. "Invalid data structure" Error

**Problem**: Data doesn't match expected format

**Solutions**:
- Use the mapping panel to see actual data
- Add data transformation functions
- Check if field exists: `{{if(exists(1.email); 1.email; "N/A")}}`

#### 3. Scenario Not Triggering

**Problem**: Automation doesn't run

**Solutions**:
- Check if scenario is ON
- Verify trigger settings
- Look at execution history
- For webhooks: test with curl/Postman

#### 4. High Operations Consumption

**Problem**: Using too many operations

**Solutions**:
- Reduce "Maximum results" in Watch modules
- Use filters early in the flow
- Batch operations when possible
- Check for infinite loops

#### 5. Timeout Errors

**Problem**: Module takes too long

**Solutions**:
- Increase timeout in advanced settings
- Process smaller batches
- Use pagination
- Split scenario into multiple scenarios

### Debugging Tools

#### 1. Execution History

```
Dashboard → Scenario → History
```

See:
- All bundles processed
- Data passed between modules
- Error messages
- Execution time

#### 2. Run Once

Test scenario manually:
```
Scenario Editor → Run once (bottom)
```

#### 3. Run This Module Only

Test single module:
```
Right-click module → Run this module only
```

#### 4. Incomplete Executions

View failed runs:
```
Dashboard → Incomplete executions
```

You can:
- See error details
- Resolve manually
- Re-run from failed point

## Next Steps

### Level 1: Beginner
- ✅ Create 3-5 simple scenarios
- ✅ Master basic modules (Email, Slack, Sheets)
- ✅ Understand data mapping
- ✅ Use filters and conditions

### Level 2: Intermediate
- ✅ Use routers and iterators
- ✅ Implement error handling
- ✅ Work with APIs (HTTP module)
- ✅ Create data stores
- ✅ Use webhooks

### Level 3: Advanced
- ✅ Build complex multi-route scenarios
- ✅ Optimize for operation efficiency
- ✅ Create reusable templates
- ✅ Integrate custom APIs
- ✅ Use aggregators and array functions

## Resources

### Official Resources
- [Make Academy](https://www.make.com/en/academy) - Free courses
- [Help Center](https://www.make.com/en/help) - Documentation
- [API Docs](https://www.make.com/en/api-documentation) - Technical reference
- [Template Library](https://www.make.com/en/templates) - Pre-built scenarios

### Community
- [Make Community Forum](https://community.make.com) - Ask questions
- [YouTube Channel](https://www.youtube.com/c/Makecom) - Video tutorials
- [Blog](https://www.make.com/en/blog) - Tips and use cases

### Tools
- [Webhook.site](https://webhook.site) - Test webhooks
- [JSONLint](https://jsonlint.com) - Validate JSON
- [Regex101](https://regex101.com) - Test regex
- [Postman](https://www.postman.com) - Test APIs

## Support

Need help?

- 📧 **Email**: support@make.com
- 💬 **Community**: community.make.com
- 📚 **Docs**: make.com/en/help
- 🎥 **Academy**: make.com/en/academy

---

**Happy Automating! 🚀**

*Built with ❤️ for automation enthusiasts*

