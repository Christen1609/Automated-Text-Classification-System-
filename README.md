# Automated-Text-Classification-System  

## Introduction  
This project builds a rule-based system to classify **22K+ NLP-related Stack Overflow posts**. Using API-collected data, preprocessing pipelines, and visualization, it categorizes issues like **text preprocessing, model training, tool usage, and sentiment analysis**, creating a structured developer knowledge base.  

## Project Overview  
The system is based on data collected from the **Stack Exchange API** and applies a combination of **data collection, preprocessing, visualization, and rule-based classification** to organize developer challenges into meaningful categories.  

## Key Features  
- **Data Collection**: Extracted 22K+ Stack Overflow posts tagged with [nlp].  
- **Preprocessing**: Dual pipeline with heavy cleaning for visualization and light cleaning for categorization.  
- **Visualization**: Generated WordCloud to highlight the most frequent NLP-related terms.  
- **Categorization**: Rule-based logic to classify posts into categories such as:  
  - Text Preprocessing  
  - Tool Usage  
  - Model Training  
  - Sentiment Analysis  
  - Implementation Issues  
  - Conceptual Understanding  

##  Steps to Reproduce  
1. Clone this repository:  
   ```bash
   git clone https://github.com/<your-username>/automated-text-classification.git
   cd automated-text-classification
2. Install dependencies (Python 3.8+ recommended):

       pip install pandas numpy matplotlib nltk

 3. Run preprocessing scripts to clean and structure the data.

 4. Generate WordCloud visualizations.

  5. Apply categorization functions to classify posts.


##  Dataset  
The dataset contains **22,725 Stack Overflow posts** with:  
- Question ID, title, body, and tags  
- Accepted answers  
- Metadata such as creation date, view count, score, and answer count  

##  Results  
- **WordClouds** show frequent terms like *python*, *text*, *sentence*, and *model*.  
- Posts successfully classified into categories with **sentence-level, rule-based logic**.  
- Final output: a **searchable knowledge base** of NLP-related developer problems and solutions.  

##  Literature Survey  
- **Croft et al. (2021):** Empirical study of developer discussions about security challenges in programming languages.  
- **Tahaei et al. (2020):** Understanding privacy-related questions on Stack Overflow.  
- **Other related works:** Highlight the importance of structuring unorganized Q&A content for better insights.  
