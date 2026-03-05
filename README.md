# Netflix Content Analysis

## Project Overview

This project analyzes the Netflix content dataset to explore trends in movies and TV shows available on the platform. The analysis focuses on understanding content distribution, production countries, genres, and rating patterns.

The goal of this project is to demonstrate skills in **data cleaning, exploratory data analysis (EDA), and data visualization using Python**.

---

## Dataset

The dataset used for this project is the **Netflix Titles Dataset**, which contains information about movies and TV shows available on Netflix.

Features included in the dataset:

* Title
* Type (Movie or TV Show)
* Director
* Country
* Release Year
* Rating
* Duration
* Genre
* Date Added
* Description

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Jupyter Notebook

---

## Data Cleaning

The following preprocessing steps were performed:

* Checked for missing values in the dataset
* Removed incomplete records where necessary
* Converted the `date_added` column into datetime format
* Extracted the year content was added to Netflix for trend analysis

---

## Exploratory Data Analysis

The analysis addresses several key questions:

### 1. Distribution of Movies vs TV Shows

A pie chart was used to visualize the proportion of movies and TV shows available on Netflix.

### 2. Content Added Over the Years

A count plot was used to analyze how Netflix's content catalog has grown over time.

### 3. Top Countries Producing Netflix Content

A bar chart highlights the countries contributing the most content to Netflix.

### 4. Distribution of Content Ratings

The distribution of ratings helps understand the target audience demographics.

### 5. Top Directors on Netflix

This analysis identifies the most prolific directors contributing to Netflix’s catalog.

### 6. Most Popular Genres

Shows which genres dominate the Netflix content library.

### 7. Movie Duration by Genre

A box plot was used to analyze the distribution of movie durations across different genres.

---

## Key Insights

* Movies represent the majority of Netflix content compared to TV shows.
* Netflix’s content library has grown significantly over the past decade.
* The United States produces the largest share of Netflix content.
* TV-MA and TV-14 are the most common ratings on the platform.
* Drama and international movies are among the most popular genres.

---

## Project Structure

```
netflix-content-analysis
│
├── netflix_analysis.ipynb
├── netflix_titles.csv
├── images
│
└── README.md
```

---

## Conclusion

This project demonstrates how **exploratory data analysis and visualization can uncover insights from entertainment industry data**. The analysis highlights Netflix’s content distribution trends and the global production landscape.

---

## Author

Shama Arzeena
Data Science Graduate | Aspiring Data Analyst
