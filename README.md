Named Entity Recognition (NER) with Python

A Natural Language Processing (NLP) project focused on identifying and extracting named entities from text using a Jupyter Notebook and a structured dataset.

Table of Contents

Overview
What Is Named Entity Recognition?
Project Features
Technologies Used
Repository Structure
Installation and Setup
Running the Notebook
Understanding the Results
Troubleshooting
Future Improvements
License
Author

Overview

Named Entity Recognition is an NLP technique used to identify and classify important information in unstructured text.

This project contains a Jupyter Notebook named nlp name entity recog.ipynb and an Excel dataset named ner_dataset.xlsx. The notebook provides the starting point for exploring and implementing named entity recognition using the available data.

The project demonstrates how structured datasets and NLP techniques can be used to extract useful information from text.

What Is Named Entity Recognition?

Named Entity Recognition (NER) identifies words or phrases that represent specific entities in text.

Common entity categories include:

PERSON: Names of people, such as Ada Lovelace.
ORG: Organizations, such as Microsoft.
GPE: Countries, cities, and other geopolitical entities, such as Nigeria.
LOC: Geographical locations, such as the Sahara Desert.
DATE: Dates and calendar expressions.
MONEY: Monetary amounts.
PRODUCT: Named products.

The categories recognized depend on the NLP model or annotation scheme used by the implementation.

For example, given the sentence:

Microsoft opened a new office in Lagos in 2025.

An NER system might identify:

Entity	Category
Microsoft	ORG
Lagos	GPE
2025	DATE

This is an illustrative example, not a recorded output from this repository.

Project Features

Jupyter Notebook-based workflow.
Excel dataset for working with structured data.
Exploration of named entity recognition concepts.
A foundation for text analysis and information extraction.

The exact NLP library, entity labels, model architecture, and evaluation results should be confirmed by running and reviewing the notebook.

Technologies Used

The repository contains a Python Jupyter Notebook and an Excel dataset. The specific libraries required should be confirmed from the notebook imports.

Potential tools for this type of project include:

Python: Programming language.
Jupyter Notebook: Interactive development environment.
Pandas: Data loading and manipulation.
NumPy: Numerical operations.
spaCy or NLTK: NLP processing, if used by the notebook.
OpenPyXL: Reading Excel files with Pandas, if required.

Repository Structure

text
Name-Entity-Recognition/
│
├── ner_dataset.xlsx
├── nlp name entity recog.ipynb
└── README.md

File descriptions
ner_dataset.xlsx: Excel dataset used by the project.
nlp name entity recog.ipynb: Notebook containing the project's analysis and NER workflow.
README.md: Documentation and instructions for running the project.

Installation and Setup

Follow these steps to set up the project on your computer.

Step 1: Install Python

Install Python from the official website:

https://www.python.org/downloads/

Check that Python is available:

bash
python --version

Step 2: Install Git

If Git is not installed, download it from:

https://git-scm.com/downloads

Verify the installation:

bash
git --version

Step 3: Clone the repository

Open your terminal and run:

bash
git clone https://github.com/salami24/Name-Entity-Recognition.git

Step 4: Navigate to the project directory
bash
cd Name-Entity-Recognition

Step 5: Create a virtual environment

A virtual environment helps isolate the project's dependencies.

Windows:

bash
python -m venv venv
venv\Scripts\activate


macOS or Linux:

bash
python3 -m venv venv
source venv/bin/activate

Step 6: Install Jupyter and the Excel reader

Install the basic tools required to open the notebook and read Excel files:

bash
python -m pip install --upgrade pip
python -m pip install notebook pandas openpyxl


The notebook may require additional libraries. Review its import statements and install the relevant dependencies before running all cells.

Running the Notebook

Step 1: Start Jupyter Notebook

From the repository directory, run:

bash
jupyter notebook


Your browser should open the Jupyter interface.

Step 2: Open the notebook

Select:

nlp name entity recog.ipynb

Step 3: Check the dataset path

Ensure that ner_dataset.xlsx is in the expected location.

If the notebook loads the file using a relative path, run Jupyter from the repository directory or update the path to match your setup.

Step 4: Execute the notebook

Run the cells sequentially, starting from the top.

Review the outputs and resolve any missing-package, file-path, or data-format errors before proceeding.

Step 5: Review the results

Inspect the generated outputs to understand how the notebook processes the dataset and identifies entities.

Depending on the implementation, the notebook may produce processed text, entity labels, visualizations, or evaluation results.

These outputs should be confirmed by executing the notebook.

 Understanding the Results

A typical NER workflow involves the following stages:

Data loading: Read the dataset into Python.
Data inspection: Examine the columns, data types, and sample records.
Text preparation: Prepare the text for the chosen NLP method.
Entity identification: Identify words and phrases representing named entities.
Entity classification: Assign entity labels where supported.
Result analysis: Inspect the extracted entities and evaluate the output where suitable.

The precise workflow depends on the code in the notebook.

Troubleshooting

1. ModuleNotFoundError

Install the missing library inside the active virtual environment:

bash
python -m pip install package-name


Replace package-name with the missing module's package name.

