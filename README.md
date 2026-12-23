# Global Airbnb Performance Dashboard

![Power BI Dashboard](Airban%20project.pdf)

An interactive **Power BI** dashboard for exploring Airbnb listing performance, market share, customer reviews, host trust, and review activity across major global cities.

## Dashboard Preview

The complete dashboard is available as:

- [Airban project.pdf](Airban%20project.pdf) - exported dashboard preview
- [Airban project.pbix](Airban%20project.pbix) - editable Power BI report

## Project Overview

This project analyzes Airbnb listing and review data to understand how the global marketplace has evolved across cities and property types. The report combines listing information with review activity and provides a high-level view of supply growth, market concentration, pricing, ratings, and customer behavior.

### Key Metrics

| Metric | Dashboard value |
|---|---:|
| Listings | 279,712 |
| Hosts | 182,024 |
| Property types | 144 |
| Reviews | 5.373M |
| Cities | 10 |

## Dashboard Pages

### 1. Global Performance

- New listings trend by year
- Airbnb's growth, maturity, decline, and reinvention phases
- Pre-COVID and post-COVID listing context
- Distribution of listings by room and property type

### 2. Market Share and Ratings

- Listings and reviews by city
- Market share for Paris, New York, Sydney, Rome, Rio de Janeiro, Istanbul, Mexico City, Bangkok, Cape Town, and Hong Kong
- Superhost listings versus non-Superhost listings
- Average listing price by room type
- Overall and detailed city ratings
- City comparison for cleanliness, communication, location, check-in, value, and accuracy

### 3. Review Frequency and Trust

- Distribution of reviewers by review frequency
- Cumulative review share
- Identification of highly active reviewers
- Comparison of reviewers with and without profile pictures
- Verified versus non-verified host identity

## Key Insights

- Paris, New York, and Sydney account for almost half of total listings and 48% of total reviews.
- Paris has the highest listing and review volume in the analyzed dataset.
- Mexico City and Rio de Janeiro have the strongest overall ratings, while Hong Kong and Istanbul have the lowest.
- Cleanliness and value-for-money ratings generally score lower than the other rating dimensions.
- Most customers write only one review: 98.8% of reviewers provide three or fewer reviews.
- Hotel rooms and entire-place listings have higher average prices than private and shared rooms.

## Data Sources

The project uses two CSV files:

| File | Description |
|---|---|
| [Listings.csv](Listings.csv) | Listing-level data for locations, hosts, property details, prices, capacity, amenities, and ratings |
| [Reviews.csv](Reviews.csv) | Reviewer activity with listing, review, reviewer, and review-date fields |

Field descriptions are available in:

- [Listings_data_dictionary.csv](Listings_data_dictionary.csv)
- [Reviews_data_dictionary.csv](Reviews_data_dictionary.csv)

## Data Model

The listings and reviews tables are related through `listing_id`.

### Listings Fields

The listings dataset includes:

- Host information: `host_id`, `host_since`, `host_location`, `host_response_time`, `host_response_rate`, `host_acceptance_rate`, `host_is_superhost`, and `host_total_listings_count`
- Listing location: `neighbourhood`, `district`, `city`, `latitude`, and `longitude`
- Property details: `property_type`, `room_type`, `accommodates`, `bedrooms`, `amenities`, and `instant_bookable`
- Booking information: `price`, `minimum_nights`, and `maximum_nights`
- Review scores: overall rating and scores for accuracy, cleanliness, check-in, communication, location, and value

### Reviews Fields

The reviews dataset contains:

- `listing_id`
- `review_id`
- `date`
- `reviewer_id`

## Tools and Technologies

- Microsoft Power BI Desktop
- Power BI data modeling and DAX
- CSV data sources
- Interactive filters, slicers, charts, maps, and KPI cards

## How to Use

1. Clone or download this repository.
2. Open [Airban project.pbix](Airban%20project.pbix) in **Microsoft Power BI Desktop**.
3. If prompted, update the CSV source paths to this repository folder.
4. Refresh the data to load [Listings.csv](Listings.csv) and [Reviews.csv](Reviews.csv).
5. Use the dashboard slicers and filters to compare cities, room types, ratings, and listing categories.

## Repository Structure

```text
Airbnb Data/
├── Airban project.pbix
├── Airban project.pdf
├── Listings.csv
├── Listings_data_dictionary.csv
├── Reviews.csv
├── Reviews_data_dictionary.csv
└── README.md
```
