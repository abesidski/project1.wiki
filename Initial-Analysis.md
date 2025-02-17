# Problem Statement

We are looking to build out a suite of portfolio management tools to support our real estate desk. The portfolio consists entirely of single-family rental homes within the United States. Because homes are highly illiquid, valuation is a difficult problem and often relies on a mix of public and non-public or hard-to-access data. Often, the value of a home is calculated based on the recent sale price of other homes in the same geographic region coupled with some scoring factor of the geographic region that the home is in.

The first portion of this project is to develop a proposal for calculating a “Neighborhood Score” that can be used for the valuation of homes within the portfolio. There is a myriad of factors that could go into this score: public local government data, federal census data and proprietary sources. It will be important to clearly define what a “Neighborhood” is and what factors might reasonably go into the score. In addition, it would be useful to prioritize the perceived value of the factor to the model against the cost to acquire and/or effort to integrate them.

The second portion of this project is to develop a set of tools to reason about the portfolio and evaluate its performance.  The tools should be able to aggregate and filter by different dimensions, show relative values across different geographic regions, and provide drill down details about each of the homes in the portfolio.  There are existing vendor products that perform these functions, so an analysis of these tools should be part of the determination if the product will be built from scratch versus integrations with any third-party tools or software.

# Context

While researching this project, I encountered articles suggesting that some companies, such as CoreLogic, might solve many aspects of the valuation problem, including their own dynamic neighborhood definitions and valuation models. However, our problem statement seeks a detailed answer to what neighborhoods are and how we would go about scoring them.

As such, I will not focus on searching for out-of-the-box solutions but will instead define a neighborhood from first principles, score it using data relevant to single-family rentals (SFRs), and base my approach on available data within this condensed timeframe.

Additionally, because we are prioritizing quick progress, this system will be developed as a minimum viable product (MVP) that can be iterated upon over time. While the final system may become sophisticated, the goal of this version is to deliver actionable insights quickly for the real estate team.

# Introduction

