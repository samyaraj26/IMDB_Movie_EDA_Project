# IMDB Movie Data EDA

This project conducts an exploratory data analysis (EDA) of a comprehensive IMDb movie dataset. The goal is to uncover insights into movie trends, including rating distributions, the relationship between Rating and revenue, and the most popular film genres.

## Problem Statement / Motivation
The dataset is raw and requires significant cleaning and transformation before analysis. Key questions addressed in this project include:
- What is the overall distribution of average movie ratings?
- Is there a clear relationship between a movie's Rating and its gross revenue? Does all the high rated movies earn high revenue?
- Which movie genres are the most common?

## Data Source
The dataset used is the "IMDb movies and ratings" from Kaggle.
- **Link:** [https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows](https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows)

## Methodology
The project follows a standard data science workflow:
1.  **Data Cleaning:** The initial dataset was loaded using **Pandas**, and missing values were handled. Unnecessary columns were dropped to streamline the DataFrame.
2.  **Exploratory Data Analysis (EDA):** The cleaned data was then analyzed to answer the project's key questions.
3.  **Visualization:** **Matplotlib** and **Seaborn** were used to create compelling visualizations that communicate the findings.

## Key Findings & Visualizations
Here are the most important insights derived from the analysis:

**1. Distribution of Ratings**
The majority of movies in the dataset have an average IMDb vote between 5.5 and 7.5, indicating that most movies are rated as "average."

![Ratings Distribution](visualizations/Average_Votes.png)

**2. Budget vs. Gross Revenue**
A scatter plot between Rating and gross revenue suggests a positive correlation, concluding that a highly rated film doesn't always earn high figures.

![Budget vs. Gross Revenue](visualizations/Rating_&_Gross_Revenue.png)

**3. Most Common Genres**
The most common genres in the dataset are Drama, Comedy, and Thriller.

![Top Genres](visualizations/top_genres.png)

## Technologies Used
- **Pandas:** For data manipulation and cleaning.
- **NumPy:** For numerical operations.
- **Matplotlib & Seaborn:** For data visualization.

## File Structure
- `data/raw/`: Contains the original, unaltered `IMDb movies.csv` file.
- `data/processed/`: Stores the cleaned dataset (`clean_movie_data.csv`).
- `notebooks/`: Includes the Jupyter notebooks for the project's workflow.
- `visualizations/`: Stores all generated plots as PNG files.
- `README.md`: This file, which summarizes the project.
- `requirements.txt`: Lists all necessary Python libraries.