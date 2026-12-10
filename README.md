# Cryptocurrency Market Data Pipeline

## 1. Project Overview

This project focuses on building a cryptocurrency market data pipeline using Python and the CoinGecko API.

The pipeline retrieves cryptocurrency market information through API requests and stores the extracted data as timestamped JSON files for further processing and analysis.

## 2. Project Objectives

- Retrieve cryptocurrency market data using the CoinGecko API.
- Extract and store raw cryptocurrency data.
- Validate API responses and check data quality.
- Maintain timestamped JSON snapshots.
- Prepare structured data for further processing and analysis.

## 3. Technologies Used

- Python
- CoinGecko API
- Visual Studio Code
- Git and GitHub
- SQLite
- JSON

## 4. Repository Structure

```text
crypto-market-data-pipeline/
│
├── data/
│   └── raw/
│
├── src/
│
├── .gitignore
├── data_dictionary.md
├── env.example
├── requirements.txt
└── verify_setup.py
```

## 5. Main Components

### Data Extraction

The `src/` directory contains the Python extraction script used to retrieve cryptocurrency market data from the CoinGecko API.

### Raw Data Storage

The `data/raw/` directory stores timestamped JSON snapshots generated during data extraction.

### Data Dictionary

The `data_dictionary.md` file documents the dataset fields and their descriptions.

### Environment Verification

The `verify_setup.py` script checks whether the required development environment is configured correctly.

### Dependencies

The `requirements.txt` file specifies the Python packages required by the project.

## 6. Setup Instructions

1. Clone the repository.
2. Create a Python virtual environment.
3. Install the required dependencies.
4. Configure the required environment variables using `env.example`.
5. Run the setup verification script.
6. Execute the extraction script according to its available command-line options.

## 7. Data Source

Cryptocurrency market information is retrieved from the CoinGecko API.

Official documentation: https://docs.coingecko.com/

## 8. Current Project Progress

- Development environment configured.
- CoinGecko API explored and tested.
- Initial cryptocurrency data extraction implemented.
- Raw JSON snapshots generated.
- Data validation and duplicate checks implemented.
- Data dictionary prepared.

## 9. Future Development

The project will be extended with data transformation, database loading, pipeline automation and analytical visualisation.

---

**Project:** Cryptocurrency Market Data Pipeline  
**Intern:** Bavathahini Jeevakan
