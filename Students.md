Students are applicants in the Xtern recruiting process.  They contain all the necessary information required for viewing student information and comments related to them made by recruiters.

## API Overview
The following routes are supported for performing operations on the Student entity.

[CreateStudent POST /student](#CreateStudent)  
[GetStudent GET /student/{studentKey}](#GetStudent)  
[GetStudents GET /student](#GetStudents)  
[ExportStudents GET /student/export](#ExportStudents)  
[SetGrade PUT /student/{studentKey}/grade](#SetGrade)  
[SetStatus PUT /student/{studentKey}/status](#SetStatus)  
[(Deprecated) UpdateResume POST /student/{Id}](#UpdateResume)

## JSON Representation:

### Skill Structure:
Skills are categorized in order to provide filtering for a particular desired skill domain and to provide a color code for skills to make recruiting easier. 
>	**name** _string_ Language or skill name  
	**category** _string_ Category the language falls under

### Grade Structure:
Grades are given in the recruitment process to provide a ranking mechanism for Students.  Each Grade contains the key to the reviewer and the associated grade.
>	**reviewer** _int_ Id of the reviewer 
	**grade** _float_ Numeric value of assessment to control granularity

### Comment Structure:
>	**authorName** _string_ Author of Comment  
	**author** _int_ Id of the author
	**message** _string_ Content of comment  

### <a name="StudentStruct"></a>Student Structure:  
A Student contains all the information that was filled out during the application process.  The Student uses the Language, Grade and Comment structures for fields.
>	**_id** _int64_ Id reference   
	**firstName** _string_ First name  
	**lastName** _string_ Last name  
	**email** _string_ Email address  
	**university** _string_ University attended  
	**major** _string_ Student major  
	**gradYear** _string_ Expected graduation year  
	**workStatus** _string_ Current work status (Citizen, Visa, etc.)  
	**homeState** _string_ Home state  
	**gender** _string_ Gender  
	**skills** _List of(Skill)_ List of known programming languages and skills  
	**resume** _string_ Link to resume for retrieval  
	**linkedinUrl** _string_ Link to LinkedIn profile  
	**personalWebiteUrl** _string_ Link to personal website  
	**interests** _List of(string)_  List of job types student is interested in  
	**grade** _float_ Grade from reviewing the student  
        **reviewerGrades** _List of(Grade)_ Grades from reviewers of the student  
	**status** _string_ Current status in the Recruitment process  
  
## API Reference
Note: to run in Postman, just take the information contained in the quotes of --data and paste in the body field.
### <a name="CreateStudent"></a>CreateStudent
>	Takes an array of students and adds them to the database  

#### URL Structure:
>	(POST) xtern-matching.appspot.com/student

#### Example Request:
```bash
curl -X POST xtern-matching.appspot.com/student \
--data '[{
"firstName": "Darla", 
"lastName": "Leach", 
"email":"darlaleach@stockpost.com",
"university": "Rose-Hulman Institute of Technology", 
"major": "Computer Engineering",
"gradYear": "2017", 
"workStatus": "US Citizen", 
"homeState": "West Virginia", 
"gender": "female",
"languages": [{"name": "Hadoop", "category": "Database"}, 
              {"name": "Firebase", "category": "Database"}],
"resume": "", 
"githubUrl": "https://github.com/xniccum", 
"linkedinUrl": null, 
"personalWebiteUrl": null,
"interestedIn": ["Software Engineer- Middle-tier Dev.", "Product Management"], 
"interestedInEmail": "false",
"r1Grade": {"text": "C", "value": "2"}, 
"status": "Stage 1 Approved",
"comments": [{"author": "Yesenia Larsen", "group": "Xtern", "text": "Lorem ipsum ..."}]}]'
```
#### Returns  
>	None

#### Errors

###### Internal Server Error 500:
>	Invalid Student JSON formatting  
	Invalid structure for Datastore

***
### <a name="GetStudent"></a>GetStudent
>	Retrieves the requested Student by Id

#### URL Structure:
>	xtern-matching.appspot.com/student/{Id}

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/student/01234567
```

#### Returns
>	Student JSON representation.  See [Student data format](#StudentStruct) for more information. 

#### Errors

##### Bad Request 400:
>	Missing or invalid Id in request

##### Internal Server Error 500:
>	Datastore ErrFieldMismatch if types do not agree of if data structure models differ


***
### <a name="GetStudents"></a>GetStudents
>	Retrieves all Students in the database

#### URL Structure:
>	xtern-matching.appspot.com/student

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/student
```

#### Returns
>	List of Student JSON representations from entire dataset.  See [Student data format](#StudentStruct) for more information. 

#### Errors

##### Internal Server Error 500:
>	Datastore ErrFieldMismatch if types do not agree of if data structure models differ

***
### <a name="ExportStudents"></a>ExportStudents
>	Exports all students in the database to a csv file

#### URL Structure:
>	xtern-matching.appspot.com/student/export

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/student/export
```

#### Returns
>	students.csv : Exported list of students in CSV formatting 

#### Errors

##### Internal Server Error 500:
>	Datastore ErrFieldMismatch if types do not agree of if data structure models differ

***
### <a name="SetGrade"></a>SetGrade
>	Sets the Grade of a particular student

#### URL Structure:
>	xtern-matching.appspot.com/{studentKey}/grade

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/{studentKey}/grade
--data '[{grade : 5.0}]'
```

#### Returns
>	None

#### Errors

##### Internal Server Error 500:
>	Datastore ErrFieldMismatch if types do not agree of if data structure models differ

### <a name="SetStatus"></a>SetStatus
>	Sets the Status of a particular student

#### URL Structure:
>	xtern-matching.appspot.com/{studentKey}/status

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/{studentKey}/status
--data '[{status : "Accepted"}]'
```

#### Returns
>	None

#### Errors

##### Internal Server Error 500:
>	Datastore ErrFieldMismatch if types do not agree of if data structure models differ

***
### <a name="UpdateResume"></a>UpdateResume
>	(Deprecated) Updates the resume of a particular student

#### URL Structure:
>	xtern-matching.appspot.com/student/resume/{Id}

#### Example Request:
```bash
curl -X POST xtern-matching.appspot.com/student/resume/01234567	\
-F "file=@sample-resume.pdf"
```
#### Returns  
>	None

#### Errors

##### Forbidden 403:
>	Maximum alotted file size of 8Mb exceeded
	Missing or invalid Id in request

##### Internal Server Error 500:
>	No file included in multi-part form  
	Error creating storage bucket if nonexistent  
	Error adding resume to storage bucket  
	Error retrieving student  
	Error updating student  