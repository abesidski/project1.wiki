# Progress Update

## Overview
- The development on Part 1 is complete
  - All code to be pushed to GitHub after additional testing
  - Detailed explanation below
- Part 2 work is next
  - Will attempt a Tableau POC with a few visualizations
  - Detailed explanation below
- Presentation structure outlined below

## Part 1 - Neighborhood Score

### Neighborhood Definition
- Neighborhoods are defined using Census Tracts.

### Spatial Data
- TIGER shapefiles were downloaded for counties, ZIP codes, and Census Tracts.
- Spatial joins used NAD83 CRS (EPSG:4269) to match the Census Bureau’s data storage format.

### Score Data Inputs
- **ACS (American Community Survey) Median Income:**
  - **Level:** Census Tract
  - **Purpose:** Measures tenant affordability and economic stability.
  - **Source:** Census REST API (api.census.gov)
  - **Update Frequency:** Annual
- **ACS Median Home Values:**
  - **Level:** Census Tract
  - **Purpose:** Tracks long-term property value trends and market strength for investment potential.
  - **Source:** Census REST API (api.census.gov)
  - **Update Frequency:** Annual
- **UCR Crime (Uniform Crime Reporting):**
  - **Level:** State-level
  - **Purpose:** Assesses safety and livability.
  - **Source:** FBI’s Uniform Crime Reporting program (https://cde.ucr.cjis.gov/LATEST/webapp/#/pages/downloads)
  - **Update Frequency:** Annual
  - **Note:** Currently state-level; county-level data has been requested.
- **ZORI (Zillow Observed Rent Index):**
  - **Level:** ZIP code
  - **Purpose:** Monitors rental market trends and pricing (e.g., rental demand, competitive pricing, income potential).
  - **Source:** CSV files from Zillow’s research page (https://www.zillow.com/research/data/), due to API delays (10+ days).
  - **Update Frequency:** Monthly; latest value used.
- **ZHVI (Zillow Home Value Index):**
  - **Level:** ZIP code
  - **Purpose:** Estimates typical single-family home values to assess property value trends, enhancing the Neighborhood Score’s insight into housing market dynamics.
  - **Source:** CSV files from Zillow’s research page (https://www.zillow.com/research/data/), due to API delays (10+ days).
  - **Update Frequency:** Monthly; latest value used.

### Factors
- **Four Factors Used:**
  - These aren’t exhaustive; they demonstrate the types of data relevant for a robust technical design.
  - **ACR Median Income:** Reflects economic stability and tenant affordability.
  - **ACR Median Home Value:** Indicates long-term market strength and investment potential.
  - **ZORI Rent:** Tracks rental market trends and pricing potential.
    - Because Zillow data is at ZIP level, we use ST_Intersection to find the dominant ZIP for a given neighborhood, and use its data.
  - **UCR Crime:** Measures safety and livability (lower is better).
    - Because UCR data is at state level, we join it to tracts using reference data.
- **Normalization Approach:**
  - **Z-Score Method:** Uses z-scores to normalize factors across all Census Tracts, scaled to 0-100 (50 is average, crime inverted).
  - **Details:** Captures 90% of values to limit outlier impact.
  - **Note:** Naive approach due to time constraints; sufficient for a proof-of-concept (POC).
- **Score:**
  - Linear combination of factors with arbitrarily chosen equal weights (25% each), producing a 0-100 score.  Naive approach assuming low factor correlation.
  - Production factor considerations will be discussed in the presentation but aren’t key for the technical implementation.  

### Tricon Data
- **Source:** Scraped rental property data from Tricon Residential’s website.
- **Scope:** Covers all Tricon homes across multiple regions, not limited to one neighborhood.
- **Details:** Each home includes coordinates (latitude, longitude) used to determine its parent Census Tract.
- **Purpose:** Provides actual rent values and property details for single-family homes in our portfolio.
- **Use:** Supplies comprehensive rent data to test and validate the Neighborhood Score and home valuation approach.

### Home Valuation
- **Approach:**
  - Basic implementation included, even though not strictly required, to fully evaluate our solution’s effectiveness.
  - **Formula:** Estimated Home Value = Tricon Rent × 12 × GRM × Neighborhood Multiplier
    - Tricon Rent is the monthly rent from Tricon homes across regions.
    - Multiplied by 12 for annual rent.
    - GRM is computed from monthly ZIP-level Zillow data (ZHVI for single-family home values, ZORI for rents).
    - Neighborhood Multiplier fine-tunes for local quality.
  - Extends the Neighborhood Score to estimate home values using Tricon’s broad dataset.
  - Uses a Gross Rent Multiplier (GRM) scaled by a neighborhood multiplier.
  - ZORI data is missing for roughly 5% of relevant neighborhoods, leading to missing valuations.
- **Gross Rent Multiplier (GRM):**
  - Standard industry metric combining home value with annual rent.
  - **Formula:** GRM = ZHVI / (ZORI × 12)
    - ZHVI: Zillow Home Value Index (monthly typical single-family home value at ZIP level).
    - ZORI: Zillow Observed Rent Index (monthly typical rent at ZIP level).
  - Shows years of rent needed to match home value, aiding investment decisions.
- **Neighborhood Multiplier:**
  - Aligns with industry practice of adjusting valuations for local quality, though simplified here.
  - Based on the distribution of neighborhood scores within a ZIP code.
  - Naively uses z-score for simplicity to scale the adjustment.
  - Boosts or reduces GRM to reflect a neighborhood’s relative appeal in its ZIP.

### Technical Details
- System runs on AWS using EC2 for compute and RDS for managed Postgres/PostGIS.
- Chose PostGIS for its rich GIS support and Stone Ridge’s existing use of Postgres.
- Wrote Bash and Python scripts to automate data extraction and staging to PostGIS.
- Automated data downloads wherever possible (TIGER shapefiles, ACS, UCR).
- All extracted data is staged as-is into staging tables in PostGIS and loaded into final tables via stored procedures.
- Automated all staging processes for consistency and efficiency.
- Four tables are ready for BI consumption:
  - **neighborhood:** Defines geographic boundaries, designed as a separate table to support future flexibility beyond Census Tracts.
  - **property:** Stores Tricon home details (e.g., address, rent, bedrooms, coordinates).
  - **neighborhood_snapshot:** Captures factor scores, Neighborhood Scores, gross rent multiplier, and neighborhood multiplier over time.
  - **position:** Tracks property financials (e.g., rent, estimated value) by date, linked to the other three tables in a STAR schema design.
- Verified spatial data consistency visually using Quantum Geographic Information System (QGIS) and spot-checked a few homes to ensure valid Tract matching.

## Part 2 - Analysis Tools

- **Goal**:  
  Deliver a set of tools to aggregate portfolio data, filter by key dimensions, compare regions, and enable drill-down analysis to individual properties within the Tricon real estate portfolio.

- **Approach**:  
  Leverage Tableau for its rapid deployment, robust geospatial capabilities, and seamless integration with PostGIS databases. We agreed to defer evaluation of alternatives such as Power BI due to time constraints, though they remain options for future consideration.

- **Data Source**:  
  Utilize four PostGIS tables—`neighborhood`, `property`, `neighborhood_snapshot`, and `position`—containing a single snapshot of Tricon portfolio homes. Key elements include:  
  - **Geographic Attributes**: State, county, and neighborhood, enabling filtering and analysis at multiple regional levels.  
  - **Key Data Points**: Rent, estimated property value, neighborhood score.  
  - **Additional Factors**: Median income, median home value, ZORI rent estimates, and UCR crime statistics.

- **Tableau POC**:  
  The proof of concept will validate Tableau’s connectivity with the PostGIS tables and explore the following visualizations within the project’s time constraints.  Note that I have no prior experience with Tableau and will do what time permits.
  - **Portfolio Overview Dashboard**:  
    Displays aggregated metrics such as total estimated value, total monthly rent, and average rental yield for a comprehensive portfolio snapshot.  
  - **Regional Comparison Pivot Table**:  
    A dynamic tool for comparing metrics (e.g., estimated value, rent, rental yield, GRM) across regions, with filters for dimensions like state, county, or ZIP code.  
  - **Property Details Table with Drill-Down**:  
    Provides a filterable list of portfolio homes (e.g., by state, county, neighborhood, or score ranges), with the ability to drill down into individual property details like rent, estimated value, and GRM.  
  - **Geospatial Map of Portfolio Properties**:  
    Plots properties on a map, color-coded by metrics such as rental yield, or estimated value, with interactive filters for geographic attributes (state, county, neighborhood).  

  For any visualizations not fully implemented within the POC due to time limitations, wireframes will be created to outline their design and functionality for future development.

## Presentation Outline (45 min + 15 min Q&A)

### Introduction
- **Recap project objectives**:
  - Develop a Neighborhood Score to drive single-family rental home valuation.
  - Create analysis tools to support portfolio valuation.
- **Address challenges**:
  - Define what constitutes a neighborhood for consistent analysis.
  - Source data at the neighborhood or compatible geographic level.
  - Demonstrate that the scoring approach supports home valuation.
  - Deliver a functional POC under tight time constraints.

### Context
- Home valuation is a new domain for me.
- Started with basic valuation concepts and built up from there.
- Researched using diverse sources: Google, ChatGPT, YouTube to understand SFR dynamics and industry practices.
- Validated reasoning by mapping out the full workflow—data inputs to Neighborhood Score to valuation—to ensure all components align logically.

### Neighborhood Definition
- Chose **Census Tracts** for consistent, homogeneous areas.
- Designed by Census Bureau to match socio-economic data.
- Stable, well-established for real estate analysis.
- Considered alternatives:
  - ZIPs (too diverse).
  - Dynamic boundaries (too complex).

### Neighborhood Factors
- Chose representative factors to demonstrate project viability.
- **Table of factors with applicability and effort**:

| Factor             | Applicability                     | Effort                     |
|--------------------|-----------------------------------|----------------------------|
| **Income (POC)**   | Reflects tenant affordability    | Low effort via ACS         |
| **Census Home Value (POC)** | Tract-level lagged market strength          | Low effort via ACS, moderate via ZHVI |
| **Recent Home Value (POC)** | ZIP-level current market strength          | Moderate effort via ZHVI |
| **Recent Rent (POC)**     | ZIP-level current rental demand          | Moderate effort via ZORI   |
| **Crime (POC)**    | Assesses safety                  | Low effort via UCR, state-level.  TBD at county level. |
| **School Quality** | Impacts renter appeal            | TBD |
| **Employment Rates** | Signals economic stability     | Moderate effort, Census-based |
| **Home Age/Ownership** | Reflects property quality    | TBD |
- **Data Sources in POC**: Utilized publicly available data from ACS (American Community Survey), UCR (Uniform Crime Reporting), ZORI (Zillow Observed Rent Index), and ZHVI (Zillow Home Value Index) for their accessibility and relevance to the POC.
- **Production Considerations**: In production, we will need to consider alternative data sources like ATTOM and CoreLogic to enhance accuracy and granularity beyond what the POC data sources provide.  
  - **CoreLogic**: Per their sales representative, provides granular crime data (e.g., street-level statistics) via API, enabling more precise safety assessments compared to the state-level UCR data used in the POC.

### Neighborhood Scoring
- **Normalization**: Each factor (e.g., income, home value, rent, crime) is normalized using z-scores to ensure consistent scaling across different metrics.
- **Weighting**: Factors are combined linearly with equal weights to keep the proof-of-concept (POC) simple and straightforward: `(1/4) * (z_income + z_home_value + z_rent + z_crime)`.
- **Production Considerations**: The production implementation will differ from this POC approach, incorporating refined weights and normalization techniques (e.g., regional adjustments or appreciation metrics) to better reflect real-world conditions.
- **Flexibility**: The scoring framework is designed to be adaptable, allowing customization based on input from the real estate team to meet specific valuation needs.

### Home Valuation
- Use ZIP as the broader region for POC valuation, aligning with recent sales data (ZHVI) and rent trends (ZORI) per requirements.
- Compute **GRM (Gross Rent Multiplier)** at ZIP level: `GRM = ZHVI / (ZORI × 12)`, a standard metric showing years of rent to match home value.
- Apply Neighborhood Score via a neighborhood multiplier, using a simplified z-score to adjust GRM for neighborhood quality.
- Calculate **Estimated Home Value**: `Estimated Home Value = Tricon Rent × 12 × GRM × Neighborhood Multiplier`, combining Tricon’s rent, regional GRM, and a local score adjustment.

### POC Architecture
- **System Diagram**: Include a diagram to show the POC’s structure.
- **Data Pipeline**: Bash and Python scripts fetch data and stage it into the database; stored procedures handle the business logic and fill final tables for BI use.
- **Spatial Integration**: PostGIS handles joins across Census Tracts and ZIP codes, using NAD83-aligned TIGER shapefiles for accurate geospatial analysis.
- **Cloud Infrastructure**: Hosted on AWS EC2 for compute power and RDS for the Postgres/PostGIS database, providing scalability and smooth integration with cloud resources.

### Database Selection
- **Postgres with PostGIS**: Chosen for its spatial data capabilities, ideal for handling Census Tracts and coordinate-based data.
- **Alternative Options**: Considered Amazon's Snowflake and SQL Server, which could also work for this use case; however, in the interest of time, further comparison is left out of this scope.
- **Compatibility**: Aligns seamlessly with Stone Ridge’s existing Postgres setup, leveraging familiarity and infrastructure.
- **Scalability**: PostGIS’s spatial indexing, such as R-tree indexes, ensures efficient and fast queries on large geospatial datasets.

### Final Table Structure

- **Star Schema Design**: The database employs a star schema centered around the **`position`** table, which serves as the fact table storing key metrics such as valuation and rent.  
- **Dimension Tables**: The **`position`** table is linked to the following dimension tables:  
  - **`property`**: Contains home details, such as address, size, and location.  
  - **`neighborhood`**: Holds static neighborhood information, including name and geographic boundaries.  
  - **`neighborhood_snapshot`**: Captures time-dependent data, such as neighborhood factors (e.g., income levels, crime rates) and score.  
- **Purpose**: This star schema design simplifies queries and enhances performance for business intelligence (BI) tools by organizing data efficiently for aggregation and analysis.  
- **Diagram**: A diagram will be included here to visually illustrate the star schema and its table relationships.  

## Analysis Tools
- **General Capabilities:**
  - BI tools typically support aggregation, filtering, and visualization of large datasets.
  - May offer drill-down features (e.g., from region to property) and spatial mapping.
- **Cautions:**
  - Specific capabilities vary by tool; assumptions are avoided here.

## Tableau POC
- **Why Tableau:**
  - Chosen for PostGIS connectivity, ease of use, and visualization features.
- **Planned Dashboards:**
  - **Portfolio Overview:** Total value, rent, and yield aggregates.
  - **Regional Comparison:** Metrics by state/county with filters.
  - **Property Details:** Filterable list with drill-down to individual homes.
  - **Map Visualization:** Properties plotted, color-coded by metrics (e.g., yield).
- **Scope:**
  - Limited by time and my lack of prior Tableau experience; wireframes will supplement incomplete dashboards.

## Technical Roadmap
TBD

## Risk Factors
- **Data Quality and Availability**: The project depends on Census Tract-level data, and gaps or unreliability could impact scoring accuracy; we also need to reach out to vendors like CoreLogic and ATTOM to understand what they have, as it could make the project substantially better, but change data assumptions meaningfully.
- **Factor Sensitivity**: Fixed factors and a naïve normalization approach may not fit all regions, potentially skewing accuracy.
- **Granularity Gaps**: Census Tract data might miss small-scale trends, reducing valuation precision.
- **User Adoption**: Without input from the real estate desk, the system may not align with their needs, risking low adoption.

## What We Learned
TBD

## Challenges Encountered
TBD

## Q&A