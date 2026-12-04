# YouTube-Comment-Analysis
YouTube Comment Sentiment Analysis using Python and NLP
# YouTube Comment Sentiment Analysis

A Python-based project that analyzes YouTube comments and identifies audience opinions using Natural Language Processing (NLP) and VADER Sentiment Analysis.

## Project Overview

This project extracts comments from YouTube videos using the YouTube Data API v3 and classifies them into three sentiment categories: Positive, Negative, and Neutral.

## Features

- Extract comments from YouTube videos using a video URL.
- Analyze up to 500 comments.
- Perform sentiment analysis using VADER.
- Display positive, negative, and neutral comment percentages.
- Visualize results using interactive graphs.
- Filter comments based on sentiment.
- Download the analysis report as a CSV file.

## Technologies Used

- Python
- Streamlit
- Pandas
- Plotly
- VADER Sentiment Analysis
- YouTube Data API v3

## Project Structure

- `1st page.ipynb` – Jupyter Notebook for project implementation.
- `comments (1).xls` – Original YouTube comments dataset.
- `Cleaned_YouTube_Comments (3).xls` – Cleaned comments dataset.
- `utube.py` – Streamlit application.
- `README.md` – Project documentation.

## Installation and Setup

1. Clone this repository:

   `git clone https://github.com/radhika-025/YouTube-Comment-Analysis.git`

2. Navigate to the project folder.

3. Install the required libraries:

   `pip install streamlit pandas requests plotly vaderSentiment`

4. Run the application:

   `streamlit run utube.py`

## API Configuration

This project requires a YouTube Data API v3 key.

Enter your API key in the sidebar of the application before analyzing comments.

## Output

The application displays:
- Total comments analyzed.
- Positive, Negative, and Neutral sentiment distribution.
- Sentiment analysis graphs.
- Individual comment sentiment results.
- Downloadable CSV report.

## Author

Radhika Shukla

**Project:** YouTube Comment Sentiment Analysis using Python and NLP
