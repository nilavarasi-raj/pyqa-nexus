
# PyQA Nexus

[![PyQA Nexus CI](https://github.com/nilavarasi-raj/pyqa-nexus/actions/workflows/playwright-tests.yml/badge.svg)](https://github.com/nilavarasi-raj/pyqa-nexus/actions/workflows/playwright-tests.yml)



### Python Playwright Test Automation Framework

PyQA Nexus is a Python-based UI automation framework
developed using Playwright, Pytest, and the Page Object
Model (POM) design pattern.

The project automates key user workflows of the
SauceDemo e-commerce application.


## Framework Highlights

- 15 automated test executions using Playwright with Python
- Page Object Model (POM) architecture
- Data-driven testing with Pytest parametrization
- Positive and negative test coverage
- Login, Products, Cart and Checkout workflows
- HTML test reporting using pytest-html
- Failure screenshots and Playwright traces
- Automated CI/CD with GitHub Actions
- Successfully executed on Windows (Edge) and GitHub Actions (Linux Chromium)


## Tech Stack

- Python 3.13
- Playwright
- Pytest
- Page Object Model (POM)
- pytest-html
- Microsoft Edge
- Data-Driven Testing (Pytest Parametrize)

## Application Under Test

https://www.saucedemo.com/

## Test Coverage


## Test Coverage

| Module   | Test Executions | Coverage |
|----------|----------------:|----------|
| Login    | 6               | Valid login, locked-out user, required fields, data-driven invalid credentials |
| Products | 4               | Product visibility, price sorting (low/high), name sorting (A–Z) |
| Cart     | 3               | Add product, remove product, add multiple products |
| Checkout | 2               | Mandatory field validation, successful checkout |
|**Total** | **15**          | **15 automated test executions** |


## Project Structure

```text

pyqa-nexus/
├── .github/
│   └── workflows/
│       └── playwright-tests.yml
├── pages/
│   ├── login_page.py
│   ├── products_page.py
│   ├── cart_page.py
│   └── checkout_page.py
├── tests/
│   ├── test_login.py
│   ├── test_products.py
│   ├── test_cart.py
│   └── test_checkout.py
├── requirements.txt
├── .gitignore
└── README.md

```

## Installation

Clone the repository:

    git clone https://github.com/nilavarasi-raj/pyqa-nexus.git

Navigate to the project:

    cd pyqa-nexus

Create virtual environment:

    python -m venv .venv

Activate virtual environment (PowerShell):

    .venv\Scripts\Activate.ps1

Install dependencies:

    python -m pip install -r requirements.txt

Install Playwright Chromium:

    python -m playwright install chromium

## Test Execution

Run all tests:

    python -m pytest tests/ -v

Run with Microsoft Edge:

    python -m pytest tests/ --browser-channel msedge --headed -v

## HTML Reporting

Generate HTML report:

    python -m pytest tests/ --browser-channel msedge -v --html=report.html --self-contained-html

Open report:

    start report.html

## Current Execution Results

- Total Test Executions: 15
- Passed: 15
- Failed: 0
- Pass Rate: 100%
- Execution Time: 20.74 seconds
- Browser: Microsoft Edge


## CI/CD Execution

- Platform: GitHub Actions (Ubuntu)
- Browser: Chromium (Headless)
- Total Test Executions: 15
- Passed: 15
- Failed: 0
- HTML Report: Available as a GitHub Actions artifact
- Failure Evidence: Screenshots and Playwright traces retained on failure

[View CI Execution Results](https://github.com/nilavarasi-raj/pyqa-nexus/actions)


## Future Enhancements

- Additional test scenarios
- Allure reporting
- Cross-browser execution
- Parallel test execution
- External test data management


## Author

Nilavarasi Raj
