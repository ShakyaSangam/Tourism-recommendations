# 📊 Part 2: Tourism Data Analysis & Recommendation System

## Project Overview

The second part of this project focuses on **Data Science, Exploratory Data Analysis (EDA), and Recommendation Systems** using tourism datasets from Indonesia.

The main objective is to understand tourist preferences, identify popular destinations, explore tourism trends across different cities, and build a recommendation system that suggests similar tourist attractions based on a user's current destination.

## 🎯 Project Objectives

- Analyze tourist demographics, including age distribution and visitor locations.
- Identify the most popular tourist destinations.
- Explore different categories of tourist attractions.
- Determine which cities have the most popular tourist destinations.
- Identify tourism categories preferred by visitors.
- Analyze destinations suitable for different tourist interests, particularly nature enthusiasts.
- Develop a collaborative filtering recommendation system using Cosine Similarity.

---

## 📁 Dataset Description

Three datasets were used for this analysis.

| Dataset | Description |
|---|---|
| `user.csv` | Contains user demographic information, including user ID, location, and age. |
| `tourism_with_id.csv` | Contains tourist attraction information, including destination name, category, city, price, rating, and geographical coordinates. |
| `tourism_rating.csv` | Contains user IDs, place IDs, and ratings provided by visitors. |

### Dataset Features

**1. User Dataset (`user.csv`)**

- `User_Id`: Unique identification of each visitor.
- `Location`: Location visited by the user.
- `Age`: Age of the visitor.

**2. Tourism Dataset (`tourism_with_id.csv`)**

- `Place_Id`: Unique identification of each tourist attraction.
- `Place_Name`: Name of the destination.
- `Description`: Description of the attraction.
- `Category`: Category of the tourist attraction.
- `City`: City where the attraction is located.
- `Price`: Entrance or visiting price.
- `Rating`: Rating of the destination.
- `Time_Minute`: Estimated time required to explore the destination.
- `Coordinate`, `Lat`, `Long`: Geographical information.

**3. Tourism Rating Dataset (`tourism_rating.csv`)**

- `User_Id`: Unique identification of the visitor.
- `Place_Id`: Unique identification of the rated destination.
- `Place_Rating`: Rating provided by the visitor.

---

## 🧹 Data Cleaning and Preprocessing

Before performing exploratory data analysis, the datasets were inspected and prepared for further analysis.

The following operations were performed:

- Imported datasets using Pandas.
- Inspected dataset dimensions, columns, and data types.
- Checked for missing values.
- Identified duplicate records.
- Investigated unusual or invalid values.
- Removed unnecessary columns, including unnamed columns.
- Handled missing values where required.
- Prepared datasets for merging and further analysis.

## 📈 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand tourist demographics, destination popularity, and tourism preferences.

### 1. Tourist Demographic Analysis

The user dataset was explored to understand the characteristics of visitors.

Key analyses:

- Age distribution of tourists.
- Identification of locations from which visitors originate.
- Understanding the demographic distribution of users who provided tourism ratings.

### 2. Tourist Destination Analysis

The tourism dataset was analyzed to identify popular destinations and understand how tourist attractions are distributed across Indonesian cities.

Key analyses:

- Identify the most popular tourist attractions.
- Compare destination popularity across cities.
- Analyze the average ratings of tourist destinations.
- Identify cities with the most loved tourist attractions.

### 3. Tourism Category Analysis

Indonesia offers various types of tourist attractions, including historical landmarks, cultural destinations, natural attractions, and amusement parks.

The analysis explored:

- Different categories of tourist destinations.
- Distribution of attractions across categories.
- Most preferred tourism categories based on visitor ratings.
- Cities that are particularly suitable for nature enthusiasts.

### 4. Combining Tourism and User Rating Data

To prepare the data for recommendation modelling, the tourism destination information was combined with user rating information.

This created a consolidated dataset containing destination details and visitor preferences.

The combined dataset helped connect tourist attractions with the ratings provided by different users.

## 🤖 Tourism Recommendation System

### Collaborative Filtering

A collaborative filtering recommendation system was developed to recommend tourist attractions based on similarities in user preferences.

The system uses **Cosine Similarity** to calculate similarities between tourist destinations using user rating patterns.

### Recommendation System Workflow

1. Combine tourism information with user ratings.
2. Create a User-Item Rating Matrix.
3. Calculate the average rating for each user.
4. Normalize ratings by subtracting each user's average rating.
5. Handle missing rating values.
6. Calculate cosine similarity between tourist destinations.
7. Generate recommendations based on destination similarity.

### User-Item Rating Matrix

A user-item matrix was created where:

- Rows represent individual users.
- Columns represent tourist destinations.
- Values represent ratings provided by users.

This matrix provides the foundation for comparing tourist preferences.

### Cosine Similarity

Cosine Similarity measures how similar two destinations are based on their rating patterns.

The formula is:

\[
\text{Cosine Similarity}(A,B)=
\frac{A\cdot B}{\|A\|\times\|B\|}
\]

A higher similarity score indicates that two destinations have more similar rating patterns.

### Recommendation Function

A recommendation function named `recommendPlaces()` was implemented to suggest similar tourist destinations based on a given place name.

Example:

```python
recommendPlaces("Monumen Nasional", n=5)
```

The function accepts:

- `place_name`: Name of the current tourist destination.
- `n`: Number of recommendations to return.

It returns a list of similar tourist attractions based on cosine similarity.
---
### Recommendation Results

| Place ID | Place Name | Category | City | Similarity |
|---|---|---|---|---:|
| 128 | Gumuk Pasir Parangkusumo | Taman Hiburan | Yogyakarta | 0.337 |
| 354 | Semarang Contemporary Art Gallery | Budaya | Semarang | 0.260 |
| 428 | Monumen Bambu Runcing Surabaya | Budaya | Surabaya | 0.206 |
| 97 | Monumen Yogya Kembali | Budaya | Yogyakarta | 0.204 |
| 112 | Bukit Bintang Yogyakarta | Taman Hiburan | Yogyakarta | 0.201 |

---

## 🛠️ Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Cosine similarity and data analysis |
| Jupyter Notebook | Development and experimentation |

## 💡 Key Learnings

Through this part of the project, I gained practical experience in:

- Working with multiple real-world datasets.
- Data cleaning and preprocessing using Pandas.
- Exploratory Data Analysis and statistical visualization.
- Analyzing user demographics and tourism preferences.
- Combining datasets using common identifiers.
- Understanding user-item rating matrices.
- Implementing collaborative filtering.
- Applying cosine similarity for recommendation systems.
- Generating personalized destination recommendations.

## 🔮 Future Improvements

- Build an interactive tourism recommendation web application.
- Incorporate geographical distance into recommendations.
- Include more user preferences to improve recommendation quality.
- Experiment with alternative recommendation algorithms.
- Develop a hybrid recommendation system combining content-based filtering and collaborative filtering.

---

**Focuses on transforming tourism data into meaningful insights and building a recommendation system that helps visitors discover destinations based on similar tourist preferences.**