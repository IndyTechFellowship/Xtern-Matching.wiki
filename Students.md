Students are applicants in the Xtern recruiting process.  They contain all the necessary information required for viewing student information and comments related to them made by recruiters.

## API Overview
The following routes are supported for performing operations on the Student entity.

[CreateStudent POST /student](#CreateStudent)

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

### Student Structure:  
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

### <a name="CreateStudent"></a>CreateStudent
>	Takes an array of students and adds them to the database  

#### URL Structure:
>	xtern-matching.appspot.com/student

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
              {"name": "Hadoop", "category": "Database"}],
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