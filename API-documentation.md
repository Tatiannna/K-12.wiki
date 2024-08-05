# Introduction
This document instructs on how to interact with the API's to manage and retrieve data. The API follows RESTful principles and uses JSON for data exchange.

## Endpoints

### Assessments Feature

- endpoint: '/assessments'
- Method: POST
- Description: Generate a new assessment based on grade level and area of subject.
- Request Example:

```
POST /assessments 
Content-Type: application/json

{
   "grade_level": 1,
   "subject": math,
}
```





