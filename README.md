# Breakfast Shop Data Analysis

This case study analyzes customer visits and order patterns at a breakfast shop using the end-of-day sales data gathered. The goal is to identify trends in customer behavior and dish popularity in order to inform inventory decisions, staffing, and marketing strategies.

## Business Tasks

- What menu items are more popular? How can the shop adjust supplies and inventory based on this?
- What are the trends of customer visits and their dine-in or take-out rate? How can the shop tailor staffing and scheduling to best fit its needs?
- What are some marketing strategies that the shop can incorporate?

## Key Finds and Recommendations

- **Boiled eggs, aloo paratha, and idli are the most popular items** -> keep a larger inventory of the ingredients in those dishes; use those items in bundle sales to upsell other dishes
- **Samosa is the least popular dish** -> plan for promotion events such as discounts or combos to increase orders
- **Aloo paratha generates the most sales** -> highlight as "signature dish" on menu and social media
- Fridays had the highest average customer visits, though **differences across days were small** -> keep staff scheduling consistant each day; establish a "dish of the day" for each day of the week to help with planning and preparation of ingredients
- **Dine-in and take-out rates were consistent across days and dishes** -> market both choices: emphasize the dine-in experience with the vibes in the restaurant and hot, fresh dishes while featuring take-out for its convenience
- **Lowest-traffic days showed no weekday pattern** → explore external factors (e.g., weather, local events)

Full Project: [Click me for my code, visualizations, and detailed analysis](https://github.com/Yvonne-Wang-82/breakfast-data-analysis/blob/main/breakfast-shop-sales-analysis.ipynb)

## Methods

- **Data Cleaning:** Checked for and handled missing values and duplicates, standardized categories, and verified logical consistency (e.g., total customers vs. dine-in/take-out).
- **Exploratory Data Analysis (EDA):** Summarized sales and customer visit patterns by day of week, dish, and dining type (dine-in vs. take-out).
- **Visualization:** Created plots (bar charts and line graphs) to identify trends in customer behavior and dish popularity.
- **Statistical Analysis:** Calculated correlations (e.g., between customer visits and sales) to quantify relationships between variables.
- **Business Framing:** Translated data insights into recommendations for inventory, staffing, and marketing strategies.

## Tools and Libraries
- R  
- dplyr, tidyr, ggplot2, lubridate, rstatix
- R Notebook 
