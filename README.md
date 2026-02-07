# EVOASTRA-MINI-PROJECT
Evoastra Mini-Project: Web Scraping with Playwright
This project demonstrates a robust web scraping solution using the Playwright library in a Python environment. It is designed to handle modern, dynamic websites by automating a browser instance to fetch and process data.

Table of Contents
Prerequisites

Installation

Project Structure

Usage

Key Features

Prerequisites
To run this notebook, you need:

Python 3.x

Jupyter Notebook or Google Colab

Basic understanding of CSS selectors and HTML structure

Installation
The project requires several libraries and system dependencies to run correctly, particularly for the Playwright browser automation.

1. Install Python Libraries
Bash
pip install playwright
2. Install Browser Binaries
Playwright requires specific browser binaries (Chromium, Firefox, WebKit) to operate:

Bash
playwright install
3. Install System Dependencies
If you are running this in a Linux environment (like Google Colab), you must install the following system libraries to support the browser GUI:

Bash
apt-get update && apt-get install -y libxcomposite1 libgtk-3-0 libatk1.0-0
Project Structure
Import Section: Loads necessary libraries like playwright for automation.

Setup: Configures the browser environment and handles the installation of necessary binaries.

Scraping Logic: (Contained in subsequent cells) Implements the logic to navigate to target URLs and extract specific data points.

Usage
Open the Evoastra_MiniProject_Webscraping.ipynb notebook in your preferred environment.

Execute the first cell to install all necessary dependencies and browser binaries.

Follow the code comments to input your target URL and define the data fields you wish to extract.

Key Features
Dynamic Content Handling: Uses Playwright to interact with pages that require JavaScript rendering.

Multi-Browser Support: Capable of running headless or headed sessions in Chromium, Firefox, and WebKit.

Automated Setup: Includes built-in scripts to manage browser installations and system-level dependencies.
