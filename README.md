# Project repository 

## How Do AI Bills Move Through Congress?

This is my DSAN 5000 final project where I wanted to see what Congress was proposing about AI and what happened after those bills were introduced. I used the Congress.gov API to collect 353 House and Senate bills from the 116th through 119th Congresses. I looked at which bills got support from both parties, how many cosponsors they had, if they moved past committee. I also tried predicting policy groups from bill titles and grouping bills by what they said.

### Getting set up

You’ll need Python and Quarto and the Python packages I used are requests, python-dotenv, pandas, beautifulsoup4, numpy, scipy, scikit-learn, plotly and sentence-transformers. You’ll also need ipykernel to run the notebooks and nbformat for the Plotly charts. Install the packages in the same Python environment you select as your notebook kernel.

If you’re collecting the data yourself, get a Congress.gov API key and put it in a file named .env in the project root. Set CONGRESS_API_KEY to your key. Keep that file local, the first time you make the text embeddings, sentence-transformers may need to download the model.

### Running the project

Start with Data Collection under Technical details and then run the notebook to get the bill lists, search the titles and save the raw JSON. The notebook skips files it already downloaded which helps if a request times out or you need to run it again.

After that, we need to run Data Cleaning. It reads the raw files and saves bills.csv and summaries.csv under data/processed-data. Then run EDA, Unsupervised Learning and Supervised Learning. Those notebooks use the cleaned files and the unsupervised notebook also saves the text embeddings so it can reuse them on later runs.

Run quarto preview from the project root to open the site locally. The landing page has the research questions and related work. The Final Report has the main findings and charts and the Technical details menu has the notebooks, progress log and LLM usage log.

### A couple things about the data

The sample comes from a title search which means it can miss bills that only mention AI in the full text. It also picked up six AI/AN CAPTA bills because AI/AN stands for American Indian and Alaska Native. I kept them because it is only 2% of the data, it won't matter that much. Only 97 bills had usable summaries so I used titles for the rest when grouping bills by text. The 119th Congress was still in session when I retrieved the data so I left it out of the models for bipartisan support and cosponsor counts.