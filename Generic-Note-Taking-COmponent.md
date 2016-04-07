This component is a generic note taking component which requires the options below and will send them to the server. 

```javascript
var options = {
 noteType: this.props.noteType
 note: 'string',
 menteeName: this.props.menteeUsername,
 mentorName: this.props.mentorusername,
 date: 'dateString'
}

// the types of notes will be 'feedbackForm', 'menteeNotes', 'preChatUpdate'

```

It will send an axios.post('/getNotes', options). (note that axios is a promise based ajax request. To require, import axios from 'axios')
