# AbhiCares: From a Home Services Case Study to an Excel Dashboard

How can a home services platform keep skilled providers engaged and give customers a reason to book through the app again?

Our team, Wisdom Riders, explored this question for AbhiCares in Darbhanga, Bihar, during ENCASED 1.0. After the competition, I took the project further. I used a hypothetical dataset to study how provider training, booking outcomes and service categories relate to business performance, and then built an Excel dashboard to track these metrics across eight cities in Bihar.

**Quick links:** [Excel dashboard](#) | [Case presentation](#) | [Original brief](#)

> **Data note:** The Excel study uses synthetic data for 2025. All figures below describe the simulated marketplace. Actual AbhiCares performance and the impact of our proposals remain unmeasured.

## Table of Contents

1. [Team Case Study](#1-team-case-study)
2. [Independent Excel Analysis](#2-independent-excel-analysis)
3. [Explore the Workbook](#3-explore-the-workbook)
4. [What I Would Test Next](#4-what-i-would-test-next)

## 1. Team Case Study

A customer who trusts a local electrician may call them directly for the next job. The customer gets convenience, the provider keeps the relationship, and the platform loses the repeat booking and its commission.

We looked at why providers might struggle to join the platform and what would make it worth using over time.

| Challenge | Our proposal | How we would measure progress |
| --- | --- | --- |
| Skilled workers may need help getting started | Offer assisted onboarding and in person app training | Share of new providers completing their first job within 30 days |
| Service quality varies across providers | Combine practical training with customer feedback | Completion rate and customer ratings by training status |
| Customers and providers can arrange repeat jobs directly | Reward consistent provider performance and repeat bookings made through the app | Repeat booking rate in the app and active provider retention |

**Team Wisdom Riders:** Prasan Jaiswal, Prashant Kumar and Krishna Mahawar

## 2. Independent Excel Analysis

I turned our recommendations into questions that I could explore with sample data. Were bookings with trained providers less likely to be cancelled? Did the city with the most completed jobs also generate the highest booking value? Which services contributed the most commission?

The workbook covers 650 customers, 210 service providers, 1,500 bookings, 210 training records and 8 marketing campaigns. I used Excel PivotTables and charts to compare cities, service categories, monthly trends and campaign spending.

### Marketplace Snapshot

| Metric | Result |
| --- | ---: |
| Total bookings | 1,500 |
| Completed | 1,113 (74.20%) |
| Cancelled | 128 (8.53%) |
| No shows | 73 (4.87%) |
| Still scheduled | 186 (12.40%) |
| Gross value of completed bookings | ₹6,66,100 |
| Platform commission | ₹1,03,697.10 |
| Average completed booking value | ₹598.47 |

Status percentages use all 1,500 bookings, including scheduled jobs. The Revenue field in the workbook is the full value of completed services, and the Commission field is the platform's share.

### What I Found

**Provider training and cancellations.** Among bookings assigned to trained providers, 64 of 889 were cancelled (7.20%). For providers without completed training, 64 of 611 were cancelled (10.47%). The gap of 3.28 percentage points makes training worth investigating. A follow up study should check whether training came before each booking, and compare providers with similar experience and service categories.

**City performance.** Purnia led with 171 completed bookings worth ₹95,880. Gaya had the highest booking value at ₹1,05,560 from 156 completed jobs. I would compare the mix of services in both cities before deciding where to expand supply.

**Service economics.** Carpentry generated the highest booking value at ₹1,40,850. Appliance repair earned the most commission at ₹22,692.60, because its commission rate is 18% against 15% for carpentry. This difference matters when choosing which services to promote.

## 3. Explore the Workbook

Download `Abhi cares analytics study.xlsx` and open it in Microsoft Excel.

1. Start with the **Dashboard** sheet to review monthly bookings, booking value, service categories, commission and marketing campaigns.
2. Open **Pivot** to compare the underlying totals by city, month, category and campaign.
3. Use **Bookings** to reproduce the training comparison. Place Training Completed in rows, Booking Status in columns and the count of Booking ID in values. Then show values as a percentage of the row total.

## 4. What I Would Test Next

The original case raised a question that the workbook cannot answer directly. When a customer stops booking through the platform, did they hire the same provider privately, or did they simply have no further need for the service?

I would pilot a **Book Again** option that lets customers request their previous provider. I would then compare the share of eligible customers who complete another booking in the app within 90 days against a group using the existing booking flow. A short survey afterwards would help separate direct bookings from customers who had no further service needs.
