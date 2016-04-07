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
    timeSpentMentoring: num }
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
    aboutme: string }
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

