# DSAN 6600 Final Project

This project looks to analyze textual data collected from the All India Council for Technical Education, encompassing written feedback and requests from students, faculty, and other associated members of various technical institutes by categorizing the text as different sentiments using neural networks. We're interested in this topic because it can be difficult prioritizing everyday tasks including work emails and school responsibilies when you have a lot of requests and feedback coming your way at all times. It would be useful to explore whether mixed text types of requests and feedback can be organized into sentiment categories in order to help someone prioritize their deliverables and responsibilities. 

---

## Document Links

* [Check-In 1](docs/check-in-1.md)
* [Check-In 2](docs/check-in-2.md)
* [Check-In 3](docs/check-in-3.md)
* [Final Report](docs/final_report.md)

---

## Project Structure

```
6600-final-project-group5/
├── README.md                          # Project overview
├── environment.yml                    # Conda environment specification
├── data/
│   ├── raw_data.xlsx                  # Original AICTE feedback dataset
│   └── clean_data.csv                 # Cleaned dataset used for modeling
├── data_exploration/
│   ├── clean_data.ipynb               # Data cleaning: raw_data.xlsx -> clean_data.csv
│   └── EDA.ipynb                      # Exploratory data analysis
├── models/
│   ├── tfidf_logistic_regression.ipynb  # TF-IDF + Logistic Regression baseline
│   ├── neural_baseline.ipynb            # PyTorch neural network baseline
│   ├── advanced_extension.ipynb         # Fine-tuned transformer model
│   └── class_distribution.png           # Sentiment class distribution plot
├── demo_artifact/
│   └── artifact.pdf                   # Demo artifact
└── docs/
    ├── check-in-1.md                  # Check-In 1 writeup
    ├── check-in-2.md                  # Check-In 2 writeup
    ├── check-in-3.md                  # Check-In 3 writeup
    └── final_report.md                # Final project report
```

---

## Data
* Singh, Manoj, Subhash Panwar, and Sanju Choudhary. "A fine-grained labeled dataset for textual sentiment analysis in technical education." Data in Brief 57 (2024): 111120.
* Size: 14,272 original observations, 14,133 cleaned observations ~2.4 MB.
* [License/Usage Notes](http://creativecommons.org/licenses/by-nc/4.0)
* Data can be downloaded [here](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EITGBB) after accepting the terms and conditions.

---

## Set Up

This project uses a conda environment defined in `environment.yml`.

1. Clone the repository and move into it:
   ```bash
   git clone https://github.com/mauramann/6600-final-project-group5
   cd 6600-final-project-group5
   ```
2. Create the environment from the file:
   ```bash
   conda env create -f environment.yml
   ```
3. Activate the environment:
   ```bash
   conda activate dsan6600-final-project
   ```
4. Launch Jupyter and open any notebook in `data_exploration/` or `models/`:
   ```bash
   jupyter lab
   ```

---

## How To Run

Run all notebooks top to bottom in order.

```mermaid
flowchart LR
    subgraph cleaning["Data Cleaning"]
        A["clean_data.ipynb"]
    end
    subgraph eda["Exploratory Data Analysis"]
        B["EDA.ipynb"]
    end
    subgraph training["Training/Evaluation"]
        direction TB
        C["neural_baseline.ipynb"]
        D["tfidf_logistic_regression.ipynb"]
        E["advanced_extension.ipynb"]
    end
    A --> B
    B --> C
    B --> D
    B --> E
```

---

## Authors
- Hillary Metcheka
- Maura Mann
