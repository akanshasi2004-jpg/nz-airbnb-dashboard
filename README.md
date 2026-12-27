# nz-airbnb-dashboard
# nz-airbnb-dashboard

## Questions
- Where are listings concentrated, and what do they cost by area and room type?
- Do a few hosts run many listings?
- How does review activity change over time?
- Does price relate to review score?

## Method
- I used Inside Airbnb's New Zealand data (1 November 2026).
- I cleaned it in Power Query by removing columns I didn't need, fixing the headers and adding the review scores.
- I linked listings, reviews, and neighbourhoods.
- I built measures and charts in Power BI. I made price bands in accordance to: Low under 200, Mid 200 to under 400, High 400+. Listings with no price are left out of that chart.

## Insights
1. I see that around 53% of all listings (around 28K of the 53K) are held by hosts that host more than one listing. So the market isn't just people renting out a single place.
2. Almost 10K listings are situated in Auckland. However, the costliest district is Queenstown-Lakes, comes at a median price of around $550, with entire homes/apartments costing the most there. So the busiest area isn't the priciest one.
3. Review count started off at 23 in 2011 (part year), rising to approximately 210,000 in 2019 before hitting a plateau till 2021, and reaching a peak of approximately 650,000 in 2025.
4. As opposed to my hypothesis, I see that price hardly relates to review score, with High, Mid and Low averaging 4.86, 4.84 and 4.83 respectively.

## Limitations
- Reviews are not bookings.
- 2011 and 2026 are not full years.

## Data credit
Inside Airbnb. (2026). New Zealand Airbnb listings data, November 2026 [Data set]. Housing Justice Data Lab. https://insideairbnb.com/get-the-data/ (CC BY 4.0).
