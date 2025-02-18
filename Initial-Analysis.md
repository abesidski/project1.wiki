# Problem Statement

We are looking to build out a suite of portfolio management tools to support our real estate desk. The portfolio consists entirely of single-family rental homes within the United States. Because homes are highly illiquid, valuation is a difficult problem and often relies on a mix of public and non-public or hard-to-access data. Often, the value of a home is calculated based on the recent sale price of other homes in the same geographic region coupled with some scoring factor of the geographic region that the home is in.

The first portion of this project is to develop a proposal for calculating a “Neighborhood Score” that can be used for the valuation of homes within the portfolio. There is a myriad of factors that could go into this score: public local government data, federal census data and proprietary sources. It will be important to clearly define what a “Neighborhood” is and what factors might reasonably go into the score. In addition, it would be useful to prioritize the perceived value of the factor to the model against the cost to acquire and/or effort to integrate them.

The second portion of this project is to develop a set of tools to reason about the portfolio and evaluate its performance.  The tools should be able to aggregate and filter by different dimensions, show relative values across different geographic regions, and provide drill down details about each of the homes in the portfolio.  There are existing vendor products that perform these functions, so an analysis of these tools should be part of the determination if the product will be built from scratch versus integrations with any third-party tools or software.

As a starting point create a portfolio of homes by scraping data from the [Tricon Residential](https://triconresidential.com/) website and layer in additional data and analysis that you may want to prove out from there.

The deliverables for this project include:

* Any code, slides or other supporting material you may have written in working on this project.
* A presentation (approximately one hour, including about 15 minutes of Q&A) describing the product that you propose to build including:
   * An analysis of existing vendor products and services that may be licensed instead of building this product.
   * An inventory of vendor products or datasets that you may license to build this product.
   * A technical roadmap for the delivery of this product.
   * Mockups for the UI/UX of the product.
   * An inventory of risk factors to the successful delivery of the product.
   * A discussion of any interesting things that you learned, things you would be interested to learn more about, and things you wish you could unlearn.

# Context

Since our problem statement seeks a detailed answer to what neighborhoods are and how we should score them, I will not focus on searching for out-of-the-box solutions but will instead define a neighborhood from first principles, score it using data relevant to single-family rentals (SFRs), and keep my approach practical to make sure that it can result in a viable product.

Additionally, because we are prioritizing quick progress, this system will be developed as a minimum viable product (MVP) that can be iterated upon over time. While the final system may become sophisticated, the goal of this version is to deliver actionable insights quickly for the real estate team.

Finally, beyond this exercise, I would collaborate with the real estate desk to receive guidance and refine the approach.

# Big picture

## Neighborhood vs Geographic Region

The problem statement calls for an approach that relies on recent sales within a geographic region, coupled with a neighborhood score. On one hand, a neighborhood should be relatively compact so that its score accurately represents the homes within it. On the other hand, we may need to look beyond the neighborhood for recent sales, given that real estate is illiquid and there may not be enough relevant transactions within the neighborhood itself. By designing the system to accommodate different neighborhood and region definitions, we can optimize neighborhood boundaries while allowing flexibility in how comparable sales are sourced (e.g., using ZIP Codes or distance-based searches).

## What is not covered
1. **Transaction capture** - In order to analyze our portfolio's performance, a substantial amount of in-house data will need to be made available.  Rental income and past valuations will drive gross yield, while operating expenses will contribute to CAP rates.  We will assume that another system, capturing all relevant real estate transactions already exists and can be used to feed our analysis platform on-demand.
2. **Home valuation** - while it is the long-term objective, home valuation is not covered by the initial project requirements.  As such we will only make sure that our solution enables valuation down the line.  

# Neighborhood Score
## Boundaries

A well-defined neighborhood should reflect consistency among homes, meaning that properties within it share similar demographic, economic, and real estate characteristics. The U.S. Census Bureau designs Census Tracts with this principle in mind, aiming to create areas that are socio-economically homogeneous while maintaining a manageable population size. Given these properties, Census Tracts provide an effective, data-driven way to define neighborhoods for real estate analysis.

While more sophisticated, dynamically generated neighborhood definitions could be explored in the future, this initial approach prioritizes a structured and well-established framework that ensures practicality, data availability, and interpretability. 

### Why Census Tracts?
* **Stable & Consistent** – Defined by the Census Bureau and updated only every 10 years, ensuring reliable historical comparisons.
* **Designed for Homogeneity** – Tracts aim to group similar populations and housing types, making them well-suited for real estate analysis.
* **Rich Data Availability** – Directly linked to Census ACS, FBI crime data, and economic indicators, enabling robust neighborhood scoring.
* **Granular but Meaningful** – Typically covering 4,000 residents, they provide detailed insights while maintaining statistical reliability.

### Limitations of Census Tracts
* **Boundaries May Not Align with Real Estate Markets** – Tracts are drawn for demographic and policy purposes, which do not always match how housing markets function.
* **Not Updated Frequently** – While stable, tract boundaries change only once per decade, potentially lagging behind real estate trends.
* **Size Variability** – While generally small, some tracts in less populated areas can be quite large, reducing precision.

Despite these limitations, Census Tracts remain a widely used and interpretable geographic unit that allows us to leverage existing data sources efficiently.

### Why Not ZIP Codes (ZCTAs)?
* **Too Large & Diverse** – Many ZIPs contain mixed housing stock, reducing their usefulness for defining distinct investment areas.
* **Lack of Demographic Data** – While real estate platforms use ZIPs for home prices and rental yield, socio-economic data (e.g., income, employment) is not well-aligned with ZIP boundaries.

### Why Not Dynamically Generated Neighborhoods?
* **Too Complex for an MVP** – While clustering methods (e.g., K-Means) could define data-driven neighborhoods, they introduce unnecessary complexity.
* **Harder to Interpret** – Unlike Census Tracts, dynamically generated areas do not align with public datasets, making analysis less comparable.

## Factors

The Neighborhood Score is intended to measure the economic conditions, real estate market strength, and livability of a Census Tract. Given that this is only the initial analysis, these are the factors I plan to explore further, based on their expected relevance to single-family rental (SFR) investments and availability from public or paid APIs.  Factors may be adjusted or replaced if data availability or effectiveness proves insufficient.  Data sources would have to be researched and tested to confirm their functional and technical viability.  Consistency and accuracy will be key to getting meaningful scores, and I would be inclined to use paid data in situations where free data is either incomplete, requires extensive transformation, or does not instill confidence.  Prices would have to be evaluated in the context of the the overall Stone Ridge SFR business.

### Economic Strength
* Median Household Income (Census ACS, Tract-Level, Annual Update) – Higher income suggests greater affordability and rental stability.
* Unemployment Rate (Census ACS, Tract-Level, Annual Update) – High unemployment can indicate economic instability and rental risk.
### Real Estate Market
* Home Price Appreciation (Redfin API, Zip-Level, Monthly Update) – Tracks housing market growth, signaling desirability and investment potential.
* Rental Yield (Zillow API, Zip-Level, Monthly Update; ATTOM/CoreLogic (Paid), County-Level, Monthly Update; HUD FMR API, ZIP-Level, Annual Update) – Measures potential rental income relative to home prices. ATTOM and CoreLogic provide pre-calculated rental yield metrics that may be used as an alternative to using FMR and home price data from another source. 

### Market Liquidity
* Days on Market (Redfin API, Zip-Level, Monthly Update) – Indicates how quickly homes sell, reflecting demand. Will be interpolated to Census Tract level.
### Livability
* Crime Rate (FBI UCR API, Metro/County-Level, Annual Update) – High crime can reduce property values and rental demand. Requires interpolation or alternative sources for finer granularity.
* School Quality (NCES API, School District-Level, Annual Update; GreatSchools API, More Frequent but Paid) – Good schools drive demand for family rentals. Will be assigned to Census Tracts based on school district boundaries.

### Why These Factors?
These factors were chosen based on their importance in real estate investment decisions and availability from structured datasets. Economic indicators help assess tenant stability and affordability, real estate market factors capture property appreciation and rental income potential, and livability metrics influence long-term demand and property performance.

### Potential Data Gaps and Adjustments
Since this is an initial approach, I acknowledge that some data sources may:

* **Lack Census Tract granularity** – ZIP-level data will be allocated to Census Tracts when necessary.
* **Have infrequent updates** – Alternative sources may need to be explored for more real-time insights.
* **Be less relevant than expected** – Factors will be revised based on practical effectiveness in valuation models.

## Score
The score is computed as a weighted sum of selected factors. Since factors use different scales, a normalization process needs to be researched and then applied to ensure comparability of factors within a score, as well as score comparability across regions.

Factor weights can be assigned using an initial expert-driven approach, with the potential for regression-based optimization in the future:

* **Expert-Driven Weighting** – The first iteration will use weights based on real estate analyst insights and industry knowledge. These will be fine-tuned through iterative testing and validation.
* **Regression-Based Weighting** – If sufficient historical data on home valuations and rental performance becomes available, a regression analysis will be performed to determine the statistical impact of each factor on investment returns. This would allow for data-driven weight adjustments, improving accuracy.

# Portfolio Performance

## In-house data requirements

The problem statement calls for analysis of portfolio properties, which requires in-house information on holdings and their performance.  Since gathering this data is outside the scope of our project I will only describe roughly what is needed, and how to store it for analysis.  First, we need to collect property characteristics (year_built, location, bedrooms, bathrooms, etc...).  Second, we will need the financial metrics relevant to the real estate desk (rental income, operating expenses, market value, etc...).    The data will be stored across two tables:
* property - { PK property_id, lat, long, address, bedrooms, bathrooms, year_built, etc... }
* position - { PK date, PK property_id, rental_income, property_value, operating_expenses, etc... }.  
The idea is to snapshot the relevant metrics on dates of interest.  It could be that we only run real estate analysis monthly due to illiquidity of the market, but the model is flexible.  The exact time frames over which these performance metrics are calculated needs to be researched as well (e.g. rental income over last month, last year, or other)

## Analysis tools
The requirements state that "the tools should be able to aggregate and filter by different dimensions, show relative values across different geographic regions, and provide drill down details about each of the homes in the portfolio."  They are a good match for business intelligence (BI) solutions such as Tableau, and others.  Mapping capabilities are also available in some BI tools, making an even stronger case for using them.  Using such tools would also enable quicker delivery with potentially richer functionality than what we could build from scratch.  A custom build would be deferred unless we encounter specific scenarios where BI tools do not suffice.
 
The BI tools will need to be evaluated to make sure that they can
* Aggregate on the various geographic dimensions, or by stratified neighborhood scores.  
* Perform drill downs into individual properties
* Ideally support maps such that we could break down portfolio performance intuitively

# Technical Details

## Database selection
We need a GIS-enabled database to handle spatial queries and integrate with external data sources.  Several databases provide GIS support, including PostGIS (PostgreSQL), Snowflake, and Microsoft SQL Server.  We are choosing PostGIS because it:
* has full GIS capabilities for spatial joins, mapping Census Tracts, ZIPs, and properties.
* is Cost-effective and open-source compared to proprietary solutions.
* natively integrates with Tableau and Power BI for analysis.
* has AWS-managed options simplify scaling and maintenance.
Other options can be considered in the future, but will not be a focus of this project due to time constraints.

## External Data
We will need to ensure that all required data sets are programmatically accessible, meaning they can be reliably retrieved and updated without manual intervention. This includes integration via APIs, FTP, or other automated data pipelines.

Key considerations include:
* **Geographic Mapping** – Some sources, such as real estate and rental data, are provided at the ZIP or county level and must be mapped to Census Tracts for consistency.
* **Data Completeness & Consistency** – Certain sources, like HUD’s FMR, provide only partial insights (e.g., rental prices without home values), requiring merging with other data sets. This increases complexity and introduces the risk of mismatched or inconsistent data.
* **Vendor-Provided Data** – Commercial providers like ATTOM and CoreLogic offer pre-calculated rental yields and cap rates, which could simplify analysis and reduce data integration risks, but their cost must be evaluated.
* **Reference Data** – We will track Census Tracts with their boundaries and counties, as well as ZIP Codes (ZCTAs), and potentially other data as needed.  This type of information should be available free of charge from the US government. 

## Data Ingestion & Processing

We will implement an automated pipeline to retrieve, clean, and integrate external data efficiently. Data will be pulled via APIs, FTP, or batch downloads on a scheduled basis, stored in staging tables, processed for consistency, and then mapped to the correct geographic level.

Key processing steps:

* **Automated Retrieval** – APIs like Census, Redfin, and HUD will be queried at regular intervals (e.g., monthly for real estate, annually for Census). Batch downloads will be used where APIs are unavailable.
* **Staging & Cleaning** – Incoming data will be stored in raw form, and checked for missing values or bad data prior to loading into final tables.  An interesting question will be how to normalize factor data, because we would like to compare neighborhood scores across regions, and therefore individual factors would have to be comparable across regions as well.
* **Geographic Mapping** – ZIP or county-level data (e.g., home prices, rental yields) will be allocated to Census Tracts.

## BI Tool
Project requirements call for "Mockups for the UI/UX of the product".  So my focus will be on evaluating BI tools and demonstrating how the data will be visualized, rather than building a working system.

### BI Tool Requirements
We need a BI solution that:
* Handles required data relationships efficiently – Linking properties to their financials and neighborhood context.
* Supports interactive filtering and grouping – Allowing investors to explore their holdings by various dimension attributes and metrics.
* Enables property-level drill-downs – Viewing individual asset details, including purchase price, rental income, cap rate, etc...
* Provides geospatial visualization – To display held properties on a map, perhaps color-coded by performance metrics.

### BI Mockups
BI mockups are needed to demonstrate that this technology is the right fit for the problem.  However integrating real data is beyond project scope.  So I will create static UI mockups using a wireframing tool, and only look into rendering with Tableau or alternatives if there is some time left in the end.

# Next Steps
Beyond this initial analysis there are areas that need further development to ensure my proposal aligns with the requirements. The following steps will help refine the approach and demonstrate feasibility:

## Improve the "Neighborhood Score" by Prioritizing Factors & Evaluating Vendor Data
Factor Prioritization – We need to further assess which factors are most impactful vs. most challenging to integrate in terms of availability, cost, and effort.
Vendor Data Evaluation – ATTOM and CoreLogic provide precomputed real estate metrics (e.g., rental yields, cap rates). We should explore how these compare to public datasets.

## Demonstrate Data Integration & Model Readiness for BI Tools
* Ingest sample property data (using Tricon as an example) and merge it with geographic and financial datasets to confirm feasibility.
* Ensure geographic alignment, correctly associating properties with Census Tracts and ZIP Codes.
* Structure the data for BI tools, showing that portfolio-wide and property-level insights can be effectively queried and visualized.

## Refine BI Tool Mockups to Emphasize Portfolio Insights
* Portfolio-Centric View – Create mockups to focus on held properties, with neighborhood data as supporting context.  Make sure that we can see relative values across geographic regions and that we could support displaying additional regional data to evaluate performance drivers.
* Drill-Down Analysis – Ensure our BI approach allows users to explore insights at different levels, from portfolio-wide summaries down to individual property details.

## Address Risk Factors & Open Questions
* Data Availability & Consistency – Acknowledge potential challenges with data completeness, geographic mapping, and merging multiple sources.
* Alternative Approaches & Future Enhancements – Discuss possible refinements, such as additional financial metrics, that could be explored in later iterations.
