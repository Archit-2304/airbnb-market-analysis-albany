# Airbnb Market Analysis — Albany, New York

A MongoDB-led analysis of Airbnb listing supply, pricing, host concentration, availability policies and guest-review activity in Albany, New York.

## Project overview

This group project uses MongoDB Atlas aggregation pipelines and MongoDB Atlas Charts to examine the Albany short-term rental market. The analysis looks at how listings are distributed across neighbourhoods (wards), how listed prices vary, how concentrated listings are among hosts, and how availability, minimum-night rules and review activity differ across wards.

## Project team

| Team member | Roll number | Area of responsibility |
|---|---:|---|
| Archit Sarkar | 075066 | Neighbourhood supply |
| Satyadeepa Patra | 075102 | Pricing analytics |
| Karthik Mathur | 075082 | Host concentration |
| Rohini Raji | 075100 | Listing operations and engagement |

**Faculty:** Prof. Aditya Dua  
**Programme:** PGDM – Big Data Analytics, FORE School of Management

## Dataset at a glance

The final project report records the following working dataset:

- 500 Airbnb listings
- 200 hosts
- 15 wards
- 182,500 calendar records
- 30,251 guest reviews

The report states that the listing data was scraped on 16 September 2026. The original dataset source URL and licence were not recorded in the supplied project materials; these should be added if confirmed from the original dataset/provider.

## Analytical questions

1. **Neighbourhood supply:** Which wards contain the most listings, and how concentrated is listing supply?
2. **Pricing:** How do average listing prices vary by ward and room type?
3. **Host concentration:** What share of listings is managed by the top 10 hosts?
4. **Listing operations and engagement:** How do availability, minimum-night rules and monthly-review activity vary across wards?
5. **Shared group analysis:** How do ward-level supply, pricing, availability, minimum stays and review activity compare?

## Key findings

- The Sixth Ward contains 116 listings, representing 23.2% of the 500-listing dataset.
- The five largest wards account for 61.2% of listings.
- The overall average listed price is **US$164.87** and the median is **US$142.25**.
- The top 10 hosts manage 153 listings, or 30.6% of total supply.
- Average yearly calendar availability is approximately **251.6 days**.
- The median minimum stay is **2 nights**; the mean is **6.79 nights**.
- Average monthly reviews are approximately **1.75 per listing**.

These are descriptive results from the project dataset, not estimates of the entire Albany market.

## Tools and technologies

- MongoDB Atlas
- MongoDB aggregation pipelines
- MongoDB Atlas Charts
- JSON data exports
- PDF reporting and presentation materials

## Repository contents

The repository is intended to contain the final project deliverables:

- `docs/` — final project report and presentation PDFs
- `dashboard/` — MongoDB Atlas dashboard export and chart images
- `data-exports/` — exported MongoDB collections, where sharing is permitted

The exported JSON archive supplied with the project contains collection exports (including listing, calendar and review records). It is a data-export package, **not the original aggregation-pipeline source code**. Add the actual `.js`/`.mongodb` pipeline scripts or notebook files if the team has them.

## Important data and reproducibility notes

- The report describes the analysis collections and validation checks, but the supplied export archive does not include the aggregation-pipeline source scripts.
- The source URL and data licence should be documented before redistributing the underlying dataset.
- Raw listing and review exports may contain host/reviewer names, profile links, IDs, review text and location information. Do not publish raw exports in a public repository unless the team has confirmed the dataset's redistribution terms and reviewed the files for personal or sensitive information. If that clearance is not available, keep raw exports out of the public repository or use a private repository with access granted to the faculty.
- Calendar availability is not the same as occupancy; listed price is not revenue; review activity is not a booking count or a direct measure of satisfaction.
- Some room-type categories have very small sample sizes, so interpret their averages cautiously.

## How to view the project

1. Read the final project report in `docs/` for the methodology, validation, findings and limitations.
2. Open the presentation PDF in `docs/` for the executive-level summary.
3. Refer to the dashboard export and chart images in `dashboard/` for the MongoDB Atlas Charts outputs.
4. Review the data exports only if you have permission to access and redistribute the underlying records.

## Academic context

Prepared as a group project for the Database Management System / MongoDB coursework at FORE School of Management.

---

*This repository documents the team's submitted project deliverables. Please refer to the final report for detailed definitions, denominators, validation checks and interpretation of the reported metrics.*
