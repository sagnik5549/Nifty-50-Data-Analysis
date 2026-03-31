# NIFTY 50 Trend Analysis

## Project Overview  
This project analyzes NIFTY 50 stock data to understand market performance, stock behavior, volatility, and relationships between key financial indicators using exploratory data analysis.

## Dataset  
- Source: National Stock Exchange (NSE)  
- Records: NIFTY 50 companies  
- Features include symbol, open price, 52 week high/low, percentage changes (30d, 365d), volume, and turnover.

## Tools & Libraries  
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

## Analysis Performed  
- Data cleaning  
- Feature engineering 
- Exploratory Data Analysis (EDA)  
- Correlation analysis using heatmaps  
- Outlier detection using box plots  
- Categorization of stocks based on short-term and long-term performance  

## Key Insights  
- Majority of stocks show positive long-term returns, indicating a broadly bullish market  
- Returns are concentrated among a few high-performing stocks, creating significant outliers  
- Weak correlation between 30-day and 365-day returns suggests short-term performance does not predict long-term trends  
- Strong correlation among price-related variables indicates redundancy in the dataset  
- Volatility varies significantly across stocks and does not always correspond to higher returns  
- Some stocks exhibit correction phases with strong long-term but weak short-term performance  

## Conclusion  
The analysis shows that while the overall market trend is positive, performance is unevenly distributed. A small group of stocks drives major gains, highlighting the importance of selective and long-term investment strategies.
