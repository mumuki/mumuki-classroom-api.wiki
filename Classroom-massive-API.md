# Massive Classroom API

El dominio a cual realizar los request es `https://classroom-api.mumuki.io`.

* [Massive](#massive)
  * [Create Students](#create-students)
  * [Retrive Course Progress](#retrive-course-progress)
  * [Detach Student from Course](#detach-student-from-course)
  * [Attach Student to a Course](#attach-student-to-a-course)
  * [Add Student to a Exam](#add-student-to-a-exam)

## Massive

Los endpoints masivos adminten lotes de hasta `100` estudiantes. Si hay más de estos en el request,
se procesarán solamente los primero `100`. Indicando en la respuesta cuáles y cuántos fueron procesados.

### Create Students 

#### POST `/{organization}/api/courses/{course}/massive/students`

+ Request

    + Headers

            Authorization: Bearer 0123456789ABCDEF
            Content-Type: application/json

    + Body

            {
                "students": [
                    { 
                      "first_name": "John", 
                      "last_name": "Doe", 
                      "email": "john.doe@gmail.com" 
                    },
                    { 
                      "first_name": "Jane", 
                      "last_name": "Doe", 
                      "email": "jane.doe@gmail.com"
                    }
                ]
            }

+ Response 200 (application/json)

            {
                "status": "created",
                "processed_count": 2,
                "processed": [
                    { 
                      "first_name": "John", 
                      "last_name": "Doe", 
                      "email": "john.doe@gmail.com" 
                    },
                    { 
                      "first_name": "Jane", 
                      "last_name": "Doe", 
                      "email": "jane.doe@gmail.com"
                    }
                ]
            }

+ Response 400 (application/json)

            {
                "existent_students": [
                    { 
                      "first_name": "John", 
                      "last_name": "Doe", 
                      "email": "john.doe@gmail.com" 
                    },
                    { 
                      "first_name": "Jane", 
                      "last_name": "Doe", 
                      "email": "jane.doe@gmail.com"
                    }
                ]
            }

### Retrive Course Progress 

#### GET `/{organization}/api/courses/{course}/massive/students?page={n}`

+ Request

    + Headers

            Authorization: Bearer 0123456789ABCDEF

+ Response 200 (application/json)

            {
                "page": 11,
                "total_pages": 11,
                "total_results": 1003,
                "total_page_results": 3
                "guide_students_progress": [
                    {
                        "student": "jane.doe@gmail.com",
                        "guide": "mumumkiproject/mumuki-guide-gobstones-primeros-programas",
                        "progress": {
                            "organization": "{organizacion}",
                            "course": "{organizacion}/{curso}",
                            "exercise":{
                                "eid": 1,
                                "name": "Limpiar celda",
                                "number": 13
                            },
                            "submission": {
                                "content": "",
                                "expectation_results":[],
                                "feedback": "",
                                "result": "",
                                "sid": "12345678901234567890",
                                "status": "passed",
                                "submissions_count": 0,
                                "test_results":[]
                            },
                            "stats": {
                                "passed": 13,
                                "passed_with_warnings": 0,
                                "failed": 0
                            },
                        }
                    },
                    { 
                      "student": "jane.doe@gmail.com",
                      "guide": "mumumkiproject/mumuki-guide-gobstones-variables",
                        "progress": {
                            "organization": "{organizacion}",
                            "course": "{organizacion}/{curso}",
                            "exercise":{
                                "eid": 78,
                                "name": "Var y able",
                                "number": 15
                            },
                            "submission": {
                                "content": "",
                                "expectation_results":[],
                                "feedback": "",
                                "result": "",
                                "sid": "12345678900987654321",
                                "status": "passed",
                                "submissions_count": 0,
                                "test_results":[]
                            },
                            "stats": {
                                "passed": 1,
                                "passed_with_warnings": 8,
                                "failed": 2
                            },
                        }
                    },
                    { 
                      "student": "john.doe@gmail.com",
                      "guide": "mumumkiproject/mumuki-guide-gobstones-variables",
                        "progress": {
                            "organization": "{organizacion}",
                            "course": "{organizacion}/{curso}",
                            "exercise":{
                                "eid": 77,
                                "name": "Mas variables",
                                "number": 14
                            },
                            "submission": {
                                "content": "",
                                "expectation_results":[],
                                "feedback": "",
                                "result": "",
                                "sid": "abcdefabcdefabcedfabcdef",
                                "status": "passed",
                                "submissions_count": 0,
                                "test_results":[]
                            },
                            "stats": {
                                "passed": 1,
                                "passed_with_warnings": 0,
                                "failed": 12
                            },
                        }
                    },
                ]
            }

### Detach Student from Course 

#### POST `/{organization}/api/courses/{course}/massive/students/detach`

+ Request

    + Headers

            Authorization: Bearer 0123456789ABCDEF
            Content-Type: application/json

    + Body

            {
                "uids": [
                    "john.doe@gmail.com", 
                    "jane.doe@gmail.com"
                ]
            }

+ Response 200 (application/json)

            {
                "status": "updated",
                "processed_count": 2,
                "processed": [
                    "john.doe@gmail.com",
                    "jane.doe@gmail.com"
                ]
            }

### Attach Student to a Course 

#### POST `/{organization}/api/courses/{course}/massive/students/attach`

+ Request

    + Headers

            Authorization: Bearer 0123456789ABCDEF
            Content-Type: application/json

    + Body

            {
                "uids": [
                    "john.doe@gmail.com", 
                    "jane.doe@gmail.com"
                ]
            }

+ Response 200 (application/json)

            {
                "status": "updated",
                "processed_count": 2,
                "processed": [
                    "john.doe@gmail.com",
                    "jane.doe@gmail.com"
                ]
            }

### Add Student to a Exam 

#### POST `/{organization}/api/courses/{course}/massive/{examid}/students`

+ Request

    + Headers

            Authorization: Bearer 0123456789ABCDEF
            Content-Type: application/json

    + Body

            {
                "uids": [
                    "john.doe@gmail.com", 
                    "jane.doe@gmail.com"
                ]
            }

+ Response 200 (application/json)

            {
                "eid": "{examid}",
                "status": "updated",
                "processed_count": 2,
                "processed": [
                    "john.doe@gmail.com",
                    "jane.doe@gmail.com"
                ]
            }

