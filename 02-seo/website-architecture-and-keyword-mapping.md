# Website Architecture and Keyword-to-Page Mapping

**Status:** PROPOSED FOR APPROVAL  
**Target geography:** Entire Aurangabad city (Chhatrapati Sambhajinagar), from launch  
**Positioning:** Farm-fresh cow milk · Daily home delivery  
**Product scope:** Cow milk only

## Principles
- One distinct search intent and one primary keyword theme per page.
- Do not create a separate page for every keyword variation.
- City-wide delivery is the actual service coverage. Do not describe Ulkanagari as the only delivery area or create misleading neighbourhood pages.
- Keep English, Marathi and Hindi versions with translated content, self-canonicals and reciprocal hreflang.
- Local long-tail phrases below are intent-based targets, not verified volume claims.

## Recommended launch architecture

Five focused pages are recommended. This separates customer intents without manufacturing thin content.

| Page | Proposed path | Primary keyword target | Supporting themes | Intent |
|---|---|---|---|---|
| Home | / | cow milk in Aurangabad | farm fresh cow milk, Bhadra Agro Milk, daily milk home delivery | Commercial / transactional |
| Cow Milk | /cow-milk/ | fresh cow milk | cow milk, farm fresh cow milk, cow milk price, cow milk in Chhatrapati Sambhajinagar | Commercial investigation |
| Home Delivery | /milk-home-delivery/ | milk home delivery in Aurangabad | daily milk delivery, cow milk home delivery, daily cow milk delivery | Transactional |
| Our Farm | /our-farm/ | farm fresh cow milk from our farm | our dairy farm, farm to home milk, how our milk is handled | Trust / supporting purchase |
| Contact | /contact/ | Bhadra Agro Milk contact | cow milk enquiry, milk delivery enquiry, WhatsApp Bhadra Agro Milk | Navigational / transactional |

## Pages not recommended as separate launch URLs

- **Service Areas:** Do not create a page just to repeat the city name. State city-wide service clearly on Home and Home Delivery. Reconsider only if useful area-specific details can be provided.
- **How It Works:** Keep process details on Home Delivery or Our Farm unless there is enough unique factual material for a separate page.
- **About Us:** Combine the family/business story with Our Farm.
- **Pricing:** Put the current ₹65/litre price and paid three-day trial details on Cow Milk and Home Delivery. A separate price page is unnecessary at present.
- **FAQ:** Add useful visible answers to relevant pages instead of creating a thin keyword page.

## Keyword evidence and intent

The city-targeted English Keyword Planner export previously documented:
| Seed phrase | Average monthly searches recorded |
|---|---:|
| cow milk | 50 |
| fresh cow milk | 50 |
| farm fresh milk | 50 |
| milk home delivery | 50 |
| cow milk delivery | 0 |
| cow milk subscription | 0 |

These are Keyword Planner estimates, not exact counts. Low or zero values do not prove no demand. Hindi and Marathi tests were reported lower than English, but exact figures are not documented here.

The export supports the seed phrases above. It does not establish exact search volumes for the location-modified phrases in the mapping table. Those are relevance and intent hypotheses, not volume claims.

## Page-level specifications

### Home /
- Primary target: cow milk in Aurangabad
- Supporting themes: farm fresh cow milk; Bhadra Agro Milk; daily milk home delivery
- Purpose: Explain product, city-wide delivery, price and enquiry route immediately.
- CTA: Enquire for daily milk delivery.
- Avoid competing with the dedicated delivery page for every delivery phrase.

### Cow Milk /cow-milk/
- Primary target: fresh cow milk
- Supporting themes: cow milk; farm fresh cow milk; cow milk price; cow milk in Chhatrapati Sambhajinagar
- Purpose: Explain product, source, handling, price and availability.
- CTA: Enquire about cow milk.
- Only make claims about breed, feed, testing, fat/SNF, pasteurization, additives, certifications or health benefits when substantiated.

### Home Delivery /milk-home-delivery/
- Primary target: milk home delivery in Aurangabad
- Supporting themes: daily milk delivery; cow milk home delivery; daily cow milk delivery
- Purpose: Explain city-wide coverage, schedule, enquiry/order process, daily quantity options, price and paid three-day trial.
- CTA: Check delivery and enquire.
- Confirm timings, payment, packaging and trial terms before publishing specifics.

### Our Farm /our-farm/
- Primary target: farm fresh cow milk from our farm
- Supporting themes: our dairy farm; farm to home milk; how our milk is handled
- Purpose: Build trust with genuine farm information, people, animal care and actual milk-handling process.
- CTA: Learn about the milk / enquire.
- Use original farm photos and verified details. Do not use generic stock imagery as evidence of the actual farm.

### Contact /contact/
- Primary target: Bhadra Agro Milk contact
- Supporting themes: cow milk enquiry; milk delivery enquiry; WhatsApp Bhadra Agro Milk
- Purpose: Make phone, WhatsApp, enquiry form and coverage easy to find.
- CTA: Submit enquiry / WhatsApp.
- Preserve the existing form's Apps Script integration. It currently collects name, mobile number, delivery address and daily quantity; test it after migration.

## Language URL structure

| English | Marathi | Hindi |
|---|---|---|
| / | /mr/ | /hi/ |
| /cow-milk/ | /mr/cow-milk/ | /hi/cow-milk/ |
| /milk-home-delivery/ | /mr/milk-home-delivery/ | /hi/milk-home-delivery/ |
| /our-farm/ | /mr/our-farm/ | /hi/our-farm/ |
| /contact/ | /mr/contact/ | /hi/contact/ |

These are proposed slugs. Localized Marathi/Hindi slugs can be considered if the static deployment supports them cleanly. Every language version needs genuinely translated content, correct self-canonical, reciprocal hreflang, language navigation and sitemap inclusion.

## Internal linking
- Home links to Cow Milk, Home Delivery, Our Farm and Contact.
- Cow Milk links to Home Delivery, Our Farm and Contact.
- Home Delivery links to Cow Milk and Contact.
- Our Farm links to Cow Milk and Home Delivery.
- Contact links back to relevant product and delivery information.
- Use natural descriptive anchors; avoid repetitive exact-match anchors.

## Before writing final copy, confirm
- Actual daily delivery timings and whether delivery is every day.
- Whether ₹65/litre remains the launch price.
- Exact paid three-day trial terms and eligibility.
- Whether milk is raw or pasteurized and what storage instructions should be stated.
- Packaging type, bottle deposit/return policy and payment options.
- Verifiable farm details and original photographs.
- Whether every city address/PIN code is serviceable from day one or operational exclusions apply.

## Approval status
This five-page architecture and keyword assignment is a recommended draft, not yet approved final copy. Exact search volumes for local long-tail phrases remain unverified. Do not publish unsupported product claims.
