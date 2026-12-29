# Swastik Toprani

**Data Analytics · Business Intelligence · Data Quality**

[LinkedIn](https://www.linkedin.com/in/swastik-t-8aa131168/) · [Portfolio](https://swastiktoprani.com)

I use SQL, Python, Excel and Power BI to investigate business questions and check whether the data supports the conclusions. My projects cover retail profitability, customer behaviour and transport data.

My background in software development and testing shapes how I approach reporting. I check what each row represents, test how joins affect totals and document assumptions so others can reproduce the analysis.

Based in Greater Noida, India. Open to roles in data analytics, business intelligence, business analysis and data governance.

## Selected projects

### [Northstar Metrics — Retail profitability](https://github.com/SoftDev-Candy/Northstar-Metrics)

*Excel · Power Query · Power BI · DAX*

**Why were sales healthy while operating profit was weak?** In this case study of a fictional retailer, I compared margins and operating costs across eight stores and an online channel.

- Built a dimensional model and DAX measures to compare revenue, gross profit and operating costs by location.
- Found that reported operating costs were roughly ten times adjusted gross profit. The scale of the gap conflicted with the business brief, so I recommended that Finance verify the cost figures before management considered cuts.

### [E-Retail — Customer behaviour and delivery performance](https://github.com/SoftDev-Candy/E-RetailPerformanceAnalysis)

*Python · pandas · SQL · SQLite · Matplotlib*

**How much revenue came from returning customers, and how long did online orders take to arrive?**

- Checked that joining customer, product and store data preserved all 62,884 sales rows. Repeat customers accounted for 82.4% of customer revenue.
- Calculated an average delivery time of 4.5 days. I counted each order once so orders with more items carried the same weight as single-item orders.

### NYC Mobility Analytics Warehouse · In progress

*Python · pandas · Amazon S3*

**How reliable are passenger counts in NYC taxi trip data?**

- Profiled 3.72 million yellow taxi trips and found that 1,088,058 records (29.2%) lacked a passenger count.
- Investigated how missing values varied by payment type. Treating missing counts as zero would pull the average below the figure for trips with recorded passenger counts.

## Engineering background

In [SOUL](https://github.com/SoftDev-Candy/SecureOribitalUplinkLayer), I built a C++ application that receives telemetry from three simulated satellites, stores readings in SQLite and displays live status and historical trends in a Qt dashboard.
