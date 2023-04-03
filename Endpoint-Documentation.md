# API Data Types

### CredentialsDto
``` javascript
{
  username: string,
  password: string
}
```

### ProfileDto
``` javascript
{
  firstname: string,
  lastname: string,
  email:string,
  phone: string
}
```

### BasicUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  admin: boolean,
  active: boolean,
  status: string
}
```

### FullUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  admin: boolean,
  active: boolean,
  status: string,
  companies: [CompanyDto],
  teams: [TeamDto]
}
```

### UserRequestDto
``` javascript
{
  credentials: CredentialsDto,
  profile: ProfileDto,
  admin: boolean,
}
```

### UserAddRequestDto
``` javascript
{
  user: UserRequestDto,
  credentials: CredentialsDto
}
```

### TeamDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  teammates: [BasicUserDto]
}
```

### TeamRequestDto
``` javascript
{
  name: string,
  description: string,
  teammates: [BasicUserDto],
  projects: [ProjectRequestDto],
  credentials: CredentialsDto
}
```

### CompanyDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  teams: [TeamDto],
  employees: [BasicUserDto]
}
```

### AnnouncementDto
``` javascript
{
  id: long,
  date: timestamp,
  title: string,
  message: string,
  author: BasicUserDto
}
```

### AnnouncementRequestDto
``` javascript
{
  credentials: CredentialsDto,
  title: string,
  message: string,
  companyId: long
}
```

### ProjectResponseDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  active: boolean,
  deleted: boolean,
  team: TeamDto
}
```

### ProjectRequestDto
``` javascript
{
  name: string,
  description: string,
  active: boolean,
  team: TeamDto,
  credentials: CredentialsDto
}
```

---

# API Endpoints

### `POST /users/login`
Logs a user into the application. If any required fields are missing or the `credentials` passed in do not match those of an active user in the database, an error should be sent in lieu of a response.

#### Request
``` javascript
'CredentialsDto'
```

#### Response
``` javascript
'FullUserDto'
```

### `PATCH /users/{id}`
Updates a user of the id in url to contain values passed in request body. If the `credentials` passed in do not match those of an active user in the database, an error should be sent in lieu of a response. Email is expected to contain '@' and '.' symbols (name@email.com) and will return an error otherwise. Phone number expects a string of 10 numbers without formatting (1234567890). Passing a string shorter than 10 will return an error and passing in formatting could result in unexpected values. 

#### Request
``` javascript
'UserAddRequestDto'
```

#### Response
``` javascript
'FullUserDto'
```

### `POST /users/{companyId}`
Creates a new user and returns a BasicUserDto. If `username` is already in use, returns an error. If the `credentials` passed in do not match those of an active user in the database, returns an error. If requesting user is not an admin, returns an error. A username and password for the new user are required fields and will return an error if not present. Email is expected to contain '@' and '.' symbols (name@email.com) and will return an error otherwise. Phone number expects a string of 10 numbers without formatting (1234567890), passing a string shorter than 10 will return an error and passing in formatting could result in unexpected values. 

#### Request
``` javascript
'UserAddRequestDto'
```

#### Response
``` javascript
'BasicUserDto'
```

### `DELETE /users/{id}`
Deletes the user with the specified ID. If the `credentials` passed in do not match those of the author or an admin, returns an error. If the user id passed in does not match those of an active user in the database, returns an error.

#### Request
``` javascript
'CredentialsDto'
```

#### Response
``` javascript
'FullUserDto'
```

### `GET /company/{id}/users`
Retrieves a list of all active users that work for the given company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['FullUserDto']
```

### `GET /company/{id}/announcements`
Retrieves a list of all non-deleted announcements for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['AnnouncementDto']
```

### `GET /company/{id}/teams`
Retrieves a list of all non-deleted teams for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['TeamDto']
```

### `GET /company/{id}/teams/{id}/projects`
Retrieves a list of all non-deleted projects for the provided company's team. If the company id or team id provided do not match an active company or team in the database, respectively, an error should be sent in lieu of a response.

#### Response
``` javascript
['ProjectDto']
```

### `POST /team/{companyId}`
Creates a new team. If any required fields are missing or the `credentials` passed in is not an admin an error should be sent in lieu of a response.  

#### Request
``` javascript
'TeamRequestDto'
```

#### Response
``` javascript
'TeamDto'
```

### `PATCH /team/{teamId}`
Edits a team. If the `credentials` passed in do not belong to an admin an error should be sent in lieu of a response.  

#### Request
``` javascript
'TeamRequestDto'
```

#### Response
``` javascript
'TeamDto'
```

### `DELETE /team/{id}`
Deletes a team. If the `credentials` passed in is not an admin or the id passed in is invalid or already deleted an error should be sent in lieu of a response.  

#### Request
``` javascript
'CredentialsDto'
```

#### Response
``` javascript
'TeamDto'
```

### `GET /announcements`
Retrieves a list of all non-deleted announcements.

#### Response
``` javascript
['AnnouncementDto']
```

### `POST /announcements/{companyid}`
Creates a new announcement and returns an AnnouncementDto. If the `credentials` passed in do not match those of an active user in the database, returns an error. If the `company` passed in does not match those of an active company in the database, returns an error.

#### Request
``` javascript
'AnnouncementRequestDto'
```

#### Response
``` javascript
'AnnouncementDto'
```

### `DELETE /announcements/{id}`
Deletes the announcement with the specified ID. If the `credentials` passed in do not match those of the author or an admin, returns an error. If the `announcement` passed in does not match those of an active announcement in the database, returns an error.

#### Request
``` javascript
'CredentialsDto'
```

#### Response
``` javascript
'Announcement'
```

### `PATCH /announcements/{id}`
Edits an existing announcement using the announcement id. If `credentials` do not match a user or an admin, returns an error. If the announcement id does not exist in the database, returns an error.

#### Request
``` javascript
'AnnouncementRequestDto'
```

#### Response
``` javascript
'AnnouncementDto'
```

### `POST /projects/{teamId}`
Posts a new project for a team using the team id. `deleted` defaults to `false`. If `credentials` do not match a user, returns an error. If the team id does not match a team, returns an error. Default active field is true.

#### Request
``` javascript
'ProjectRequestDto'
```

#### Response
``` javascript
'ProjectResponseeDto'
```

### `PATCH /projects/{projectId}`
Edits an existing project for a team using the project id. If `credentials` do not match a user, returns an error. If the project id does not exist in the database, returns an error. If a user does not provide new values for the name or description of the project, the project will keep the previous value for that field. Only and admin can edit the active status.

#### Request
``` javascript
'ProjectRequestDto'
```

#### Response
``` javascript
'ProjectResponseeDto'
```

### `DELETE /projects/{projectId}`
Deletes a project if admin credentials are supplied. Accomplished by setting `deleted: true`. Checks `credentials` for validity; returns NotAuthorizedException if password does not correspond to username, or if `user` is not an admin. If no active project is found, returns NotFoundException.
#### Request
``` javascript
'CredentialsDto'
```
#### Response
``` javascript
'ProjectResponseDto'
```