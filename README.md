# Recomendation-Engine---Predict-Restaurant-chosen-by-coustomer
📌 Project Title

Restaurant Recommendation Engine

📌 Objective

The goal of this project is to build a recommendation engine that predicts which restaurants (vendors) customers are most likely to order from, using:

Customer information (ID, location)

Restaurant (vendor) details

Historical order data

📌 Dataset Overview

train_customers → customer profile info

train_locations → each customer’s multiple locations (masked lat/lon)

train_orders → historical orders (customer_id, vendor_id, order details)

vendors → restaurant/vendor details (id, tags, location)

test_customers / test_locations → customers to generate recommendations for

📌 Evaluation Criteria
1. Preprocessing, Data Analysis, and Understanding

Renamed columns for consistency (id → vendor_id)

Merged orders with vendors for popularity counts

Converted masked lat/lon to numeric for distance calculation

Checked missing values and handled with defaults

2. Data Exploration (EDA)

Distribution of orders per vendor → Most vendors have low counts, few vendors are very popular.

Distribution of orders per customer → Long-tail distribution (few heavy users, many light users).

Plotted customer vs vendor locations using masked coordinates → shows clustering.

Identified top cuisines/vendor tags by frequency.

3. Model Building

We implemented three simple recommenders:

Popularity-based

Always recommends top vendors globally (baseline).

Location-based

Finds vendors nearest to a customer’s location (masked lat/lon).

Scores vendors using a combination of distance (60%) and popularity (40%).

Collaborative Filtering (user-based)

Built a customer × vendor matrix.

Found similar customers using cosine similarity.

Recommended vendors that similar customers ordered, excluding already ordered vendors.

Hybrid Model (final)

Combines all three:

First tries location-based

Falls back to collaborative filtering

Defaults to popularity if no data

📌 Submission Format

The company requires predictions in the format:

CID X LOC_NUM X VENDOR target


Example:

Z59FTQD X 0 X 243 0
0JP29SK X 0 X 243 0
0JP29SK X 1 X 243 0


CID → customer_id

LOC_NUM → location_number

VENDOR → recommended vendor_id

target → always 0

Our notebook generates a file: submission_file.csv in the required format.

📌 Files in this Project

notebook.ipynb → main Colab notebook with preprocessing, EDA, models, and generation of predictions.

submission_file.csv → final output in required format.

README.md (this file) → project overview & explanation.
