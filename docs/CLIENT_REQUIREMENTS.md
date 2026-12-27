# Client requirements: Conactivy Business Center (PRD)

Source: the client's Product Requirements Document, received 23 December 2026. The text below is the client's own wording. Names and the personal sign-off were left out. Developer notes and our design decisions are in `DEVELOPER_NOTES.md`.

---

# CONACTIVY – BUSINESS CENTER
## Product Requirements Document (PRD)

**Purpose:** Developer-ready specification for the Conactivy Business Center.

## 1. Product Overview

The Conactivy Business Center is the central management platform for businesses registered on Conactivy.

It allows businesses to manage their profiles, monitor visitor activity, publish events and stories, create rewards, interact with their community, and track their performance in regional and national rankings.

The goal is to help local businesses increase visibility, attract visitors, build customer loyalty, and become part of the Conactivy social-discovery ecosystem.

## 2. Main Navigation

The Business Center should include the following sections:

1. Dashboard
2. Statistics
3. Events
4. Stories
5. Rewards
6. Business Ranking
7. Community
8. Business Profile
9. Settings

## 3. Dashboard

The dashboard provides an overview of the business's current performance.

**Key metrics:**
- Total monthly visits
- Unique visitors
- New vs. returning visitors
- Business profile views
- Event views
- Active events
- Story views
- Reward activations and redemptions
- Business Score
- Current regional and national ranking

The dashboard should display the most important metrics in a clear and visually appealing format.

## 4. Statistics

Businesses should be able to analyze their performance over different periods.

**Available statistics:**
- Daily, weekly, monthly and yearly activity
- Visitor trends
- New and returning visitors
- Profile views
- Event interactions
- Story reach and engagement
- Reward activations and redemptions
- Peak activity times
- Weekday comparisons
- Monthly performance comparisons

**Important distinction:**

Profile views and actual physical visits must be measured separately.

Physical visits should initially be based on verifiable methods such as voluntary QR check-ins. Profile views, map activity or other digital interactions must not be presented as confirmed physical visits.

Occupancy figures should only be displayed if reliable measurement and capacity data are available. Otherwise, the platform should use terms such as "check-in activity" or "visitor activity indicators".

## 5. Events

Businesses can create, manage and promote events directly through the Business Center.

**Event creation fields:**
- Event name
- Description
- Category
- Cover image
- Location
- Date and time
- Recurring event option
- Optional participant capacity
- Optional reward integration
- Optional Heatwave integration

**User interactions:**
- View event details
- Mark as interested
- Save events
- Share events
- Receive reminders
- Check in at events

**Business analytics:**
- Event views
- Interested users
- Check-ins
- Interactions
- Engagement rate

## 6. Stories

Businesses can publish content to increase visibility and communicate with their community.

**Story features:**
- Upload photos and videos
- Add text and stickers
- Link events
- Link rewards and promotions
- Add location information
- Publish stories with a default duration of 24 hours

Businesses should also be able to create permanent Story Highlights, for example:
- Events
- Offers
- Menu
- Team
- Guest Feedback
- Promotions

**Guest Stories:**

All users should be able to link their stories to businesses.

Businesses may reshare guest stories only after receiving explicit permission from the original creator.

The original creator must remain identifiable, and permission should be revocable.

The platform should distinguish between:
- Verified visits, for example through QR check-ins
- Unverified location tags

**Story analytics:**
- Views
- Reach
- Interactions
- Replies
- Profile clicks
- Event clicks
- Reward clicks

## 7. Rewards

Businesses can create their own reward and loyalty systems.

**Important distinction:**

Conactivy should use two separate point systems:

- **XP:** Used for user progression, levels and gamification. XP cannot be redeemed.
- **Reward Points:** Used for redeemable offers and business-specific loyalty systems.

**Reward types:**
- Percentage discounts
- Fixed discounts
- Free products
- Buy one, get one free
- Exclusive event access
- Challenge-based rewards
- Special promotions

**Reward configuration:**
- Required points
- Start and end date
- Redemption limit
- Limit per user
- Minimum purchase amount
- Validity period after activation
- Terms and conditions

**Redemption process:**

Rewards should be redeemed using unique, single-use QR codes.

The backend must validate each redemption to prevent:
- Reuse of QR codes
- Screenshot-based fraud
- Expired redemptions
- Duplicate transactions

**Reward analytics:**
- Reward views
- Activations
- Redemptions
- Redemption rate

## 8. Business Ranking

Conactivy should feature both **regional and national public rankings**.

Businesses should be able to compete with other businesses in their industry.

**Regional ranking filters:**
- 1 km
- 5 km
- 10 km
- 25 km
- 50 km
- City-wide ranking

**National ranking:**
- Germany-wide ranking

**Business categories:**
- Restaurants
- Cafés
- Bars
- Clubs
- Hairdressers
- Beauty salons
- Gyms
- Retail
- Leisure and entertainment
- Other local business categories

Industry assignment should be suggested automatically, but businesses must be able to correct their categories manually.

Businesses may belong to multiple categories, but one primary category should be selected for fair ranking comparisons.

### Business Score

Each business receives a score between 0 and 100.

Suggested initial weighting:

| Category | Weight |
|---|---:|
| Visitor activity | 25% |
| User interactions | 25% |
| Ratings | 20% |
| Events and promotions | 15% |
| Customer retention | 15% |
| **Total** | **100%** |

The scoring system should:
- Normalize results to account for different business sizes.
- Use genuine and verifiable user activity.
- Prevent duplicate interactions from artificially increasing scores.
- Exclude self-generated ratings and purchased reviews.
- Ensure paid promotions do not influence organic rankings.
- Display "Insufficient Data" when there is not enough reliable information.
- Apply recency weighting so current activity matters more than outdated activity.

Popularity and customer quality ratings should be displayed separately.

**Potential ranking awards:**
- Top 10 Frankfurt
- Top 50 Hesse
- Top 100 Germany
- Riser of the Month

## 9. Community

Businesses should be able to understand and engage with their community.

**Community features:**
- Story mentions
- Event interactions
- Reward activity
- User feedback
- Community engagement overview

Businesses must not have access to individual users' private location histories or personal movement profiles.

All analytics should respect user privacy and applicable data protection requirements.

## 10. Business Profile

Businesses should be able to manage their public Conactivy profile.

**Editable information:**
- Business name
- Description
- Business categories
- Address and coordinates
- Opening hours
- Phone number
- Website
- Social media links
- Images
- Logo
- Offers and promotions

**Map integration:**
- Partner businesses receive a gold map pin.
- Non-partner businesses can still appear on the map where supported.
- Active Heatwaves should visually highlight participating businesses, for example with a purple ring or additional animation around the gold pin.

## 11. User Roles and Permissions

The Business Center should support different access levels.

**Owner / Admin**
- Full access to all features
- Manage business settings
- Manage employees
- View all statistics

**Manager**
- Manage statistics
- Create and manage events
- Publish stories
- Manage rewards

**Employee**
- Scan QR codes
- Validate and redeem rewards
- Limited access to business functions

Support for multiple business locations under one parent account can be added in a later development phase.

## 12. Privacy and Security Requirements

Conactivy must be developed in compliance with GDPR and applicable data protection regulations.

Key requirements:
- Transparent, opt-in location permissions
- Data minimization
- No individual movement profiles for businesses
- Role-based access control
- Secure QR-code validation
- Protection against fraudulent check-ins
- Story moderation and reporting
- Explicit permission for resharing user-generated content
- Clear data retention and deletion policies
- Aggregated business statistics wherever possible

## 13. Development Roadmap

### Phase 1 – Essential Launch Features

The following features should be prioritized for the initial launch:

- Business dashboard
- Business profile management
- Basic statistics
- Event creation and management
- Business stories
- Guest stories with explicit sharing permission
- Basic regional rankings
- Initial Business Score
- Rewards system
- QR-code redemption

### Phase 2 – Advanced Features

- Extended visitor statistics
- Occupancy and activity heatmaps where reliable data is available
- Permanent Story Highlights
- Advanced story analytics
- National rankings
- Detailed Business Score breakdown
- Challenges and customer retention features
- Employee management

### Phase 3 – Monetization and Expansion

- Paid Heatwaves
- Sponsored promotions and advertisements
- Advanced business recommendations
- Predictive analytics and forecasts
- Multiple business locations
- Expanded business subscription packages

## 14. Key Development Principles

The Business Center should be designed with the following priorities:

1. **User-friendly:** Businesses must be able to use the platform without technical knowledge.
2. **Data-driven:** All relevant business activity should be measurable and understandable.
3. **Transparent:** Businesses must understand how statistics and rankings are calculated.
4. **Scalable:** The system must support expansion from Frankfurt to nationwide operations.
5. **Secure:** User data, rewards and business accounts must be protected.
6. **Monetizable:** The platform should provide a clear foundation for future paid business packages.

## 15. Open Questions for Development

Before implementation, the development team should clarify:

- Which existing features and backend components can be reused?
- Which features require new database structures or backend logic?
- Which features can realistically be completed before the initial launch?
- Which features should be moved to Phase 2?
- How will physical visits and check-ins be verified?
- How will the Business Score be calculated and protected against manipulation?
- What are the estimated development times and costs for each phase?

**Final Objective:**

The Conactivy Business Center should become a central tool for local businesses to increase visibility, understand their customers, promote events, reward loyal visitors and compete with other businesses — while connecting the physical world with Conactivy's interactive social-discovery platform.
