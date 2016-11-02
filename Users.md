Users belong to a particular organization.  There are varying roles that a user can take from admin to company recruiter.  Any comment left for a student is tied to a User account

## API Overview
The following routes are supported for performing operations on the User entity.

[RegisterUser POST /admin](#RegisterUser)  
[BulkRegister POST /admin-collection](#BulkRegister)  
[GetUsers GET /admin/getusers/{Role}/{Organization}](#GetUsers)  
[GetStudents GET /student](#GetStudents)  
[UpdateUser PUT /admin}](#UpdateUser)
[DeleteUser DELETE /admin/{Id}](#DeleteUser)

## JSON Representation:

### <a name="UserStruct"></a>User Structure
A user contains sufficient information to be able to login and perform operations on behalf of an organization.
>	**_id** _int64_ Id reference  
	**name** _string_ Name  
	**email** _string_ Email address, used for authentication  
	**password** _string_ Account password, represented as "*********" when getting User(s)  
	**organization** _string_ Organization account belongs to  
	**Role** _string_ Role the account takes 
  
## API Reference
Note: to run in Postman, just take the information contained in the quotes of --data and paste in the body field.
### <a name="RegisterUser"></a>### RegisterUser
>	Registers a User to the database

#### URL Structure:
>	http://xtern-matching.appspot.com/admin

#### Example Request:
```bash
curl -X POST http://xtern-matching.appspot.com/admin \
--data '{"name": "Joe Smith",
         "email":"somewhere@gmail.com",
         "password":"admin1",
         "organization": "admin", 
         "role": "admin"}'
```

#### Returns
>	None

#### Errors

##### Bad Request 400:
>	Invalid User JSON formatting

##### Conflict 409:
>	User already exists in Datastore  

##### Internal Server Error 500:
>	Error executing query  
	Error hashing password  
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

### <a name="BulkRegister"></a>BulkRegister
### BulkRegister
>	Bulk Registers Users to the database

#### URL Structure:
>	xtern-matching.appspot.com/admin-collection

#### Example Request:
```bash
curl -X POST xtern-matching.appspot.com/admin-collection \
--data '[{"name": "Joe Smith", 
          "email":"somewhere@gmail.com",
          "password":"admin1", 
          "organization": "admin", 
          "role": "admin"}]'
```

#### Returns
>	None

#### Errors

##### Created 201:
>	An error occured when processing one of the Users  
	Some Users already exist

##### Accepted 202:
>	No new users added

##### Internal Server Error 500:
>	Invalid User JSON formatting  
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ  
	Error hashing password  
	Invalid structure for Datastore  
***
### <a name="GetUsers"></a>GetUsers
>	Gets Users that contain the proper Role and Organization

#### URL Structure:
>	xtern-matching.appspot.com/admin/getusers/{Role}/{Organization}

#### Example Request:
```bash
curl -X GET xtern-matching.appspot.com/admin/getusers/admin/init
```

#### Returns
>	User JSON Representation

##### Errors

###### Bad Request 400:
>	Missing or invalid Role or Organization in request

###### Internal Server Error 500:
>	Error executing query  
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ  

***
### <a name="UpdateUser"></a>UpdateUser
>	Updates a user in the database.  Uses the Id provided in the JSON request body to update the User.
	If the password is to remain the same, use "******" for the value

#### URL Structure:
>	xtern-matching.appspot.com/admin

#### Example Request:
```bash
curl -X PUT xtern-matching.appspot.com/admin \
--data '{"_id" : 6348855016685568, 
         "name": "Joe Smith",
	 "email":"somewhere-different@gmail.com", 
         "password":"admin1",
	 "organization": "admin", 
         "role":"admin"}'
```

#### Returns
>	None

#### Errors

##### Bad Request 400:
>	Invalid User JSON formatting

##### Internal Server Error 500:
>	Error hashing new password  
	Datastore ErrFieldMismatch if types do not agree of if data structure models differ  
***
### <a name="DeleteUser"></a>DeleteUser
>	Removes a User from the database

#### URL Structure:
> xtern-matching.appspot.com/admin/{Id}

#### Example Request:
```bash
curl -X DELETE xtern-matching.appspot.com/admin/6348855016685568
```

#### Returns
>	None

#### Errors

##### Bad Request 400:
>	Missing or invalid Id in request

##### Internal Server Error 500:
>	Error deleting User in Datastore
