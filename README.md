# Content

This repository contains examples of n8n automation templates including workflow evaluation, calendar assistant, financial analyst, tool agents, and video generation.

## Table of Content

**Workflow evaluation**
- Evaluation.json: Classifying research papers in categories and evaluating the precision and token usage.

**Calendar Assistant**
- Google Calendar.json: Connect to your Google calendar and add, retrieve and delete events based on your chat entries.

**Financial Analyst**
- Financial Analyst.json: Gather the latest Market news from 10 different rss feeds and give you a sentiment analysis focused on the stock, cryptocurrency or asset class from your chat entries.

**Tool Agents**
- Tools.json: Use differents tools to answer the questions you entered in the chat session.

**Video Generation**
- Yeti by Veo3.json: Create a short video of the Yeti based on your scenario. It divides you scenario in 6 scenses that are then aggregated to compose the final short.

## How to Use This Code Repository

### Requirements

All files have been tested using n8n v1.106.3.
Depending on the template, you will require:
- an openAI API key
- a google VEO3 API key
- a google account 


### Step 1: Choose your workflow

Download the json file of you interest

### Step 2: Import the files

- Launch n8n locally and connect to your n8n account or connect directly to your online n8n account
- click on the "Create Workflow" button
- click on the '...' link on the top right of the window
- choose 'Import from file' in the menu
- select the downloaded file
- click Select 

for the 'Evaluation.json' template:
- create a shhet file in your Google Drive and import or paste the content from the 'Classification - Results.csv' file in the data folder in this repo. Do not forget to split the csv data into columns if necessary.

### Step 3: Condfigure the Workflow

Depending on the workflow, you will have to:
- in 'openAI chat toolbox'/'model': 'create new credential' in 'Credential to connect with', using your openAI API
- in 'Edit Fields': modify the prompts, file path or VEO3 api key
- in 'Create/Retireve/Delete Events': 'create new credential' in 'Credential to connect with', using your Google account and choose your email address in 'Calendar/From list'
- in 'When fetching a dataset row' and 'Set Outputs': 'create new credential' in 'Credential to connect with', using your Google drive account and choose the Document and Sheet containing the dataset from the 'Classification - Results.csv' file in the data folder in this repo. 
