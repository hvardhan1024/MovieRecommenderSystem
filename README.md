# Movie Recommendation System with Sentiment Analysis

![Python](https://img.shields.io/badge/Python-3.8-blueviolet)
![Framework](https://img.shields.io/badge/Framework-Flask-red)
![Frontend](https://img.shields.io/badge/Frontend-HTML/CSS/JS-green)
![API](https://img.shields.io/badge/API-TMDB-fcba03)

## Overview

This project is a content-based movie recommendation system that suggests movies similar to a user's input and performs sentiment analysis on user reviews fetched from IMDb. It leverages machine learning, web scraping, and API integration to deliver a seamless user experience. The system uses Flask as the backend framework, with a frontend built using HTML, CSS, JavaScript, and Bootstrap for styling. The TMDB API fetches movie details, and BeautifulSoup is used for scraping IMDb reviews. The recommendation engine relies on cosine similarity to identify similar movies based on text features.

This project is designed to help users discover movies tailored to their preferences while providing insights into the sentiment of reviews, making it a valuable tool for exploring movie recommendations with a data-driven approach.

## Features

- **Movie Recommendations**: Suggests movies similar to the user's input using content-based filtering with cosine similarity.
- **Sentiment Analysis**: Analyzes IMDb user reviews to classify them as positive or negative using a pre-trained NLP model.
- **Autocomplete Suggestions**: Provides real-time movie title suggestions as the user types, powered by the `@tarekraafat/autocomplete.js` library.
- **Movie Details**: Fetches detailed movie information (title, genre, runtime, rating, poster, cast, etc.) from the TMDB API.
- **Responsive Design**: Built with Bootstrap for a clean, mobile-friendly interface.
- **Web Scraping**: Extracts user reviews from IMDb using BeautifulSoup with proper error handling and headers.
- **AJAX Integration**: Enables asynchronous data fetching for a smooth user experience without page reloads.

## Project Structure

```
.
├── datasets
│   ├── data.csv
│   ├── final_data.csv
│   ├── main_data.csv
│   ├── movie_metadata.csv
│   ├── new_data.csv
│   └── reviews.txt
├── main_data.csv
├── main.py
├── Miniconda3-latest-Linux-x86_64.sh
├── nlp_model.pkl
├── Procfile
├── README.md
├── requirements.txt
├── static
│   ├── autocomplete.js
│   ├── bgimg.jpg
│   ├── image.jpg
│   ├── loader.gif
│   ├── recommend.js
│   └── style.css
├── templates
│   ├── home.html
│   └── recommend.html
└── tranform.pkl
```

### Key Files and Directories

- **datasets/**: Contains CSV files with movie data, including `main_data.csv` used for generating recommendations.
- **main.py**: The core Flask application that handles routing, recommendation logic, and sentiment analysis.
- **nlp_model.pkl**: Pre-trained NLP model for sentiment analysis of IMDb reviews.
- **tranform.pkl**: Pre-trained TF-IDF vectorizer for text processing.
- **static/**: Contains frontend assets:
  - `autocomplete.js`: Configures the autocomplete feature for movie suggestions.
  - `recommend.js`: Handles AJAX requests to fetch movie details and recommendations.
  - `style.css`: Custom styles for the frontend, integrated with Bootstrap.
  - `bgimg.jpg`, `image.jpg`, `loader.gif`: Static images for background and loading animations.
- **templates/**: HTML templates for the frontend:
  - `home.html`: Main page with the movie search input.
  - `recommend.html`: Displays movie details, recommendations, and reviews.
- **requirements.txt**: Lists all Python dependencies for the project.

## Architecture

The following diagram illustrates the high-level architecture of the movie recommendation system:

```mermaid
graph TD
    A[User Input] -->|Movie Title| B[Flask Backend]
    B -->|Fetch Suggestions| C[Autocomplete.js]
    C -->|Display Suggestions| D[Frontend: home.html]
    B -->|Search Movie| E[TMDB API]
    E -->|Movie Details| B
    B -->|Get Recommendations| F[Cosine Similarity Model]
    F -->|Use main_data.csv| G[Dataset]
    B -->|Scrape Reviews| H[IMDb via BeautifulSoup]
    H -->|Reviews| I[NLP Model: nlp_model.pkl]
    I -->|Sentiment Analysis| B
    B -->|Render Results| J[Frontend: recommend.html]
    J -->|Display| K[User]
```

### Workflow

1. **User Input**: The user enters a movie title in the search bar on the homepage (`home.html`).
2. **Autocomplete Suggestions**: As the user types, `autocomplete.js` fetches movie titles from `main_data.csv` via the Flask backend and displays suggestions.
3. **Movie Search**: Upon submitting a movie title, the Flask backend (`main.py`) sends a request to the TMDB API to fetch movie details (poster, genres, runtime, etc.).
4. **Recommendation Generation**: The backend uses a content-based filtering approach with cosine similarity (computed using `CountVectorizer` on `main_data.csv`) to generate a list of similar movies.
5. **Review Scraping and Sentiment Analysis**: The backend scrapes IMDb reviews using BeautifulSoup and classifies them as positive or negative using the pre-trained NLP model (`nlp_model.pkl`) and TF-IDF vectorizer (`tranform.pkl`).
6. **Display Results**: The movie details, recommendations, and review sentiments are rendered on the `recommend.html` page using AJAX for a seamless experience.

## Technologies Used

- **Python 3.8**: Core programming language for the backend.
- **Flask**: Lightweight web framework for handling routes and serving the frontend.
- **Pandas & NumPy**: Used for data manipulation and processing of movie datasets.
- **Scikit-learn**: Provides `CountVectorizer` and `cosine_similarity` for the recommendation engine.
- **BeautifulSoup4**: Facilitates web scraping of IMDb reviews.
- **TMDB API**: Source for movie metadata (title, poster, cast, genres, etc.).
- **Bootstrap 5**: CSS framework for responsive and modern styling.
- **jQuery & AJAX**: Enables asynchronous requests for dynamic content loading.
- **@tarekraafat/autocomplete.js**: Library for autocomplete functionality in the search bar.
- **HTML/CSS/JavaScript**: Frontend technologies for rendering the user interface.

## How to Run the Project

1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd <project-directory>
   ```

2. **Install Dependencies**:
   Ensure you have Python 3.8 installed. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```

3. **Get a TMDB API Key**:
   - Sign up at [TMDB](https://www.themoviedb.org/) and request an API key.
   - Replace `YOUR_API_KEY` in `static/recommend.js` (lines 15 and 29) with your API key.

4. **Run the Application**:
   ```bash
   python main.py
   ```

5. **Access the App**:
   Open a browser and navigate to `http://127.0.0.1:5000/`.

## Datasets

The recommendation system uses the following datasets located in the `datasets/` directory:
- **main_data.csv**: Primary dataset with movie titles and combined features (e.g., genres, cast, director) for generating recommendations.
- **data.csv, final_data.csv, movie_metadata.csv, new_data.csv**: Additional datasets used for data preprocessing and experimentation.
- **reviews.txt**: Contains sample reviews for testing sentiment analysis.

The datasets are sourced from publicly available repositories like Kaggle and Wikipedia, focusing on movie metadata from 2018–2020.

## Recommendation Algorithm

The recommendation engine uses a content-based filtering approach:
- **Text Processing**: Movie features (e.g., genres, cast, director) are combined into a single text column (`comb`) in `main_data.csv`.
- **Vectorization**: `CountVectorizer` converts the text data into a count matrix.
- **Similarity Calculation**: Cosine similarity measures the similarity between movies based on their feature vectors.
- **Recommendation**: For a given movie, the system returns the top 10 most similar movies based on cosine similarity scores.

### Cosine Similarity
Cosine similarity measures the cosine of the angle between two vectors in a multi-dimensional space. It is effective for text-based recommendation systems because it focuses on the orientation of vectors rather than their magnitude, making it robust to differences in document length.

## Sentiment Analysis

The sentiment analysis component classifies IMDb reviews as positive or negative:
- **Web Scraping**: BeautifulSoup extracts reviews from IMDb using the movie’s IMDb ID.
- **Text Vectorization**: The pre-trained TF-IDF vectorizer (`tranform.pkl`) converts reviews into numerical features.
- **Classification**: The pre-trained NLP model (`nlp_model.pkl`) predicts the sentiment (Good or Bad) for each review.

## Notes

- If a movie is not auto-suggested, users can still type the full title and submit to get recommendations.
- The system handles typos gracefully by leveraging the TMDB API’s fuzzy search.
- For large datasets, the recommendation engine may require significant memory due to the computation of the cosine similarity matrix. Ensure sufficient resources when running locally.

## Future Improvements

- Add support for multi-language movies by integrating a more scalable recommendation engine.
- Enhance the NLP model with advanced techniques like BERT for better sentiment analysis.
- Implement caching for API responses to improve performance.
- Expand the dataset to include more recent movies and additional metadata.

This project demonstrates a practical application of machine learning, web development, and API integration, making it a valuable tool for showcasing skills in data science and full-stack development.# MovieRecommenderSystem
