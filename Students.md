Students are applicants in the Xtern recruiting process.  They contain all the necessary information required for viewing student information and comments related to them made by recruiters.

## API Overview
The following routes are supported for performing operations on the Student entity.

[CreateStudent POST /student](#CreateStudent)  
[GetStudent GET /student/{Id}](#GetStudent)  
[GetStudents GET /student](#GetStudents)  
[UpdateResume POST /student/{Id}](#UpdateResume)

## JSON Representation:

### Language Structure:
Languages and skills are categorized in order to provide filtering for a particular desired skill domain and to provide a color code for skills to make recruiting easier. 
>	**name** _string_ Language or skill name  
	**category** _string_ Category the language falls under

### Grade Structure:
Grades are given in the recruitment process to provide a ranking mechanism for Students.  To allow for different grading schemes such as a letter grade, there is a text representation that correlates to a numeric value.
>	**text** _string_ Text representation of the grade  
	**value** _string_ Numeric value of assessment to control granularity

### Comment Structure:
>	**author** _string_ Author of Comment  
	**group** _string_ Group author belongs to  
	**text** _string_ Content of comment  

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
	**languages** _List of(Language)_ List of known programming languages and skills  
	**resume** _string_ Link to resume for retrieval  
	**linkedinUrl** _string_ Link to LinkedIn profile  
	**personalWebiteUrl** _string_ Link to personal website  
	**interestedIn** _List of(string)_  List of job types student is interested in  
	**interestedInEmail** _string_ True or false: if student is interested in receiving emails  
	**r1Grade** _Grade_ Grade from reviewing the student  
	**status** _string_ Current status in the Recruitment process  
	**comments** _List of(Comment)_ Comments made on student  
  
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
### <a name="UpdateResume"></a>UpdateResume
>	Updates the resume of a particular student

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