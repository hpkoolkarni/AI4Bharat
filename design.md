# Autonomous Market Research Agent - Design Document

## 1. SYSTEM ARCHITECTURE OVERVIEW

### High-Level Architecture

The system follows a multi-agent architecture pattern with the following layers:

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend Layer                          │
│              (React + AWS Amplify)                          │
└─────────────────────────────────────────────────────────────┘
                            ↓ HTTPS
┌─────────────────────────────────────────────────────────────┐
│                      API Layer                              │
│           (API Gateway + Lambda Functions)                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                 Orchestration Layer                         │
│              (Step Functions + EventBridge)                 │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                     Agent Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Data       │  │   Analysis   │  │   Report     │     │
│  │  Collector   │  │    Agent     │  │  Generator   │     │
│  │   Agent      │  │              │  │    Agent     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐                                          │
│  │    Alert     │                                          │
│  │   System     │                                          │
│  │    Agent     │                                          │
│  └──────────────┘                                          │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │   RDS    │  │    S3    │  │OpenSearch│  │ElastiCache│ │
│  │PostgreSQL│  │          │  │          │  │   Redis   │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Multi-Agent System Design

The system employs four specialized autonomous agents:

1. **Data Collector Agent**: Scrapes competitor websites and social media
2. **Analysis Agent**: Processes data and generates insights using AI
3. **Report Generator Agent**: Creates intelligence reports
4. **Alert System Agent**: Monitors conditions and sends notifications


### AWS Services Integration

| Service | Purpose | Usage Pattern |
|---------|---------|---------------|
| Amplify | Frontend hosting & CI/CD | Hosts React app, auto-deploys on git push |
| API Gateway | REST API endpoints | Routes requests to Lambda functions |
| Lambda | Serverless compute | Handles API logic, lightweight processing |
| Step Functions | Workflow orchestration | Coordinates multi-agent workflows |
| ECS Fargate | Container-based scraping | Runs headless browsers for dynamic sites |
| RDS PostgreSQL | Relational database | Stores structured data (users, competitors, prices) |
| S3 | Object storage | Stores raw HTML, images, reports |
| OpenSearch | Search & analytics | Full-text search, log analytics |
| ElastiCache Redis | Caching layer | Caches API responses, session data |
| Bedrock (Claude) | AI analysis | Generates insights and recommendations |
| Comprehend | NLP & sentiment | Analyzes text sentiment |
| SNS | Pub/sub messaging | Distributes alerts to multiple channels |
| SES | Email delivery | Sends alert emails and reports |
| EventBridge | Event scheduling | Triggers scraping jobs, report generation |
| CloudWatch | Monitoring & logging | Tracks metrics, stores logs |
| Secrets Manager | Secrets storage | Stores API keys, DB credentials |
| IAM | Access control | Manages permissions across services |

### Data Flow

1. **User Interaction Flow**:
   - User → Amplify (React) → API Gateway → Lambda → RDS/S3
   - Response cached in ElastiCache for subsequent requests

2. **Scraping Flow**:
   - EventBridge (cron) → Step Functions → Data Collector Agent (ECS Fargate)
   - Scraped data → S3 (raw HTML) + RDS (structured data)
   - Data indexed in OpenSearch for search

3. **Analysis Flow**:
   - Step Functions → Analysis Agent (Lambda + Bedrock)
   - Reads from RDS → Generates insights → Stores in RDS

4. **Alert Flow**:
   - Alert Agent (Lambda) → Evaluates conditions → SNS → SES/SMS
   - Alert history stored in RDS

5. **Report Flow**:
   - EventBridge (weekly) → Report Generator Agent (Lambda + Bedrock)
   - Generates PDF → S3 → SES (email to user)

---

## 2. COMPONENT DESIGN

### A. Frontend Layer

**Technology Stack**: React 18 + TypeScript + Tailwind CSS + AWS Amplify

**Key Pages**:

1. **Dashboard** (`/dashboard`)
   - Key metrics cards (competitors, products, alerts)
   - Recent activity feed
   - Price trend charts (Chart.js)
   - Quick actions (add competitor, view alerts)

2. **Competitors** (`/competitors`)
   - Competitor list with status indicators
   - Add/edit/delete competitor forms
   - Competitor detail view with product list
   - Bulk import CSV functionality

3. **Alerts** (`/alerts`)
   - Alert configuration panel
   - Alert history table with filters
   - Alert detail modal
   - Notification preferences

4. **Reports** (`/reports`)
   - Report history list
   - Report viewer (PDF embed)
   - Generate custom report form
   - Export options (PDF, CSV, Excel)

5. **Settings** (`/settings`)
   - User profile management
   - Business profile settings
   - Notification preferences
   - API keys (future)

**State Management**: React Context API + React Query for server state

**Responsive Design**:
- Mobile-first approach
- Breakpoints: 640px (sm), 768px (md), 1024px (lg), 1280px (xl)
- Collapsible sidebar on mobile
- Touch-optimized buttons and forms

**Component Structure**:
```
src/
├── components/
│   ├── common/          # Reusable UI components
│   ├── dashboard/       # Dashboard-specific components
│   ├── competitors/     # Competitor management components
│   ├── alerts/          # Alert components
│   └── reports/         # Report components
├── pages/               # Page components
├── hooks/               # Custom React hooks
├── services/            # API service layer
├── utils/               # Utility functions
└── types/               # TypeScript type definitions
```

### B. API Layer

**Technology**: AWS API Gateway (REST) + Lambda Functions (Node.js 20)

**Authentication**: JWT tokens issued after login, validated on each request

**REST Endpoints**:

| Method | Endpoint | Lambda Function | Description |
|--------|----------|-----------------|-------------|
| POST | `/auth/register` | auth-register | User registration |
| POST | `/auth/login` | auth-login | User login |
| POST | `/auth/reset-password` | auth-reset | Password reset |
| GET | `/competitors` | competitors-list | List all competitors |
| POST | `/competitors` | competitors-create | Add new competitor |
| GET | `/competitors/{id}` | competitors-get | Get competitor details |
| PUT | `/competitors/{id}` | competitors-update | Update competitor |
| DELETE | `/competitors/{id}` | competitors-delete | Delete competitor |
| GET | `/products` | products-list | List products with filters |
| GET | `/products/{id}` | products-get | Get product details |
| GET | `/prices/history` | prices-history | Get price history |
| GET | `/prices/compare` | prices-compare | Compare prices |
| GET | `/alerts` | alerts-list | List alerts |
| POST | `/alerts` | alerts-create | Create alert rule |
| PUT | `/alerts/{id}` | alerts-update | Update alert rule |
| DELETE | `/alerts/{id}` | alerts-delete | Delete alert rule |
| GET | `/reports` | reports-list | List reports |
| POST | `/reports/generate` | reports-generate | Generate custom report |
| GET | `/reports/{id}` | reports-get | Get report |
| GET | `/dashboard/metrics` | dashboard-metrics | Get dashboard metrics |

**Rate Limiting**: 100 requests/minute per user (API Gateway throttling)

**Error Handling**:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid competitor URL",
    "details": {
      "field": "url",
      "reason": "URL must start with http:// or https://"
    }
  }
}
```

**Lambda Function Structure**:
```javascript
// Example: competitors-create Lambda
exports.handler = async (event) => {
  try {
    // 1. Parse and validate request
    const body = JSON.parse(event.body);
    const userId = event.requestContext.authorizer.userId;
    
    // 2. Business logic
    const competitor = await createCompetitor(userId, body);
    
    // 3. Return response
    return {
      statusCode: 201,
      body: JSON.stringify({ data: competitor })
    };
  } catch (error) {
    return handleError(error);
  }
};
```

### C. Orchestration Layer

**Technology**: AWS Step Functions + EventBridge

**State Machine Workflow** (Scraping Orchestration):

```json
{
  "Comment": "Competitor Scraping Workflow",
  "StartAt": "GetActiveCompetitors",
  "States": {
    "GetActiveCompetitors": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:get-active-competitors",
      "Next": "ScrapingLoop"
    },
    "ScrapingLoop": {
      "Type": "Map",
      "ItemsPath": "$.competitors",
      "MaxConcurrency": 10,
      "Iterator": {
        "StartAt": "ScrapeCompetitor",
        "States": {
          "ScrapeCompetitor": {
            "Type": "Task",
            "Resource": "arn:aws:states:::ecs:runTask.sync",
            "Parameters": {
              "Cluster": "scraping-cluster",
              "TaskDefinition": "scraper-task",
              "LaunchType": "FARGATE"
            },
            "Retry": [
              {
                "ErrorEquals": ["States.TaskFailed"],
                "IntervalSeconds": 60,
                "MaxAttempts": 3,
                "BackoffRate": 2.0
              }
            ],
            "Catch": [
              {
                "ErrorEquals": ["States.ALL"],
                "Next": "LogError"
              }
            ],
            "Next": "ProcessScrapedData"
          },
          "ProcessScrapedData": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:...:function:process-scraped-data",
            "Next": "RunAnalysis"
          },
          "RunAnalysis": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:...:function:analyze-data",
            "Next": "CheckAlerts"
          },
          "CheckAlerts": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:...:function:check-alerts",
            "End": true
          },
          "LogError": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:...:function:log-scraping-error",
            "End": true
          }
        }
      },
      "End": true
    }
  }
}
```

**EventBridge Schedules**:

| Schedule | Cron Expression | Target | Description |
|----------|----------------|--------|-------------|
| Every 30 min | `cron(*/30 * * * ? *)` | Scraping Step Function | Trigger competitor scraping |
| Twice daily | `cron(0 9,18 * * ? *)` | Social Media Scraper | Scrape Twitter, Instagram |
| Daily 8 AM | `cron(0 8 * * ? *)` | News Monitor | Check news mentions |
| Weekly Mon 6 AM | `cron(0 6 ? * MON *)` | Report Generator | Generate weekly reports |

**Error Handling**:
- Exponential backoff for retries (60s, 120s, 240s)
- Failed tasks logged to CloudWatch
- SNS notification to admin for critical failures
- Dead letter queue (DLQ) for unprocessable tasks

### D. Agent Layer

#### 1. Data Collector Agent

**Technology**: ECS Fargate + Puppeteer (headless Chrome)

**Responsibilities**:
- Scrape competitor websites (static and dynamic)
- Extract product data (name, price, availability, images)
- Handle anti-bot detection (user-agent rotation, delays)
- Store raw HTML in S3
- Store structured data in RDS

**Implementation**:
```javascript
// Scraper container (Node.js + Puppeteer)
const puppeteer = require('puppeteer');

async function scrapeCompetitor(competitorUrl) {
  const browser = await puppeteer.launch({
    headless: true,
    args: ['--no-sandbox', '--disable-setuid-sandbox']
  });
  
  const page = await browser.newPage();
  
  // Set realistic user agent
  await page.setUserAgent('Mozilla/5.0 ...');
  
  // Navigate to competitor site
  await page.goto(competitorUrl, { waitUntil: 'networkidle2' });
  
  // Extract product data
  const products = await page.evaluate(() => {
    // Custom extraction logic per competitor
    return Array.from(document.querySelectorAll('.product')).map(el => ({
      name: el.querySelector('.name')?.textContent,
      price: parseFloat(el.querySelector('.price')?.textContent),
      url: el.querySelector('a')?.href,
      image: el.querySelector('img')?.src
    }));
  });
  
  await browser.close();
  return products;
}
```

**Anti-Bot Mitigation**:
- Randomized delays between requests (2-5 seconds)
- User-agent rotation
- Respect robots.txt
- Proxy rotation (if needed, using AWS VPC NAT Gateway)
- CAPTCHA detection and logging

**Scaling**: Auto-scale ECS tasks based on queue depth


#### 2. Analysis Agent

**Technology**: Lambda (Python) + Bedrock (Claude 3 Sonnet) + Comprehend

**Responsibilities**:
- Analyze price trends and patterns
- Generate insights and recommendations
- Perform sentiment analysis on social media
- Identify market opportunities

**Bedrock Claude Prompt Example**:
```python
import boto3

bedrock = boto3.client('bedrock-runtime', region_name='ap-south-1')

def analyze_competitor_data(competitor_data):
    prompt = f"""You are a market intelligence analyst for a retail business.
    
Analyze the following competitor data and provide actionable insights:

Competitor: {competitor_data['name']}
Products tracked: {len(competitor_data['products'])}
Average price change: {competitor_data['avg_price_change']}%
New products launched: {competitor_data['new_products']}
Stock-outs detected: {competitor_data['stockouts']}

Provide:
1. Key insights (3-5 bullet points)
2. Pricing recommendations
3. Opportunity identification
4. Risk assessment

Format as JSON with keys: insights, recommendations, opportunities, risks"""

    response = bedrock.invoke_model(
        modelId='anthropic.claude-3-sonnet-20240229-v1:0',
        body={
            'anthropic_version': 'bedrock-2023-05-31',
            'max_tokens': 2000,
            'messages': [{'role': 'user', 'content': prompt}]
        }
    )
    
    return response['content'][0]['text']
```

**Comprehend Sentiment Analysis**:
```python
comprehend = boto3.client('comprehend', region_name='ap-south-1')

def analyze_sentiment(text):
    response = comprehend.detect_sentiment(
        Text=text,
        LanguageCode='en'
    )
    return response['Sentiment']  # POSITIVE, NEGATIVE, NEUTRAL, MIXED
```

**Analysis Frequency**:
- Real-time: After each scraping run
- Batch: Daily aggregated analysis
- Weekly: Comprehensive trend analysis for reports

#### 3. Report Generator Agent

**Technology**: Lambda (Python) + Bedrock (Claude) + ReportLab (PDF generation)

**Responsibilities**:
- Generate weekly intelligence reports
- Create custom on-demand reports
- Export data to PDF, CSV, Excel
- Email reports to users

**Report Structure**:
1. Executive Summary (AI-generated)
2. Key Metrics (charts and tables)
3. Competitor Activity Analysis
4. Price Trend Analysis
5. Recommendations (AI-generated)
6. Appendix (detailed data)

**PDF Generation**:
```python
from reportlab.lib.pagesizes import letter
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Table
from reportlab.lib.styles import getSampleStyleSheet

def generate_pdf_report(report_data, output_path):
    doc = SimpleDocTemplate(output_path, pagesize=letter)
    story = []
    styles = getSampleStyleSheet()
    
    # Title
    story.append(Paragraph("Weekly Market Intelligence Report", styles['Title']))
    story.append(Spacer(1, 12))
    
    # Executive Summary
    story.append(Paragraph("Executive Summary", styles['Heading1']))
    story.append(Paragraph(report_data['summary'], styles['BodyText']))
    story.append(Spacer(1, 12))
    
    # Key Metrics Table
    story.append(Paragraph("Key Metrics", styles['Heading1']))
    metrics_data = [
        ['Metric', 'Value'],
        ['Competitors Tracked', str(report_data['competitors_count'])],
        ['Products Monitored', str(report_data['products_count'])],
        ['Price Changes', str(report_data['price_changes'])],
        ['Alerts Triggered', str(report_data['alerts_count'])]
    ]
    table = Table(metrics_data)
    story.append(table)
    
    doc.build(story)
```

**Report Storage**: S3 bucket with 90-day lifecycle policy


#### 4. Alert System Agent

**Technology**: Lambda (Node.js) + SNS + SES

**Responsibilities**:
- Evaluate alert conditions after each scraping run
- Send notifications via email, SMS, WhatsApp
- Manage alert history
- Handle notification preferences

**Alert Evaluation Logic**:
```javascript
async function evaluateAlerts(userId, newData) {
  // Get user's alert rules
  const alertRules = await getAlertRules(userId);
  
  for (const rule of alertRules) {
    if (rule.type === 'PRICE_DROP') {
      const triggered = checkPriceDrop(newData, rule.threshold);
      if (triggered) {
        await sendAlert(userId, {
          priority: rule.priority,
          type: 'PRICE_DROP',
          message: `Competitor ${newData.competitor} dropped price by ${triggered.percentage}%`,
          data: triggered
        });
      }
    }
    
    if (rule.type === 'NEW_PRODUCT') {
      const newProducts = detectNewProducts(newData);
      if (newProducts.length > 0) {
        await sendAlert(userId, {
          priority: rule.priority,
          type: 'NEW_PRODUCT',
          message: `${newProducts.length} new products detected`,
          data: newProducts
        });
      }
    }
    
    // Additional alert types...
  }
}
```

**Alert Priority Levels**:
- **High**: Immediate email + SMS (if enabled)
- **Medium**: Email within 15 minutes
- **Low**: Daily digest email

**SNS Topic Structure**:
```
alerts-high-priority → SES (email) + SNS (SMS)
alerts-medium-priority → SES (email)
alerts-low-priority → Lambda (daily digest aggregator)
```

### E. Data Layer

#### RDS PostgreSQL Schema

**Tables**:

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  business_name VARCHAR(255),
  business_category VARCHAR(100),
  role VARCHAR(50) DEFAULT 'owner',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Competitors table
CREATE TABLE competitors (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  website_url VARCHAR(500) NOT NULL,
  twitter_handle VARCHAR(100),
  instagram_handle VARCHAR(100),
  status VARCHAR(50) DEFAULT 'active',
  last_scraped_at TIMESTAMP,
  scraping_frequency_minutes INT DEFAULT 30,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products table
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  competitor_id UUID REFERENCES competitors(id) ON DELETE CASCADE,
  name VARCHAR(500) NOT NULL,
  sku VARCHAR(255),
  url VARCHAR(1000),
  image_url VARCHAR(1000),
  category VARCHAR(255),
  first_seen_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_seen_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  is_available BOOLEAN DEFAULT true
);

-- Price history table
CREATE TABLE price_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  price DECIMAL(10, 2) NOT NULL,
  currency VARCHAR(10) DEFAULT 'INR',
  scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_product_scraped (product_id, scraped_at)
);

-- Alert rules table
CREATE TABLE alert_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  type VARCHAR(50) NOT NULL,
  priority VARCHAR(20) DEFAULT 'medium',
  threshold JSONB,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Alerts table
CREATE TABLE alerts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  alert_rule_id UUID REFERENCES alert_rules(id),
  type VARCHAR(50) NOT NULL,
  priority VARCHAR(20) NOT NULL,
  message TEXT NOT NULL,
  data JSONB,
  is_read BOOLEAN DEFAULT false,
  sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Reports table
CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  type VARCHAR(50) DEFAULT 'weekly',
  s3_key VARCHAR(500),
  generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  period_start DATE,
  period_end DATE
);

-- Scraping logs table
CREATE TABLE scraping_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  competitor_id UUID REFERENCES competitors(id) ON DELETE CASCADE,
  status VARCHAR(50) NOT NULL,
  products_found INT,
  error_message TEXT,
  scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Indexes**:
```sql
CREATE INDEX idx_competitors_user ON competitors(user_id);
CREATE INDEX idx_products_competitor ON products(competitor_id);
CREATE INDEX idx_price_history_product ON price_history(product_id, scraped_at DESC);
CREATE INDEX idx_alerts_user ON alerts(user_id, sent_at DESC);
CREATE INDEX idx_reports_user ON reports(user_id, generated_at DESC);
```


#### S3 Bucket Structure

```
market-research-agent-data/
├── raw-html/
│   ├── {competitor_id}/
│   │   └── {timestamp}.html
├── product-images/
│   ├── {product_id}/
│   │   └── {image_hash}.jpg
├── reports/
│   ├── {user_id}/
│   │   └── {report_id}.pdf
└── exports/
    └── {user_id}/
        └── {export_id}.csv
```

**Lifecycle Policies**:
- raw-html: Delete after 30 days
- product-images: Transition to Glacier after 90 days
- reports: Delete after 90 days
- exports: Delete after 7 days

#### OpenSearch Index Design

**Products Index**:
```json
{
  "mappings": {
    "properties": {
      "product_id": { "type": "keyword" },
      "competitor_id": { "type": "keyword" },
      "name": { "type": "text", "analyzer": "standard" },
      "category": { "type": "keyword" },
      "current_price": { "type": "float" },
      "availability": { "type": "boolean" },
      "last_updated": { "type": "date" }
    }
  }
}
```

**Usage**: Fast product search, price range queries, category filtering

#### ElastiCache Redis Usage

**Cache Keys**:
- `user:{user_id}:dashboard` - Dashboard metrics (TTL: 5 minutes)
- `competitor:{competitor_id}:products` - Competitor products (TTL: 30 minutes)
- `user:{user_id}:alerts` - Recent alerts (TTL: 5 minutes)
- `session:{session_id}` - User session data (TTL: 24 hours)

**Cache Strategy**: Cache-aside pattern with lazy loading

---

## 3. DATA MODELS

### User Model
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "businessName": "My Retail Store",
  "businessCategory": "Electronics",
  "role": "owner",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

### Competitor Model
```json
{
  "id": "uuid",
  "userId": "uuid",
  "name": "Competitor A",
  "websiteUrl": "https://competitor-a.com",
  "twitterHandle": "@competitorA",
  "status": "active",
  "lastScrapedAt": "2024-01-20T14:30:00Z",
  "scrapingFrequencyMinutes": 30
}
```

### Product Model
```json
{
  "id": "uuid",
  "competitorId": "uuid",
  "name": "Product Name",
  "sku": "SKU123",
  "url": "https://competitor-a.com/product/123",
  "imageUrl": "https://s3.../image.jpg",
  "category": "Electronics",
  "currentPrice": 1999.00,
  "isAvailable": true,
  "firstSeenAt": "2024-01-15T10:00:00Z",
  "lastSeenAt": "2024-01-20T14:30:00Z"
}
```

### Price History Model
```json
{
  "id": "uuid",
  "productId": "uuid",
  "price": 1999.00,
  "currency": "INR",
  "scrapedAt": "2024-01-20T14:30:00Z"
}
```

### Alert Rule Model
```json
{
  "id": "uuid",
  "userId": "uuid",
  "type": "PRICE_DROP",
  "priority": "high",
  "threshold": {
    "percentage": 10,
    "amount": 500
  },
  "isActive": true
}
```

### Alert Model
```json
{
  "id": "uuid",
  "userId": "uuid",
  "alertRuleId": "uuid",
  "type": "PRICE_DROP",
  "priority": "high",
  "message": "Competitor A dropped price by 15%",
  "data": {
    "competitorName": "Competitor A",
    "productName": "Product X",
    "oldPrice": 2000,
    "newPrice": 1700,
    "percentageChange": -15
  },
  "isRead": false,
  "sentAt": "2024-01-20T14:35:00Z"
}
```

---

## 4. SCRAPING STRATEGY

### Static vs Dynamic Website Handling

**Static Websites** (HTML-only):
- Use lightweight HTTP client (axios)
- Parse with Cheerio (jQuery-like)
- Fast and cost-effective
- Example: Simple e-commerce sites

**Dynamic Websites** (JavaScript-rendered):
- Use Puppeteer (headless Chrome)
- Wait for content to load
- Higher cost but necessary for modern sites
- Example: React/Vue-based e-commerce

**Detection Logic**:
```javascript
async function detectWebsiteType(url) {
  // Try static scraping first
  const html = await axios.get(url);
  const $ = cheerio.load(html.data);
  
  // Check if products are present
  const productsFound = $('.product').length > 0;
  
  if (productsFound) {
    return 'static';
  } else {
    // Likely dynamic, use Puppeteer
    return 'dynamic';
  }
}
```

### Anti-Bot Detection Mitigation

1. **User-Agent Rotation**:
   - Maintain pool of realistic user agents
   - Rotate on each request

2. **Request Delays**:
   - Random delays between 2-5 seconds
   - Mimic human browsing patterns

3. **Respect robots.txt**:
   - Check robots.txt before scraping
   - Honor crawl-delay directive

4. **CAPTCHA Detection**:
   - Detect CAPTCHA presence
   - Log and notify user
   - Pause scraping for that competitor

5. **IP Rotation** (if needed):
   - Use AWS VPC with multiple NAT Gateways
   - Rotate outbound IPs

### Data Extraction Logic

**Product Extraction Template**:
```javascript
const extractionRules = {
  'competitor-a.com': {
    productSelector: '.product-card',
    nameSelector: '.product-title',
    priceSelector: '.price',
    imageSelector: 'img.product-image',
    urlSelector: 'a.product-link'
  },
  'competitor-b.com': {
    productSelector: 'div[data-product]',
    nameSelector: 'h3.name',
    priceSelector: 'span.amount',
    imageSelector: 'img.thumb',
    urlSelector: 'a.link'
  }
};
```

**Adaptive Extraction**:
- Store extraction rules per competitor
- Allow users to customize selectors
- Fallback to AI-based extraction if rules fail

### Validation Rules

1. **Price Validation**:
   - Must be numeric and positive
   - Flag if >10x previous price (likely error)
   - Currency detection and normalization

2. **URL Validation**:
   - Must be valid HTTP/HTTPS URL
   - Must be accessible (200 status)

3. **Data Completeness**:
   - Product name is required
   - Price is required
   - URL and image are optional

4. **Duplicate Detection**:
   - Check if product already exists (by URL or SKU)
   - Update existing record instead of creating duplicate

---

## 5. AI/ML INTEGRATION

### Bedrock Claude Usage

**Use Cases**:
1. Market trend analysis
2. Competitive intelligence insights
3. Report generation (executive summaries)
4. Pricing recommendations

**Prompt Template for Analysis**:
