The following data formats will be used at the given endpoints. Note that the username is the Twitter handle you provide.

Route: /auth/login/mentee, method 'GET'  
In the GetAllMentors.js file      
```javascript
Mentors: [{ username: Jqckem, 
    apiId: string,
    age: num,
    firstName: string,
    lastName: string,
    gender: string,
    profession: string,
    topics: [strings],
    aboutme: string }, ...
}
```
***

Route: /auth/login/mentor, method 'GET'
In the MentorLogin.js file
```javascript
Mentors: { username: { 
    apiId: string,
    age: num,
    firstName: string,
    lastName: string,
    gender: string,
    profession: string,
    topics: [strings],
    aboutme: string,
    feedback: [{date: num,
                mentee: string,
                content: string}],
    timeSpentMentoring: num,
    previousMentees: [strings] }
}

MenteeNotes: { username: {notes: [{date: num,
                                   content: string}],...}
}
```
***

Route: /auth/signup/mentor, method 'GET'
```javascript 
 {
isLoginSuccessful: true,
isSignedUp: false,
isMentor: true
}

```

***
Route: /auth/signup/mentee, method 'GET'
```javascript 
{
isLoginSuccessful: true,
isSignedUp: false,
isMentor: false
}
 
```

***

Route: /menteesignup, method: POST

```javascript
Mentees: { username: { 
    apiId: string,
    apiPassword: string,
    age: num,
    firstName: string,
    lastName: string,
    gender: string,
    aboutme: string }
}
```

Route: /setFeedback, method 'POST'

```javascript
{
feedback : "string",
menteeName: name,
date: 01/01/1980
}
```
***
Route: /note, method 'POST' Username is of mentee
```javascript
const options = {
noteType: 'feedbackForm',
menteeUsername: 'string',
mentorUsername: 'string',
note: 'string',
date: 'string'
}
```

