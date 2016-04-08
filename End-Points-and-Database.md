The following data formats will be used at the given endpoints. Note that the username is the Twitter handle you provide.

Route: /auth/login/mentee, method 'GET'        
```javascript
Mentors: { username: { 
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

Route: /mentorsignup, method 'POST'
```javascript 
 Mentors: { username: { 
    apiId: 'mentor-1',
    apiPassword: 'mentor1234',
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
    timeSpentMentoring: num }
}

```

***

Route: /menteesignup, method: POST

```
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

