# Movie Recommendation System

This project builds a **content-based movie recommendation system** that suggests similar movies based on movie features such as genres, keywords, cast, and overview.

## Project Overview

Recommendation systems are widely used in platforms like Netflix, Amazon, and YouTube to suggest content to users.  

This project recommends movies similar to a given movie using machine learning techniques.

The system calculates similarity between movies based on their textual features and suggests the most similar movies.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## Machine Learning Techniques

- Text preprocessing
- CountVectorizer
- Cosine Similarity

## Dataset

The dataset used in this project is the **TMDB 5000 Movie Dataset**, which contains metadata about movies including:

- title
- overview
- genres
- keywords
- cast
- crew

## Steps in the Project

1. Load movie dataset
2. Merge movie and credits datasets
3. Select important features
4. Combine features into a single text column
5. Convert text data into vectors using CountVectorizer
6. Compute similarity between movies using cosine similarity
7. Recommend top similar movies based on user input

## Example

Input Movie:

Avatar

Recommended Movies:

The Fifth Element
Across the Universe
Interstellar
Damnation Alley
Everybody's Fine  