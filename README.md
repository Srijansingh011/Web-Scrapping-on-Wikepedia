🌐 Basic Web Scraping Project

This is my first beginner project on web scraping using Python. The goal of this project is to extract data from a website and save it in a structured format for analysis.

📌 Project Overview

In this project, I used Python libraries to scrape data from a Wikipedia page and store it in a CSV file.

The scraped data includes:

Company names
Relevant details from the webpage
🔗 Source Website

Data was scraped from the following Wikipedia page:
👉 https://en.wikipedia.org/wiki/List_of_largest_companies_by_revenue

🛠️ Technologies Used
Python 🐍
BeautifulSoup
Requests
Pandas


📂 Files in this Repository
Web Scrapping.ipynb → Jupyter Notebook with scraping code
Companies.csv → Extracted dataset
⚙️ How It Works
Send a request to the Wikipedia page
Parse the HTML content using BeautifulSoup
Extract table data
Convert data into a structured format using Pandas
Save the data as a CSV file


🚀 How to Run
Install required libraries:

pip install requests beautifulsoup4 pandas

Open the notebook:

jupyter notebook
Run all cells in Web Scrapping.ipynb


📖 What I Learned
Basics of web scraping
HTML structure (tables, tags, classes)
Data extraction and cleaning
Saving data to CSV
