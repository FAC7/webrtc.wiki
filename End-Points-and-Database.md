Route: /getAvailableMentors, method 'GET'        
We will send the data back in this form
```javascript
[
  {
    mentorUsername: Sam,
    picture: 'http://image.jpg',
    age: 105,
    gender: 'male',
    specialities: ['depression', 'anorexia'],
    background: 'student of psychology',
    status: boolean
  }, ...
]
```
***
Route: /mentorSignUp, method 'POST'
```javascript 
 {
 mentorUsername: 'SuperJackie',
 name: 'Jackie',
 age: 105,
 gender: 'male',
 specialities: ['depression', 'anorexia'],
 background: 'student of psychology',
 status: boolean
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

