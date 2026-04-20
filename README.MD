Product Recommendation System using Collaborative Filtering

Overview

This project implements a Product Recommendation System using Collaborative Filtering, one of the most widely used techniques in real-world recommendation engines like Amazon, Netflix, and Flipkart.

The system analyzes user behavior (ratings) to recommend products that similar users have liked.

---

Objective

The goal of this project is to:

* Build a recommendation system using real-world data
* Understand how user similarity can drive recommendations
* Learn data preprocessing, transformation, and modeling techniques


Dataset
Dataset Loading

To simplify data access, this project uses the `kagglehub` library to download the dataset programmatically.

This allows users to directly fetch the dataset without manually downloading it.

Install kagglehub

bash
pip install kagglehub
The dataset used in this project is the Amazon Product Reviews Dataset.

It contains:

* `UserId` → Unique ID of the user
* `ProductId` → Unique ID of the product
* `Score` → Rating given by the user (1–5)
* Additional fields like review text and summary (not used in this model)

For this project, only relevant columns were selected and cleaned.

---

Approach

This system is built using User-Based Collaborative Filtering.

Steps involved:

1. Data Preprocessing

   * Selected relevant columns (`UserId`, `ProductId`, `Score`)
   * Renamed columns to (`userId`, `productId`, `rating`)
   * Removed missing values and duplicates

2. Data Filtering

   * Kept only active users (≥ 20 ratings)
   * Kept only popular products (≥ 10 ratings)

3. User-Item Matrix Creation

   * Transformed data into a matrix:

     * Rows → Users
     * Columns → Products
     * Values → Ratings

4. Similarity Computation

   * Used Cosine Similarity to measure similarity between users

5. Recommendation Generation

   * Found users similar to the target user
   * Recommended products liked by similar users but not yet interacted with

---

How It Works (Simple Explanation)

The system follows a simple idea:

> "If two users have similar tastes, products liked by one user can be recommended to the other."

Example:

* User A and User B like similar products
* User B likes Product X
* Then Product X is recommended to User A

---

Tech Stack

* Python → Programming language
* Pandas → Data manipulation and analysis
* NumPy→ Numerical operations
* Scikit-learn → Similarity computation (cosine similarity)

---

 How to Run the Project

 1. Clone the repository

```bash
git clone https://github.com/Ashborn-33/product-recommendation-system.git
cd product-recommendation-system
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run the project

```bash
python recommender.py
```

---

Project Structure

```
product-recommendation-system/
│
├── recommender.py        # Main code
├── requirements.txt      # Dependencies
├── README.md             # Project documentation
└── data/                 # Dataset (optional or sample)



Sample Output

Recommendations for User: A3J5KJ4...
1. Product ID: B001E4KFG0
2. Product ID: B00813GRG4
3. Product ID: B000LQOCH0


Limitations

* Does not use product content (text reviews)
* Cold start problem (new users/products)
* Memory-heavy for very large datasets



## 🚀 Future Improvements

* Add Item-Based Collaborative Filtering
* Implement Matrix Factorization (SVD)
* Use NLP on review text
* Build a Streamlit Web App
* Add real product names instead of IDs



Author

* Sanket Urkude
* B.Tech Computer Science Student
* Aspiring Data Scientist

---

Acknowledgment

Dataset sourced from Amazon product reviews (public dataset used for learning purposes).
