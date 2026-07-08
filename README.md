# Automated REST API Testing Framework

A lightweight, robust API testing framework built to validate RESTful services. This project automates the verification of API endpoints, ensuring data integrity, correct HTTP status codes, and expected response times. 

## Features

- **Automated REST API Testing:** Streamlines the validation of API endpoints.
- **Status Code Validation:** Ensures endpoints return expected HTTP responses (e.g., 200 OK, 201 Created).
- **Data Structure Verification:** Confirms JSON response payloads contain all required fields and are not empty.
- **Performance Benchmarking:** Tests response times to ensure API efficiency.
- **Comprehensive Reporting:** Automatically generates detailed, interactive HTML reports of test executions.

## Tech Stack

- **Language:** Python 3
- **Framework:** PyTest
- **HTTP Client:** Requests
- **Reporting:** Pytest-HTML

## Tested Endpoints

The current test suite covers:
- `Posts`: Status validation and POST request creation.
- `Users`: Status validation, data population checks, required field verification, and response time metrics.

## Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [your-repository-url]
   cd [your-repository-name]