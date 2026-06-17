# API Testing Project - JSONPlaceholder

## Project Overview
This project was completed to practice API testing using Postman. The main purpose of this project is to test different HTTP methods and validate API responses using a free fake REST API called JSONPlaceholder.

## Application Tested
JSONPlaceholder Fake REST API

## Base URL
https://jsonplaceholder.typicode.com

## Tool Used
- Postman
- Microsoft Excel
- GitHub

## Testing Type
- API Testing
- Functional Testing
- Positive Testing
- Negative Testing

## HTTP Methods Tested
- GET
- POST
- PUT
- PATCH
- DELETE

## API Endpoints Tested
| Method | Endpoint    | Description                       |
|--------|-------------|-----------------------------------|
| GET    | /posts      | Retrieve all posts                |
| GET    | /posts/1    | Retrieve a single post            |
| GET    | /posts/9999 | Validate invalid post ID          |
| POST   | /posts      | Create a new post                 |
| PUT    | /posts/1    | Fully update an existing post     |
| PATCH  | /posts/1    | Partially update an existing post |
| DELETE | /posts/1    | Delete an existing post           |

## Test Case Summary
| Total Test Cases | Passed | Failed |
|------------------|--------|--------|
|         7        |   7    |    0   |

## Project Files
- `Test_Cases.xlsx` - API test cases with expected and actual results
- `Test_Summary_Report.md` - Summary of test execution
- `Postman_Collection/` - Exported Postman collection
- `Screenshots/` - Screenshots of executed API requests

## What I Learned
Through this project, I practiced:
- Creating and saving API requests in Postman
- Testing GET, POST, PUT, PATCH, and DELETE requests
- Validating HTTP status codes such as 200, 201, and 404
- Writing API test cases
- Preparing QA documentation
- Exporting a Postman collection for project submission

## Project Status
Completed