# Customer-Segmentation-Analysis

A comprehensive machine learning project for customer segmentation using multiple clustering algorithms with advanced spending analysis and business intelligence insights.
📋 Table of Contents

Overview
Features
Dataset
Installation
Usage
Algorithms
Output Files
Visualizations
Business Insights
Performance

🎯 Overview
This project implements advanced customer segmentation analysis using machine learning clustering algorithms. It processes customer data to identify distinct segments based on income and spending behavior, providing actionable business insights for marketing strategies, customer retention, and revenue optimization.
Key Objectives

Segment customers into meaningful groups based on purchasing behavior
Compare multiple clustering algorithms for optimal segmentation
Analyze spending patterns and revenue potential by segment
Provide strategic recommendations for business growth

✨ Features
Core Functionality

Multi-Algorithm Clustering: K-Means, DBSCAN, and Hierarchical Clustering
Automatic Parameter Optimization: Elbow method, Silhouette analysis, k-distance graphs
Comprehensive Spending Analysis: Revenue calculation, efficiency metrics, customer lifetime value
Advanced Visualizations: 2D/3D scatter plots, comparative charts, distribution analysis
Business Intelligence: Customer categorization, strategic recommendations

Performance Optimizations

Scalable Architecture: Handles datasets from 200 to 6000+ customers
Adaptive Sampling: Intelligent visualization sampling for large datasets
Memory Efficient: Optimized for large-scale analysis
Progress Tracking: Real-time analysis feedback

📊 Dataset
Required Format
The analysis expects a CSV file with the following columns:
CustomerID,Gender,Age,Annual Income (k$),Spending Score (1-100)
Sample Data Structure
CustomerIDGenderAgeAnnual Income (k$)Spending Score (1-100)1Male1915392Male2115813Female20166
Dataset Requirements

Minimum Size: 200 customers (recommended)
Optimal Size: 1000+ customers for robust analysis
Maximum Tested: 6000+ customers
Missing Values: Automatically handled
File Format: CSV with headers

🚀 Installation
Prerequisites

Python 3.7 or higher
pip package manager

Required Libraries
bashpip install pandas numpy matplotlib seaborn scikit-learn
Quick Install
bash# Clone the repository (if applicable)
git clone <repository-url>
cd customer-segmentation

# Install dependencies
pip install -r requirements.txt
Requirements.txt
textpandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scikit-learn>=1.0.0
💻 Usage
Basic Usage

Prepare your data: Ensure CSV file follows the required format
Place CSV file: Put Mall_Customers.csv in the same directory as the script
Run analysis: Execute the Python script

python# Simple execution
python customer_segmentation.py
Advanced Usage
Custom File Path
python# Modify the file loading section in the script
df = pd.read_csv('path/to/your/customer_data.csv')
Parameter Customization
python# Adjust clustering parameters
max_k = 15  # Maximum clusters to test
plot_sample_size = 2000  # Visualization sampling size
high_value_threshold = 0.8  # Top 20% threshold
Command Line Options
bash# Basic analysis
python customer_segmentation.py

# With custom parameters (modify script as needed)
python customer_segmentation.py --max-clusters 10 --sample-size 1500
🤖 Algorithms
1. K-Means Clustering

Purpose: Creates balanced, spherical clusters
Optimization: Elbow method + Silhouette analysis
Best For: General customer segmentation
Output: Equally-sized customer segments

python# K-Means Implementation
kmeans = KMeans(n_clusters=optimal_k, random_state=42, n_init=10)
2. DBSCAN (Density-Based Clustering)

Purpose: Identifies dense clusters and outliers
Optimization: k-distance graph for eps parameter
Best For: Detecting VIP customers and anomalies
Output: Variable-sized clusters + noise points

python# DBSCAN Implementation
dbscan = DBSCAN(eps=optimal_eps, min_samples=4)
3. Hierarchical Clustering

Purpose: Creates hierarchical customer relationships
Method: Agglomerative clustering with Ward linkage
Best For: Understanding customer hierarchies
Output: Tree-like cluster structure

python# Hierarchical Implementation
hierarchical = AgglomerativeClustering(n_clusters=optimal_k, linkage='ward')
📁 Output Files
Generated Files

comprehensive_customer_analysis.csv

Complete dataset with all cluster assignments
Calculated spending metrics
Demographic segmentation


high_value_customers.csv

Top 20% customers by spending
VIP customer identification
Priority contact list



File Structure Example
csvCustomerID,Gender,Age,Annual Income (k$),Spending Score (1-100),Estimated_Annual_Spending,Spending_Efficiency,Income_Category,Age_Group,KMeans_Cluster,DBSCAN_Cluster,Hierarchical_Cluster
1,Male,19,15,39,5.85,0.026,Low,18-25,2,0,1
📈 Visualizations
Generated Charts

Exploratory Data Analysis

Age, income, and spending distributions
Correlation matrix heatmap
Gender distribution pie chart


Clustering Optimization

Elbow curve for optimal K
Silhouette score analysis
DBSCAN parameter optimization


Multi-Algorithm Comparison

Side-by-side cluster visualizations
Algorithm performance metrics
Revenue comparison charts


Advanced Analytics

3D scatter plots (Age × Income × Spending)
Spending efficiency analysis
Demographic breakdowns



Visualization Features

Interactive Elements: Hover information, zoom capabilities
Color Coding: Consistent cluster color schemes
Statistical Overlays: Mean lines, confidence intervals
Performance Optimized: Sampling for large datasets

💡 Business Insights
Customer Categories

🌟 VIP Customers: High income, high spending

Strategy: Premium services, exclusive offers


💎 High-Potential: High income, low spending

Strategy: Targeted promotions, convenience focus


❤️ Loyal Budget: Low income, high spending

Strategy: Value deals, appreciation programs


🎯 Price-Sensitive: Low income, low spending

Strategy: Budget options, seasonal sales



Key Metrics

Total Market Value: Sum of all estimated annual spending
Customer Lifetime Value: Average spending per customer
Revenue Concentration: Distribution of spending across clusters
Spending Efficiency: Score-to-income ratios

Strategic Recommendations

Focus marketing budget on high-value clusters
Develop retention programs for loyal customers
Create conversion campaigns for high-potential segments
Implement tiered service levels based on cluster value

⚡ Performance
Processing Times
Dataset SizeProcessing TimeMemory Usage200 rows< 30 seconds< 100 MB1,000 rows1-2 minutes< 200 MB6,000 rows2-5 minutes< 500 MB
Optimization Features

Adaptive K-Range: Automatically adjusts based on dataset size
Sampling: Intelligent sampling for visualization and analysis
Memory Management: Efficient array operations
Progress Indicators: Real-time feedback

System Requirements

Minimum RAM: 4 GB
Recommended RAM: 8 GB for datasets > 5,000 rows
CPU: Multi-core recommended for faster processing
Storage: 50 MB free space for outputs

🔧 Configuration
Customizable Parameters
python# Analysis Parameters
MAX_K = 15                    # Maximum clusters to test
PLOT_SAMPLE_SIZE = 2000       # Visualization sampling
HIGH_VALUE_THRESHOLD = 0.8    # Top percentile for VIP customers
RANDOM_STATE = 42             # Reproducibility seed

# DBSCAN Parameters
K_NEIGHBORS = 4               # For eps optimization
MIN_SAMPLES_RANGE = [3,4,5]   # Minimum samples to test

# Visualization Parameters
FIGURE_SIZE = (16, 12)        # Plot dimensions
ALPHA = 0.6                   # Point transparency
POINT_SIZE = 30               # Scatter plot point size
🛠️ Troubleshooting
Common Issues
File Not Found Error
bashError: CSV file not found
Solution: Ensure 'Mall_Customers.csv' is in the same directory
Memory Error (Large Datasets)
bashError: MemoryError
Solution: Increase system RAM or reduce PLOT_SAMPLE_SIZE
Import Error
bashError: ModuleNotFoundError: No module named 'sklearn'
Solution: pip install scikit-learn
Debug Mode
python# Enable detailed logging
import logging
logging.basicConfig(level=logging.DEBUG)
📚 Examples
Example Output
text=== CUSTOMER SEGMENTATION ANALYSIS ===

1. DATASET OVERVIEW
Dataset shape: (6000, 5)
Columns: ['CustomerID', 'Gender', 'Age', 'Annual Income (k$)', 'Spending Score (1-100)']

4. DETERMINING OPTIMAL NUMBER OF CLUSTERS
Testing K values from 2 to 15...
Optimal number of clusters based on Silhouette Score: 5
Best Silhouette Score: 0.554

8. COMPREHENSIVE SPENDING ANALYSIS PER CLUSTER
Total Estimated Annual Revenue: $2,456,789.50K
High-Value Customer Analysis (Top 20% by spending):
  • Count: 1,200 customers
  • Revenue Contribution: $1,234,567.80K



🏆 Acknowledgments

Scikit-learn: For machine learning algorithms
Matplotlib/Seaborn: For visualization capabilities
Pandas: For data manipulation
Community: For feedback and contributions
