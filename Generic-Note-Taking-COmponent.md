This component is a generic note taking component which requires the options below and will send them to the server. 
endPoints:
'/feedback/{mentorName}',
'/notes/prechat/{menteeName}',
'/notes/postchat/{menteeName}


```javascript
var options = {
 note: 'string',
 menteeName: this.props.menteeUsername,
 mentorName: this.props.mentorusername,
 date: 'dateString'
}

// the types of notes will be 'feedbackForm', 'menteeNotes', 'preChatUpdate'

```

It will send an axios.post('/url', options). (note that axios is a promise based ajax request. To require, import axios from 'axios')
