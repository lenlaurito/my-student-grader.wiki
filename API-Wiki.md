# My Student Grader Wiki
## Table of Contents
- **[Student](#student)**
  - View all Students
  - [View Student](#view-student)
  - [Create Student](#create-student)
  - Update Student
  - Delete Student
  - Student Response Body
- Grade
  - View All Grades of Student
  - Create Grade for Student
  - Update Grade of Student
  - Delete Grade of Student

### Student

#### View all Students
##### Request
GET: `/api/v1/student`

##### Response
HTTP Status: `200 OK`

Response Body: [Student Response Body](#student-response-body)

#### Create Student
##### Request
POST: `/api/v1/student`

###### Request Body
```json
{
  "name": "John",
  "age": 18,
  "gender": "MALE"
}
```

| name                    | description                                          | required | type   |
|-------------------------|------------------------------------------------------|----------|------- |
| name               | Name of the student               | true     | String|
| age | Age of the student| true     | Integer     |
| gender | Gender of the student. Possible values are: MALE, FEMALE | true     | String     |

##### Response
HTTP Status: `201 OK`

Response Body: [Student Response Body](#student-response-body)

#### Student Response Body
```json
{
  "id": 1,
  "name": "John",
  "age": 18,
  "gender": "MALE"
}
```

| name           | description                                     |
|----------------|-------------------------------------------------|
| id             | The id of the student.                          |
| name           | The name of the student.                        |
| age            | The age of the student.                         |
| gender         | The gender of the student. Possible values: "FEMALE", "MALE" |

