# Amazon India Sales Dashboard
**Student:** Rahul Meena | **Tool used:** Microsoft Excel
## 1. Project overview
The main objective of this project is to analyse Amazon India's sales and profit performance using an interactive Excel dashboard.The dashboard helps management understand sales trends, product performance, customer order status, payment methods, fulfilment methods, and geographical performance. 
It is designed for managers and business decision-makers who need a simple overview of business performance to identify opportunities, monitor profitability, and make better business decisions.
## 2. Dataset
- Total records: 10,000 orders, Total columns : 13, Total rows : 10,001 
- Date range: 1 January 2024 to 30 August 2026.
- Data format: Excel (.xlsx)
The Whole dataset contain the information about:
- Order ID and Order Date
- Category and Product
- Quantity and Unit Price
- Discount Percentage
- Total Sales and Profit
- Payment Method
- Fulfilment Method
- Order Status
- Shipping State
- The dashboard is divided into four main business objectives, as specified in the project requirements:
1. Overall Sales and Profit Performance.
2. Category and Product Performance.
3. Order Status and Revenue Loss.
4. Payment, Fulfilment and Geographic Performance.
## 3. Data preparation
**Checks performed**:
- Missing values: No missing values found.
- Duplicate records: No duplicate records found.
- Duplicate Order IDs: None found.
- Data types: Checked numerical, date and categorical fields.
**Fields created**:
1. Month-Year – To analyse monthly sales and profit trends.
2. Net Sales – Can be created after accounting for refunds and cancellations, if refund information is available.
**Treatment of cancelled and returned orders**:
Cancelled and returned orders were retained in the dataset to analyse order performance. They were separated from delivered and shipped orders using Order Status.
The recorded sales and profit figures should not automatically be treated as final realised revenue because the dataset does not provide separate refund or recovery amounts.
## 4. KPI definitions   
- Total Sales =  SUM(Total Sales) [formula] = ₹15,57,89,893.89  [measure]
- Profit Margin % = (Total Profit/Total Sales)*100 = 21.29% [measure]
- Return Rate %  = (Returned Order/Total Order)*100 = 4.85% [measure]
## 5. Dashboard preview
According to  (screenshots/dashboard.png)
Here, dashboard  present the four main sections:
- Overall Sales & Profit Performance
- Category & Product Performance
- Order Status & Revenue Loss
- Payment, Fulfilment & Geographic Performance
The dashboard uses KPI cards, charts, graphs, and slicers to make business information easier to understand.
## 6. Key findings
**1. Electronics & Mobiles is the leading category.**
Electronics & Mobiles contributes approximately 79.32% of total recorded sales, making it the largest sales-generating category.
**2. UPI is the leading payment method.**
UPI contributes approximately ₹7.85 crore in recorded sales, making it the highest-performing payment method.
**3. Maharashtra is the leading state.**
Maharashtra generates approximately ₹2.96 crore in recorded sales, followed by Karnataka and Delhi.
Additional findings:
- Laptop Backpack is the highest-selling product by sales value.
- Amazon (FBA) is the leading fulfilment method by recorded sales.
- The highest monthly sales occurred in July 2026.
**Generally, findings in which a product or method or a category preform a specific role in the whole market or in programm.**
**1.Focus on high-performing categories and products.**
The business should maintain product availability and strengthen marketing efforts for Electronics & Mobiles because it contributes the largest share of recorded sales.
**2.Improve order management and customer experience.**
The business should investigate returned and cancelled orders to identify their causes and reduce potential revenue loss. check where we are doing mistake and try to correct it.
**3.Strengthen regional sales strategies.**
Maharashtra, Karnataka and Delhi are important sales markets. The business can focus on maintaining customer satisfaction and expanding its reach in these regions.
## 8. How to use the dashboard
Users can apply the following slicers and filters:like
slicer/filters and their work:
**Category** :	Analyse individual product categories
**Month-Year**:	View monthly sales and profit
**Order Status**	:Compare delivered, shipped, returned and cancelled orders and try to analyse
**Payment Method**	:Compare different payment methods
**Fulfilment**:	Analyse fulfilment performance
**Ship State**	:Compare sales across different states
by the way I have added the slicer to the particular graph or chart. 
Selecting a particular filter updates the relevant charts and KPI information, allowing users to examine specific parts of the business.
## 9. Limitations
1. The dataset does not provide detailed customer information, so individual customer purchasing behaviour cannot be analysed.
2. Separate refund amounts are not available, which limits the calculation of actual net realised sales.
3. The dataset does not contain advertising and marketing expenses, so the impact of marketing campaigns cannot be evaluated.
4. The analysis is limited to the available date range and recorded sales information.
5. The dashboard provides historical business analysis and does not predict future sales.















