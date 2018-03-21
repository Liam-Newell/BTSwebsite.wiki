# Calendar Event Insertion
This wiki page is created to take note of how the insertion of the event works.  
By experimenting with Google's API explorer, the functionality of the function has been clarified.  

## Requesting to Insert Event
The code block below shows what Google API needs to insert an event on the calendar.  


To begin, the application must be able to make **HTTP requests** to access Google Calendar API. Also, make sure that the authorization function has been implemented (Wiki page can be found [here](https://github.com/hibyguy/BTSwebsite/wiki/Calendar-Feature-Integration)). Then, a **POST URL** is needed to be implemented to make a HTTP request, and it must include the **calendar ID** and the **API key** provided by Google. Optional attributes that can be implemented as part of a post request can be **maxAttendees, sendNotifications, and supportsAttachments**. Once the POST request has been implemented, a request body must be implemented. For this request to be executed properly, the body must implement a start and end dates. The title of the event (summary) and other attributes are considered optional. To add a time to the event, dateTime attribute must be implemented, and it requires a date and time as a string.  

More information about the insert function can be found [here](https://developers.google.com/calendar/v3/reference/events/insert).  
API Explorer that shows how the insert function works can be found [here](https://developers.google.com/apis-explorer/?hl=en_US#p/calendar/v3/calendar.events.insert)  

Project Calendar ID (required to execute insertion request): eskmblui7diket7q64ms95cv58@group.calendar.google.com
```javascript
POST https://www.googleapis.com/calendar/v3/calendars/eskmblui7diket7q64ms95cv58%40group.calendar.google.com/events?key={YOUR_API_KEY}
 
{
 "end": {
  "date": "2018-04-01" //date must be strictly written in this format
 },
 "start": {
  "date": "2018-04-01"
 },
 "summary": "Easter" //Title of the event
}
```
## Sources
**API Explorer**   
https://developers.google.com/apis-explorer/?hl=en_US#p/calendar/v3/calendar.events.insert  

**Event Insertion API**  
https://developers.google.com/calendar/v3/reference/events/insert  

**4 ways for making HTTP(S) requests with Node.js**  
https://codeburst.io/4-ways-for-making-http-s-requests-with-node-js-c524f999942d
