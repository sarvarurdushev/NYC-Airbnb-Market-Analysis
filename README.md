# NYC-Airbnb-Market-Analysis
This project takes a closer look at the New York Airbnb market by combining data from multiple file types like .csv, .tsv, and .xlsx to provide comprehensive insights into pricing, room types, and review patterns across NYC's diverse neighborhoods.
# NYC Airbnb Market Analysis 🏙️

Welcome to New York City, one of the most-visited cities in the world! There are many Airbnb listings in New York City to meet the high demand for temporary lodging for travelers, which can be anywhere between a few nights to many months. 

This project takes a closer look at the New York Airbnb market by combining data from multiple file types like `.csv`, `.tsv`, and `.xlsx` to provide comprehensive insights into pricing, room types, and review patterns across NYC's diverse neighborhoods.

## 📊 Dataset Overview

This analysis demonstrates data integration skills by combining three different file formats containing 2019 Airbnb listings data:

### **Data Sources**

**data/airbnb_price.csv** - CSV file containing pricing and location data
- **`listing_id`**: unique identifier of listing
- **`price`**: nightly listing price in USD
- **`nbhood_full`**: name of borough and neighborhood where listing is located

**data/airbnb_room_type.xlsx** - Excel file containing listing descriptions and room types
- **`listing_id`**: unique identifier of listing
- **`description`**: listing description
- **`room_type`**: Airbnb has three types of rooms: shared rooms, private rooms, and entire homes/apartments

**data/airbnb_last_review.tsv** - TSV file containing host information and review dates
- **`listing_id`**: unique identifier of listing
- **`host_name`**: name of listing host
- **`last_review`**: date when the listing was last reviewed

## 🔍 Analysis Overview

This comprehensive analysis explores key questions about the NYC Airbnb market:

**1.** **Review Timeline**: What are the earliest and most recent review dates in the dataset?  
**2.** **Room Type Distribution**: How many listings are private rooms vs. other types?  
**3.** **Pricing Analysis**: What is the average nightly listing price across NYC?  
**4.** **Data Integration**: How can multiple file formats be efficiently combined for analysis?

## 🔧 Complete Analysis Code

```python
# Import necessary packages
import pandas as pd
import numpy as np

# Import CSV for prices
airbnb_price = pd.read_csv('data/airbnb_price.csv')

# Import Excel file for room types
airbnb_room_type = pd.read_excel('data/airbnb_room_type.xlsx')

# Import TSV for review dates
airbnb_last_review = pd.read_csv('data/airbnb_last_review.tsv', sep='\t')

# Join the three data frames together into one
listings = pd.merge(airbnb_price, airbnb_room_type, on='listing_id')
listings = pd.merge(listings, airbnb_last_review, on='listing_id')

# What are the dates of the earliest and most recent reviews?
# To use a function like max()/min() on last_review date column, it needs to be converted to datetime type
listings['last_review_date'] = pd.to_datetime(listings['last_review'], format='%B %d %Y')
first_reviewed = listings['last_review_date'].min()
last_reviewed = listings['last_review_date'].max()

# How many of the listings are private rooms?
# Since there are differences in capitalization, make capitalization consistent
listings['room_type'] = listings['room_type'].str.lower()
private_room_count = listings[listings['room_type'] == 'private room'].shape[0]

# What is the average listing price?
# To convert price to numeric, remove " dollars" from each value
listings['price_clean'] = listings['price'].str.replace(' dollars', '').astype(float)
avg_price = listings['price_clean'].mean()

# Create summary results DataFrame
review_dates = pd.DataFrame({
    'first_reviewed': [first_reviewed],
    'last_reviewed': [last_reviewed],
    'nb_private_rooms': [private_room_count],
    'avg_price': [round(avg_price, 2)]
})

print(review_dates)
```

## 📈 Key Findings

### **Market Overview Results**
The analysis generates a comprehensive summary DataFrame with key market insights:
- **Review Timeline**: Identifies the temporal span of the dataset from first to last review
- **Room Type Count**: Quantifies the number of private room listings in the market
- **Average Pricing**: Calculates mean nightly rates across all NYC listings
- **Data Quality**: Ensures consistent analysis through proper data cleaning

### **Technical Achievements**
- **Multi-format Integration**: Successfully merges CSV, Excel, and TSV files
- **Data Standardization**: Handles inconsistent text capitalization
- **Type Conversion**: Converts price strings and date formats for analysis
- **Data Quality Control**: Implements proper data cleaning workflows

## 🛠️ Technical Highlights

### **Data Integration Challenges Solved**
- **Multiple File Formats**: Successfully handles `.csv`, `.xlsx`, and `.tsv` files
- **Data Merging**: Implements sequential pandas merge operations on common keys
- **Format Standardization**: Normalizes text data for consistent analysis
- **Type Conversions**: Handles datetime parsing and string-to-numeric conversions

### **Data Processing Techniques**
- **Pandas DataFrame Operations**: Efficient data manipulation and merging
- **String Processing**: Text cleaning and standardization methods
- **Date Handling**: Custom datetime parsing with specified formats
- **Aggregation Functions**: Statistical calculations and summary generation

### **Data Quality Management**
- **Capitalization Consistency**: Standardizes room type categories
- **Price Data Cleaning**: Removes text artifacts from numeric price data
- **Date Format Parsing**: Converts text dates to datetime objects for analysis
- **Missing Data Handling**: Implements robust data processing workflows

## 📋 Requirements

```python
pandas
numpy
openpyxl  # Required for reading Excel files
xlrd      # Additional Excel support if needed
```

## 🚀 Getting Started

**1.** Clone this repository  
**2.** Install required packages: `pip install pandas numpy openpyxl`  
**3.** Ensure data files are in the `data/` directory:
   - `data/airbnb_price.csv`
   - `data/airbnb_room_type.xlsx` 
   - `data/airbnb_last_review.tsv`
**4.** Run the analysis script to generate market insights

## 📊 Expected Output Format

The script generates a summary DataFrame with these key metrics:
- **`first_reviewed`**: Earliest review date in the dataset
- **`last_reviewed`**: Most recent review date in the dataset  
- **`nb_private_rooms`**: Total count of private room listings
- **`avg_price`**: Average nightly price across all listings (rounded to 2 decimal places)

## 🏢 Business Applications

### **Market Research Insights**
- **Pricing Strategy**: Understanding average market rates for competitive positioning
- **Room Type Analysis**: Identifying market composition and demand patterns  
- **Temporal Trends**: Analyzing review activity as a proxy for booking patterns
- **Geographic Distribution**: Examining neighborhood-level market dynamics

### **Investment Analysis**
- **Market Entry Decisions**: Data-driven insights for potential Airbnb hosts
- **Portfolio Optimization**: Understanding room type preferences and pricing
- **Competitive Analysis**: Benchmarking against market averages
- **Trend Identification**: Historical review patterns for demand forecasting

## 🔬 Technical Learning Outcomes

This project demonstrates proficiency in:
- **Multi-format Data Integration**: Working with CSV, TSV, and Excel files
- **Data Merging Strategies**: Implementing complex join operations
- **Data Cleaning Workflows**: Handling real-world data quality issues
- **Statistical Analysis**: Computing meaningful summary statistics
- **DataFrame Manipulation**: Advanced pandas operations and transformations

## 🤝 Contributing

Feel free to fork this project and explore additional analysis directions such as:
- **Geographic Analysis**: Neighborhood-level pricing and room type patterns
- **Temporal Analysis**: Seasonal trends in reviews and pricing
- **Host Analysis**: Multi-listing hosts and their market impact
- **Availability Analysis**: Booking patterns and occupancy rates
- **Review Sentiment**: Text analysis of listing descriptions

## 📝 License

This project is available under the MIT License. Dataset represents publicly available Airbnb market data for educational and research purposes.
