Organizations are entities that can recruit and browse Students.  They have the ability to make a preference list of who they would like to interview.

## API Overview
The following routes are supported for performing operations on the Organization entity.

[CreateOrganization POST /organization](#CreateOrganization)  
[GetOrganizationStudents GET /organization/students](#GetOrganizationStudents)  
[GetCurrentOrganization GET /organization/current](#GetCurrentOrganization)  
[AddStudent POST organization/addStudent](#AddStudent)  
[RemoveStudent POST /organization/removeStudent](#RemoveStudent)  
[SwitchStudents POST /organization/switchStudents](#SwitchStudents)  

## JSON Representation:

### <a name="OrganizationStruct"></a>Organization Structure:
>	**name** _string_ Name of Organization   
	**studentIds** _List of(int64)_ List of Students the Organization is interested in recruiting.  Order pertains to preference.

  
## API Reference
Note: to run in Postman, just take the information contained in the quotes of --data and paste in the body field.
### <a name="CreateOrganization"></a>CreateOrganization
>	Adds Companies to the database

#### URL Structure:
>	xtern-matching.appspot.com/organization

#### Example Request:
```bash
curl -X POST xtern-matching.appspot.com/organization \
--data '[{"name": "Test Company"}]'
```
#### Returns
>	None

#### Errors

##### Internal Server Error 500:
>	Invalid Organization JSON formatting  
	Invalid structure for Datastore

***

### <a name="GetOrganizationStudents"></a>GetOrganizationStudents
>	Gets the Students in the wishlist for a particular organization

#### URL Structure:
>	xtern-matching.appspot.com/organization/students

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/organization/
--data '{"org" : 5066549580791808}'
```

#### Returns
>	{"keys" : _List of(int64 <Student keys>)_, "students" : _List of(Student)_}

#### Errors

##### Bad Request 400:
>	Missing or Invalid Id in request  

##### Internal Server Error 500:
>	Datastore ErrFieldMismatch if types do not agree of if data structure models differ

***

### <a name="GetCurrentOrganization"></a>GetCurrentOrganization
>	Gets the current Organization in according to Organization login credentials

#### URL Structure:
>	xtern-matching.appspot.com/organization/current

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/organization/current
```

#### Returns
>	Organization JSON Representation

#### Errors

##### Internal Server Error 500:
>	Missing Id in request  
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ  

  
***

### <a name="AddStudent"></a>AddStudent
>	Adds a student to a given Organization

#### URL Structure:
>	xtern-matching.appspot.com/organization/addStudent

#### Example Request:
```bash
curl xtern-matching.appspot.com/organization/addStudent \
--data '{"studentId": 5733953138851840}'
```
#### Returns  
>	None

#### Errors

##### Internal Server Error 500:
>	Error decoding body into map
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ


### <a name="RemoveStudent"></a>RemoveStudent
>	Removes a Student from a given Organization

#### URL Structure:
>	xtern-matching.appspot.com/organization/removeStudent

#### Example Request:
```bash
curl xtern-matching.appspot.com/organization/removeStudent \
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
>	Switches two students in a preference list in a given Organization

#### URL Structure:
>	xtern-matching.appspot.com/organization/switchStudents

#### Example Request:
```bash
curl xtern-matching.appspot.com/organization/switchStudents \
--data '{"student1Id": 5733953138851840, "student2Id": 5733953138851841}'
```

#### Returns
>	None

#### Errors

##### Internal Server Error 500:
>	Error decoding body into map
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ
