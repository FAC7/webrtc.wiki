Route: /auth/login/mentee, method 'GET'        
We will send the data back in this form. Note that the username is the Twitter handle you provide.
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
Route: /auth/signup/mentor, method 'POST'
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
    timeSpentMentoring: num }, ...
}

```

***
Route: /auth/signup/mentee, method 'POST'
```javascript 
 Mentees: { username: { 
    apiId: string,
    apiPassword: string,
    age: num,
    firstName: string,
    lastName: string,
    gender: string,
    aboutme: string }, ...
}

```
***

Route: /mentorProfile, method 'GET'
```javascript
{
    Username: name,
    age: 105,
    gender: 'male',
    specialities: ['depression', 'anorexia'],
    background: 'student of psychology',
    status: boolean,
    feedbacks: [...],
    notes: [...]
}
```
***

Route: /setFeedback, method 'POST'
```javascript
{
feedback : "string",
menteeName: name,
date: 01/01/1980
}
```
***
Route: /setNote, method 'POST'
```javascript
{
note : "string",
menteeName: name,
date: 01/01/1980
}
```

