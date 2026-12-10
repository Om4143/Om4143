![From particle collisions to business insights](banner.svg?v=4)

# Hi, I'm Omveer 👋

**Data Analyst & Data Scientist · PhD Physicist · turning complex data into decision-ready insights**

📍 Darmstadt, Germany

---

### About me

For 8+ years I analysed large, complex datasets in particle physics, first in my PhD, then as a postdoc at Goethe University Frankfurt working with GSI/FAIR. My job was to separate real signals from noise and to make sure the data could be trusted before anyone drew conclusions from it.

Now I bring that same rigour to business questions. I'm completing the Data Science Bootcamp at WBS CODING SCHOOL, where I turn raw data into clear recommendations with SQL, Python, Machine Learning and Tableau.

- 🔬 **Analytical rigour** - statistics and machine learning to find what's real in noisy data
- ✅ **Data quality** - I built an automated QA framework that caught data errors before analysis
- 🗣️ **Communication** - 20+ peer-reviewed publications explaining complex results clearly

---

### Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

---

### Projects

#### 📊 Data Analytics

**[A/B Test of Homepage Buttons](https://github.com/Om4143/eniac-ab-test-chi-square)** · Python · SciPy

Compared four button designs across ~100,000 homepage visits with a chi-square test and Bonferroni-corrected comparisons.
> **Result:** white buttons roughly doubled the click-through rate of red ones (2.0–2.1% vs. 0.8–1.1%).

**[Discount Strategy Analysis](https://github.com/Om4143/eniac-discount-strategy)** · Python · Pandas

Cleaned three raw sales tables (8,700+ duplicate rows, malformed prices) to test whether discounts pay off.
> **Result:** sales stop rising above a 20% discount → recommended capping discounts and shifting them to high-end products.

**[Market-Entry Analysis](https://github.com/Om4143/eniac-magist-analysis)** · MySQL · Tableau

Queried a 9-table marketplace database to decide whether an online tech retailer should partner with a Brazilian platform.
> **Result:** ~93% of orders arrive on time and tech makes up ~14% of revenue → recommended signing the deal.

**[Smartwatch Activity Dashboard](https://github.com/Om4143/samsung-health-analysis)** · BigQuery · Tableau

Cleaned 960 days of my own Samsung Health data and built an interactive dashboard.
> **Result:** my 10,000-step goal rate rose from under 30% to 73% in 2026.


#### 🤖 Machine Learning

**[Late or On Time? Train Delay Prediction](https://github.com/Om4143/late-or-on-time)** · Python · DuckDB · scikit-learn · Streamlit · 🚀 [Live app](https://late-or-on-time.streamlit.app)

Analysed ~105,000 train arrivals at Frankfurt Hbf from Deutsche Bahn's open data and built two models: one that predicts the risk of a delay at booking, one that updates it while the train is on its way. Final project at WBS CODING SCHOOL, with a journey-planner style app in English and German.
> **Result:** delays build up during the day (1 in 5 trains late at 5 am, 1 in 2 at 4 pm); with the delay at the last stop, the model separates late from on-time trains very reliably (ROC-AUC 0.95).
 
**[Playlist Clustering for a Music Startup](https://github.com/Om4143/moosic-playlist-clustering)** · Python · scikit-learn · Spotify API

Grouped 5,000+ Spotify songs into 34 playlists (50–250 songs each) with PowerTransformer, PCA and K-Means, then posted them to Spotify.
> **Result:** good first drafts in seconds, but an expert is still needed: the audio features capture a song's mood, not its genre.

**[House Prices: Classification & Regression](https://github.com/Om4143/Housing-Price-Classification)** · Python · Pandas · scikit-learn · 🏆 [Kaggle notebook](https://www.kaggle.com/code/omveersingh1420/housing-price)

Predicted whether a house is expensive from 79 features (only ~15% of houses are expensive, so the classes are imbalanced). I built one preprocessing pipeline with ordinal and one-hot encoding, then tuned 7 models with GridSearchCV and stratified 5-fold cross-validation.
> **Result:** SVM and HistGradientBoosting did best (97% accuracy on held-out data), compared with 92% for a single decision tree. Random Forest scored 100% on the training data, a sign of overfitting.

#### ⚙️ Data Engineering

**[Cloud ETL Pipeline](https://github.com/Om4143/gans-data-pipeline)** · Python · Pandas · MySQL · Cloud SQL · Cloud Functions · Cloud Scheduler

Automated pipeline that scrapes city data from Wikipedia, pulls weather and flight data from two APIs, and loads it into MySQL on Google Cloud on a schedule.
> 📝 Read what broke and how I fixed it: [*Scraping, APIs and Cloud SQL: What My First Data Pipeline Taught Me*](https://medium.com/@o.singh.phy/scraping-apis-and-cloud-sql-what-my-first-data-pipeline-taught-me-568787d87cd4)

**QA Data Framework** · Python · C++ · CI/CD

Framework that automatically checks large scientific datasets for errors, with quality checks built into the CI pipeline.

---

### Find me elsewhere

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/osingh4143)
[![Portfolio](https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://om4143.github.io/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:o.singh.phy@gmail.com)

*Thanks for stopping by!*
