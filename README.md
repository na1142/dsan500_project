# Project repository 

* Instructions: Open `_site/index.html` and read the "Getting started" and "Instructions" pages

This project looks at AI-related House and Senate bills from the 116th through 119th Congresses. It uses Congress.gov data to study cosponsor counts, bipartisan support, policy areas and how far bills got. It also uses bill summaries to answer questions about AI legislation.

To rerun the project, get a Congress.gov API key and save it as CONGRESS_API_KEY in a .env file in the project root. Install the notebook dependencies and run data collection, data cleaning and EDA in that order. Run the unsupervised, supervised and Q&A notebooks after the clean tables are ready. The Q&A notebook uses the summary embeddings made in the unsupervised notebook.

The notebooks used so far need Python, requests, python-dotenv, pandas, beautifulsoup4, numpy, matplotlib and scikit-learn. Quarto renders the site. The .env file and the data/ folder stay local.