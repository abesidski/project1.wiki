# Progress Update

## Overview
- The development on Part 1 is complete
  - All code to be pushed to GitHub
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
  Leverage Tableau for its rapid deployment, robust geospatial capabilities, and seamless integration with PostGIS databases. Alternatives such as Power BI were evaluated but deferred due to time constraints and potential limitations in geospatial functionality, though they remain options for future consideration.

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

## Presentation Outline (45 min + 15 Q&A)
- **Intro (5 min):** Recap, SFR focus.
- **Vendor Analysis (10 min):** Tableau/Power BI, SFR fit, license vs. build.
- **Datasets (5 min):** ACS, UCR, ZORI, ATTOM?, costs.
- **Roadmap (10 min):** Data prep, POC, rollout, timeline.
- **UI/UX (5 min):** Portfolio, regions, property dashboards.
- **Risks (5 min):** Data gaps (e.g., UCR), integration, adoption.
- **Insights (5 min):** Trends, next steps, unlearning.
- **Wrap-up (5 min):** Feedback ask.
- **Feedback:** Structure? Focus? Timing?