**About**

This repository contains data and code to the article titled “Left at the Curb: How city contractors are failing Access-A-Ride users.” The piece contains key context and details pertaining to the Access-A-Ride paratransit service, so please give it a read before proceeding.

**Data**

My reporting drew from two datasets: <a href="https://data.ny.gov/Transportation/MTA-NYCT-Paratransit-Customer-Complaints-Beginning/re4e-8rv8/about_data">MTA NYCT Paratransit Customer Complaints</a> and <a href="https://catalog.data.gov/dataset/mta-nyct-paratransit-ride-time-beginning-2024">MTA NYCT Paratransit Ride Time</a>.

The resulting piece relies on data from February 2024 to September 2026. The MTA has publicly available complaints and ride time data dating back to 2016, but it only began sorting by specific complaint types and provider types in February 2024. I focused on data from recent years, and particularly from this year, because I wanted my reporting to have a higher degree of detail and focus on current developments in the Access-A-Ride customer experience.

**Methodology**

My data analysis is separated into two files labeled complaints and ride time analysis. 

In the complaints file, I filtered and cleaned the data from “MTA NYCT Paratransit Customer Complaints.” Then, I sorted the data to show changes in the number of complaints over time. 
However, since complaints over time naturally increase with a growing customer base, I focused my analysis on the number of complaints per 1,000 trips by category. With this data, I created charts showing the number of complaints by complaint type and provider type. 

In the ride time analysis file, I filtered and cleaned the data from NYCT Paratransit Ride Time. Then, I sorted the data to show the percentage of Access-A-Ride trips that were early, on-time, and late, both by provider type and other variables. For the sake of my story, however, I mainly focused on producing charts that showed timeliness among primary providers and broker providers.

Please note that my charts adhere to the MTA’s definition of an “on-time” trip, which includes trips that are under 30 minutes early to those that are less than a minute late. Please also note that I used Claude Code to help generate and refine some of the code used for my data analysis. 

**Reproducibility**

You can run this analysis yourself using Python and the libraries pandas and matplotlib. All of the files in this repository are available to the public under the MIT License. 

**About Me**

I’m Cole van Miltenburg, a data and multimedia journalist based in New York. I completed this project as my capstone at the CUNY Graduate School of Journalism.
