# DataDeck — Product Requirements Document

---

# 🌟 THE NORTH STAR VISION

## One Interface to Rule Them All

**DataDeck isn't just a data tool. It's the universal translation layer between human intent and machine execution.**

Imagine this: You describe what you want in plain English. DataDeck understands your entire technology landscape — your APIs, databases, SaaS tools, cloud infrastructure, data pipelines — and orchestrates the right actions across all of them. No context switching. No glue code. No "let me check with engineering."

```
You: "When a customer upgrades to Enterprise in Stripe, 
     update their Salesforce account tier, 
     notify the success team in Slack, 
     provision their AWS resources, 
     and start tracking their usage metrics."

DataDeck: Done. Here's the workflow I created. Want me to run it?
```

**That's DataDeck.**

---

## The Problem We're Solving

Every modern company drowns in integration complexity:

| The Reality | The Pain |
|-------------|----------|
| 15+ SaaS tools | Each with its own API, auth, rate limits |
| Multiple databases | SQL, NoSQL, warehouses, lakes — all siloed |
| Cloud infrastructure | Terraform, CloudFormation, CDK — pick your poison |
| Data pipelines | Airflow, dbt, Fivetran — more tools to manage |
| No single source of truth | Context lives in tribal knowledge |

**The typical "solution":** Hire engineers to write glue code. Forever. The glue code becomes the most fragile, undocumented, critical part of your stack.

**The DataDeck solution:** A semantic layer that understands ALL your systems, and AI that translates intent into action.

---

## The DataDeck Stack

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CONVERSATIONAL INTERFACE                           │
│        Talk to DataDeck in plain English. Ask questions.                │
│        Describe what you want. Get answers and actions.                 │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         SEMANTIC LAYER                                  │
│                   (The Universal Knowledge Map)                          │
│                                                                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │    APIs     │ │   SaaS      │ │ Databases   │ │   Infra     │       │
│  │  REST/GQL   │ │  Salesforce │ │  Postgres   │ │    AWS      │       │
│  │  Webhooks   │ │  HubSpot    │ │  Snowflake  │ │    GCP      │       │
│  │  Internal   │ │  Slack      │ │  MongoDB    │ │  Terraform  │       │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘       │
│                                                                         │
│  Everything described in YAML. Relationships mapped.                    │
│  DataDeck knows what you have and how it connects.                      │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        AI EXECUTION ENGINE                              │
│                                                                         │
│   Intent → Plan → Code → Execute → Monitor → Learn                      │
│                                                                         │
│   Generates: API calls, SQL queries, Terraform, Airflow DAGs,           │
│              dbt models, Lambda functions, webhooks — whatever          │
│              is needed to accomplish the goal                           │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## The Conversational Interface

DataDeck is not just a CLI that compiles YAML. It's a **conversation partner** that understands your entire technical landscape.

### How Users Interact

**1. Ask Questions**
```
User: "What data do we have about customer churn?"

DataDeck: Based on your semantic layer, you have:
          - Stripe: subscription.canceled events, cancellation_reason
          - Snowflake: dim_customers with churn_date, last_active_date
          - HubSpot: Contact lifecycle stage = "Churned"
          - Intercom: Conversation sentiment scores
          
          Want me to build a unified churn analysis model?
```

**2. Describe Outcomes**
```
User: "I need to know within 5 minutes when any customer's 
       monthly spend drops more than 20%"

DataDeck: I'll create:
          1. Snowflake stream on payment events
          2. Aggregation comparing 30-day rolling windows  
          3. Slack alert to #revenue-alerts when threshold breached
          4. PagerDuty escalation for Enterprise customers
          
          Estimated: 3 new objects in your semantic layer.
          Want me to generate and deploy?
```

**3. Debug Issues**
```
User: "The sales dashboard is showing weird numbers for Q4"

DataDeck: I found the issue. Your stg_opportunities model 
          is using close_date instead of fiscal_close_date.
          
          The fiscal calendar shifted dates into Q1.
          
          Fix: Update the grain in transforms/marts/fct_sales.yaml
          I can apply this fix now if you approve.
```

**4. Explore Possibilities**
```
User: "What can I do with our Stripe and HubSpot data together?"

DataDeck: Currently you're not joining them. But I see:
          - Stripe customer.email matches HubSpot contact.email (87% match rate)
          - Stripe subscription tier could enrich HubSpot lead scoring
          - HubSpot marketing attribution could explain Stripe cohort LTV
          
          Recommendations:
          1. Create customer_360 model joining both sources
          2. Reverse ETL Stripe LTV back to HubSpot
          3. Attribution analysis: campaigns → conversions → LTV
          
          Which interests you?
```

### The Conversation Loop

```
┌──────────────────────────────────────────────────────────────┐
│  USER                                                        │
│  Describes intent, asks questions, approves actions          │
└──────────────────────────────────────────────────────────────┘
              │                              ▲
              ▼                              │
┌──────────────────────────────────────────────────────────────┐
│  DATADECK AI                                                 │
│  - Interprets intent against semantic layer                  │
│  - Proposes plan (YAML changes + generated code)             │
│  - Executes approved actions                                 │
│  - Reports results, learns from feedback                     │
└──────────────────────────────────────────────────────────────┘
              │                              ▲
              ▼                              │
┌──────────────────────────────────────────────────────────────┐
│  SYSTEMS                                                     │
│  APIs, databases, infrastructure — DataDeck handles it all   │
└──────────────────────────────────────────────────────────────┘
```

---

## The Expanded Semantic Layer

The semantic layer isn't just for data pipelines. It's a **complete map of your technology landscape**.

### 1. API Integrations

```yaml
# integrations/stripe.yaml
integration:
  name: stripe
  type: api
  category: payments
  
  connection:
    base_url: https://api.stripe.com/v1
    auth:
      type: bearer
      secret_ref: STRIPE_API_KEY
    rate_limits:
      requests_per_second: 25
      retry_strategy: exponential_backoff
  
  capabilities:
    read:
      - customers
      - subscriptions
      - invoices
      - payments
      - products
      - prices
    write:
      - customers.update
      - subscriptions.create
      - subscriptions.cancel
    events:
      - customer.created
      - customer.subscription.created
      - invoice.payment_succeeded
      - invoice.payment_failed
  
  semantic_mappings:
    customer:
      natural_names: [customer, subscriber, buyer, account]
      key_fields:
        id: "Unique Stripe customer identifier"
        email: "Customer email address"
        metadata: "Custom attributes set by your team"
    subscription:
      natural_names: [subscription, plan, membership]
      key_fields:
        status: "active | past_due | canceled | trialing"
        current_period_end: "When this billing period ends"
    
  # What questions can DataDeck answer with this integration?
  queryable:
    - "How much revenue from customer X?"
    - "What's the MRR trend?"
    - "Which customers are past due?"
    - "When does subscription Y renew?"
```

### 2. SaaS Tool Definitions

```yaml
# integrations/salesforce.yaml
integration:
  name: salesforce
  type: saas
  category: crm
  
  connection:
    type: oauth2
    instance_url_ref: SALESFORCE_INSTANCE_URL
    auth:
      client_id_ref: SALESFORCE_CLIENT_ID
      client_secret_ref: SALESFORCE_CLIENT_SECRET
  
  objects:
    Account:
      natural_names: [company, organization, account, customer]
      key_fields:
        Id: "Salesforce Account ID"
        Name: "Company name"
        Industry: "NAICS industry classification"
        AnnualRevenue: "Reported annual revenue"
        Type: "Prospect | Customer | Partner"
      custom_fields:
        - Lifetime_Value__c
        - Health_Score__c
        - CSM_Owner__c
    
    Contact:
      natural_names: [contact, person, stakeholder]
      related_to: [Account]
      key_fields:
        Email: "Primary email"
        Title: "Job title"
        
    Opportunity:
      natural_names: [deal, opportunity, sale]
      related_to: [Account, Contact]
      stages: [Prospecting, Qualification, Proposal, Negotiation, Closed Won, Closed Lost]
  
  semantic_mappings:
    # How natural language maps to Salesforce concepts
    "customer":
      object: Account
      filter: Type = 'Customer'
    "prospect":
      object: Account  
      filter: Type = 'Prospect'
    "deal":
      object: Opportunity
    "closed deal":
      object: Opportunity
      filter: StageName LIKE 'Closed%'
    "won deal":
      object: Opportunity
      filter: StageName = 'Closed Won'
  
  queryable:
    - "What deals are closing this month?"
    - "Who owns the Acme account?"
    - "What's the pipeline for Q2?"
```

```yaml
# integrations/slack.yaml
integration:
  name: slack
  type: saas
  category: communication
  
  connection:
    type: oauth2
    auth:
      bot_token_ref: SLACK_BOT_TOKEN
  
  capabilities:
    actions:
      - send_message
      - create_channel
      - add_reaction
      - upload_file
      - schedule_message
    events:
      - message.received
      - reaction_added
      - channel_created
      - user_joined
  
  channels:
    # Map semantic names to actual channels
    revenue_alerts: "#revenue-alerts"
    data_team: "#data-engineering"
    sales_wins: "#wins"
    support_escalation: "#support-urgent"
    general: "#general"
  
  templates:
    # Reusable message templates
    deal_won: |
      🎉 *Deal Closed!*
      *Account:* {{account_name}}
      *Value:* {{deal_value | currency}}
      *Owner:* {{owner_name}}
    
    churn_alert: |
      ⚠️ *Churn Risk Detected*
      *Customer:* {{customer_name}}
      *Risk Score:* {{risk_score}}
      *Reason:* {{reason}}
      *CSM:* {{csm_name}}
```

### 3. Infrastructure Definitions

```yaml
# infrastructure/aws.yaml
infrastructure:
  name: aws_production
  provider: aws
  region: us-east-1
  
  services:
    rds:
      instances:
        - name: prod-postgres
          engine: postgres
          version: "14"
          instance_class: db.r5.xlarge
          semantic_name: "production database"
          
    s3:
      buckets:
        - name: company-data-lake
          semantic_name: "data lake"
          purpose: "raw data storage"
        - name: company-ml-models
          semantic_name: "model registry"
          purpose: "trained ML models"
    
    lambda:
      functions:
        - name: process-webhook
          semantic_name: "webhook processor"
          triggers: [api_gateway, sqs]
        - name: daily-etl
          semantic_name: "nightly data sync"
          triggers: [cloudwatch_events]
    
    ecs:
      clusters:
        - name: prod-cluster
          services:
            - name: api
              semantic_name: "backend API"
              desired_count: 3
  
  # DataDeck can provision infrastructure
  provisionable:
    - s3_bucket
    - lambda_function
    - rds_instance
    - ecs_service
  
  semantic_mappings:
    "database": rds.instances.prod-postgres
    "data lake": s3.buckets.company-data-lake
    "api": ecs.clusters.prod-cluster.services.api
```

```yaml
# infrastructure/terraform.yaml
infrastructure:
  name: terraform_managed
  type: iac
  tool: terraform
  
  state:
    backend: s3
    bucket: company-terraform-state
    
  modules:
    networking:
      path: modules/vpc
      semantic_name: "network infrastructure"
      outputs:
        - vpc_id
        - private_subnet_ids
        - public_subnet_ids
    
    kubernetes:
      path: modules/eks
      semantic_name: "Kubernetes cluster"
      outputs:
        - cluster_endpoint
        - cluster_name
    
    database:
      path: modules/rds
      semantic_name: "managed databases"
  
  # DataDeck can apply Terraform changes
  capabilities:
    - plan
    - apply
    - destroy
    - import
```

### 4. Database Connections

```yaml
# databases/snowflake.yaml
database:
  name: snowflake_warehouse
  type: snowflake
  category: data_warehouse
  
  connection:
    account_ref: SNOWFLAKE_ACCOUNT
    user_ref: SNOWFLAKE_USER
    password_ref: SNOWFLAKE_PASSWORD
    warehouse: ANALYTICS_WH
    database: ANALYTICS
  
  schemas:
    raw:
      purpose: "Ingested source data"
      tables:
        - stripe_customers
        - stripe_subscriptions
        - hubspot_contacts
        - salesforce_accounts
    
    staging:
      purpose: "Cleaned, typed data"
      models:
        - stg_customers
        - stg_subscriptions
        - stg_contacts
    
    marts:
      purpose: "Business-ready data"
      models:
        - dim_customers
        - fct_revenue
        - fct_churn
  
  semantic_mappings:
    "customers": marts.dim_customers
    "revenue data": marts.fct_revenue
    "raw stripe": raw.stripe_*
```

```yaml
# databases/mongodb.yaml
database:
  name: mongodb_production
  type: mongodb
  category: operational
  
  connection:
    uri_ref: MONGODB_URI
    database: production
  
  collections:
    users:
      semantic_name: "user accounts"
      key_field: _id
      indexes:
        - email (unique)
        - created_at
    
    events:
      semantic_name: "product events"
      key_field: _id
      time_field: timestamp
      event_types:
        - page_view
        - feature_used
        - error_occurred
    
    sessions:
      semantic_name: "user sessions"
      ttl: 24h
```

---

## Multi-System Workflows

Here's where DataDeck shines: orchestrating actions across your entire stack from a single natural language description.

### Example 1: Customer Upgrade Flow

**User says:**
> "When a customer upgrades to Enterprise in Stripe, update their Salesforce account tier, assign them a dedicated CSM, notify the success team in Slack, provision a dedicated database, and start tracking their API usage separately."

**DataDeck generates:**

```yaml
# workflows/enterprise_upgrade.yaml
workflow:
  name: enterprise_upgrade
  description: Handle customer upgrade to Enterprise tier
  trigger:
    type: webhook
    source: stripe
    event: customer.subscription.updated
    condition: |
      data.plan.id == 'enterprise' AND 
      previous_attributes.plan.id != 'enterprise'
  
  steps:
    - name: update_salesforce
      action: salesforce.Account.update
      find_by:
        Stripe_Customer_Id__c: "{{ trigger.data.customer }}"
      set:
        Account_Tier__c: "Enterprise"
        Upgrade_Date__c: "{{ now | date }}"
    
    - name: assign_csm
      action: salesforce.Account.update
      ref: update_salesforce.record
      set:
        CSM_Owner__c: "{{ round_robin('enterprise_csm_pool') }}"
    
    - name: notify_team
      action: slack.send_message
      channel: customer_success
      template: enterprise_upgrade
      data:
        account_name: "{{ update_salesforce.record.Name }}"
        csm_name: "{{ assign_csm.record.CSM_Owner__c }}"
        mrr: "{{ trigger.data.plan.amount / 100 | currency }}"
    
    - name: provision_database
      action: terraform.apply
      module: customer_database
      variables:
        customer_id: "{{ trigger.data.customer }}"
        tier: "enterprise"
        size: "db.r5.large"
    
    - name: configure_tracking
      action: datadog.create_dashboard
      template: enterprise_customer
      tags:
        customer_id: "{{ trigger.data.customer }}"
        tier: "enterprise"
    
    - name: update_feature_flags
      action: launchdarkly.segment.add_user
      segment: "enterprise-features"
      user_id: "{{ trigger.data.customer }}"
```

### Example 2: Data Quality Alert and Remediation

**User says:**
> "If our daily revenue numbers are off by more than 10% from yesterday and it's not month-end, alert the data team, pause the executive dashboard refresh, and create a ticket."

**DataDeck generates:**

```yaml
# workflows/revenue_anomaly.yaml
workflow:
  name: revenue_anomaly_handler
  description: Detect and respond to suspicious revenue data
  trigger:
    type: schedule
    cron: "0 6 * * *"  # Daily at 6 AM
  
  steps:
    - name: check_revenue
      action: snowflake.query
      sql: |
        WITH daily_revenue AS (
          SELECT date, SUM(amount) as revenue
          FROM marts.fct_revenue
          WHERE date >= CURRENT_DATE - 2
          GROUP BY date
        )
        SELECT 
          today.revenue as today_revenue,
          yesterday.revenue as yesterday_revenue,
          ABS(today.revenue - yesterday.revenue) / yesterday.revenue as variance
        FROM daily_revenue today
        CROSS JOIN daily_revenue yesterday
        WHERE today.date = CURRENT_DATE - 1
          AND yesterday.date = CURRENT_DATE - 2
    
    - name: check_month_end
      action: evaluate
      expression: "{{ (now | day) not in [1, 2, 28, 29, 30, 31] }}"
    
    - name: alert_condition
      action: evaluate
      expression: |
        {{ check_revenue.variance > 0.10 AND check_month_end.result }}
    
    - name: alert_team
      when: alert_condition.result == true
      action: slack.send_message
      channel: data_team
      message: |
        🚨 *Revenue Anomaly Detected*
        
        Yesterday's revenue: {{ check_revenue.today_revenue | currency }}
        Previous day: {{ check_revenue.yesterday_revenue | currency }}
        Variance: {{ check_revenue.variance | percent }}
        
        Automated response:
        - Executive dashboard paused
        - Jira ticket created
        
        Please investigate immediately.
    
    - name: pause_dashboard
      when: alert_condition.result == true
      action: preset.pause_refresh
      dashboard: executive_daily_metrics
    
    - name: create_ticket
      when: alert_condition.result == true
      action: jira.create_issue
      project: DATA
      type: Bug
      priority: High
      summary: "Revenue data anomaly - {{ now | date }}"
      description: |
        Automated alert: Revenue variance of {{ check_revenue.variance | percent }}
        
        Yesterday: {{ check_revenue.today_revenue | currency }}
        Day before: {{ check_revenue.yesterday_revenue | currency }}
        
        Dashboard paused. Please investigate source data.
```

### Example 3: End-to-End Customer 360

**User says:**
> "I want a complete view of every customer that combines their Stripe payments, Salesforce opportunities, HubSpot marketing touches, Intercom conversations, and product usage from our MongoDB events. Update it hourly and make it queryable by anyone on the team."

**DataDeck generates:**

```yaml
# transforms/marts/customer_360.yaml
transform:
  name: customer_360
  description: Unified customer view across all touchpoints
  materialization: table
  schema: marts
  refresh: hourly
  
  grain:
    - customer_id
  
  sources:
    - ref: stg_stripe_customers
    - ref: stg_stripe_subscriptions
    - ref: stg_stripe_invoices
    - ref: stg_salesforce_accounts
    - ref: stg_salesforce_opportunities
    - ref: stg_hubspot_contacts
    - ref: stg_hubspot_marketing_events
    - ref: stg_intercom_conversations
    - ref: stg_mongodb_product_events
  
  logic: |
    Create a unified customer record by matching on email across all systems.
    
    From Stripe: current subscription status, MRR, lifetime revenue, 
    payment history, failed payment count.
    
    From Salesforce: account tier, owner, industry, company size, 
    total opportunity value (won), open opportunity value.
    
    From HubSpot: first touch attribution, lead source, marketing 
    engagement score (emails opened, links clicked, forms submitted).
    
    From Intercom: total conversations, average sentiment, 
    last conversation date, NPS response.
    
    From MongoDB events: last login, total sessions last 30 days, 
    features used, most active feature.
    
    Calculate derived fields:
    - health_score: 0-100 based on payment status, engagement, support sentiment
    - expansion_likelihood: based on usage growth and engagement
    - churn_risk: based on declining usage, negative sentiment, payment issues
  
  columns:
    # Identity
    - name: customer_id
      description: Unified customer identifier
      tests: [unique, not_null]
    - name: email
      pii: true
    - name: company_name
    
    # Stripe
    - name: subscription_status
    - name: current_mrr
    - name: lifetime_revenue
    - name: failed_payments_90d
    
    # Salesforce  
    - name: account_tier
    - name: account_owner
    - name: open_pipeline_value
    
    # HubSpot
    - name: first_touch_source
    - name: marketing_engagement_score
    
    # Intercom
    - name: support_sentiment_avg
    - name: nps_score
    
    # Product
    - name: last_login_date
    - name: sessions_30d
    - name: top_features_used
    
    # Calculated
    - name: health_score
    - name: expansion_likelihood
    - name: churn_risk

# Also generates:
# - Semantic search interface (ask questions about any customer)
# - Preset dashboard with key metrics
# - Salesforce sync to push health scores back
```

---

## Phased Roadmap

### Phase 1: Data Pipelines (Current)
*The semantic layer for data engineering*

- YAML-defined sources, transforms, targets
- Compile to dbt, Airflow, Snowflake
- AI generates SQL from natural language logic
- **This is built and documented below** ⬇️

### Phase 2: Integration Layer
*Expand beyond data to APIs and SaaS*

- Add integration definitions (APIs, SaaS tools)
- Cross-system workflows
- Webhook handlers and event routing
- Reverse ETL as first-class citizen

### Phase 3: Infrastructure
*Codify your entire stack*

- Infrastructure definitions (AWS, GCP, Terraform)
- Provisioning workflows
- Environment management
- Cost tracking and optimization suggestions

### Phase 4: Conversational Interface
*Talk to your stack*

- Natural language query interface
- Intent → action translation
- Interactive debugging and exploration
- Learning from user feedback

### Phase 5: Autonomous Operations
*DataDeck takes the wheel*

- Proactive anomaly detection
- Self-healing workflows
- Cost optimization actions
- Capacity planning recommendations

---

## Why This Wins

| Competitor | What They Do | What They're Missing |
|------------|--------------|----------------------|
| **Zapier** | Connect apps, simple automations | No semantic understanding, brittle triggers |
| **Terraform** | Infrastructure as code | Just infra, no data, no intelligence |
| **dbt** | Data transformations | Just SQL, just data, no broader integration |
| **Fivetran** | Data ingestion | Read-only, no actions, no custom logic |
| **Airbyte** | Open-source ingestion | Same as Fivetran, just self-hosted |
| **Retool** | Internal tools | UI-first, not conversation-first |

**DataDeck combines:**
- Zapier's connectivity
- Terraform's declarative model
- dbt's transformation power
- ChatGPT's natural language understanding
- A unified semantic layer that ties it all together

**The moat:** The more systems you connect, the more valuable the semantic layer becomes. DataDeck learns your business — the relationships, the workflows, the tribal knowledge that lives in people's heads. That understanding compounds.

---

## The DataDeck Promise

> *"Describe what you want. We'll figure out the how."*

No more:
- Context switching between 15 tools
- Writing glue code that nobody maintains
- Explaining your business to every new tool
- Losing knowledge when people leave

With DataDeck:
- One conversation, many systems
- Intent captured in readable YAML
- AI handles the translation
- Your knowledge persists and compounds

---

# 📋 PHASE 1: DATA PIPELINES

*The foundation — a semantic layer for data engineering that compiles to production code*

---

## Overview

**DataDeck** is Dave Melillo's data engineering consultancy, offering fractional/contract data architecture services to startups and mid-market companies.

**Tagline:** *Stack the data in your favor*

**Target Market:** Series A-C startups, mid-market companies ($5M-$100M revenue) who need senior data expertise without full-time headcount.

---

## Brand Identity

### Logo Concept
- Card/deck motif integrated with data visualization elements
- Clean, modern, professional
- Works in dark and light modes
- Square version for social/favicons
- **Selected:** DataDeck logo suite (in Google Drive)

### Color Palette
- TBD based on final logo colors
- Avoid: Generic corporate blue, anything too "enterprise"

### Voice
- Expert but approachable
- Direct, no bullshit
- Opinionated (we have a point of view on tools and architecture)

---

## Service Offerings

### 1. Data Platform Architecture
- Design modern data stack from scratch
- Cloud selection and setup (AWS, GCP, Snowflake)
- Data modeling and warehouse design

### 2. Pipeline Development
- Build production ingestion pipelines
- CDC, streaming, batch processing
- Airflow DAG development and optimization

### 3. Fractional Data Leadership
- Part-time Data Architect/Head of Data role
- Team mentoring and code review
- Vendor evaluation and selection

### 4. Data Stack Audit
- Review existing infrastructure
- Identify bottlenecks and technical debt
- Roadmap for modernization

---

## Technology Stack (DataDeck Recommendations)

### Ingestion & Orchestration

| Tool | Best For | Complexity |
|------|----------|------------|
| **Airflow** | Production orchestration, full control | Medium |
| Fivetran | SaaS connectors, minimal maintenance | Low |
| Airbyte | Open-source, custom connectors | Medium |
| Estuary | Real-time CDC, streaming | Medium |

> **🃏 DataDeck Opinion:** Airflow is the default recommendation for orchestration. Battle-tested, flexible, and gives clients full ownership of their pipelines. We're opinionated about this.

### Storage & Warehouse

| Tool | Best For | Complexity |
|------|----------|------------|
| **Snowflake** | Analytics warehouse, separation of compute/storage | Low |
| **Databricks** | Unified analytics + ML, lakehouse architecture | Medium |
| **Postgres on AWS** | Operational data, smaller scale analytics | Low |
| BigQuery | GCP-native, serverless analytics | Low |
| Redshift | AWS-native, familiar SQL | Medium |

> **🃏 DataDeck Opinion:** Snowflake for pure analytics warehousing, Databricks when ML/data science is a priority, Postgres on RDS/Aurora for operational workloads or budget-conscious startups.

### Transformation

| Tool | Best For | Complexity |
|------|----------|------------|
| **dbt** | SQL-based transformation, testing, docs | Low |
| Spark | Heavy processing, ML pipelines | High |

> **🃏 DataDeck Opinion:** dbt is non-negotiable for transformation. It's the standard for a reason.

### Visualization

| Tool | Best For | Complexity |
|------|----------|------------|
| **Preset/Superset** | Open-source, SQL-native, cost-effective | Low |
| Looker | Enterprise, governed metrics layer | Medium |
| Metabase | Quick wins, self-service | Low |
| Tableau | Executive dashboards, existing investment | Medium |

> **🃏 DataDeck Opinion:** Preset (hosted Superset) is our go-to recommendation. Open-source DNA, great SQL experience, fraction of the cost of Looker/Tableau.

---

## 🎯 Core Differentiator: AI-Native Data Engineering

**The DataDeck Advantage:** We don't just build pipelines — we build *generative infrastructure*. AI is baked into every layer of the stack.

### The Concept

Traditional consultancies deliver code. DataDeck delivers a **semantic layer** that *compiles* to code via AI.

```
┌─────────────────────────────────────────────────────────┐
│                    SEMANTIC LAYER                        │
│              (YAML definitions you own)                  │
├─────────────────────────────────────────────────────────┤
│  Sources      │  Transforms     │  Targets              │
│  - schemas    │  - business     │  - destinations       │
│  - connections│    logic        │  - SLAs               │
│  - freshness  │  - grain        │  - quality gates      │
│  - CDC config │  - tests        │  - integrations       │
└───────────────┴─────────────────┴───────────────────────┘
                          │
                          ▼ AI "compiles"
┌─────────────────────────────────────────────────────────┐
│                  GENERATED CODE                          │
│           (production-ready implementation)              │
├─────────────────────────────────────────────────────────┤
│  Airflow DAGs  │  dbt Models    │  Connectors           │
│  - schedules   │  - SQL         │  - API calls          │
│  - sensors     │  - tests       │  - webhooks           │
│  - alerting    │  - docs        │  - reverse ETL        │
└────────────────┴────────────────┴───────────────────────┘
```

### Why This Matters

1. **Portability** — Client owns the semantic layer (plain YAML), not vendor-locked code
2. **Speed** — Define once, generate implementation for any target platform
3. **Maintainability** — Change the definition, regenerate the code
4. **Documentation** — The YAML *is* the documentation
5. **Quality** — AI-generated code follows consistent patterns, includes tests

### Semantic Layer Specification (Draft)

#### Source Definition (`sources/*.yaml`)

```yaml
# sources/stripe.yaml
source:
  name: stripe
  type: api
  connection:
    base_url: https://api.stripe.com/v1
    auth:
      type: bearer
      secret_ref: STRIPE_API_KEY
  
  endpoints:
    - name: customers
      path: /customers
      method: GET
      pagination:
        type: cursor
        param: starting_after
        limit: 100
      schema:
        primary_key: id
        columns:
          - name: id
            type: string
          - name: email
            type: string
          - name: created
            type: timestamp
          - name: metadata
            type: json
      freshness:
        warn_after: 1 hour
        error_after: 6 hours
      
    - name: subscriptions
      path: /subscriptions
      incremental:
        cursor_field: created
        lookback_window: 1 day
```

#### Transform Definition (`transforms/*.yaml`)

```yaml
# transforms/marts/dim_customers.yaml
transform:
  name: dim_customers
  description: Customer dimension with subscription status
  materialization: table
  schema: marts
  
  grain:
    - customer_id
  
  sources:
    - ref: stg_stripe_customers
    - ref: stg_stripe_subscriptions
    - ref: stg_hubspot_contacts
  
  logic: |
    Join customers with their most recent subscription.
    Enrich with HubSpot contact data where email matches.
    Calculate customer lifetime value as sum of all payments.
    Classify customers as: prospect, trial, active, churned, reactivated.
  
  columns:
    - name: customer_id
      description: Unique customer identifier
      tests: [unique, not_null]
    - name: email
      tests: [not_null]
      pii: true
    - name: status
      description: Current customer status
      accepted_values: [prospect, trial, active, churned, reactivated]
    - name: lifetime_value
      description: Total revenue from this customer
    - name: first_purchase_date
      description: Date of first paid transaction
    - name: current_plan
      description: Active subscription plan name
  
  tests:
    - name: ltv_not_negative
      condition: lifetime_value >= 0
    - name: churned_has_end_date
      condition: status = 'churned' implies churn_date is not null
```

#### Target Definition (`targets/*.yaml`)

```yaml
# targets/salesforce_sync.yaml
target:
  name: salesforce_account_sync
  description: Sync customer data back to Salesforce
  type: reverse_etl
  
  destination:
    platform: salesforce
    object: Account
    auth:
      secret_ref: SALESFORCE_OAUTH
  
  source:
    ref: marts.dim_customers
    filter: status in ('active', 'churned')
  
  mapping:
    - source: customer_id
      target: External_Id__c
      match_key: true
    - source: lifetime_value
      target: Lifetime_Value__c
    - source: status
      target: Customer_Status__c
    - source: current_plan
      target: Current_Plan__c
  
  schedule:
    cron: "0 */4 * * *"  # Every 4 hours
  
  sla:
    max_latency: 6 hours
    alert_channel: slack://data-alerts
```

### How AI Fits In

The semantic layer has **two types of fields:**

| Type | Example | Compilation |
|------|---------|-------------|
| **Structured** | `primary_key: customer_id`, `type: string` | Deterministic templates |
| **Natural Language** | `logic: "Join customers with subscriptions..."` | AI interprets and generates |

**The `logic` field is where AI shines.** Instead of writing SQL, you describe the transformation in plain English. AI converts that to working code.

```yaml
# Human writes this:
logic: |
  Join customers with their most recent subscription.
  Calculate lifetime value as sum of all payments.
  Classify as: whale (>$1000), regular ($100-1000), casual (<$100).

# AI generates this:
WITH customer_subs AS (
  SELECT 
    c.customer_id,
    c.email,
    s.plan_name,
    s.started_at,
    ROW_NUMBER() OVER (PARTITION BY c.customer_id ORDER BY s.started_at DESC) as rn
  FROM {{ ref('stg_customers') }} c
  LEFT JOIN {{ ref('stg_subscriptions') }} s ON c.customer_id = s.customer_id
),
customer_ltv AS (
  SELECT 
    customer_id,
    SUM(amount) as lifetime_value
  FROM {{ ref('stg_payments') }}
  GROUP BY 1
)
SELECT
  cs.customer_id,
  cs.email,
  cs.plan_name as current_plan,
  COALESCE(ltv.lifetime_value, 0) as lifetime_value,
  CASE 
    WHEN ltv.lifetime_value > 1000 THEN 'whale'
    WHEN ltv.lifetime_value >= 100 THEN 'regular'
    ELSE 'casual'
  END as customer_segment
FROM customer_subs cs
LEFT JOIN customer_ltv ltv ON cs.customer_id = ltv.customer_id
WHERE cs.rn = 1
```

### AI Compilation Process

```
datadeck compile --target dbt --output ./generated/
```

**Step-by-step:**

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. PARSE                                                        │
│    Read all YAML files in sources/, transforms/, targets/       │
│    Build dependency graph from refs                             │
│    [Deterministic - no AI]                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 2. VALIDATE                                                     │
│    Check required fields, valid types, refs exist               │
│    Flag warnings (missing descriptions, no tests)               │
│    [Deterministic - no AI]                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 3. CONTEXT ASSEMBLY                                             │
│    For each transform with natural language `logic`:            │
│    - Gather source schemas (columns, types, keys)               │
│    - Include column descriptions and tests                      │
│    - Add target platform context (Snowflake vs Postgres syntax) │
│    [Deterministic - no AI]                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 4. AI CODE GENERATION                                     🤖    │
│    Send to LLM with structured prompt:                          │
│    - "Generate {target} code for this transformation"           │
│    - Include: source schemas, logic description, output cols    │
│    - Constraints: use these refs, follow this style guide       │
│    LLM returns: SQL/Python code for the transformation          │
│    [AI - this is where the magic happens]                       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 5. CODE VALIDATION                                              │
│    Parse generated SQL for syntax errors                        │
│    Verify all refs are valid                                    │
│    Check output columns match YAML definition                   │
│    [Deterministic - no AI]                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 6. TEST GENERATION                                        🤖    │
│    For each column test in YAML:                                │
│    - Simple tests (unique, not_null) → deterministic templates  │
│    - Custom tests (conditions) → AI generates test SQL          │
│    [Hybrid - templates + AI for complex tests]                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 7. OUTPUT                                                       │
│    Write generated code to target structure:                    │
│    - dbt: models/*.sql, schema.yml, tests/                      │
│    - airflow: dags/*.py, operators/                             │
│    Generate documentation from YAML descriptions                │
│    [Deterministic - no AI]                                      │
└─────────────────────────────────────────────────────────────────┘
```

### Where AI Adds Value (vs Templates)

| Component | Without AI | With AI |
|-----------|-----------|---------|
| **Source ingestion** | Template-based, works fine | Could suggest schema from sample data |
| **Transform logic** | Must write SQL manually | Describe in English → get SQL |
| **Complex joins** | Error-prone, time-consuming | AI handles join logic from description |
| **Test conditions** | Write SQL assertions | Describe invariants in English |
| **Documentation** | Manual | Auto-generated from context |
| **Debugging** | Read error logs | AI explains what went wrong |

### The AI "Compiler" Under the Hood

```python
# Pseudocode for the AI compilation step

def compile_transform(yaml_def: dict, target: str) -> str:
    # 1. Gather context
    source_schemas = get_schemas_for_refs(yaml_def['sources'])
    output_columns = yaml_def['columns']
    logic_description = yaml_def['logic']
    
    # 2. Build prompt
    prompt = f"""
    Generate a {target} SQL model.
    
    SOURCE SCHEMAS:
    {format_schemas(source_schemas)}
    
    TRANSFORMATION LOGIC:
    {logic_description}
    
    OUTPUT COLUMNS (must include all):
    {format_columns(output_columns)}
    
    CONSTRAINTS:
    - Use {{{{ ref('...') }}}} syntax for dbt
    - Follow {target} SQL dialect
    - Include comments explaining complex logic
    - Handle nulls defensively
    """
    
    # 3. Call LLM
    generated_sql = llm.generate(prompt, model="claude-sonnet")
    
    # 4. Validate output
    validate_sql_syntax(generated_sql)
    validate_output_columns(generated_sql, output_columns)
    
    return generated_sql
```

### Regeneration & Iteration

```bash
# First compile
datadeck compile --target dbt

# Human reviews generated SQL, finds issue with join logic
# Edit the YAML logic description to be more specific

# Recompile just that model
datadeck compile --target dbt --only dim_customers

# Or ask AI to fix it interactively
datadeck fix dim_customers "the join is creating duplicates, need to dedupe first"
```

**Key insight:** The YAML is the source of truth. Generated code can be regenerated anytime. If the AI gets it wrong, you refine the `logic` description and recompile — you don't manually edit the SQL.

### Supported Compilation Targets

| Target | Generates |
|--------|-----------|
| `airflow` | DAGs, operators, sensors |
| `dbt` | Models, tests, schema.yml, docs |
| `snowflake` | DDL, streams, tasks, procedures |
| `databricks` | Notebooks, jobs, Delta tables |
| `postgres` | DDL, functions, triggers |

### Why This Beats the Alternatives

| Approach | Problem |
|----------|---------|
| **Write SQL by hand** | Slow, error-prone, tribal knowledge |
| **Use dbt + write SQL** | Still writing SQL, just organized better |
| **No-code tools (Fivetran, etc.)** | Limited customization, vendor lock-in |
| **AI chat ("write me a dbt model")** | One-off, no versioning, not reproducible |

**DataDeck's edge:**
- YAML definitions are **versionable** (git), **readable** (non-engineers can review), **portable** (switch targets without rewriting)
- AI generation is **reproducible** — same YAML + same model = same output
- The `logic` field captures **intent**, not just implementation
- When requirements change, update the description and recompile

### The Client Experience

```
Week 1: Discovery
├── DataDeck interviews stakeholders
├── Documents data sources, business logic, KPIs
└── Delivers: Initial YAML definitions for review

Week 2-3: Build  
├── Client reviews YAMLs (readable even for PMs!)
├── DataDeck refines logic descriptions
├── `datadeck compile` generates all code
└── Delivers: Working pipelines in client's infrastructure

Week 4: Handoff
├── Client owns the YAML files (checked into their repo)
├── Training on how to modify and recompile
├── Documentation auto-generated
└── Delivers: Self-sufficient team
```

**The magic:** Client gets working infrastructure PLUS the semantic layer that describes it. When they hire their own data engineer later, that person can read the YAMLs and understand everything immediately.

---

## 📊 Sample Datasets

Reference datasets for development, testing, and client demos.

### Primary: Chinook

**Digital media store** — customers, invoices, tracks, albums, artists, playlists.

- **Why:** Clean schema, good complexity, widely known
- **Tables:** 11 tables, realistic relationships
- **Use cases:** Sales analytics, customer segmentation, inventory

```
chinook/
├── raw/
│   ├── customers.csv
│   ├── invoices.csv
│   ├── invoice_lines.csv
│   ├── tracks.csv
│   ├── albums.csv
│   ├── artists.csv
│   ├── genres.csv
│   ├── media_types.csv
│   ├── playlists.csv
│   ├── playlist_track.csv
│   └── employees.csv
└── datadeck/
    ├── sources/
    ├── transforms/
    └── targets/
```

### Secondary: Pagila

**DVD rental store** — customers, films, rentals, payments, inventory, staff.

- **Why:** More complex, PostgreSQL native, SCD examples
- **Tables:** 15+ tables, many-to-many relationships
- **Use cases:** Inventory management, customer analytics, time-series

### Tertiary: DataDeck SaaS Co (Custom)

**Fictional B2B SaaS company** — most relevant to target market.

- Product usage events (feature adoption, session tracking)
- Subscription lifecycle (trials, conversions, upgrades, churn)
- Support tickets (CSAT, resolution time)
- Marketing attribution (campaigns, touchpoints)

> **Future:** Build this as the "hero" demo dataset that mirrors real startup data patterns.

---

## Website (Phase 1)

### Pages
1. **Home** — Hero, value prop, services overview
2. **Services** — Detailed offerings with pricing tiers
3. **About** — Dave's background, credentials, philosophy
4. **Blog** — Technical content, case studies (SEO play)
5. **Contact** — Simple form, Calendly integration

### Tech Stack
- Next.js or Astro (static-first)
- Tailwind CSS
- Deployed on Vercel
- Simple contact form (Formspree or similar)

---

## Content Strategy

### Blog Topics (SEO + Thought Leadership)
- "When to Hire Your First Data Engineer"
- "Snowflake vs Databricks: A Practitioner's Guide"
- "Why Airflow is Still the Right Choice in 2026"
- "The Modern Data Stack for Series A Startups"
- "Data Contracts: Stop Breaking Your Dashboards"
- **"The Semantic Layer That Writes Your Code"** — DataDeck's AI-native approach
- "From YAML to Production: Declarative Data Pipelines"
- "Why Your Data Stack Should Be Generative Infrastructure"

### Social Presence
- LinkedIn (primary) — professional network
- Twitter/X — data community engagement
- Medium — cross-post blog content

---

## Pricing Model (Draft)

| Tier | Hours/Month | Rate | Monthly |
|------|-------------|------|---------|
| Advisory | 10 | $300/hr | $3,000 |
| Fractional | 20-40 | $275/hr | $5,500-$11,000 |
| Project | Fixed scope | — | $15,000-$50,000 |

*Rates reflect 15+ years experience, Snowflake/dbt/Airflow expertise*

---

## Phase 1 Deliverables

### Brand & Web
- [x] Logo concepts (multiple versions)
- [x] Logo selected (DataDeck suite)
- [ ] Brand guidelines document
- [ ] Website wireframes
- [ ] Landing page live
- [ ] LinkedIn company page
- [ ] First blog post

### Semantic Layer MVP
- [ ] Finalize YAML specification
- [ ] Build schema validator
- [ ] Source compiler (YAML → Airflow ingestion DAG)
- [ ] Transform compiler (YAML → dbt model)
- [ ] Target compiler (YAML → reverse ETL job)
- [ ] CLI tool: `datadeck compile`

### Sample Data
- [ ] Chinook dataset loaded (Postgres + Snowflake)
- [ ] Full DataDeck semantic layer for Chinook
- [ ] Working demo: Chinook → transforms → Preset dashboard
- [ ] Walkthrough documentation

---

## Open Questions

1. LLC vs S-Corp structure?
2. Domain name — datadeck.io? datadeck.co? getdatadeck.com?
3. Testimonials — can we get quotes from Edge Delta / Ncontracts?
4. Professional headshot needed?

---

*Last updated: January 2025 — Expanded vision: universal integration layer, conversational interface, multi-system workflows*
