# Bhadra Agro Milk — Digital Marketing Roadmap

A documentation-first workspace for learning, planning, implementing and measuring digital marketing for **Bhadra Agro Milk**. We will work through one topic at a time, document decisions and evidence, and update statuses only when the corresponding work has actually progressed.

## Business context

| Item | Context |
|---|---|
| Business | Bhadra Agro Milk |
| Product positioning | Farm-fresh cow milk |
| Delivery model | Daily home delivery |
| Location and target market | Aurangabad city (Chhatrapati Sambhajinagar), Maharashtra, India |
| Primary goal | Generate relevant website enquiries and convert them into regular milk delivery customers |
| Existing foundation | The website has an enquiry form |

## Customer acquisition journey

```mermaid
flowchart LR
    A[Organic Search / Social Media / Social Ads] --> B[Website Visit]
    B --> C[Enquiry Form Submission]
    C --> D[Lead Collection]
    D --> E[Customer Follow-up]
    E --> F[Customer Conversion]
    F --> G[Regular Milk Delivery]
    G --> H[Customer Retention]
    H -->|Reviews and referrals| A
```

## Progress dashboard

Statuses distinguish learning from implementation and verification.

| Area | Status | Starting point |
|---|---|---|
| [Strategy & Research](01-strategy-and-research/README.md) | NOT STARTED | Establish market, customer, competitor and channel understanding |
| [SEO](02-seo/README.md) | LEARNING | Keyword research explored; next finalize keyword strategy and work through on-page, technical and local SEO |
| [Paid Advertising](03-paid-advertising/README.md) | LEARNING | Google Keyword Planner explored; Google Ads deferred for now; social advertising to be evaluated separately |
| [Social Media](04-social-media/README.md) | NOT STARTED | Next channel area after website SEO |
| [Website & Conversion](05-website-conversion/README.md) | NOT STARTED | Improve the visitor-to-enquiry journey |
| [Analytics & Tracking](06-analytics-and-tracking/README.md) | NOT STARTED | Define measurement before relying on channel outcomes |
| [Lead Management & Retention](07-lead-management-and-retention/README.md) | NOT STARTED | Organize follow-up and customer retention workflows |
| [Growth & Optimization](08-growth-and-optimization/README.md) | NOT STARTED | Use evidence to improve acquisition, retention and revenue |

**Allowed statuses:** NOT STARTED · LEARNING · READY TO IMPLEMENT · IN PROGRESS · IMPLEMENTED · VERIFIED

## Complete digital marketing roadmap

### 1. Strategy & Research

- Market research
- Customer personas
- Competitor analysis
- Target audience
- Marketing objectives
- Budget and channel selection

**Platforms:** Google Search, Google Trends, Meta Ad Library, Google Sheets.

### 2. SEO (Organic Search)

**A. Keyword research**
- Short-tail and long-tail keywords
- Search volume and keyword difficulty
- Search intent
- Language and local keyword variations

**B. On-page SEO**
- Title tags and meta descriptions
- H1, H2 and H3 headings
- Content optimization
- Image alt attributes
- Internal linking
- URL structure

**C. Technical SEO**
- Sitemap.xml
- Robots.txt
- Indexing and crawling
- Mobile responsiveness
- Core Web Vitals
- Structured data / Schema

**D. Off-page SEO**
- Backlinks
- Local citations
- Brand mentions
- Reputation building

**E. Local SEO**
- Google Business Profile
- Local keywords
- Customer reviews
- Business directories
- Local search visibility

**Platforms:** Google Search Console, Google Keyword Planner, Google Trends, Ahrefs, Semrush, Screaming Frog, PageSpeed Insights, Google Business Profile.

See [SEO](02-seo/README.md) and [Keyword Research](02-seo/keyword-research.md).

### 3. Paid Advertising

**A. Google Ads**
- Search, Display, Performance Max and YouTube campaigns
- Keyword bidding
- Ad copy and extensions
- Search demand and geographic targeting research

**B. Meta Ads**
- Facebook and Instagram Ads
- Lead generation, traffic and awareness campaigns
- Retargeting

**C. Campaign optimization**
- Audience targeting
- Budget allocation and bidding strategies
- A/B testing
- Cost per lead
- Return on ad spend

**Current decision:** Google Keyword Planner was explored using Chhatrapati Sambhajinagar city targeting and English, Hindi and Marathi keyword variations. The observed search-volume estimates for the tested milk-related terms were low. We therefore decided **not to launch Google Ads at this stage**. This is a provisional channel decision, not proof that no local demand exists. See [Google Ads exploration and decision](03-paid-advertising/google-ads-decision.md).

### 4. Social Media Marketing

- Platform selection: Instagram, Facebook and YouTube
- Educational posts and product photography
- Reels and videos
- Customer testimonials and behind-the-scenes content
- Content calendar
- Community management
- Influencer marketing
- Paid social campaign exploration

**Platforms:** Instagram, Facebook, YouTube, Meta Business Suite, Meta Ads Manager, Canva and CapCut.

This is the next channel area to explore after finalizing website SEO. See [Social Media](04-social-media/README.md).

### 5. Website & Conversion Optimization

- Landing page optimization
- Product and pricing information
- Trust signals and testimonials
- Calls to action
- Enquiry form optimization
- WhatsApp integration
- Mobile experience
- Conversion Rate Optimization and A/B testing

**Platforms:** Website, WhatsApp Business, Microsoft Clarity, VWO.

### 6. Analytics & Tracking

- Website analytics: visitors, sessions, traffic sources, landing pages and user behaviour
- Conversions and lead reporting
- Google Tag Manager and Google Analytics 4
- Google Ads conversion tracking and Meta Pixel
- UTM parameters
- Cost per lead, customer acquisition cost and ROI

**Platforms:** GA4, GTM, Looker Studio, Meta Events Manager.

### 7. Lead Management & Retention

- Lead collection and lead database
- Lead source tracking
- Follow-up management and sales pipeline
- WhatsApp communication
- Customer feedback
- Referral campaigns and repeat purchase campaigns
- Customer retention

**Platforms:** Google Sheets, Google Apps Script, WhatsApp Business, n8n, CRM tools.

### 8. Customer Acquisition & Business Growth

- Customer acquisition
- Campaign scaling
- Marketing optimization
- Customer lifetime value
- Retention and referrals
- Revenue analysis

## Learning and implementation sequence

1. **SEO keyword research:** document the Google Keyword Planner exploration and limitations of the local search-volume estimates.
2. **Finalize website SEO:** choose relevant keywords based on product fit and intent, then complete on-page, technical and local SEO work.
3. **Website conversion and measurement:** ensure the enquiry path is clear and trackable.
4. **Social media marketing:** research platforms used by the intended audience, plan organic content and evaluate paid social advertising.
5. **Lead follow-up and retention:** create a consistent way to respond, learn and encourage repeat orders.
6. **Optimization:** review evidence and run documented experiments.

**Google Ads decision:** Do not launch Google Ads at this stage because the tested local keyword estimates were low. Revisit only if new evidence, business priorities or search demand justify testing. Google Search is not being abandoned: organic SEO and Google Business Profile remain part of the plan.

## Documentation standard

Each topic will eventually cover: concept, importance, fundamentals, subtopics, platforms, implementation, verification, results, learnings and next steps.

Until evidence is available, implementation, verification, results and learnings stay explicitly unrecorded. Use the [implementation log](implementation-log/README.md) and [experiment log](experiments/README.md) to record actual work.

## Repository map

| Area | Documentation |
|---|---|
| Strategy & Research | [Overview](01-strategy-and-research/README.md) |
| SEO | [Overview](02-seo/README.md) · [Keyword research](02-seo/keyword-research.md) · [Website architecture & keyword mapping](02-seo/website-architecture-and-keyword-mapping.md) · [On-page](02-seo/on-page-seo.md) · [Technical](02-seo/technical-seo.md) · [Off-page](02-seo/off-page-seo.md) · [Local](02-seo/local-seo.md) |
| Paid Advertising | [Overview](03-paid-advertising/README.md) · [Google Ads](03-paid-advertising/google-ads.md) · [Google Ads decision](03-paid-advertising/google-ads-decision.md) · [Meta Ads](03-paid-advertising/meta-ads.md) · [Campaign optimization](03-paid-advertising/campaign-optimization.md) |
| Social Media | [Overview](04-social-media/README.md) · [Content strategy](04-social-media/content-strategy.md) · [Content calendar](04-social-media/content-calendar.md) · [Community management](04-social-media/community-management.md) |
| Website & Conversion | [Overview](05-website-conversion/README.md) · [Landing pages](05-website-conversion/landing-page-optimization.md) · [Enquiry form](05-website-conversion/enquiry-form.md) · [CRO](05-website-conversion/conversion-rate-optimization.md) |
| Analytics & Tracking | [Overview](06-analytics-and-tracking/README.md) · [GA4](06-analytics-and-tracking/google-analytics.md) · [GTM](06-analytics-and-tracking/google-tag-manager.md) · [Conversion tracking](06-analytics-and-tracking/conversion-tracking.md) · [Reporting](06-analytics-and-tracking/reporting.md) |
| Lead Management & Retention | [Overview](07-lead-management-and-retention/README.md) · [Lead management](07-lead-management-and-retention/lead-management.md) · [CRM and automation](07-lead-management-and-retention/crm-and-automation.md) · [Customer retention](07-lead-management-and-retention/customer-retention.md) · [Referral marketing](07-lead-management-and-retention/referral-marketing.md) |
| Growth & Optimization | [Overview](08-growth-and-optimization/README.md) |
| Records and references | [Implementation log](implementation-log/README.md) · [Experiments](experiments/README.md) · [Resources](resources/README.md) |

## Working agreements

- Keep the work practical and specific to Bhadra Agro Milk and Aurangabad.
- Separate learning, implementation and verification.
- Do not invent implementation history, customer outcomes, budgets or business results.
- Record dates, decisions and evidence when work actually happens.
- Prefer simple tools and processes that meet the current need.
