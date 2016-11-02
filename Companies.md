Companies are entities that can recruit and browse Students.  They have the ability to make a preference list of who they would like to interview.

## API Overview
The following routes are supported for performing operations on the Company entity.

[CreateCompany POST /company](#CreateCompany)  
[GetCompany GET /company/{Id}](#GetCompany)  
[GetCurrentCompany GET /company/getCurrentCompany](#GetCurrentCompany)  
[AddStudent POST company/addStudent](#AddStudent)  
[RemoveStudent POST /company/removeStudent}](#RemoveStudent)  
[SwitchStudents POST /company/switchStudents](#SwitchStudents)  

## JSON Representation:

### <a name="CompanyStruct"></a>Company Structure:
>	**_id** _int64_ Id reference  
	**name** _string_ Name of Company   
	**studentIds** _List of(int64)_ List of Students the company is interested in recruiting.  Order pertains to preference.

  
## API Reference
Note: to run in Postman, just take the information contained in the quotes of --data and paste in the body field.
### <a name="CreateCompany"></a>CreateCompany
>	Adds Companies to the database

#### URL Structure:
>	xtern-matching.appspot.com/company

#### Example Request:
```bash
curl -X POST xtern-matching.appspot.com/company/addStudent \
--data '[{"name": "Test Company","studentIds": [6296903092273152, 5171003185430528, 5733953138851840]}]'
```
#### Returns
>	None

#### Errors

##### Internal Server Error 500:
>	Invalid Company JSON formatting  
	Invalid structure for Datastore

***

### <a name="GetCompany"></a>GetCompany
>	Gets the Company requested by Id

#### URL Structure:
>	xtern-matching.appspot.com/company/{Id}

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/company/5066549580791808
```

#### Returns
>	Company JSON Representation

#### Errors

##### Bad Request 400:
>	Missing or Invalid Id in request  

##### Internal Server Error 500:
>	Datastore ErrFieldMismatch if types do not agree of if data structure models differ

***

### <a name="GetCurrentCompany"></a>GetCurrentCompany
>	Gets the current Company in according to Company login credentials

#### URL Structure:
>	xtern-matching.appspot.com/company/getCurrentCompany/

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/company/getCurrentCompany
```

#### Returns
>	Company JSON Representation

#### Errors

##### Internal Server Error 500:
>	Missing Id in request  
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ  

  
***

### <a name="AddStudent"></a>AddStudent
>	Adds a student to a given company

#### URL Structure:
>	xtern-matching.appspot.com/company/addStudent

#### Example Request:
```bash
curl xtern-matching.appspot.com/company/addStudent \
--data '{"studentId": 5733953138851840}'
```
#### Returns  
>	None

#### Errors

##### Internal Server Error 500:
>	Error decoding body into map
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ


### <a name="RemoveStudent"></a>RemoveStudent
>	Removes a Student from a given Company

#### URL Structure:
>	xtern-matching.appspot.com/company/removeStudent

#### Example Request:
```bash
curl xtern-matching.appspot.com/company/removeStudent \
--data '{"studentId": 5733953138851840}'
```
#### Returns
>	None

#### Errors

##### Internal Server Error 500:
>	Error decoding body into map  
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ

***

### <a name="SwitchStudents"></a>SwitchStudents
>	Switches two students in a preference list in a given company

#### URL Structure:
>	xtern-matching.appspot.com/company/switchStudents

#### Example Request:
```bash
curl xtern-matching.appspot.com/company/switchStudents \
--data '{"student1Id": 5733953138851840, "student2Id": 5733953138851841}'
```

#### Returns
>	None

#### Errors

##### Internal Server Error 500:
>	Error decoding body into map
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ
