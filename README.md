# Restful-Booker-API-Testing-Automation-Testing
API testing and automation project using Postman and Newman to validate RESTful Booker API endpoints, execute automated tests, and generate HTML reports.
# Restful Booker API Testing & Automation

![Postman](https://img.shields.io/badge/API%20Testing-Postman-orange?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Automation-Newman-brightgreen)
![REST API](https://img.shields.io/badge/API-REST-blue)
![JSON](https://img.shields.io/badge/Data-JSON-black?logo=json)
![GitHub](https://img.shields.io/badge/Platform-GitHub-black?logo=github)

## Project Overview

This project focuses on API Testing and Automation using Postman and Newman. It includes API collections, environment configurations, automated test execution, JSON files, and HTML test reports.

The main objective is to validate API functionality, execute automated API tests, and generate test reports for analyzing test results.

## Tools & Technologies

- Postman
- Newman
- JSON
- REST API
- HTML Reports

## Project Structure

```text
Restful-Booker/
│
├── API Automation with Runner Test/
├── API Collection/
├── Environment/
├── JsonFile/
├── newman/
├── HTML_REPORT
│
└── README.md
```

## Project Screenshots

Add screenshots of your API testing activities here.

<!-- Add your actual screenshot paths below -->

### Postman API Collection

![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/fca08597c3770c2a22f941077d18d718263f94c7/API%20Collection/BookingID.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/24f08da983fbe2be9124a581e7d0db8f12ff4be7/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193054.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/24f08da983fbe2be9124a581e7d0db8f12ff4be7/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193113.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/24f08da983fbe2be9124a581e7d0db8f12ff4be7/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193147.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/24f08da983fbe2be9124a581e7d0db8f12ff4be7/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193228.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/24f08da983fbe2be9124a581e7d0db8f12ff4be7/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193258.png)
### Environment 

![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/Environment/BookingEnvironment.png)


# API Automation With Runner 

![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/API%20AutoMation%20with%20Runner%20Test/BookingID.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193054.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193113.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193147.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193228.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/API%20AutoMation%20with%20Runner%20Test/Screenshot%202026-11-22%20193258.png)


### Newman HTML Report

![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/newman/Screenshot%202026-11-23%20140537.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/newman/Screenshot%202026-11-23%20140551.png)
![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/e99affb9ae2b044dc106364ec48eba2be496461a/HTML%20REPORT.png)

## API Reference

This project uses the **Restful Booker API** for practicing API Testing and Automation.

**Base URL:**
```text
https://restful-booker.herokuapp.com
```

### Available API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/ping` | Health Check |
| POST | `/auth` | Create Authentication Token |
| GET | `/booking` | Get All Booking IDs |
| GET | `/booking/{id}` | Get Booking Details |
| POST | `/booking` | Create New Booking |
| PUT | `/booking/{id}` | Update Existing Booking |
| PATCH | `/booking/{id}` | Partially Update Booking |
| DELETE | `/booking/{id}` | Delete Booking |

### Authentication

**Create Token**

![image alt](https://github.com/muhaiminur-rahman-raj/Restful-Booker-API-Testing-Automation-Testing/blob/b5fe142042df598594de62b29130b3f68837846a/API%20Collection/CreateToken.png)

### Booking Request Example

**Create Booking**

- Method: POST
- Endpoint: `/booking`

```json
{
  "firstname": "Jim",
  "lastname": "Brown",
  "totalprice": 111,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-01-01",
    "checkout": "2026-01-10"
  },
  "additionalneeds": "Breakfast"
}
```

### Authentication Requirements

The following operations require authentication:

- PUT `/booking/{id}`
- PATCH `/booking/{id}`
- DELETE `/booking/{id}`

Authentication methods:
- Token-based Authentication (Cookie)
- Basic Authentication

### Response Validation

- HTTP Status Code Validation
- Response Body Validation
- JSON Data Validation
- Response Header Validation
- Response Time Validation
- Authentication Validation

### API Documentation

[Restful Booker Official API Documentation](https://restful-booker.herokuapp.com/apidoc/)

## Appendix

This section contains additional project resources and supporting documentation.

### Project Resources

- **Postman Collection:** API requests used for testing.
- **Environment Files:** Environment variables and configurations.
- **JSON Files:** Test data and JSON configurations.
- **Newman:** Command-line execution of Postman collections.
- **HTML Report:** Visual summary of API test execution results.

### Supporting Documentation

- [Restful Booker API Documentation](https://restful-booker.herokuapp.com/apidoc/)
- [Postman Documentation](https://learning.postman.com/docs/)
- [Newman Documentation](https://github.com/postmanlabs/newman)

### Additional Notes

- This project was developed for learning and practical implementation of API Testing.
- Postman was used to create and execute API requests.
- Newman was used for automated collection execution.
- HTML reports were generated to review test execution results.

## Acknowledgements

I would like to express my sincere gratitude to everyone who supported and guided me throughout this API Testing and Automation project.

Special thanks to the developers of **Postman and Newman** for providing powerful tools that helped me practice API testing, automate test execution, and generate HTML reports.

I would also like to thank my mentors and learning resources for helping me improve my practical knowledge of API Testing and Software Quality Assurance (SQA).

This project has been a valuable learning experience in understanding API validation, test automation, and reporting.

## Authors

**Muhaiminur Rahman Raj**

- Role: API Testing & Automation
- GitHub: [muhaiminur-rahman-raj](https://github.com/muhaiminur-rahman-raj)
- Project: Restful Booker API Testing & Automation

This project was developed as part of my learning journey in Software Quality Assurance (SQA), focusing on API Testing and Automation.
